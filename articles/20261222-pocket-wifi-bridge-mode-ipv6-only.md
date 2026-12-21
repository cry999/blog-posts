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
- ルーターモード（通常）
  - Wi-Fi 側に `192.168.x.x` を DHCP で何台にも配る
  - 外に出るときに自分の `100.x` へ NAT。通信会社の CGNAT と合わせて二重 NAT になるが、携帯回線では普通
  - 外から来る通信は NAT とファイアウォールで止まる
- ブリッジモード
  - NAT をやめて、もらった `100.x` をそのまま 1 台に DHCP で渡す（IP パススルー）
  - アドレスが 1 つしかないので、受け取れるのは 1 台だけ
  - 本来は、後ろに自前のルーターを置くときに使うモード

```html-embed
<div class="fig">
  <div class="title">ルーターモード（通常）</div>
  <div class="row">
    <div class="node">Mac<br><small>IPv4: 192.168.x.x<br>IPv6: 2001:268:...</small></div>
    <div class="edge">Wi-Fi<br>→</div>
    <div class="node hl">ポケット WiFi<br><small>DHCP / NAT / FW<br>WAN: 100.x</small></div>
    <div class="edge">4G/5G<br>→</div>
    <div class="node">通信会社の網<br><small>CGNAT</small></div>
    <div class="edge"><br>→</div>
    <div class="node cloud">インターネット</div>
  </div>
  <div class="title">ブリッジモード（今回の状態）</div>
  <div class="row">
    <div class="node bad">Mac<br><small>IPv4: 100.x（1 台だけ）<br>IPv6: 2001:268:...</small></div>
    <div class="edge">Wi-Fi<br>→</div>
    <div class="node">ポケット WiFi<br><small>中継のみ<br>（IP パススルー）</small></div>
    <div class="edge">4G/5G<br>→</div>
    <div class="node">通信会社の網<br><small>CGNAT</small></div>
    <div class="edge"><br>→</div>
    <div class="node cloud">インターネット</div>
  </div>
  <ul class="note">
    <li>IPv4: DHCP で 100.x を 1 台にだけ渡す。MAC アドレスが変わると Offer が返らない</li>
    <li>IPv6: ルーター広告（RA）を受けて各端末が自分でアドレスを作る。影響なし</li>
  </ul>
</div>
<style>
  .fig { font-family: sans-serif; font-size: 13px; color: #333; padding: 8px; }
  .title { font-weight: bold; margin: 12px 0 6px; }
  .row { display: flex; align-items: center; gap: 4px; flex-wrap: wrap; }
  .node { border: 2px solid #888; border-radius: 8px; padding: 6px 8px; text-align: center; background: #fff; min-width: 96px; }
  .node small { color: #555; font-size: 11px; }
  .hl { border-color: #3ea8ff; background: #eaf5ff; }
  .bad { border-color: #e06c6c; background: #fdeeee; }
  .cloud { border-radius: 24px; border-style: dashed; }
  .edge { text-align: center; color: #666; font-size: 11px; min-width: 40px; }
  .note { margin: 12px 0 0; padding-left: 20px; color: #444; }
</style>
```

## 調査 1: まず DNS を疑う

- 繋がらないサイトと繋がるサイトを並べて比較するループを書いた
  - `dig` で A / AAAA、既定 DNS と `1.1.1.1` の両方
  - `curl -4` / `curl -6` で IPv4 / IPv6 別に HTTP ステータス
  - 小ネタ: `dig` は既定で 5 秒 × 3 回待つので `+time=3 +tries=1` を付けた
- 結果: **すべて**名前解決でタイムアウト。外部 DNS（`1.1.1.1`）にも届かない
- → DNS の設定ミスではなく、もっと手前で詰まっている

## 調査 2: IP を直打ちしても外に出られない

- `ping 1.1.1.1` → `No route to host`
- `route -n get default` → `not in table`（IPv4 のデフォルトルートが無い）
- `scutil --dns` を見たら DNS が `100.100.100.100`
  - Tailscale の MagicDNS だった
  - Tailscale は真犯人ではない（オフにしても IPv4 は取れなかった）
  - ただし「IPv6 対応サイトまで名前解決に失敗した」のは Tailscale の DNS のせいかもしれない（要実験: IPv6 だけの状態を再現し、Tailscale のオン・オフで比べる）

## 調査 3: ルーティングテーブルを読む

- `ifconfig` で en0（Wi-Fi）を見ると、**IPv4 アドレスが無い**。あるのは `2001:268:xxxx:...` の IPv6 だけ
- `netstat -rn`
  - IPv6 のデフォルトルートは WiMAX 本体（`fe80::...%en0`）を向いていて生きている
  - IPv4 のデフォルトルートは Tailscale の utun にしか無い（しかも `I` フラグ付き＝インターフェース専用で、普通の通信には使われない）
- `ping6` で IPv6 だけなら外まで届くことを確認
- → **IPv6 対応サイトだけ繋がり、IPv4 しか無いサイト（例: github.com）は繋がらない**。これが「一部だけ繋がる」の正体
  - Claude などのアプリが使えていたのも IPv6 経由だったと思われる

## 調査 4: tcpdump で DHCP を覗く

- Tailscale を切り、「DHCP リースを更新」しても IPv4 が取れない
- `sudo tcpdump -ni en0 -v port 67 or port 68` を流しながら `sudo ipconfig set en0 DHCP`
- Mac の `DHCP Discover` が 6 回出ているのに、**`Offer` が 1 回も返ってこない**
  <!-- ここに tcpdump の抜粋（MAC アドレスは伏せる） -->
- 送信元 MAC が `7a:xx:...`（macOS のプライベート Wi-Fi アドレス）だったので疑ったが、オフ（本来の MAC）にしても変わらず
- WiMAX 本体を再起動したら IPv4（`100.x`）が取れて復旧

## 真犯人: ブリッジモード

- 取れた IPv4 が `192.168.x` ではなく `100.x` → 回線のアドレスがそのまま渡されている＝ブリッジモード
- 管理画面を見たら実際にブリッジモードが ON だった（いつ ON にしたかは覚えていない）
- 推測される仕組み（要確認: 機種の実装に依存）
  - `100.x` は 1 つしかなく、最初に受け取った MAC アドレスに紐づく
  - プライベートアドレスの切り替えなどで MAC が変わると、本体は新しい Discover に答えられない
  - 再起動で割り当てがリセットされて一時的に直る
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
- プライバシーセパレーター有効（同じ Wi-Fi の端末同士の直接通信は遮断。Tailscale 経由なら通る）
- ファームウェアは自動更新、DMZ はオフ
- 教訓: 再起動で直ったら「原因は設定ではなく、本体が覚えている状態にある」と疑う
  - 今回、本体が覚えていた状態は「`100.x` をどの MAC アドレスに渡したか」という割り当て
  - 再起動はその状態を消すだけなので、MAC が変わればまた詰まる。根本対策はブリッジモードを切ること
  - 一般論として、ルーターは DHCP の割り当てや NAT の対応表などの状態を持っていて、設定を変えても古い状態が残ることがある（要確認: この機種で設定変更が即時反映されるか）

## まとめ

- 「一部のサイトだけ繋がらない」は、IPv4 だけが死んでいるサインかもしれない
- `ifconfig` / `netstat -rn` / `tcpdump` の 3 つで、層を下りながら切り分けられた
- ポケット WiFi のブリッジモードは、後ろにルーターを置かないなら使わない
- <!-- 感想・反省を一言 -->
