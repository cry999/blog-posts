---
title: "ポケットWiFiで一部のサイトだけ繋がらない謎を追ったら、犯人はブリッジモードだった"
emoji: "📡"
type: "tech"
topics:
  - "network"
  - "wifi"
  - "ipv6"
  - "dhcp"
  - "macos"
published: false
---

<!-- 叩き台（骨子）。箇条書きは議論用で、仕上げで文章化する -->
<!-- 公開前の注意: MAC アドレス、IPv6 のグローバルアドレス、SSID、Tailscale のノード名などはマスクする（本文では xx で伏せてある） -->

## はじめに

- 症状: 繋がるサイトと繋がらないサイトがある。どこが悪いのか見当がつかない
- この記事は、原因を 1 つずつ確認していった体験記
- 結論を先に: ポケット WiFi が**ブリッジモード**になっていて、端末に IPv4 が配られず IPv6 だけで通信していた

## 前提: ポケット WiFi でインターネットに出るまでの仕組み

<!-- 読者が後半の推理についてこれるように、先に地図を渡すパート -->

- 経路: 端末 ─(Wi-Fi)─ ポケット WiFi ─(4G/5G)─ 基地局 ─ 通信会社の網 ─ CGNAT ─ インターネット
- ポケット WiFi が通信会社からもらうもの
  - IPv4 を 1 つ: 通信会社の網の内側でだけ使えるアドレス（CGNAT の内側）
    - 今回は `100.x`（`100.64.0.0/10`）のときと `10.x` のときがあった。図では `100.x` と表記する
  - IPv6 のプレフィックス（/64）: 端末ごとに配れるほど広い
- IPv4 と IPv6 で、端末へのアドレスの配り方が違う
  - IPv4: DHCP（端末が「ください」と言い、ルーターが「どうぞ」と返す）
  - IPv6: ルーター広告（RA）を受けて端末が自分でアドレスを作る（SLAAC）
    - RA はブロードキャストではなく、全ノード宛てのマルチキャスト（`ff02::1`）で定期的に送られる。IPv6 にはブロードキャスト自体が無い（RFC 4861、SLAAC は RFC 4862）
- ルーターモード（通常）
  - 接続している端末に、DHCP で `192.168.x.x` を割り当てる
  - 外に出るときに自分の `100.x` へ NAT。通信会社の CGNAT と合わせて二重 NAT になるが、携帯回線では普通
  - 外から来る通信は NAT とファイアウォールで止まる

```html-embed
<div class="wrap">
<div class="top"><b>ルーターモードでのポケット WiFi の役割</b>
<span class="lg"><i class="sw on"></i>働いている <i class="sw stop"></i>停止 <i class="sw warn"></i>動きが変わる</span></div>
<div class="mode ">
  <div class="head"><span class="tag ok">ルーターモード</span>（通常・今の設定）</div>
  <div class="grid">
    <div class="devs"><div class="dev "><svg viewBox="0 0 48 48"><rect x="9" y="9" width="30" height="21" rx="2" fill="#dbeafe" stroke="#1e3a8a" stroke-width="2.5"/><path d="M4 34h40l-3 5H7z" fill="#1e3a8a"/></svg><div><b>端末 A</b><br><span class="chip lan">192.168.x.10</span> <span class="ok-t">✓</span></div></div><div class="dev "><svg viewBox="0 0 48 48"><rect x="15" y="5" width="18" height="38" rx="3" fill="#dbeafe" stroke="#1e3a8a" stroke-width="2.5"/><circle cx="24" cy="38" r="2" fill="#1e3a8a"/></svg><div><b>端末 B</b><br><span class="chip lan">192.168.x.11</span> <span class="ok-t">✓</span></div></div></div>
    <div class="link">Wi-Fi<div class="line"></div></div>
    <div class="router">
      <div class="rt">ポケット WiFi の中身</div>
      <div class="pipe">
        <div class="cell on side"><svg viewBox="0 0 24 24" class="ic"><path d="M3 9a13 13 0 0 1 18 0M6.5 12.5a8 8 0 0 1 11 0M10 16a3 3 0 0 1 4 0" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"/><circle cx="12" cy="19" r="1.4" fill="currentColor"/></svg><div><b>Wi-Fi 親機</b><div class="d">WPA3 で暗号化</div></div></div><span class="arr">→</span>
        <div class="rf"><span class="rf-l">ルーター機能</span>
          <div class="rf-row"><div class="cell on "><svg viewBox="0 0 24 24" class="ic"><path d="M4 8h14l-3-3M20 16H6l3 3" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg><div><b>NAT</b><div class="d"><span class="chip lan">192.168.x</span> ⇄ <span class="chip wan">100.x</span></div></div></div><span class="arr">→</span><div class="cell on "><svg viewBox="0 0 24 24" class="ic"><path d="M12 3l7 3v5c0 5-3 8-7 10-4-2-7-5-7-10V6z" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/></svg><div><b>ファイアウォール</b><div class="d">外からの接続を遮断</div></div></div></div>
          <div class="rf-row"><div class="cell on wide"><svg viewBox="0 0 24 24" class="ic"><path d="M3 12V4h8l10 10-8 8z" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/><circle cx="7.5" cy="8.5" r="1.5" fill="currentColor"/></svg><div><b>DHCP（IPv4）</b><div class="d">接続している端末に <span class="chip lan">192.168.x</span> を割り当てる</div></div></div></div>
        </div><span class="arr">→</span>
        <div class="cell on side"><svg viewBox="0 0 24 24" class="ic"><path d="M12 10v11M8 21h8M8 6a5 5 0 0 0 0 7M16 6a5 5 0 0 1 0 7" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"/><circle cx="12" cy="9" r="1.6" fill="currentColor"/></svg><div><b>モデム</b><div class="d">回線から <span class="chip wan">100.x</span> と IPv6 を受け取る</div></div></div>
      </div>
      <div class="v6row"><div class="cell on wide"><svg viewBox="0 0 24 24" class="ic"><path d="M3 12V4h8l10 10-8 8z" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/><circle cx="7.5" cy="8.5" r="1.5" fill="currentColor"/></svg><div><b>RA（IPv6）</b><div class="d"><span class="chip v6">2001:268:…</span> の範囲を全端末にマルチキャストで通知</div></div></div></div>
    </div>
    <div class="link">4G/5G<div class="line wave"></div></div>
    <div class="box"><svg viewBox="0 0 48 48"><path d="M24 14L15 44M24 14l9 30M18.5 33h11M20.5 25h7" fill="none" stroke="#1e3a8a" stroke-width="2.5" stroke-linecap="round"/><circle cx="24" cy="12" r="3" fill="#1e3a8a"/><path d="M14 6a14 14 0 0 0 0 12M34 6a14 14 0 0 1 0 12" fill="none" stroke="#2563eb" stroke-width="2.5" stroke-linecap="round"/></svg><b>通信会社</b><div class="d">CGNAT<br><span class="chip wan">100.x</span> → グローバル</div><div class="cl"><svg viewBox="0 0 64 44"><path d="M18 38h30a10 10 0 0 0 0-20 14 14 0 0 0-27-3A11 11 0 0 0 18 38z" fill="#f1f5f9" stroke="#475569" stroke-width="2.5"/></svg><b>インターネット</b></div></div>
  </div>
  <div class="note">回線の IPv4 <span class="chip wan">100.x</span> はポケット WiFi が持ち、ルーター機能が端末と回線の間を取り持つ</div>
</div>
</div>
<style>
  .wrap { background:#fff; color:#1f2937; font-family:-apple-system,"Hiragino Sans","Noto Sans JP",sans-serif; font-size:12px; line-height:1.45; padding:14px; border-radius:10px; overflow-x:auto; }
  .top { display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:6px; margin-bottom:10px; min-width:640px; }
  .chip { display:inline-block; padding:0 4px; border-radius:4px; font-family:ui-monospace,Menlo,monospace; font-size:10.5px; }
  .chip.lan { background:#dcfce7; color:#166534; } .chip.wan { background:#ffedd5; color:#9a3412; font-weight:bold; }
  .chip.v6 { background:#ede9fe; color:#5b21b6; } .chip.none { background:#fee2e2; color:#991b1b; }
  .chip.cmd { background:#1f2937; color:#f9fafb; }
  .ok-t { color:#16a34a; font-weight:bold; } .ng-t { color:#dc2626; font-weight:bold; }
  .ic { width:18px; height:18px; flex:none; }
  .lg { font-size:11px; color:#475569; }
  .sw { display:inline-block; width:10px; height:10px; border-radius:3px; margin:0 3px 0 8px; vertical-align:-1px; }
  .sw.on { background:#dcfce7; border:1.5px solid #16a34a; } .sw.stop { background:#f1f5f9; border:1.5px dashed #94a3b8; } .sw.warn { background:#fee2e2; border:1.5px solid #dc2626; }
  .mode { border:1px solid #cbd5e1; border-radius:10px; padding:10px; min-width:640px; background:#f8fafc; }
  .bad-mode { background:#fff7f7; border-color:#fecaca; }
  .head { font-weight:bold; margin-bottom:8px; }
  .tag { display:inline-block; padding:1px 8px; border-radius:999px; color:#fff; margin-right:4px; }
  .tag.ok { background:#2563eb; } .tag.ng { background:#dc2626; }
  .grid { display:flex; align-items:center; }
  .devs { display:flex; flex-direction:column; gap:8px; width:104px; flex:none; }
  .dev { display:flex; align-items:center; gap:4px; background:#fff; border:1.5px solid #94a3b8; border-radius:8px; padding:4px; font-size:11px; }
  .dev svg { width:26px; height:26px; flex:none; }
  .dev.off { border-style:dashed; color:#64748b; }
  .link { flex:none; width:34px; text-align:center; font-size:10px; color:#475569; }
  .line { border-top:2px solid #64748b; margin:2px 2px 0; position:relative; }
  .line::after { content:""; position:absolute; right:-2px; top:-6px; border:5px solid transparent; border-left:7px solid #64748b; }
  .line.wave { border-top-style:dotted; }
  .router { border:2px solid #2563eb; border-radius:10px; background:#fff; padding:6px; flex:1; min-width:0; }
  .bad-mode .router { border-color:#dc2626; }
  .rt { font-weight:bold; text-align:center; margin-bottom:4px; }
  .pipe { display:flex; align-items:center; gap:2px; }
  .arr { color:#64748b; font-size:11px; }
  .rf { flex:1; border:2px dashed #2563eb; border-radius:8px; padding:18px 4px 4px; position:relative; background:#f8fbff; }
  .bad-mode .rf { border-color:#94a3b8; background:#f8fafc; }
  .rf-l { position:absolute; top:2px; left:6px; font-size:10.5px; font-weight:bold; color:#1d4ed8; }
  .bad-mode .rf-l { color:#64748b; }
  .rf-row { display:flex; gap:4px; }
  .rf-row + .rf-row { margin-top:4px; }
  .cell { display:flex; gap:3px; border-radius:6px; padding:4px 3px; font-size:10.5px; flex-direction:column; align-items:center; text-align:center; flex:1; min-width:0; }
  .cell.side { flex:none; width:70px; }
  .cell.wide { flex-direction:row; text-align:left; }
  .cell b { font-size:11px; }
  .cell .d { color:#334155; }
  .cell.on { background:#f0fdf4; border:1.5px solid #16a34a; color:#166534; }
  .cell.stop { background:#f1f5f9; border:1.5px dashed #94a3b8; color:#94a3b8; }
  .cell.stop b { text-decoration:line-through; } .cell.stop .d { color:#94a3b8; }
  .cell.warn { background:#fef2f2; border:1.5px solid #dc2626; color:#991b1b; }
  .v6row { margin-top:6px; display:flex; }
  .box { background:#fff; border:1.5px solid #94a3b8; border-radius:8px; padding:5px; text-align:center; width:86px; flex:none; font-size:11px; }
  .box svg { width:30px; height:26px; display:block; margin:0 auto; }
  .box .d { color:#334155; font-size:10.5px; }
  .cl { border-top:1px dashed #cbd5e1; margin-top:5px; padding-top:3px; }
  small { color:#b91c1c; }
  .note { margin-top:8px; font-size:11px; color:#334155; }
</style>
```

