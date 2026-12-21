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

- WiMAX のポケット WiFi を Mac 1 台で使っている
- 症状: 繋がるサイトと繋がらないサイトがある。どこが悪いのか見当がつかない
- ついでに「セキュアな設定」にしたかった
- この記事は、原因を一つずつ潰していった体験記
- 結論を先に: ポケット WiFi が**ブリッジモード**になっていて、Mac に IPv4 が配られず IPv6 だけで通信していた

## 前提: ポケット WiFi でインターネットに出るまでの仕組み

<!-- 読者が後半の推理についてこれるように、先に地図を渡すパート -->

- 経路: Mac ─(Wi-Fi)─ ポケット WiFi ─(4G/5G)─ 基地局 ─ 通信会社の網 ─ CGNAT ─ インターネット
- ポケット WiFi が通信会社からもらうもの
  - IPv4 を 1 つ: `100.64.0.0/10` の共有アドレス（CGNAT の内側でだけ有効）
  - IPv6 のプレフィックス（/64）: 端末ごとに配れるほど広い
- IPv4 と IPv6 で、端末へのアドレスの配り方が違う
  - IPv4: DHCP（端末が「ください」と言い、ルーターが「どうぞ」と返す）
  - IPv6: ルーター広告（RA）を受けて端末が自分でアドレスを作る（SLAAC）
    - RA はブロードキャストではなく、全ノード宛てのマルチキャスト（`ff02::1`）で定期的に送られる。IPv6 にはブロードキャスト自体が無い（RFC 4861、SLAAC は RFC 4862）
- ルーターモード（通常）
  - Wi-Fi 側に `192.168.x.x` を DHCP で何台にも配る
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
- マニュアルに書かれていない部分（今回の観測）
  - ブリッジモード中、端末は DHCP で回線側の `100.x` を受け取っていた（NAT が止まり、回線のアドレスがそのまま渡っていた）
  - 再起動前は、プライベート Wi-Fi アドレス（固定）でもオフ（本来の MAC）でも IPv4 が取れなかった
  - 再起動後は、オフでも固定でも IPv4 が取れた。MAC を変えたこと自体が原因とは言い切れない
  - 再起動前に何が「1 台目」の枠を握っていたのかは未解明（要確認: 古い接続や割り当てが残っていた可能性）
  - DHCP の割り当てがリース期限まで端末に紐づくこと自体は RFC 2131 の仕組み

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



## 調査 1: まず DNS を疑う

- 繋がらないサイトと繋がるサイトを並べて比較するループを書いた
  - `dig` で A / AAAA、既定 DNS と `1.1.1.1` の両方
  - `curl -4` / `curl -6` で IPv4 / IPv6 別に HTTP ステータス
  - 小ネタ: `dig` は既定で 5 秒 × 3 回待つので `+time=3 +tries=1` を付けた
- 結果: **すべて**名前解決でタイムアウト。外部 DNS（`1.1.1.1`）にも届かない
- → DNS の設定ミスではなく、もっと手前で詰まっている