- ブリッジモード（今回の機種 Speed Wi-Fi DOCK 5G 01 / CPS01 の[取扱説明書 詳細版](https://www.uqwimax.jp/wimax/files/terms/cps01_torisetsu_shousai.pdf)より）
  - 「ブリッジモード」をオンにすると、ルーター機能を停止し、接続できる端末は 1 台だけになります（p.56、5-6）
  - ブリッジモードで起動後は、最初の 1 台だけ接続できます（p.56、注意）
  - 本来の想定は、ドックにつないだ有線 LAN 接続での利用（p.42、3-3）
  - 「ブリッジモード」が指す中身はメーカーによって違うので、ここではこの機種のマニュアルの記述だけを根拠にする

```html-embed
<div class="wrap">
<div class="top"><b>ブリッジモードでのポケット WiFi の役割</b>
<span class="lg"><i class="sw on"></i>働いている <i class="sw stop"></i>停止 <i class="sw warn"></i>動きが変わる</span></div>
<div class="mode bad-mode">
  <div class="head"><span class="tag ng">ブリッジモード</span>（今回のトラブル時）</div>
  <div class="grid">
    <div class="devs"><div class="dev "><svg viewBox="0 0 48 48"><rect x="9" y="9" width="30" height="21" rx="2" fill="#dbeafe" stroke="#1e3a8a" stroke-width="2.5"/><path d="M4 34h40l-3 5H7z" fill="#1e3a8a"/></svg><div><b>端末 A</b><br><span class="chip wan">100.x</span> <span class="ok-t">✓</span><br><small>回線にほぼ直結</small></div></div><div class="dev off"><svg viewBox="0 0 48 48"><rect x="15" y="5" width="18" height="38" rx="3" fill="#f1f5f9" stroke="#94a3b8" stroke-width="2.5"/><circle cx="24" cy="38" r="2" fill="#94a3b8"/></svg><div><b>端末 B</b><br><span class="chip none">IPv4 なし</span> <span class="ng-t">✕</span></div></div></div>
    <div class="link">Wi-Fi<div class="line"></div></div>
    <div class="router">
      <div class="rt">ポケット WiFi の中身</div>
      <div class="pipe">
        <div class="cell on side"><svg viewBox="0 0 24 24" class="ic"><path d="M3 9a13 13 0 0 1 18 0M6.5 12.5a8 8 0 0 1 11 0M10 16a3 3 0 0 1 4 0" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"/><circle cx="12" cy="19" r="1.4" fill="currentColor"/></svg><div><b>Wi-Fi 親機</b><div class="d">WPA3 で暗号化</div></div></div><span class="arr">→</span>
        <div class="rf"><span class="rf-l">ルーター機能</span>
          <div class="rf-row"><div class="cell stop "><svg viewBox="0 0 24 24" class="ic"><path d="M4 8h14l-3-3M20 16H6l3 3" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg><div><b>NAT</b><div class="d">停止</div></div></div><span class="arr">→</span><div class="cell stop "><svg viewBox="0 0 24 24" class="ic"><path d="M12 3l7 3v5c0 5-3 8-7 10-4-2-7-5-7-10V6z" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/></svg><div><b>ファイアウォール</b><div class="d">停止</div></div></div></div>
          <div class="rf-row"><div class="cell warn wide"><svg viewBox="0 0 24 24" class="ic"><path d="M3 12V4h8l10 10-8 8z" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/><circle cx="7.5" cy="8.5" r="1.5" fill="currentColor"/></svg><div><b>DHCP（IPv4）</b><div class="d">最初の 1 台にだけ <span class="chip wan">100.x</span> を割り当てる（観測）</div></div></div></div>
        </div><span class="arr">→</span>
        <div class="cell on side"><svg viewBox="0 0 24 24" class="ic"><path d="M12 10v11M8 21h8M8 6a5 5 0 0 0 0 7M16 6a5 5 0 0 1 0 7" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"/><circle cx="12" cy="9" r="1.6" fill="currentColor"/></svg><div><b>モデム</b><div class="d">回線から <span class="chip wan">100.x</span> と IPv6 を受け取る</div></div></div>
      </div>
      <div class="v6row"><div class="cell on wide"><svg viewBox="0 0 24 24" class="ic"><path d="M3 12V4h8l10 10-8 8z" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/><circle cx="7.5" cy="8.5" r="1.5" fill="currentColor"/></svg><div><b>RA（IPv6）</b><div class="d"><span class="chip v6">2001:268:…</span> の範囲を全端末にマルチキャストで通知</div></div></div></div>
    </div>
    <div class="link">4G/5G<div class="line wave"></div></div>
    <div class="box"><svg viewBox="0 0 48 48"><path d="M24 14L15 44M24 14l9 30M18.5 33h11M20.5 25h7" fill="none" stroke="#1e3a8a" stroke-width="2.5" stroke-linecap="round"/><circle cx="24" cy="12" r="3" fill="#1e3a8a"/><path d="M14 6a14 14 0 0 0 0 12M34 6a14 14 0 0 1 0 12" fill="none" stroke="#2563eb" stroke-width="2.5" stroke-linecap="round"/></svg><b>通信会社</b><div class="d">CGNAT<br><span class="chip wan">100.x</span> → グローバル</div><div class="cl"><svg viewBox="0 0 64 44"><path d="M18 38h30a10 10 0 0 0 0-20 14 14 0 0 0-27-3A11 11 0 0 0 18 38z" fill="#f1f5f9" stroke="#475569" stroke-width="2.5"/></svg><b>インターネット</b></div></div>
  </div>
  <div class="note">マニュアル: ルーター機能を停止し、接続できるのは最初の 1 台だけ。IPv6 の RA はルーター機能の外で動き続けていた（観測）</div>
</div>
</div>
<style>
  .wrap { background:#fff; color:#1f2937; font-family:-apple-system,"Hiragino Sans","Noto Sans JP",sans-serif; font-size:12px; line-height:1.45; padding:14px; border-radius:10px; overflow-x:auto; }
  .top { display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:6px; margin-bottom:10px; min-width:640px; }
  .chip { display:inline-block; padding:0 4px; border-radius:4px; font-family:ui-monospace,Menlo,monospace; font-size:10.5px; }
  .chip.lan { background:#dcfce7; color:#166534; } .chip.wan { background:#ffedd5; color:#9a3412; font-weight:bold; }
  .chip.v6 { background:#ede9fe; color:#5b21b6; } .chip.none { background:#fee2e2; color:#991b1b; }
  .chip.cmd { background:#1f2937; color:#f9fafb; }
  .ok-t { color:#16a34a; font-weight:bold; } .ng-t { color:#dc2626; font-weight:bold; }
  .ic { width:18px; height:18px; flex:none; }
  .lg { font-size:11px; color:#475569; }
  .sw { display:inline-block; width:10px; height:10px; border-radius:3px; margin:0 3px 0 8px; vertical-align:-1px; }
  .sw.on { background:#dcfce7; border:1.5px solid #16a34a; } .sw.stop { background:#f1f5f9; border:1.5px dashed #94a3b8; } .sw.warn { background:#fee2e2; border:1.5px solid #dc2626; }
  .mode { border:1px solid #cbd5e1; border-radius:10px; padding:10px; min-width:640px; background:#f8fafc; }
  .bad-mode { background:#fff7f7; border-color:#fecaca; }
  .head { font-weight:bold; margin-bottom:8px; }
  .tag { display:inline-block; padding:1px 8px; border-radius:999px; color:#fff; margin-right:4px; }
  .tag.ok { background:#2563eb; } .tag.ng { background:#dc2626; }
  .grid { display:flex; align-items:center; }
  .devs { display:flex; flex-direction:column; gap:8px; width:104px; flex:none; }
  .dev { display:flex; align-items:center; gap:4px; background:#fff; border:1.5px solid #94a3b8; border-radius:8px; padding:4px; font-size:11px; }
  .dev svg { width:26px; height:26px; flex:none; }
  .dev.off { border-style:dashed; color:#64748b; }
  .link { flex:none; width:34px; text-align:center; font-size:10px; color:#475569; }
  .line { border-top:2px solid #64748b; margin:2px 2px 0; position:relative; }
  .line::after { content:""; position:absolute; right:-2px; top:-6px; border:5px solid transparent; border-left:7px solid #64748b; }
  .line.wave { border-top-style:dotted; }
  .router { border:2px solid #2563eb; border-radius:10px; background:#fff; padding:6px; flex:1; min-width:0; }
  .bad-mode .router { border-color:#dc2626; }
  .rt { font-weight:bold; text-align:center; margin-bottom:4px; }
  .pipe { display:flex; align-items:center; gap:2px; }
  .arr { color:#64748b; font-size:11px; }
  .rf { flex:1; border:2px dashed #2563eb; border-radius:8px; padding:18px 4px 4px; position:relative; background:#f8fbff; }
  .bad-mode .rf { border-color:#94a3b8; background:#f8fafc; }
  .rf-l { position:absolute; top:2px; left:6px; font-size:10.5px; font-weight:bold; color:#1d4ed8; }
  .bad-mode .rf-l { color:#64748b; }
  .rf-row { display:flex; gap:4px; }
  .rf-row + .rf-row { margin-top:4px; }
  .cell { display:flex; gap:3px; border-radius:6px; padding:4px 3px; font-size:10.5px; flex-direction:column; align-items:center; text-align:center; flex:1; min-width:0; }
  .cell.side { flex:none; width:70px; }
  .cell.wide { flex-direction:row; text-align:left; }
  .cell b { font-size:11px; }
  .cell .d { color:#334155; }
  .cell.on { background:#f0fdf4; border:1.5px solid #16a34a; color:#166534; }
  .cell.stop { background:#f1f5f9; border:1.5px dashed #94a3b8; color:#94a3b8; }
  .cell.stop b { text-decoration:line-through; } .cell.stop .d { color:#94a3b8; }
  .cell.warn { background:#fef2f2; border:1.5px solid #dc2626; color:#991b1b; }
  .v6row { margin-top:6px; display:flex; }
  .box { background:#fff; border:1.5px solid #94a3b8; border-radius:8px; padding:5px; text-align:center; width:86px; flex:none; font-size:11px; }
  .box svg { width:30px; height:26px; display:block; margin:0 auto; }
  .box .d { color:#334155; font-size:10.5px; }
  .cl { border-top:1px dashed #cbd5e1; margin-top:5px; padding-top:3px; }
  small { color:#b91c1c; }
  .note { margin-top:8px; font-size:11px; color:#334155; }
</style>
```

- マニュアルに書かれていない部分（今回の観測）
  - ブリッジモード中、端末は DHCP で回線側のアドレス（`100.x` や `10.x`）を受け取っていた（NAT が止まり、回線のアドレスがそのまま渡っていた）
    - DNS サーバーも通信会社のもの（`111.87.221.x`）がそのまま配られた
    - ブリッジモードにした直後は IPv4 が無く、少し待つと配られた
  - 再起動前は、プライベート Wi-Fi アドレス（固定）でもオフ（本来の MAC）でも IPv4 が取れなかった
  - 再起動後は、オフでも固定でも IPv4 が取れた。MAC を変えたこと自体が原因とは言い切れない
  - 再起動前に何が「1 台目」の枠を握っていたのかは未解明（要確認: 古い接続や割り当てが残っていた可能性）
  - DHCP の割り当てがリース期限まで端末に紐づくこと自体は RFC 2131 の仕組み
- 2 つのモードの使い分け（推測を含む）
  - ルーターモード: ポケット WiFi だけで完結させる普通の使い方。スマホや PC など複数の端末を Wi-Fi でつなげて、NAT とファイアウォールの内側で守られる
  - ブリッジモード: ドックの有線 LAN の先に自前のルーター（家庭用 Wi-Fi ルーターなど）を置き、ルーターの仕事をそちらに任せたいとき。マニュアルも有線 LAN 接続での利用を前提にしている（p.42）
    - 推測: ルーターを二重にしない（二重 NAT を避ける）、自前ルーターの機能（VPN、細かいファイアウォール設定、多数の端末の管理など）を使う、といった目的
  - Wi-Fi で端末を直接つなぐ使い方なら、ルーターモード一択

## 調査 1: まず DNS を疑う

- 繋がらないサイトと繋がるサイトを並べて比較するループを書いた
  - `dig` で A / AAAA、既定 DNS と `1.1.1.1` の両方
  - `curl -4` / `curl -6` で IPv4 / IPv6 別に HTTP ステータス
- 結果: **すべて**名前解決でタイムアウト。外部 DNS（`1.1.1.1`）にも届かない
- → DNS の設定ミスではなく、もっと手前で詰まっている
- 注意: この比較に使った 3 サイトは仮の例で、実際に「繋がる」と感じていたサイトは入っていない
  - example.com と zenn.dev は IPv6 にも対応しているのに、IPv6 でも名前解決の段階で失敗している
  - 後の調査で分かる「IPv6 は通っていた」と食い違う
  - 追加実験: ルーターモードに戻したあと、端末の IPv4 を止めて「IPv6 だけ」の状態を再現し、Tailscale のオン・オフで比べた
    - どちらでも名前解決はでき、IPv6 対応の example.com と zenn.dev は IPv6 で `200`、IPv4 しか無い github.com は失敗
    - → Tailscale は名前解決の失敗の原因ではなかった
  - 追加実験 2: ブリッジモードに戻し、Tailscale のオン・オフ、IPv4 のあり・なしの組み合わせで本体の DNS（`fe80::…`）と外部の DNS を比べた
    - どの組み合わせでも名前解決はでき、IPv6 で example.com に繋がった
    - → 「ブリッジモードで DNS 中継が止まる」わけでもなかった
  - 結論: 当時の「名前解決の全滅」は再現できなかった。DHCP が応答しなくなっていたのと同じく、本体が一時的に詰まっていた状態（再起動で解消）の一部だった可能性が高い（原因は未解明）
  - ブラウザで一部のサイトが開けたのは、DNS のキャッシュが残っていたサイトだった可能性がある（要確認）

```html-embed
<div class="wrap"><div class="ov">
<div class="top"><b>調査 1: 名前解決できるか</b><span class="what">調べたもの: DNS（ドメイン名 → IP アドレス）</span></div>
<div class="cols">
  <div class="col term"><div class="ch"><svg viewBox="0 0 48 48"><rect x="9" y="9" width="30" height="21" rx="2" fill="#dbeafe" stroke="#1e3a8a" stroke-width="2.5"/><path d="M4 34h40l-3 5H7z" fill="#1e3a8a"/></svg>端末</div><div class="c hl"><span class="st"></span><b>アプリ</b><br><span class="chip cmd">dig</span> <span class="chip cmd">curl</span> <span class="chip cmd">ping</span></div><div class="c hl bad"><span class="st">✕</span><b>DNS 設定</b><br><span class="chip">100.100.100.100</span>（Tailscale）</div><div class="c"><span class="st"></span><b>ルーティングテーブル</b><br>IPv4 / IPv6 の出口</div><div class="c"><span class="st"></span><b>アドレス</b><br>IPv4 ／ IPv6</div><div class="c"><span class="st"></span><b>DHCP クライアント</b><br>IPv4 アドレスを要求</div></div>
  <div class="lk"><div class="a hl bad">DNS 問い合わせ<div class="ln"><span class="x">✕</span></div></div></div>
  <div class="col pw"><div class="ch"><svg viewBox="0 0 64 48"><path d="M20 14a17 17 0 0 1 24 0M25 19a10 10 0 0 1 14 0" fill="none" stroke="#2563eb" stroke-width="3" stroke-linecap="round"/><rect x="10" y="24" width="44" height="18" rx="5" fill="#e0e7ff" stroke="#1e3a8a" stroke-width="2.5"/><circle cx="20" cy="33" r="2.5" fill="#16a34a"/><circle cx="28" cy="33" r="2.5" fill="#16a34a"/></svg>ポケット WiFi</div><div class="c"><span class="st"></span><b>DHCP サーバー</b><br>IPv4 アドレスを割り当て</div><div class="c"><span class="st"></span><b>RA</b><br>IPv6 の範囲を通知</div><div class="c"><span class="st"></span><b>中継</b><br>パケットを回線へ</div></div>
  <div class="lk"><div class="a"><div class="ln"></div></div></div>
  <div class="col net"><div class="ch"><svg viewBox="0 0 64 44"><path d="M18 38h30a10 10 0 0 0 0-20 14 14 0 0 0-27-3A11 11 0 0 0 18 38z" fill="#f1f5f9" stroke="#475569" stroke-width="2.5"/></svg>インターネット</div><div class="c hl bad"><span class="st">✕</span><b>DNS サーバー</b><br><span class="chip">1.1.1.1</span></div><div class="c"><span class="st"></span><b>Web サイト</b><br>github.com など</div></div>
</div>
<div class="res">既定の DNS（Tailscale）にも外部の DNS（1.1.1.1）にも届かず timed out → DNS の設定ではなく、もっと手前で詰まっている</div>
</div></div>
<style>
  .wrap { background:#fff; color:#1f2937; font-family:-apple-system,"Hiragino Sans","Noto Sans JP",sans-serif; font-size:12px; line-height:1.45; padding:14px; border-radius:10px; overflow-x:auto; }
  .top { display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:6px; margin-bottom:10px; min-width:640px; }
  .chip { display:inline-block; padding:0 4px; border-radius:4px; font-family:ui-monospace,Menlo,monospace; font-size:10.5px; }
  .chip.lan { background:#dcfce7; color:#166534; } .chip.wan { background:#ffedd5; color:#9a3412; font-weight:bold; }
  .chip.v6 { background:#ede9fe; color:#5b21b6; } .chip.none { background:#fee2e2; color:#991b1b; }
  .chip.cmd { background:#1f2937; color:#f9fafb; }
  .ok-t { color:#16a34a; font-weight:bold; } .ng-t { color:#dc2626; font-weight:bold; }
  .ic { width:18px; height:18px; flex:none; }
  .ov { min-width:640px; }
  .what { display:inline-block; background:#eff6ff; color:#1d4ed8; border:1px solid #bfdbfe; border-radius:999px; padding:1px 10px; font-size:11px; font-weight:bold; }
  .cols { display:flex; align-items:stretch; }
  .col { border:1.5px solid #cbd5e1; border-radius:10px; padding:6px; background:#f8fafc; display:flex; flex-direction:column; gap:4px; }
  .col.term { width:205px; } .col.pw { width:150px; } .col.net { width:120px; }
  .ch { display:flex; align-items:center; gap:4px; font-weight:bold; font-size:11.5px; }
  .ch svg { width:26px; height:22px; flex:none; }
  .c { border:1.5px solid #cbd5e1; border-radius:6px; padding:3px 5px; font-size:10.5px; background:#fff; color:#64748b; opacity:.45; }
  .c b { font-size:10.5px; }
  .c.hl { opacity:1; border:2px solid #2563eb; background:#eff6ff; color:#1f2937; box-shadow:0 0 0 3px #dbeafe; }
  .c.hl.bad { border-color:#dc2626; background:#fef2f2; box-shadow:0 0 0 3px #fee2e2; }
  .c.hl.good { border-color:#16a34a; background:#f0fdf4; box-shadow:0 0 0 3px #dcfce7; }
  .c .st { float:right; font-weight:bold; }
  .c.bad .st { color:#dc2626; } .c.good .st { color:#16a34a; }
  .lk { flex:1; display:flex; flex-direction:column; justify-content:center; gap:14px; padding:0 4px; min-width:56px; }
  .a { text-align:center; font-size:10px; color:#94a3b8; position:relative; opacity:.5; }
  .a.hl { color:#1f2937; opacity:1; font-weight:bold; }
  .a .ln { border-top:2px solid #cbd5e1; margin:3px 0; position:relative; }
  .a.hl .ln { border-top-color:#2563eb; }
  .a.hl.bad .ln { border-top-color:#dc2626; border-top-style:dashed; }
  .a .ln::after { content:""; position:absolute; right:-2px; top:-6px; border:5px solid transparent; border-left:7px solid #cbd5e1; }
  .a.hl .ln::after { border-left-color:#2563eb; } .a.hl.bad .ln::after { border-left-color:#dc2626; }
  .a.back .ln::after { right:auto; left:-2px; border-left:5px solid transparent; border-right:7px solid #cbd5e1; }
  .a.hl.back.bad .ln::after { border-right-color:#dc2626; border-left-color:transparent; }
  .a .x { position:absolute; left:50%; top:-9px; transform:translateX(-50%); color:#dc2626; font-size:16px; background:#fff; line-height:1; }
  .a .x.start { left:6px; }
  .res { margin-top:10px; font-size:11.5px; border-top:1px dashed #cbd5e1; padding-top:6px; }
</style>
```

```bash
hosts=(example.com github.com zenn.dev)
for h in $hosts; do
  echo "== $h"
  echo "A(既定DNS):    $(dig +short +time=3 +tries=1 $h A 2>&1 | tr '\n' ' ')"
  echo "AAAA(既定DNS): $(dig +short +time=3 +tries=1 $h AAAA 2>&1 | tr '\n' ' ')"
  echo "A(1.1.1.1):    $(dig +short +time=3 +tries=1 @1.1.1.1 $h A 2>&1 | tr '\n' ' ')"
  echo "IPv4: $(curl -4 -sS -o /dev/null -w '%{http_code} %{time_total}s' --max-time 10 https://$h 2>&1)"
  echo "IPv6: $(curl -6 -sS -o /dev/null -w '%{http_code} %{time_total}s' --max-time 10 https://$h 2>&1)"
done
```

- 実行結果（抜粋）

```text
== example.com
A(既定DNS):    ;; connection timed out; no servers could be reached
AAAA(既定DNS): ;; connection timed out; no servers could be reached
A(1.1.1.1):    ;; connection timed out; no servers could be reached
IPv4: curl: (28) Resolving timed out after 10002 milliseconds
000 10.002357s
IPv6: curl: (28) Resolving timed out after 10002 milliseconds
000 10.002228s
== github.com
A(既定DNS):    ;; connection timed out; no servers could be reached
AAAA(既定DNS): ;; connection timed out; no servers could be reached
A(1.1.1.1):    ;; connection timed out; no servers could be reached
IPv4: curl: (28) Resolving timed out after 10003 milliseconds
000 10.004007s
IPv6: curl: (28) Resolving timed out after 10005 milliseconds
000 10.005676s
```

## 調査 2: IP を直打ちしても外に出られない

- `ping 1.1.1.1` → `No route to host`
- `route -n get default` → `not in table`（IPv4 のデフォルトルートが無い）
- `scutil --dns` を見たら DNS が `100.100.100.100`
  - Tailscale の MagicDNS だった
  - Tailscale は真犯人ではない（オフにしても IPv4 は取れず、追加実験でも名前解決への影響はなかった）

```html-embed
<div class="wrap"><div class="ov">
<div class="top"><b>調査 2: IP アドレス直打ちで外に出られるか</b><span class="what">調べたもの: IP の経路（ルーティング）</span></div>
<div class="cols">
  <div class="col term"><div class="ch"><svg viewBox="0 0 48 48"><rect x="9" y="9" width="30" height="21" rx="2" fill="#dbeafe" stroke="#1e3a8a" stroke-width="2.5"/><path d="M4 34h40l-3 5H7z" fill="#1e3a8a"/></svg>端末</div><div class="c hl"><span class="st"></span><b>アプリ</b><br><span class="chip cmd">dig</span> <span class="chip cmd">curl</span> <span class="chip cmd">ping</span></div><div class="c"><span class="st"></span><b>DNS 設定</b><br><span class="chip">100.100.100.100</span>（Tailscale）</div><div class="c hl bad"><span class="st">✕</span><b>ルーティングテーブル</b><br>IPv4 の出口（default）が<b>無い</b></div><div class="c"><span class="st"></span><b>アドレス</b><br>IPv4 ／ IPv6</div><div class="c"><span class="st"></span><b>DHCP クライアント</b><br>IPv4 アドレスを要求</div></div>
  <div class="lk"><div class="a hl bad">1.1.1.1 へ（DNS なし）<div class="ln"><span class="x start">✕</span></div></div></div>
  <div class="col pw"><div class="ch"><svg viewBox="0 0 64 48"><path d="M20 14a17 17 0 0 1 24 0M25 19a10 10 0 0 1 14 0" fill="none" stroke="#2563eb" stroke-width="3" stroke-linecap="round"/><rect x="10" y="24" width="44" height="18" rx="5" fill="#e0e7ff" stroke="#1e3a8a" stroke-width="2.5"/><circle cx="20" cy="33" r="2.5" fill="#16a34a"/><circle cx="28" cy="33" r="2.5" fill="#16a34a"/></svg>ポケット WiFi</div><div class="c"><span class="st"></span><b>DHCP サーバー</b><br>IPv4 アドレスを割り当て</div><div class="c"><span class="st"></span><b>RA</b><br>IPv6 の範囲を通知</div><div class="c"><span class="st"></span><b>中継</b><br>パケットを回線へ</div></div>
  <div class="lk"><div class="a"><div class="ln"></div></div></div>
  <div class="col net"><div class="ch"><svg viewBox="0 0 64 44"><path d="M18 38h30a10 10 0 0 0 0-20 14 14 0 0 0-27-3A11 11 0 0 0 18 38z" fill="#f1f5f9" stroke="#475569" stroke-width="2.5"/></svg>インターネット</div><div class="c"><span class="st"></span><b>DNS サーバー</b><br><span class="chip">1.1.1.1</span></div><div class="c"><span class="st"></span><b>Web サイト</b><br>github.com など</div></div>
</div>
<div class="res">IPv4 の出口が端末に無いので、パケットが端末から出ていかない（No route to host）</div>
</div></div>
<style>
  .wrap { background:#fff; color:#1f2937; font-family:-apple-system,"Hiragino Sans","Noto Sans JP",sans-serif; font-size:12px; line-height:1.45; padding:14px; border-radius:10px; overflow-x:auto; }
  .top { display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:6px; margin-bottom:10px; min-width:640px; }
  .chip { display:inline-block; padding:0 4px; border-radius:4px; font-family:ui-monospace,Menlo,monospace; font-size:10.5px; }
  .chip.lan { background:#dcfce7; color:#166534; } .chip.wan { background:#ffedd5; color:#9a3412; font-weight:bold; }
  .chip.v6 { background:#ede9fe; color:#5b21b6; } .chip.none { background:#fee2e2; color:#991b1b; }
  .chip.cmd { background:#1f2937; color:#f9fafb; }
  .ok-t { color:#16a34a; font-weight:bold; } .ng-t { color:#dc2626; font-weight:bold; }
  .ic { width:18px; height:18px; flex:none; }
  .ov { min-width:640px; }
  .what { display:inline-block; background:#eff6ff; color:#1d4ed8; border:1px solid #bfdbfe; border-radius:999px; padding:1px 10px; font-size:11px; font-weight:bold; }
  .cols { display:flex; align-items:stretch; }
  .col { border:1.5px solid #cbd5e1; border-radius:10px; padding:6px; background:#f8fafc; display:flex; flex-direction:column; gap:4px; }
  .col.term { width:205px; } .col.pw { width:150px; } .col.net { width:120px; }
  .ch { display:flex; align-items:center; gap:4px; font-weight:bold; font-size:11.5px; }
  .ch svg { width:26px; height:22px; flex:none; }
  .c { border:1.5px solid #cbd5e1; border-radius:6px; padding:3px 5px; font-size:10.5px; background:#fff; color:#64748b; opacity:.45; }
  .c b { font-size:10.5px; }
  .c.hl { opacity:1; border:2px solid #2563eb; background:#eff6ff; color:#1f2937; box-shadow:0 0 0 3px #dbeafe; }
  .c.hl.bad { border-color:#dc2626; background:#fef2f2; box-shadow:0 0 0 3px #fee2e2; }
  .c.hl.good { border-color:#16a34a; background:#f0fdf4; box-shadow:0 0 0 3px #dcfce7; }
  .c .st { float:right; font-weight:bold; }
  .c.bad .st { color:#dc2626; } .c.good .st { color:#16a34a; }
  .lk { flex:1; display:flex; flex-direction:column; justify-content:center; gap:14px; padding:0 4px; min-width:56px; }
  .a { text-align:center; font-size:10px; color:#94a3b8; position:relative; opacity:.5; }
  .a.hl { color:#1f2937; opacity:1; font-weight:bold; }
  .a .ln { border-top:2px solid #cbd5e1; margin:3px 0; position:relative; }
  .a.hl .ln { border-top-color:#2563eb; }
  .a.hl.bad .ln { border-top-color:#dc2626; border-top-style:dashed; }
  .a .ln::after { content:""; position:absolute; right:-2px; top:-6px; border:5px solid transparent; border-left:7px solid #cbd5e1; }
  .a.hl .ln::after { border-left-color:#2563eb; } .a.hl.bad .ln::after { border-left-color:#dc2626; }
  .a.back .ln::after { right:auto; left:-2px; border-left:5px solid transparent; border-right:7px solid #cbd5e1; }
  .a.hl.back.bad .ln::after { border-right-color:#dc2626; border-left-color:transparent; }
  .a .x { position:absolute; left:50%; top:-9px; transform:translateX(-50%); color:#dc2626; font-size:16px; background:#fff; line-height:1; }
  .a .x.start { left:6px; }
  .res { margin-top:10px; font-size:11.5px; border-top:1px dashed #cbd5e1; padding-top:6px; }
</style>
```

```bash
# IP 直打ちで外に出られるか（DNS を使わない）
ping -c 3 1.1.1.1
curl -sS -o /dev/null -w '%{http_code} %{time_total}s\n' --max-time 10 https://1.1.1.1
# DNS を TCP で聞くと通るか
dig +short +time=3 +tries=1 +tcp @1.1.1.1 github.com
# デフォルトルート（ゲートウェイ）はあるか
route -n get default | grep gateway
# どの DNS サーバーを使っているか
scutil --dns | grep nameserver | sort -u
```

- 実行結果

```text
$ ping -c 3 1.1.1.1
PING 1.1.1.1 (1.1.1.1): 56 data bytes
ping: sendto: No route to host
ping: sendto: No route to host
Request timeout for icmp_seq 0
...
3 packets transmitted, 0 packets received, 100.0% packet loss

$ curl -sS -o /dev/null -w '%{http_code} %{time_total}s\n' --max-time 10 https://1.1.1.1
curl: (7) Failed to connect to 1.1.1.1 port 443 after 10 ms: Couldn't connect to server
000 0.010181s

$ dig +short +time=3 +tries=1 +tcp @1.1.1.1 github.com
;; Connection to 1.1.1.1#53(1.1.1.1) for github.com failed: network unreachable.

$ route -n get default | grep gateway
route: writing to routing socket: not in table

$ scutil --dns | grep nameserver | sort -u
  nameserver[0] : 100.100.100.100
  nameserver[0] : fe80::xxxx:xxxx:xxxx:xxxx%en0
  nameserver[1] : fd7a:115c:a1e0::53
```

## 調査 3: ルーティングテーブルを読む

- `ifconfig` で en0（Wi-Fi）を見ると、**IPv4 アドレスが無い**。あるのは `2001:268:xxxx:...` の IPv6 だけ
- `netstat -rn`
  - IPv6 のデフォルトルートは WiMAX 本体（`fe80::...%en0`）を向いていて生きている
  - IPv4 のデフォルトルートは Tailscale の utun にしか無い（しかも `I` フラグ付き＝インターフェース専用で、普通の通信には使われない）
- `ping6` で IPv6 だけなら外まで届くことを確認
- → **IPv6 対応サイトだけ繋がり、IPv4 しか無いサイト（例: github.com）は繋がらない**。これが「一部だけ繋がる」の正体
  - Claude などのアプリが使えていたのも IPv6 経由だったと思われる

```html-embed
<div class="wrap"><div class="ov">
<div class="top"><b>調査 3: アドレスと経路を IPv4 / IPv6 で比べる</b><span class="what">調べたもの: アドレスとルーティングテーブル</span></div>
<div class="cols">
  <div class="col term"><div class="ch"><svg viewBox="0 0 48 48"><rect x="9" y="9" width="30" height="21" rx="2" fill="#dbeafe" stroke="#1e3a8a" stroke-width="2.5"/><path d="M4 34h40l-3 5H7z" fill="#1e3a8a"/></svg>端末</div><div class="c"><span class="st"></span><b>アプリ</b><br><span class="chip cmd">dig</span> <span class="chip cmd">curl</span> <span class="chip cmd">ping</span></div><div class="c"><span class="st"></span><b>DNS 設定</b><br><span class="chip">100.100.100.100</span>（Tailscale）</div><div class="c hl"><span class="st"></span><b>ルーティングテーブル</b><br>IPv4 の出口なし ／ IPv6 の出口あり</div><div class="c hl bad"><span class="st">✕</span><b>アドレス</b><br>IPv4 <b>なし</b> ／ IPv6 <span class="chip v6">2001:268:…</span> あり</div><div class="c"><span class="st"></span><b>DHCP クライアント</b><br>IPv4 アドレスを要求</div></div>
  <div class="lk"><div class="a hl">IPv6 は通る<div class="ln"></div></div><div class="a hl bad">IPv4 は出られない<div class="ln"><span class="x start">✕</span></div></div></div>
  <div class="col pw"><div class="ch"><svg viewBox="0 0 64 48"><path d="M20 14a17 17 0 0 1 24 0M25 19a10 10 0 0 1 14 0" fill="none" stroke="#2563eb" stroke-width="3" stroke-linecap="round"/><rect x="10" y="24" width="44" height="18" rx="5" fill="#e0e7ff" stroke="#1e3a8a" stroke-width="2.5"/><circle cx="20" cy="33" r="2.5" fill="#16a34a"/><circle cx="28" cy="33" r="2.5" fill="#16a34a"/></svg>ポケット WiFi</div><div class="c"><span class="st"></span><b>DHCP サーバー</b><br>IPv4 アドレスを割り当て</div><div class="c hl good"><span class="st">✓</span><b>RA</b><br>IPv6 の範囲を通知（届いている）</div><div class="c"><span class="st"></span><b>中継</b><br>パケットを回線へ</div></div>
  <div class="lk"><div class="a hl">IPv6 は通る<div class="ln"></div></div></div>
  <div class="col net"><div class="ch"><svg viewBox="0 0 64 44"><path d="M18 38h30a10 10 0 0 0 0-20 14 14 0 0 0-27-3A11 11 0 0 0 18 38z" fill="#f1f5f9" stroke="#475569" stroke-width="2.5"/></svg>インターネット</div><div class="c"><span class="st"></span><b>DNS サーバー</b><br><span class="chip">1.1.1.1</span></div><div class="c"><span class="st"></span><b>Web サイト</b><br>github.com など</div></div>
</div>
<div class="res">IPv6 だけ使える状態 → IPv6 に対応したサイトだけ繋がる。IPv4 アドレスが無いのが問題</div>
</div></div>
<style>
  .wrap { background:#fff; color:#1f2937; font-family:-apple-system,"Hiragino Sans","Noto Sans JP",sans-serif; font-size:12px; line-height:1.45; padding:14px; border-radius:10px; overflow-x:auto; }
  .top { display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:6px; margin-bottom:10px; min-width:640px; }
  .chip { display:inline-block; padding:0 4px; border-radius:4px; font-family:ui-monospace,Menlo,monospace; font-size:10.5px; }
  .chip.lan { background:#dcfce7; color:#166534; } .chip.wan { background:#ffedd5; color:#9a3412; font-weight:bold; }
  .chip.v6 { background:#ede9fe; color:#5b21b6; } .chip.none { background:#fee2e2; color:#991b1b; }
  .chip.cmd { background:#1f2937; color:#f9fafb; }
  .ok-t { color:#16a34a; font-weight:bold; } .ng-t { color:#dc2626; font-weight:bold; }
  .ic { width:18px; height:18px; flex:none; }
  .ov { min-width:640px; }
  .what { display:inline-block; background:#eff6ff; color:#1d4ed8; border:1px solid #bfdbfe; border-radius:999px; padding:1px 10px; font-size:11px; font-weight:bold; }
  .cols { display:flex; align-items:stretch; }
  .col { border:1.5px solid #cbd5e1; border-radius:10px; padding:6px; background:#f8fafc; display:flex; flex-direction:column; gap:4px; }
  .col.term { width:205px; } .col.pw { width:150px; } .col.net { width:120px; }
  .ch { display:flex; align-items:center; gap:4px; font-weight:bold; font-size:11.5px; }
  .ch svg { width:26px; height:22px; flex:none; }
  .c { border:1.5px solid #cbd5e1; border-radius:6px; padding:3px 5px; font-size:10.5px; background:#fff; color:#64748b; opacity:.45; }
  .c b { font-size:10.5px; }
  .c.hl { opacity:1; border:2px solid #2563eb; background:#eff6ff; color:#1f2937; box-shadow:0 0 0 3px #dbeafe; }
  .c.hl.bad { border-color:#dc2626; background:#fef2f2; box-shadow:0 0 0 3px #fee2e2; }
  .c.hl.good { border-color:#16a34a; background:#f0fdf4; box-shadow:0 0 0 3px #dcfce7; }
  .c .st { float:right; font-weight:bold; }
  .c.bad .st { color:#dc2626; } .c.good .st { color:#16a34a; }
  .lk { flex:1; display:flex; flex-direction:column; justify-content:center; gap:14px; padding:0 4px; min-width:56px; }
  .a { text-align:center; font-size:10px; color:#94a3b8; position:relative; opacity:.5; }
  .a.hl { color:#1f2937; opacity:1; font-weight:bold; }
  .a .ln { border-top:2px solid #cbd5e1; margin:3px 0; position:relative; }
  .a.hl .ln { border-top-color:#2563eb; }
  .a.hl.bad .ln { border-top-color:#dc2626; border-top-style:dashed; }
  .a .ln::after { content:""; position:absolute; right:-2px; top:-6px; border:5px solid transparent; border-left:7px solid #cbd5e1; }
  .a.hl .ln::after { border-left-color:#2563eb; } .a.hl.bad .ln::after { border-left-color:#dc2626; }
  .a.back .ln::after { right:auto; left:-2px; border-left:5px solid transparent; border-right:7px solid #cbd5e1; }
  .a.hl.back.bad .ln::after { border-right-color:#dc2626; border-left-color:transparent; }
  .a .x { position:absolute; left:50%; top:-9px; transform:translateX(-50%); color:#dc2626; font-size:16px; background:#fff; line-height:1; }
  .a .x.start { left:6px; }
  .res { margin-top:10px; font-size:11.5px; border-top:1px dashed #cbd5e1; padding-top:6px; }
</style>
```

```html-embed
<div class="wrap">
<div class="top"><b>トラブル時の通信: IPv6 だけが外に出ていく</b></div>
<div class="stage">
  <div class="zone lan"><span class="zl">LAN（Wi-Fi）</span></div>
  <div class="zone net"><span class="zl">インターネット</span></div>
  <div class="node mac">
    <svg viewBox="0 0 48 48"><rect x="9" y="9" width="30" height="21" rx="2" fill="#dbeafe" stroke="#1e3a8a" stroke-width="2.5"/><path d="M4 34h40l-3 5H7z" fill="#1e3a8a"/></svg>
    <b>端末</b>
    <div class="addr"><span class="chip v6">IPv6 ✓</span><span class="chip none">IPv4 なし</span></div>
  </div>
  <div class="node pw">
    <svg viewBox="0 0 64 48"><path d="M20 14a17 17 0 0 1 24 0M25 19a10 10 0 0 1 14 0" fill="none" stroke="#2563eb" stroke-width="3" stroke-linecap="round"/><rect x="10" y="24" width="44" height="18" rx="5" fill="#e0e7ff" stroke="#1e3a8a" stroke-width="2.5"/><circle cx="20" cy="33" r="2.5" fill="#16a34a"/><circle cx="28" cy="33" r="2.5" fill="#16a34a"/></svg>
    <b>ポケット WiFi</b>
  </div>
  <div class="node web">
    <svg viewBox="0 0 64 44"><path d="M18 38h30a10 10 0 0 0 0-20 14 14 0 0 0-27-3A11 11 0 0 0 18 38z" fill="#f1f5f9" stroke="#475569" stroke-width="2.5"/></svg>
    <b>Web サイト</b>
  </div>
  <div class="lane l6">
    <div class="track"></div>
    <span class="pk p6"></span><span class="pk p6 d1"></span><span class="pk p6 d2"></span>
  </div>
  <div class="lane l4">
    <div class="track"></div>
    <span class="pk p4"></span><span class="pk p4 d1b"></span>
    <span class="wall">✕</span>
  </div>
  <div class="cap c6"><span class="chip v6">IPv6</span> アドレスもルートもある → 届く（IPv6 対応サイトは表示できる）</div>
  <div class="cap c4"><span class="chip wan">IPv4</span> アドレスもルートも無い → 端末から送り出せない（No route to host）</div>
</div>
</div>
<style>
  .wrap { background:#fff; color:#1f2937; font-family:-apple-system,"Hiragino Sans","Noto Sans JP",sans-serif; font-size:12px; line-height:1.45; padding:14px; border-radius:10px; overflow-x:auto; }
  .top { margin-bottom:8px; }
  .stage { position:relative; height:200px; min-width:640px; }
  .zone { position:absolute; top:0; bottom:54px; border:1.5px dashed #94a3b8; border-radius:10px; }
  .zone.lan { left:0; width:340px; background:#f0f9ff; }
  .zone.net { right:0; width:180px; background:#f8fafc; }
  .zl { position:absolute; top:4px; left:8px; font-size:10.5px; color:#475569; font-weight:bold; }
  .node { position:absolute; top:26px; height:104px; box-sizing:border-box; width:100px; text-align:center; background:#fff; border:1.5px solid #94a3b8; border-radius:8px; padding:4px; z-index:2; font-size:11px; }
  .node svg { width:40px; height:30px; display:block; margin:0 auto; }
  .mac { left:14px; } .pw { left:225px; border:2px solid #2563eb; } .web { right:40px; }
  .addr { display:flex; flex-direction:column; gap:2px; margin-top:2px; align-items:center; }
  .lane { position:absolute; left:116px; right:132px; height:14px; z-index:1; }
  .l6 { top:84px; } .l4 { top:108px; }
  .track { position:absolute; left:0; right:0; top:6px; border-top:2px dotted #94a3b8; }
  .pk { position:absolute; top:0; left:0; width:14px; height:14px; border-radius:50%; }
  .p6 { background:#7c3aed; box-shadow:0 0 0 3px #ede9fe; animation:go6 3s linear infinite; }
  .p4 { background:#ea580c; box-shadow:0 0 0 3px #ffedd5; animation:go4 2s ease-out infinite; }
  .d1 { animation-delay:1s; } .d2 { animation-delay:2s; } .d1b { animation-delay:1s; }
  .wall { position:absolute; left:34px; top:-6px; font-size:20px; font-weight:bold; color:#dc2626; }
  .l4::before { content:""; position:absolute; left:30px; top:-12px; height:38px; border-left:4px solid #dc2626; border-radius:2px; }
  @keyframes go6 { 0% { left:0; opacity:0; } 8% { opacity:1; } 92% { opacity:1; } 100% { left:calc(100% - 14px); opacity:0; } }
  @keyframes go4 { 0% { left:0; opacity:0; } 15% { opacity:1; } 45% { left:14px; opacity:1; transform:scale(1); } 60% { left:14px; opacity:0; transform:scale(1.6); } 100% { left:14px; opacity:0; } }
  .cap { position:absolute; left:0; font-size:11.5px; }
  .c6 { bottom:26px; } .c4 { bottom:4px; }
  .chip { display:inline-block; padding:0 5px; border-radius:4px; font-family:ui-monospace,Menlo,monospace; font-size:10.5px; }
  .chip.v6 { background:#ede9fe; color:#5b21b6; } .chip.wan { background:#ffedd5; color:#9a3412; font-weight:bold; } .chip.none { background:#fee2e2; color:#991b1b; }
  @media (prefers-reduced-motion: reduce) { .pk { animation:none; } .p6 { left:50%; } .d1,.d2,.d1b { display:none; } }
</style>
```

```bash
ifconfig | grep -E '^[a-z]|inet'
netstat -rn | head -40
# IPv6 だけなら外に出られるか
ping6 -c 3 2606:4700:4700::1111
dig +short +time=3 +tries=1 @2606:4700:4700::1111 github.com A
```

- 実行結果（抜粋）

```text
$ networksetup -getinfo Wi-Fi
DHCP Configuration
Client ID:
IPv6: Automatic
IPv6 IP address: none
IPv6 Router: none
Wi-Fi ID: xx:xx:xx:xx:xx:xx

$ ifconfig | grep -E '^[a-z]|inet'   # en0 と utun4 だけ抜粋
en0: flags=8863<UP,BROADCAST,SMART,RUNNING,SIMPLEX,MULTICAST> mtu 1500
        inet6 fe80::xxxx:xxxx:xxxx:xxxx%en0 prefixlen 64 secured scopeid 0xb
        inet6 2001:268:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx prefixlen 64 autoconf secured
        inet6 2001:268:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx prefixlen 64 autoconf temporary
utun4: flags=8051<UP,POINTOPOINT,RUNNING,MULTICAST> mtu 1280
        inet 100.xx.xx.xx --> 100.xx.xx.xx netmask 0xffffffff
        inet6 fd7a:115c:a1e0::xxxx:xxxx prefixlen 48

$ netstat -rn   # 抜粋
Internet:
Destination        Gateway            Flags               Netif Expire
default            link#20            UCSIg               utun4
100.64/10          link#20            UCS                 utun4
100.100.100.100/32 link#20            UCS                 utun4
（Tailscale の他ノード宛ての経路は省略）

Internet6:
Destination                    Gateway                          Flags   Netif Expire
default                        fe80::xxxx:xxxx:xxxx:xxxx%en0    UGcg    en0
default                        fd7a:115c:a1e0::                 UGcIg   utun4
2001:268:xxxx:xxxx::/64        link#11                          UC      en0

$ ping6 -c 3 2606:4700:4700::1111
PING6(56=40+8+8 bytes) 2001:268:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx --> 2606:4700:4700::1111
16 bytes from 2606:4700:4700::1111, icmp_seq=0 hlim=53 time=54.456 ms
16 bytes from 2606:4700:4700::1111, icmp_seq=1 hlim=53 time=71.388 ms
16 bytes from 2606:4700:4700::1111, icmp_seq=2 hlim=53 time=43.156 ms
3 packets transmitted, 3 packets received, 0.0% packet loss

$ dig +short +time=3 +tries=1 @2606:4700:4700::1111 github.com A
20.27.163.208
```

## 調査 4: tcpdump で DHCP を覗く

- Tailscale を切り、「DHCP リースを更新」しても IPv4 が取れない
- `sudo tcpdump -ni en0 -v port 67 or port 68` を流しながら `sudo ipconfig set en0 DHCP`
- 端末の `DHCP Discover` が 6 回出ているのに、**`Offer` が 1 回も返ってこない**
- 送信元 MAC が `7a:xx:...`（macOS のプライベート Wi-Fi アドレス）だったので疑ったが、オフ（本来の MAC）にしても変わらず
- WiMAX 本体を再起動したら IPv4（`100.x`）が取れて復旧

```html-embed
<div class="wrap"><div class="ov">
<div class="top"><b>調査 4: IPv4 アドレスをもらえているか</b><span class="what">調べたもの: DHCP（IPv4 アドレスの割り当て）</span></div>
<div class="cols">
  <div class="col term"><div class="ch"><svg viewBox="0 0 48 48"><rect x="9" y="9" width="30" height="21" rx="2" fill="#dbeafe" stroke="#1e3a8a" stroke-width="2.5"/><path d="M4 34h40l-3 5H7z" fill="#1e3a8a"/></svg>端末</div><div class="c"><span class="st"></span><b>アプリ</b><br><span class="chip cmd">dig</span> <span class="chip cmd">curl</span> <span class="chip cmd">ping</span></div><div class="c"><span class="st"></span><b>DNS 設定</b><br><span class="chip">100.100.100.100</span>（Tailscale）</div><div class="c"><span class="st"></span><b>ルーティングテーブル</b><br>IPv4 / IPv6 の出口</div><div class="c"><span class="st"></span><b>アドレス</b><br>IPv4 ／ IPv6</div><div class="c hl"><span class="st"></span><b>DHCP クライアント</b><br>Discover を 6 回送信</div></div>
  <div class="lk"><div class="a hl">① Discover × 6<div class="ln"></div></div><div class="a hl bad back">② Offer<div class="ln"><span class="x">✕</span></div></div></div>
  <div class="col pw"><div class="ch"><svg viewBox="0 0 64 48"><path d="M20 14a17 17 0 0 1 24 0M25 19a10 10 0 0 1 14 0" fill="none" stroke="#2563eb" stroke-width="3" stroke-linecap="round"/><rect x="10" y="24" width="44" height="18" rx="5" fill="#e0e7ff" stroke="#1e3a8a" stroke-width="2.5"/><circle cx="20" cy="33" r="2.5" fill="#16a34a"/><circle cx="28" cy="33" r="2.5" fill="#16a34a"/></svg>ポケット WiFi</div><div class="c hl bad"><span class="st">✕</span><b>DHCP サーバー</b><br>Offer を返さない</div><div class="c"><span class="st"></span><b>RA</b><br>IPv6 の範囲を通知</div><div class="c"><span class="st"></span><b>中継</b><br>パケットを回線へ</div></div>
  <div class="lk"><div class="a"><div class="ln"></div></div></div>
  <div class="col net"><div class="ch"><svg viewBox="0 0 64 44"><path d="M18 38h30a10 10 0 0 0 0-20 14 14 0 0 0-27-3A11 11 0 0 0 18 38z" fill="#f1f5f9" stroke="#475569" stroke-width="2.5"/></svg>インターネット</div><div class="c"><span class="st"></span><b>DNS サーバー</b><br><span class="chip">1.1.1.1</span></div><div class="c"><span class="st"></span><b>Web サイト</b><br>github.com など</div></div>
</div>
<div class="res">端末は何度も要求しているのに、ポケット WiFi の DHCP サーバーが応答していない → IPv4 アドレスが無い原因はここ</div>
</div></div>
<style>
  .wrap { background:#fff; color:#1f2937; font-family:-apple-system,"Hiragino Sans","Noto Sans JP",sans-serif; font-size:12px; line-height:1.45; padding:14px; border-radius:10px; overflow-x:auto; }
  .top { display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:6px; margin-bottom:10px; min-width:640px; }
  .chip { display:inline-block; padding:0 4px; border-radius:4px; font-family:ui-monospace,Menlo,monospace; font-size:10.5px; }
  .chip.lan { background:#dcfce7; color:#166534; } .chip.wan { background:#ffedd5; color:#9a3412; font-weight:bold; }
  .chip.v6 { background:#ede9fe; color:#5b21b6; } .chip.none { background:#fee2e2; color:#991b1b; }
  .chip.cmd { background:#1f2937; color:#f9fafb; }
  .ok-t { color:#16a34a; font-weight:bold; } .ng-t { color:#dc2626; font-weight:bold; }
  .ic { width:18px; height:18px; flex:none; }
  .ov { min-width:640px; }
  .what { display:inline-block; background:#eff6ff; color:#1d4ed8; border:1px solid #bfdbfe; border-radius:999px; padding:1px 10px; font-size:11px; font-weight:bold; }
  .cols { display:flex; align-items:stretch; }
  .col { border:1.5px solid #cbd5e1; border-radius:10px; padding:6px; background:#f8fafc; display:flex; flex-direction:column; gap:4px; }
  .col.term { width:205px; } .col.pw { width:150px; } .col.net { width:120px; }
  .ch { display:flex; align-items:center; gap:4px; font-weight:bold; font-size:11.5px; }
  .ch svg { width:26px; height:22px; flex:none; }
  .c { border:1.5px solid #cbd5e1; border-radius:6px; padding:3px 5px; font-size:10.5px; background:#fff; color:#64748b; opacity:.45; }
  .c b { font-size:10.5px; }
  .c.hl { opacity:1; border:2px solid #2563eb; background:#eff6ff; color:#1f2937; box-shadow:0 0 0 3px #dbeafe; }
  .c.hl.bad { border-color:#dc2626; background:#fef2f2; box-shadow:0 0 0 3px #fee2e2; }
  .c.hl.good { border-color:#16a34a; background:#f0fdf4; box-shadow:0 0 0 3px #dcfce7; }
  .c .st { float:right; font-weight:bold; }
  .c.bad .st { color:#dc2626; } .c.good .st { color:#16a34a; }
  .lk { flex:1; display:flex; flex-direction:column; justify-content:center; gap:14px; padding:0 4px; min-width:56px; }
  .a { text-align:center; font-size:10px; color:#94a3b8; position:relative; opacity:.5; }
  .a.hl { color:#1f2937; opacity:1; font-weight:bold; }
  .a .ln { border-top:2px solid #cbd5e1; margin:3px 0; position:relative; }
  .a.hl .ln { border-top-color:#2563eb; }
  .a.hl.bad .ln { border-top-color:#dc2626; border-top-style:dashed; }
  .a .ln::after { content:""; position:absolute; right:-2px; top:-6px; border:5px solid transparent; border-left:7px solid #cbd5e1; }
  .a.hl .ln::after { border-left-color:#2563eb; } .a.hl.bad .ln::after { border-left-color:#dc2626; }
  .a.back .ln::after { right:auto; left:-2px; border-left:5px solid transparent; border-right:7px solid #cbd5e1; }
  .a.hl.back.bad .ln::after { border-right-color:#dc2626; border-left-color:transparent; }
  .a .x { position:absolute; left:50%; top:-9px; transform:translateX(-50%); color:#dc2626; font-size:16px; background:#fff; line-height:1; }
  .a .x.start { left:6px; }
  .res { margin-top:10px; font-size:11.5px; border-top:1px dashed #cbd5e1; padding-top:6px; }
</style>
```

```bash
# ターミナル 1: DHCP のやりとりを観察
sudo tcpdump -ni en0 -v port 67 or port 68
# ターミナル 2: DHCP をやり直させる
sudo ipconfig set en0 DHCP
```

- 実行結果（6 回分のうち 1 回目）

```text
00:18:49.454669 IP (tos 0x0, ttl 255, id 32558, offset 0, flags [none], proto UDP (17), length 328)
    0.0.0.0.68 > 255.255.255.255.67: BOOTP/DHCP, Request from xx:xx:xx:xx:xx:xx, length 300, xid 0xde9d039d, Flags [none]
          Client-Ethernet-Address xx:xx:xx:xx:xx:xx
          Vendor-rfc1048 Extensions
            Magic Cookie 0x63825363
            DHCP-Message (53), length 1: Discover
            Parameter-Request (55), length 13:
              Subnet-Mask (1), Classless-Static-Route (121), Default-Gateway (3), Domain-Name-Server (6)
              ...
            Client-ID (61), length 7: ether xx:xx:xx:xx:xx:xx
            Lease-Time (51), length 4: 7776000
            Hostname (12), length 3: "Mac"
（同じ Discover があと 5 回。Offer は 1 回も無し）
^C
6 packets captured
```

## 真犯人: ブリッジモード

- 取れた IPv4 が `192.168.x` ではなく `100.x` → 回線のアドレスがそのまま渡されている＝ブリッジモード
- 管理画面を見たら実際にブリッジモードが ON だった
- マニュアルで分かること: ブリッジモードはルーター機能を止め、最初の 1 台だけ接続できる
- 分かっていないこと: 再起動前に何がその「1 台」の枠を握っていて、端末の Discover に応答がなかったのか（要確認）
  - 当初は MAC アドレスの切り替えを疑ったが、再起動後はどちらの MAC でも IPv4 が取れたので、それだけでは説明できない
- 再起動で一時的に直ったが、ブリッジモードのままでは同じことが起きうる
  - IPv6 は RA で各自がアドレスを作るので、この問題の影響を受けなかった
- ブリッジモードをオフにしたら `192.168.x.x` が配られ、全サイトが IPv4/IPv6 とも正常に

## まとめ

- 「一部のサイトだけ繋がらない」は、IPv4 だけが死んでいるサインかもしれない
- `ifconfig` / `netstat -rn` / `tcpdump` の 3 つで、層を下りながら切り分けられた
- ポケット WiFi のブリッジモードは、後ろにルーターを置かないなら使わない
- <!-- 感想・反省を一言 -->