```html-embed
<div class="wrap"><div class="inv">
<div class="top"><b>調査 1: 名前解決できるか</b><span class="what">調べたもの: DNS（ドメイン名 → IP アドレス）</span></div>
<div class="row">
  <div class="n focus"><svg viewBox="0 0 48 48"><rect x="9" y="9" width="30" height="21" rx="2" fill="#dbeafe" stroke="#1e3a8a" stroke-width="2.5"/><path d="M4 34h40l-3 5H7z" fill="#1e3a8a"/></svg><b>端末</b><div class="d"><span class="chip cmd">dig</span> <span class="chip cmd">curl</span></div></div>
  <div class="stack">
    <div class="ar"><span class="lbl">github.com の A / AAAA は？</span><div class="ln"><span class="x">✕</span></div><span class="lbl ng">timed out</span></div>
    <div class="ar"><span class="lbl">github.com の A は？</span><div class="ln"><span class="x">✕</span></div><span class="lbl ng">timed out</span></div>
  </div>
  <div style="display:flex;flex-direction:column;gap:10px">
    <div class="n"><svg viewBox="0 0 48 48"><rect x="10" y="6" width="28" height="14" rx="2" fill="#f1f5f9" stroke="#475569" stroke-width="2.5"/><rect x="10" y="26" width="28" height="14" rx="2" fill="#f1f5f9" stroke="#475569" stroke-width="2.5"/><circle cx="16" cy="13" r="2" fill="#475569"/><circle cx="16" cy="33" r="2" fill="#475569"/></svg><b>既定の DNS</b><div class="d"><span class="chip">100.100.100.100</span><br>（Tailscale）</div></div>
    <div class="n"><svg viewBox="0 0 48 48"><rect x="10" y="6" width="28" height="14" rx="2" fill="#f1f5f9" stroke="#475569" stroke-width="2.5"/><rect x="10" y="26" width="28" height="14" rx="2" fill="#f1f5f9" stroke="#475569" stroke-width="2.5"/><circle cx="16" cy="13" r="2" fill="#475569"/><circle cx="16" cy="33" r="2" fill="#475569"/></svg><b>外部の DNS</b><div class="d"><span class="chip">1.1.1.1</span></div></div>
  </div>
</div>
<div class="res">既定の DNS にも外部の DNS にも届かない → DNS の設定ではなく、もっと手前で詰まっている</div>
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
  .inv { min-width:640px; }
  .what { display:inline-block; background:#eff6ff; color:#1d4ed8; border:1px solid #bfdbfe; border-radius:999px; padding:1px 10px; font-size:11px; font-weight:bold; }
  .row { display:flex; align-items:center; margin-top:10px; }
  .n { flex:none; width:118px; text-align:center; background:#fff; border:1.5px solid #94a3b8; border-radius:8px; padding:5px; font-size:11px; }
  .n svg { width:34px; height:28px; display:block; margin:0 auto; }
  .n.focus { border:2px solid #2563eb; background:#eff6ff; }
  .n .d { font-size:10.5px; color:#334155; }
  .ar { flex:1; text-align:center; font-size:10.5px; color:#475569; position:relative; padding:0 4px; }
  .ar .ln { border-top:2px solid #64748b; margin:3px 0; position:relative; }
  .ar .ln::after { content:""; position:absolute; right:-2px; top:-6px; border:5px solid transparent; border-left:7px solid #64748b; }
  .ar .ln.back::after { right:auto; left:-2px; border-left:5px solid transparent; border-right:7px solid #94a3b8; }
  .ar .ln.dash { border-top:2px dashed #94a3b8; }
  .ar .x { position:absolute; left:50%; top:-1px; transform:translate(-50%,-50%); font-size:18px; color:#dc2626; font-weight:bold; background:#fff; padding:0 2px; line-height:1; }
  .ar .lbl { display:block; }
  .ar .ng { color:#b91c1c; font-weight:bold; margin-top:8px; }
  .stack { display:flex; flex-direction:column; gap:10px; flex:1; }
  .res { margin-top:10px; font-size:11.5px; border-top:1px dashed #cbd5e1; padding-top:6px; }
  .rt-tbl { margin-top:4px; border:1px solid #cbd5e1; border-radius:4px; font-family:ui-monospace,Menlo,monospace; font-size:10px; text-align:left; padding:2px 4px; background:#fff; }
  .rt-tbl .no { color:#b91c1c; font-weight:bold; }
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

<!-- 実行結果（マスク済み）: 確認後に追記 -->

## 調査 2: IP を直打ちしても外に出られない

- `ping 1.1.1.1` → `No route to host`
- `route -n get default` → `not in table`（IPv4 のデフォルトルートが無い）
- `scutil --dns` を見たら DNS が `100.100.100.100`
  - Tailscale の MagicDNS だった
  - Tailscale は真犯人ではない（オフにしても IPv4 は取れなかった）
  - ただし「IPv6 対応サイトまで名前解決に失敗した」のは Tailscale の DNS のせいかもしれない（要実験: IPv6 だけの状態を再現し、Tailscale のオン・オフで比べる）

```html-embed
<div class="wrap"><div class="inv">
<div class="top"><b>調査 2: IP アドレス直打ちで外に出られるか</b><span class="what">調べたもの: IP の経路（ルーティング）</span></div>
<div class="row">
  <div class="n focus" style="width:170px"><svg viewBox="0 0 48 48"><rect x="9" y="9" width="30" height="21" rx="2" fill="#dbeafe" stroke="#1e3a8a" stroke-width="2.5"/><path d="M4 34h40l-3 5H7z" fill="#1e3a8a"/></svg><b>端末</b><div class="d"><span class="chip cmd">ping</span> <span class="chip cmd">curl</span> <span class="chip cmd">route</span></div>
    <div class="rt-tbl">IPv4 ルーティングテーブル<br>default → <span class="no">（なし）</span></div></div>
  <div class="ar"><span class="lbl">1.1.1.1 へ（DNS を使わない）</span><div class="ln"><span class="x" style="left:12%">✕</span></div><span class="lbl ng">No route to host</span></div>
  <div class="n"><svg viewBox="0 0 64 48"><path d="M20 14a17 17 0 0 1 24 0M25 19a10 10 0 0 1 14 0" fill="none" stroke="#2563eb" stroke-width="3" stroke-linecap="round"/><rect x="10" y="24" width="44" height="18" rx="5" fill="#e0e7ff" stroke="#1e3a8a" stroke-width="2.5"/><circle cx="20" cy="33" r="2.5" fill="#16a34a"/><circle cx="28" cy="33" r="2.5" fill="#16a34a"/></svg><b>ポケット WiFi</b></div>
  <div class="ar"><div class="ln dash"></div></div>
  <div class="n"><svg viewBox="0 0 64 44"><path d="M18 38h30a10 10 0 0 0 0-20 14 14 0 0 0-27-3A11 11 0 0 0 18 38z" fill="#f1f5f9" stroke="#475569" stroke-width="2.5"/></svg><b>1.1.1.1</b></div>
</div>
<div class="res">IPv4 の出口（デフォルトルート）が端末に無いので、パケットが端末から出ていかない</div>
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
  .inv { min-width:640px; }
  .what { display:inline-block; background:#eff6ff; color:#1d4ed8; border:1px solid #bfdbfe; border-radius:999px; padding:1px 10px; font-size:11px; font-weight:bold; }
  .row { display:flex; align-items:center; margin-top:10px; }
  .n { flex:none; width:118px; text-align:center; background:#fff; border:1.5px solid #94a3b8; border-radius:8px; padding:5px; font-size:11px; }
  .n svg { width:34px; height:28px; display:block; margin:0 auto; }
  .n.focus { border:2px solid #2563eb; background:#eff6ff; }
  .n .d { font-size:10.5px; color:#334155; }
  .ar { flex:1; text-align:center; font-size:10.5px; color:#475569; position:relative; padding:0 4px; }
  .ar .ln { border-top:2px solid #64748b; margin:3px 0; position:relative; }
  .ar .ln::after { content:""; position:absolute; right:-2px; top:-6px; border:5px solid transparent; border-left:7px solid #64748b; }
  .ar .ln.back::after { right:auto; left:-2px; border-left:5px solid transparent; border-right:7px solid #94a3b8; }
  .ar .ln.dash { border-top:2px dashed #94a3b8; }
  .ar .x { position:absolute; left:50%; top:-1px; transform:translate(-50%,-50%); font-size:18px; color:#dc2626; font-weight:bold; background:#fff; padding:0 2px; line-height:1; }
  .ar .lbl { display:block; }
  .ar .ng { color:#b91c1c; font-weight:bold; margin-top:8px; }
  .stack { display:flex; flex-direction:column; gap:10px; flex:1; }
  .res { margin-top:10px; font-size:11.5px; border-top:1px dashed #cbd5e1; padding-top:6px; }
  .rt-tbl { margin-top:4px; border:1px solid #cbd5e1; border-radius:4px; font-family:ui-monospace,Menlo,monospace; font-size:10px; text-align:left; padding:2px 4px; background:#fff; }
  .rt-tbl .no { color:#b91c1c; font-weight:bold; }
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

<!-- 実行結果（マスク済み）: 確認後に追記 -->

## 調査 3: ルーティングテーブルを読む

- `ifconfig` で en0（Wi-Fi）を見ると、**IPv4 アドレスが無い**。あるのは `2001:268:xxxx:...` の IPv6 だけ
- `netstat -rn`
  - IPv6 のデフォルトルートは WiMAX 本体（`fe80::...%en0`）を向いていて生きている
  - IPv4 のデフォルトルートは Tailscale の utun にしか無い（しかも `I` フラグ付き＝インターフェース専用で、普通の通信には使われない）
- `ping6` で IPv6 だけなら外まで届くことを確認
- → **IPv6 対応サイトだけ繋がり、IPv4 しか無いサイト（例: github.com）は繋がらない**。これが「一部だけ繋がる」の正体
  - Claude などのアプリが使えていたのも IPv6 経由だったと思われる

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

<!-- 実行結果（マスク済み）: 確認後に追記 -->

## 調査 4: tcpdump で DHCP を覗く

- Tailscale を切り、「DHCP リースを更新」しても IPv4 が取れない
- `sudo tcpdump -ni en0 -v port 67 or port 68` を流しながら `sudo ipconfig set en0 DHCP`
- Mac の `DHCP Discover` が 6 回出ているのに、**`Offer` が 1 回も返ってこない**
- 送信元 MAC が `7a:xx:...`（macOS のプライベート Wi-Fi アドレス）だったので疑ったが、オフ（本来の MAC）にしても変わらず
- WiMAX 本体を再起動したら IPv4（`100.x`）が取れて復旧

```html-embed
<div class="wrap"><div class="inv">
<div class="top"><b>調査 4: IPv4 アドレスをもらえているか</b><span class="what">調べたもの: DHCP（IPv4 アドレスの割り当て）</span></div>
<div class="row">
  <div class="n focus"><svg viewBox="0 0 48 48"><rect x="9" y="9" width="30" height="21" rx="2" fill="#dbeafe" stroke="#1e3a8a" stroke-width="2.5"/><path d="M4 34h40l-3 5H7z" fill="#1e3a8a"/></svg><b>端末</b><div class="d">DHCP クライアント<br><span class="chip cmd">tcpdump</span></div></div>
  <div class="stack">
    <div class="ar"><span class="lbl">① Discover（アドレスをください）× 6 回</span><div class="ln"></div><span class="lbl">宛先 255.255.255.255（ブロードキャスト）</span></div>
    <div class="ar"><span class="lbl">② Offer（このアドレスをどうぞ）</span><div class="ln dash back"><span class="x">✕</span></div><span class="lbl ng">1 回も返ってこない</span></div>
  </div>
  <div class="n"><svg viewBox="0 0 64 48"><path d="M20 14a17 17 0 0 1 24 0M25 19a10 10 0 0 1 14 0" fill="none" stroke="#2563eb" stroke-width="3" stroke-linecap="round"/><rect x="10" y="24" width="44" height="18" rx="5" fill="#e0e7ff" stroke="#1e3a8a" stroke-width="2.5"/><circle cx="20" cy="33" r="2.5" fill="#16a34a"/><circle cx="28" cy="33" r="2.5" fill="#16a34a"/></svg><b>ポケット WiFi</b><div class="d">DHCP サーバー</div></div>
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
  .inv { min-width:640px; }
  .what { display:inline-block; background:#eff6ff; color:#1d4ed8; border:1px solid #bfdbfe; border-radius:999px; padding:1px 10px; font-size:11px; font-weight:bold; }
  .row { display:flex; align-items:center; margin-top:10px; }
  .n { flex:none; width:118px; text-align:center; background:#fff; border:1.5px solid #94a3b8; border-radius:8px; padding:5px; font-size:11px; }
  .n svg { width:34px; height:28px; display:block; margin:0 auto; }
  .n.focus { border:2px solid #2563eb; background:#eff6ff; }
  .n .d { font-size:10.5px; color:#334155; }
  .ar { flex:1; text-align:center; font-size:10.5px; color:#475569; position:relative; padding:0 4px; }
  .ar .ln { border-top:2px solid #64748b; margin:3px 0; position:relative; }
  .ar .ln::after { content:""; position:absolute; right:-2px; top:-6px; border:5px solid transparent; border-left:7px solid #64748b; }
  .ar .ln.back::after { right:auto; left:-2px; border-left:5px solid transparent; border-right:7px solid #94a3b8; }
  .ar .ln.dash { border-top:2px dashed #94a3b8; }
  .ar .x { position:absolute; left:50%; top:-1px; transform:translate(-50%,-50%); font-size:18px; color:#dc2626; font-weight:bold; background:#fff; padding:0 2px; line-height:1; }
  .ar .lbl { display:block; }
  .ar .ng { color:#b91c1c; font-weight:bold; margin-top:8px; }
  .stack { display:flex; flex-direction:column; gap:10px; flex:1; }
  .res { margin-top:10px; font-size:11.5px; border-top:1px dashed #cbd5e1; padding-top:6px; }
  .rt-tbl { margin-top:4px; border:1px solid #cbd5e1; border-radius:4px; font-family:ui-monospace,Menlo,monospace; font-size:10px; text-align:left; padding:2px 4px; background:#fff; }
  .rt-tbl .no { color:#b91c1c; font-weight:bold; }
</style>
```

```bash
# ターミナル 1: DHCP のやりとりを観察
sudo tcpdump -ni en0 -v port 67 or port 68
# ターミナル 2: DHCP をやり直させる
sudo ipconfig set en0 DHCP
```

<!-- 実行結果（マスク済み）: 確認後に追記 -->

## 真犯人: ブリッジモード

- 取れた IPv4 が `192.168.x` ではなく `100.x` → 回線のアドレスがそのまま渡されている＝ブリッジモード
- 管理画面を見たら実際にブリッジモードが ON だった（いつ ON にしたかは覚えていない）
- マニュアルで分かること: ブリッジモードはルーター機能を止め、最初の 1 台だけ接続できる
- 分かっていないこと: 再起動前に何がその「1 台」の枠を握っていて、Mac の Discover に応答がなかったのか（要確認）
  - 当初は MAC アドレスの切り替えを疑ったが、再起動後はどちらの MAC でも IPv4 が取れたので、それだけでは説明できない
- 再起動で一時的に直ったが、ブリッジモードのままでは同じことが起きうる
  - IPv6 は RA で各自がアドレスを作るので、この問題の影響を受けなかった
- ブリッジモードをオフにしたら `192.168.x.x` が配られ、全サイトが IPv4/IPv6 とも正常に

## おまけ: 混在モードなのに Mac は WPA2 で繋がっていた

- `system_profiler SPAirPortDataType` で接続中の Security を見ると `WPA2 Personal`
- 原因: 暗号化を変える前に保存されたネットワーク情報を Mac が使い回していた
- 「このネットワーク設定を削除」して繋ぎ直すと `WPA2/WPA3 Personal` 表示に
- 本体を WPA3-SAE のみにして再起動 → `WPA3 Personal` で接続できた
- WPA2-PSK と WPA3-SAE の違い（要点だけ）
  - WPA2-PSK: ハンドシェイクを盗聴されると、持ち帰ってオフラインで総当たりされうる
  - WPA3-SAE: オフラインの総当たりができない。前方秘匿性がある
  - 混在モードだと WPA2 への引き下げ攻撃の余地が残る。端末が WPA3 対応なら WPA3 のみが安心

## 最終的な設定

- ルーターモード（ブリッジモード OFF）
- 暗号化: WPA3-SAE のみ
- 管理画面のパスワードを初期値から変更
- プライバシーセパレーター有効（この機種では SSID 間の通信を遮断する機能。同じ SSID の端末同士は通信できる。取扱説明書 詳細版 p.75）
- ファームウェアは自動更新、DMZ はオフ
- 教訓: 再起動で直ったら「原因は設定ではなく、本体が覚えている状態にある」と疑う
  - 今回は、ブリッジモードの「1 台だけ」の枠を何かが握ったままになっていた状態が、再起動で消えたと考えられる（中身は未解明）
  - 再起動は状態を消すだけで原因は残る。根本対策はブリッジモードを切ること
  - 一般論として、ルーターは DHCP の割り当てや NAT の対応表などの状態を持っていて、設定を変えても古い状態が残ることがある（要確認: この機種で設定変更が即時反映されるか）

## まとめ

- 「一部のサイトだけ繋がらない」は、IPv4 だけが死んでいるサインかもしれない
- `ifconfig` / `netstat -rn` / `tcpdump` の 3 つで、層を下りながら切り分けられた
- ポケット WiFi のブリッジモードは、後ろにルーターを置かないなら使わない
- <!-- 感想・反省を一言 -->
