---
title: "Bloom Filterの偽陽性率を検証する — 最適なkとDouble Hashingの有限サイズ効果"
emoji: "🧪"
type: "tech"
topics:
  - "go"
  - "アルゴリズム"
  - "データ構造"
  - "確率"
published: true
---

## この記事について

この記事では、まず偽陽性が生じる仕組みと偽陽性率の式を整理し、最適なハッシュ回数を導出する。次にGoで実験し、理論値がどの範囲で実測値と一致するかを確認する。最後に、小さい$m$で現れたDouble Hashingの有限サイズ効果を、位置集合の重なり方から考察する。

実装と全実験データは[github.com/cry999/bloom-filter](https://github.com/cry999/bloom-filter)で公開している。

## Bloom Filterと偽陽性率の理論

### Bloom Filterのパラメータ

- $m$: ビット配列のビット数。
- $n$: 挿入する要素数。
- $k$: 1要素あたりのハッシュ回数。
- $r=n/m$: ビット数に対する挿入要素数の比。この記事では負荷率として扱う。

```html-embed
<div class="bfs-figure" role="img" aria-label="n個の入力をそれぞれk回ハッシュし、mビットのBitSetへ保存するBloom Filterの構造。負荷率rはn割るm">
  <div class="bfs-flow">
    <section class="bfs-node bfs-inputs">
      <h3><span>n</span> 個の入力</h3>
      <div class="bfs-items"><code>apple</code><code>banana</code><code>…</code></div>
      <p>挿入する要素の集合</p>
    </section>
    <div class="bfs-arrow"><span>各入力に</span></div>
    <section class="bfs-node bfs-hashes">
      <h3><span>k</span> 回のハッシュ</h3>
      <div class="bfs-hash-list"><code>h₀(x)</code><code>h₁(x)</code><code>…</code><code>hₖ₋₁(x)</code></div>
      <p>0〜m−1の位置を計算</p>
    </section>
    <div class="bfs-arrow"><span>位置を1に</span></div>
    <section class="bfs-node bfs-storage">
      <h3><span>m</span> bitのBitSet</h3>
      <div class="bfs-bits"><i>0</i><i class="on">1</i><i>0</i><i class="on">1</i><i>0</i><i>…</i><i class="on">1</i></div>
      <p>要素そのものは保存しない</p>
    </section>
  </div>
  <div class="bfs-ratio"><strong>負荷率 r = n / m</strong><span>1 bitあたり何要素を入れるか</span></div>
</div>

<style>
  .bfs-figure { box-sizing: border-box; padding: 18px; color: #1e293b; background: #fff; font-family: system-ui, sans-serif; }
  .bfs-flow { display: grid; grid-template-columns: minmax(130px,1fr) 54px minmax(150px,1fr) 54px minmax(160px,1.2fr); align-items: center; gap: 8px; }
  .bfs-node { min-height: 145px; padding: 14px; border: 2px solid #94a3b8; border-radius: 10px; background: #f8fafc; }
  .bfs-node h3 { margin: 0 0 14px; font-size: 16px; text-align: center; }
  .bfs-node h3 span { color: #0369a1; font-size: 23px; }
  .bfs-node p { margin: 12px 0 0; color: #475569; font-size: 12px; text-align: center; }
  .bfs-items, .bfs-hash-list { display: flex; flex-wrap: wrap; justify-content: center; gap: 6px; }
  .bfs-items code, .bfs-hash-list code { padding: 4px 7px; border-radius: 5px; background: #e2e8f0; font-size: 12px; }
  .bfs-hashes { border-color: #0284c7; }
  .bfs-storage { border-color: #7c3aed; }
  .bfs-bits { display: grid; grid-template-columns: repeat(7,minmax(0,1fr)); }
  .bfs-bits i { padding: 9px 0; border: 1px solid #94a3b8; background: #fff; font-style: normal; text-align: center; }
  .bfs-bits .on { border-color: #7c3aed; color: #fff; background: #7c3aed; font-weight: 700; }
  .bfs-arrow { position: relative; height: 2px; background: #64748b; }
  .bfs-arrow::after { content: ""; position: absolute; top: -5px; right: -1px; border-width: 6px 0 6px 9px; border-style: solid; border-color: transparent transparent transparent #64748b; }
  .bfs-arrow span { position: absolute; left: 50%; bottom: 7px; width: max-content; transform: translateX(-50%); color: #475569; font-size: 11px; }
  .bfs-ratio { display: flex; justify-content: center; align-items: baseline; gap: 12px; margin: 18px auto 0; padding: 10px 14px; border-radius: 8px; color: #5b21b6; background: #f5f3ff; }
  .bfs-ratio span { font-size: 12px; }
  [data-theme="dark"] .bfs-figure { color: #e2e8f0; background: #0f172a; }
  [data-theme="dark"] .bfs-node { border-color: #64748b; background: #1e293b; }
  [data-theme="dark"] .bfs-node h3 span { color: #38bdf8; }
  [data-theme="dark"] .bfs-hashes { border-color: #38bdf8; }
  [data-theme="dark"] .bfs-storage { border-color: #a78bfa; }
  [data-theme="dark"] .bfs-node p, [data-theme="dark"] .bfs-arrow span { color: #cbd5e1; }
  [data-theme="dark"] .bfs-items code, [data-theme="dark"] .bfs-hash-list code { background: #334155; }
  [data-theme="dark"] .bfs-bits i { border-color: #64748b; background: #1e293b; }
  [data-theme="dark"] .bfs-bits .on { border-color: #8b5cf6; background: #6d28d9; }
  [data-theme="dark"] .bfs-ratio { color: #ddd6fe; background: #2e1065; }
  @media (max-width: 640px) {
    .bfs-figure { padding: 14px; }
    .bfs-flow { grid-template-columns: 1fr; gap: 14px; }
    .bfs-node { min-height: 0; padding: 10px; }
    .bfs-node h3 { margin-bottom: 8px; }
    .bfs-node p { margin-top: 8px; }
    .bfs-arrow { width: 2px; height: 18px; margin: 0 auto; }
    .bfs-arrow::after { top: auto; right: -5px; bottom: -1px; border-width: 9px 6px 0; border-color: #64748b transparent transparent; }
    .bfs-arrow span { bottom: 2px; left: 12px; transform: none; }
    .bfs-ratio { flex-direction: column; align-items: center; gap: 2px; margin-top: 12px; }
  }
</style>
```

### InsertとQuery

Insertでは、入力へ$k$個のハッシュを作用させ、得られた$k$位置のbitを1にする。その位置がすでに1であれば、値は1のまま変わりない。

Queryでも同じ方法で$k$個の位置を計算し、BitSetに保存されているbitと照合する。1つでも0があれば陰性、すべて1なら陽性である。ただし、この陽性は「存在するかもしれない」という意味にすぎず、実際に挿入済みかどうかまでは区別できない。

```html-embed
<div class="bf-diagram" role="img" aria-label="appleの挿入と、grapeおよびlemonの検索で、計算したハッシュ位置とBitSetの保存済みbitを照合する図">
  <div class="bf-legend">
    <span><i class="calculated">4</i> 入力から計算した位置</span>
    <span><i class="stored">1</i> BitSetに保存済みのbit</span>
  </div>

  <div class="bf-title">Insert</div>
  <div class="bf-flow bf-insert">
    <div class="bf-box bf-input"><small>入力</small><strong>apple</strong></div>
    <div class="bf-arrow"><span>k回作用</span></div>
    <div class="bf-hash-stack">
      <code>h₀(apple)</code><code>h₁(apple)</code><code>…</code><code>hₖ₋₁(apple)</code>
    </div>
    <div class="bf-arrow"><span>位置を計算</span></div>
    <div class="bf-insert-map">
      <small>計算された位置</small>
      <div class="bf-map-grid bf-map-positions" aria-label="計算された位置1、4、7">
        <span></span><i>1</i><span></span><span></span><i>4</i><span></span><span></span><i>7</i>
      </div>
      <div class="bf-map-grid bf-map-links" aria-hidden="true">
        <span></span><i></i><span></span><span></span><i></i><span></span><span></span><i></i>
      </div>
      <div class="bf-bitset" aria-label="位置1、4、7が1のBitSet">
        <div><small>0</small><b>0</b></div><div class="on"><small>1</small><b>1</b></div>
        <div><small>2</small><b>0</b></div><div><small>3</small><b>0</b></div>
        <div class="on"><small>4</small><b>1</b></div><div><small>5</small><b>0</b></div>
        <div><small>6</small><b>0</b></div><div class="on"><small>7</small><b>1</b></div>
      </div>
    </div>
  </div>
  <p class="bf-note">同じ位置がすでに1なら、そのまま1を保持する</p>

  <div class="bf-title">Query</div>
  <div class="bf-query-head"><span>入力</span><span>k回の計算結果</span><span>保存済みbitと照合</span><span>判定</span></div>
  <div class="bf-flow bf-query">
    <div class="bf-box bf-input"><strong>grape</strong><small>未挿入</small></div>
    <div class="bf-computed"><i>1</i><i>4</i><i>7</i></div>
    <div class="bf-compare"><div><small>計算位置</small><i>1</i><i>4</i><i>7</i></div><div><small>保存bit</small><b>1</b><b>1</b><b>1</b></div></div>
    <div class="bf-result false-positive"><strong>陽性</strong><small>すべて1</small><em>未挿入 → 偽陽性</em></div>
  </div>
  <div class="bf-flow bf-query">
    <div class="bf-box bf-input"><strong>lemon</strong><small>未挿入</small></div>
    <div class="bf-computed"><i>1</i><i>3</i><i>7</i></div>
    <div class="bf-compare"><div><small>計算位置</small><i>1</i><i>3</i><i>7</i></div><div><small>保存bit</small><b>1</b><b class="zero">0</b><b>1</b></div></div>
    <div class="bf-result definitely-absent"><strong>陰性</strong><small>0を含む</small><em>確実に不在</em></div>
  </div>
</div>

<style>
  .bf-diagram { box-sizing: border-box; padding: 18px; color: #1e293b; background: #fff; font-family: system-ui,sans-serif; }
  .bf-title { margin: 8px 0 9px; font-size: 17px; font-weight: 700; }
  .bf-legend { display: flex; justify-content: flex-end; gap: 14px; margin-bottom: 8px; color: #475569; font-size: 11px; }
  .bf-legend span { display: flex; align-items: center; gap: 5px; }
  .bf-legend i, .bf-computed i, .bf-compare i, .bf-compare b, .bf-map-positions i { display: inline-grid; width: 25px; height: 25px; place-items: center; font-style: normal; font-weight: 700; }
  .bf-legend .calculated, .bf-computed i, .bf-compare i, .bf-map-positions i { border: 2px solid #0284c7; border-radius: 50%; color: #0369a1; background: #fff; }
  .bf-legend .stored, .bf-compare b { border-radius: 4px; color: #fff; background: #7c3aed; }
  .bf-flow { display: grid; align-items: center; gap: 9px; }
  .bf-insert { grid-template-columns: 76px 45px minmax(128px,.8fr) 45px minmax(235px,1.35fr); }
  .bf-query { grid-template-columns: 76px 104px minmax(205px,1fr) 125px; margin-bottom: 10px; }
  .bf-box, .bf-result { padding: 9px 7px; border: 2px solid #94a3b8; border-radius: 8px; text-align: center; background: #f8fafc; }
  .bf-input { display: grid; gap: 2px; }
  .bf-input small { color: #475569; font-size: 11px; }
  .bf-arrow { position: relative; height: 2px; background: #64748b; }
  .bf-arrow::after { content: ""; position: absolute; top: -5px; right: -1px; border-width: 6px 0 6px 9px; border-style: solid; border-color: transparent transparent transparent #64748b; }
  .bf-arrow span { position: absolute; left: 50%; bottom: 7px; width: max-content; transform: translateX(-50%); color: #475569; font-size: 10px; text-align: center; }
  .bf-hash-stack { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: 4px; }
  .bf-hash-stack code { padding: 4px; border-radius: 4px; background: #e0f2fe; font-size: 10px; text-align: center; }
  .bf-insert-map > small { display: block; margin-bottom: 3px; color: #475569; font-size: 10px; text-align: center; }
  .bf-map-grid { display: grid; grid-template-columns: repeat(8,minmax(0,1fr)); }
  .bf-map-positions > * { justify-self: center; }
  .bf-map-links { height: 18px; }
  .bf-map-links i { position: relative; justify-self: center; width: 2px; height: 16px; background: #0284c7; }
  .bf-map-links i::after { content: ""; position: absolute; left: -4px; bottom: -1px; border-width: 7px 5px 0; border-style: solid; border-color: #0284c7 transparent transparent; }
  .bf-bitset { display: grid; grid-template-columns: repeat(8,minmax(0,1fr)); }
  .bf-bitset div { display: grid; height: 44px; border: 1px solid #94a3b8; place-items: center; background: #fff; }
  .bf-bitset small { margin-top: -17px; font-size: 9px; }
  .bf-bitset b { margin-top: -22px; font-size: 13px; }
  .bf-bitset .on { border-color: #7c3aed; color: #fff; background: #7c3aed; }
  .bf-note { margin: 6px 0 16px; color: #475569; font-size: 11px; text-align: right; }
  .bf-query-head { display: grid; grid-template-columns: 76px 104px minmax(205px,1fr) 125px; gap: 9px; margin-bottom: 4px; color: #475569; font-size: 10px; text-align: center; }
  .bf-computed { display: flex; justify-content: center; gap: 5px; }
  .bf-compare { display: grid; gap: 4px; padding: 6px; border: 1px dashed #64748b; border-radius: 7px; }
  .bf-compare div { display: grid; grid-template-columns: 62px repeat(3,25px); justify-content: center; align-items: center; gap: 5px; }
  .bf-compare small { color: #475569; font-size: 10px; text-align: right; }
  .bf-compare b.zero { color: #9f1239; background: #ffe4e6; outline: 2px solid #e11d48; }
  .bf-result { display: grid; gap: 1px; }
  .bf-result small { font-size: 10px; }
  .bf-result em { font-size: 11px; font-style: normal; font-weight: 700; }
  .bf-result.false-positive { border-color: #f97316; background: #fff7ed; }
  .bf-result.false-positive strong, .bf-result.false-positive em { color: #c2410c; }
  .bf-result.definitely-absent { border-color: #22c55e; background: #f0fdf4; }
  .bf-result.definitely-absent strong, .bf-result.definitely-absent em { color: #15803d; }
  [data-theme="dark"] .bf-diagram { color: #e2e8f0; background: #0f172a; }
  [data-theme="dark"] .bf-legend, [data-theme="dark"] .bf-input small, [data-theme="dark"] .bf-arrow span, [data-theme="dark"] .bf-note, [data-theme="dark"] .bf-query-head, [data-theme="dark"] .bf-compare small, [data-theme="dark"] .bf-insert-map > small { color: #cbd5e1; }
  [data-theme="dark"] .bf-box { border-color: #64748b; background: #1e293b; }
  [data-theme="dark"] .bf-hash-stack code { background: #0c4a6e; }
  [data-theme="dark"] .bf-bitset div { border-color: #64748b; background: #1e293b; }
  [data-theme="dark"] .bf-bitset .on, [data-theme="dark"] .bf-compare b { background: #6d28d9; }
  [data-theme="dark"] .bf-legend .calculated, [data-theme="dark"] .bf-computed i, [data-theme="dark"] .bf-compare i, [data-theme="dark"] .bf-map-positions i { color: #7dd3fc; background: #0f172a; }
  [data-theme="dark"] .bf-result.false-positive { background: #431407; }
  [data-theme="dark"] .bf-result.false-positive strong, [data-theme="dark"] .bf-result.false-positive em { color: #fdba74; }
  [data-theme="dark"] .bf-result.definitely-absent { background: #052e16; }
  [data-theme="dark"] .bf-result.definitely-absent strong, [data-theme="dark"] .bf-result.definitely-absent em { color: #86efac; }
  @media (max-width: 640px) {
    .bf-diagram { padding: 13px; }
    .bf-legend { flex-wrap: wrap; justify-content: flex-start; }
    .bf-insert { grid-template-columns: 70px 24px minmax(110px,1fr); }
    .bf-insert > .bf-arrow:nth-of-type(4) { display: none; }
    .bf-insert-map { grid-column: 1 / -1; margin-top: 2px; }
    .bf-query-head { display: none; }
    .bf-query { grid-template-columns: 70px minmax(80px,.55fr) minmax(150px,1fr); gap: 6px; }
    .bf-query .bf-result { grid-column: 1 / -1; padding: 5px; }
    .bf-query .bf-result { display: flex; justify-content: center; gap: 8px; align-items: baseline; }
    .bf-computed i, .bf-compare i, .bf-compare b { width: 21px; height: 21px; font-size: 11px; }
    .bf-compare div { grid-template-columns: 52px repeat(3,21px); gap: 3px; }
  }
</style>
```

### 偽陽性が生じる仕組み

BitSetが記録するのは「その位置が一度でも選ばれたか」だけである。どの要素がそのbitを1にしたかは記録しない。そのため、未挿入要素から計算した$k$位置が、別々の挿入要素によってすでにすべて1になっていることがある。Queryはbitだけを見て陽性と判定するため、これが偽陽性になる。

一方、照合する位置に0があれば、その位置はどの挿入要素からも選ばれていない。したがって、削除しない通常のBloom Filterでは「確実に存在しない」と判定でき、挿入済み要素を陰性とするfalse negativeは発生しない。

```html-embed
<div class="fpm-figure" role="img" aria-label="apple、banana、cherryが別々のbitを1にし、未挿入のgrapeがそのbitをすべて参照して偽陽性になる仕組み">
  <div class="fpm-example">例: k = 3</div>
  <div class="fpm-lane apple">
    <strong class="fpm-input">apple</strong><div class="fpm-route"><span>h(apple)</span></div>
    <div class="fpm-map">
      <div class="fpm-grid fpm-positions"><span></span><i>1</i><i>2</i><span></span><span></span><span></span><span></span><span></span><span></span><i>9</i></div>
      <div class="fpm-grid fpm-links"><span></span><i></i><i></i><span></span><span></span><span></span><span></span><span></span><span></span><i></i></div>
      <div class="fpm-grid fpm-contribution"><b>0</b><b class="set">1</b><b class="set">1</b><b>0</b><b>0</b><b>0</b><b>0</b><b>0</b><b>0</b><b class="set">1</b></div>
    </div>
  </div>
  <div class="fpm-lane banana">
    <strong class="fpm-input">banana</strong><div class="fpm-route"><span>h(banana)</span></div>
    <div class="fpm-map">
      <div class="fpm-grid fpm-positions"><i>0</i><span></span><span></span><span></span><i>4</i><i>5</i><span></span><span></span><span></span><span></span></div>
      <div class="fpm-grid fpm-links"><i></i><span></span><span></span><span></span><i></i><i></i><span></span><span></span><span></span><span></span></div>
      <div class="fpm-grid fpm-contribution"><b class="set">1</b><b>0</b><b>0</b><b>0</b><b class="set">1</b><b class="set">1</b><b>0</b><b>0</b><b>0</b><b>0</b></div>
    </div>
  </div>
  <div class="fpm-lane cherry">
    <strong class="fpm-input">cherry</strong><div class="fpm-route"><span>h(cherry)</span></div>
    <div class="fpm-map">
      <div class="fpm-grid fpm-positions"><span></span><span></span><span></span><span></span><span></span><span></span><i>6</i><i>7</i><i>8</i><span></span></div>
      <div class="fpm-grid fpm-links"><span></span><span></span><span></span><span></span><span></span><span></span><i></i><i></i><i></i><span></span></div>
      <div class="fpm-grid fpm-contribution"><b>0</b><b>0</b><b>0</b><b>0</b><b>0</b><b>0</b><b class="set">1</b><b class="set">1</b><b class="set">1</b><b>0</b></div>
    </div>
  </div>
  <div class="fpm-merge"><span>3回の挿入を同じBitSetへ重ねる</span></div>
  <div class="fpm-stored-label">保存済みBitSet</div>
  <div class="fpm-grid fpm-stored" aria-label="位置0、1、2、4、5、6、7、8、9が1">
    <b class="banana">1<small>0</small></b><b class="apple">1<small>1</small></b><b class="apple">1<small>2</small></b><b>0<small>3</small></b><b class="banana">1<small>4</small></b>
    <b class="banana">1<small>5</small></b><b class="cherry">1<small>6</small></b><b class="cherry">1<small>7</small></b><b class="cherry">1<small>8</small></b><b class="apple">1<small>9</small></b>
  </div>

  <div class="fpm-query-label">未挿入要素をQuery</div>
  <div class="fpm-lane query">
    <strong class="fpm-input">grape</strong><div class="fpm-route"><span>h(grape)</span></div>
    <div class="fpm-map">
      <div class="fpm-grid fpm-positions"><span></span><i>1</i><span></span><span></span><i>4</i><span></span><span></span><i>7</i><span></span><span></span></div>
      <div class="fpm-grid fpm-links"><span></span><i></i><span></span><span></span><i></i><span></span><span></span><i></i><span></span><span></span></div>
      <div class="fpm-grid fpm-query-bits"><b>1</b><b class="hit apple">1</b><b>1</b><b>0</b><b class="hit banana">1</b><b>1</b><b>1</b><b class="hit cherry">1</b><b>1</b><b>1</b></div>
    </div>
  </div>
  <div class="fpm-outcome"><strong>3位置とも保存bitは1 → 陽性</strong><span>grapeは未挿入なので<strong>偽陽性</strong></span></div>
  <p>色は各bitを立てた入力を示す説明用。実際のBitSetが保存するのは0/1だけ</p>
</div>

<style>
  .fpm-figure { box-sizing: border-box; padding: 18px; color: #1e293b; background: #fff; font-family: system-ui,sans-serif; }
  .fpm-example { margin-bottom: 7px; color: #475569; font-size: 11px; font-weight: 700; }
  .fpm-lane { display: grid; grid-template-columns: 72px 78px minmax(0,1fr); align-items: center; gap: 8px; margin-bottom: 8px; }
  .fpm-input { padding: 7px 5px; border: 2px solid currentColor; border-radius: 7px; text-align: center; background: #f8fafc; }
  .fpm-lane.apple { color: #0369a1; } .fpm-lane.banana { color: #6d28d9; } .fpm-lane.cherry { color: #15803d; }
  .fpm-route { position: relative; height: 2px; color: #64748b; background: currentColor; }
  .fpm-route::after { content: ""; position: absolute; top: -5px; right: -1px; border-width: 6px 0 6px 9px; border-style: solid; border-color: transparent transparent transparent currentColor; }
  .fpm-route span { position: absolute; left: 50%; bottom: 7px; width: max-content; transform: translateX(-50%); color: #475569; font-size: 10px; }
  .fpm-map { min-width: 0; }
  .fpm-grid { display: grid; grid-template-columns: repeat(10,minmax(0,1fr)); }
  .fpm-positions > * { justify-self: center; }
  .fpm-positions i { display: inline-grid; width: 22px; height: 22px; border: 2px solid currentColor; border-radius: 50%; place-items: center; background: #fff; font-size: 11px; font-style: normal; font-weight: 700; }
  .fpm-links { height: 13px; }
  .fpm-links i { position: relative; justify-self: center; width: 2px; height: 12px; background: currentColor; }
  .fpm-links i::after { content: ""; position: absolute; left: -3px; bottom: -1px; border-width: 6px 4px 0; border-style: solid; border-color: currentColor transparent transparent; }
  .fpm-contribution b, .fpm-stored b, .fpm-query-bits b { display: grid; height: 24px; border: 1px solid #94a3b8; place-items: center; color: #64748b; background: #fff; font-size: 10px; }
  .fpm-contribution .set { color: #fff; }
  .fpm-lane.apple .fpm-contribution .set { background: #0284c7; } .fpm-lane.banana .fpm-contribution .set { background: #7c3aed; } .fpm-lane.cherry .fpm-contribution .set { background: #16a34a; }
  .fpm-merge { position: relative; height: 31px; margin: 1px auto; border-left: 2px solid #64748b; }
  .fpm-merge::after { content: ""; position: absolute; left: -6px; bottom: 0; border-width: 9px 6px 0; border-style: solid; border-color: #64748b transparent transparent; }
  .fpm-merge span { position: absolute; top: 6px; left: 10px; width: max-content; color: #475569; font-size: 10px; }
  .fpm-stored-label, .fpm-query-label { margin: 0 0 3px 158px; color: #475569; font-size: 10px; font-weight: 700; }
  .fpm-stored { margin-left: 158px; }
  .fpm-stored b { position: relative; height: 29px; color: #fff; font-size: 12px; }
  .fpm-stored b:not([class]) { color: #64748b; background: #fff; }
  .fpm-stored small { position: absolute; top: 1px; font-size: 8px; font-weight: 400; }
  .fpm-stored .apple, .fpm-query-bits .apple { background: #0284c7; } .fpm-stored .banana, .fpm-query-bits .banana { background: #7c3aed; } .fpm-stored .cherry, .fpm-query-bits .cherry { background: #16a34a; }
  .fpm-query-label { margin-top: 13px; color: #c2410c; }
  .fpm-lane.query { color: #c2410c; }
  .fpm-query-bits b { height: 27px; color: #64748b; }
  .fpm-query-bits .hit { color: #fff; outline: 3px solid #f97316; outline-offset: -3px; }
  .fpm-outcome { display: flex; justify-content: center; gap: 12px; margin: 5px 0 0 158px; padding: 7px; border: 2px solid #f97316; border-radius: 7px; text-align: center; background: #fff7ed; }
  .fpm-outcome span { color: #c2410c; font-size: 11px; }
  .fpm-figure > p { margin: 7px 0 0 158px; color: #475569; font-size: 10px; text-align: center; }
  [data-theme="dark"] .fpm-figure { color: #e2e8f0; background: #0f172a; }
  [data-theme="dark"] .fpm-input, [data-theme="dark"] .fpm-positions i, [data-theme="dark"] .fpm-contribution b, [data-theme="dark"] .fpm-stored b:not([class]), [data-theme="dark"] .fpm-query-bits b { background: #1e293b; }
  [data-theme="dark"] .fpm-lane.apple { color: #38bdf8; } [data-theme="dark"] .fpm-lane.banana { color: #a78bfa; } [data-theme="dark"] .fpm-lane.cherry { color: #4ade80; }
  [data-theme="dark"] .fpm-lane.apple .fpm-contribution .set { background: #0369a1; } [data-theme="dark"] .fpm-lane.banana .fpm-contribution .set { background: #6d28d9; } [data-theme="dark"] .fpm-lane.cherry .fpm-contribution .set { background: #15803d; }
  [data-theme="dark"] .fpm-example, [data-theme="dark"] .fpm-route span, [data-theme="dark"] .fpm-merge span, [data-theme="dark"] .fpm-stored-label, [data-theme="dark"] .fpm-figure > p { color: #cbd5e1; }
  [data-theme="dark"] .fpm-stored .apple, [data-theme="dark"] .fpm-query-bits .apple { background: #0369a1; } [data-theme="dark"] .fpm-stored .banana, [data-theme="dark"] .fpm-query-bits .banana { background: #6d28d9; } [data-theme="dark"] .fpm-stored .cherry, [data-theme="dark"] .fpm-query-bits .cherry { background: #15803d; }
  [data-theme="dark"] .fpm-query-label, [data-theme="dark"] .fpm-lane.query { color: #fdba74; }
  [data-theme="dark"] .fpm-outcome { background: #431407; }
  [data-theme="dark"] .fpm-outcome span { color: #fdba74; }
  @media (max-width: 640px) {
    .fpm-figure { padding: 11px; }
    .fpm-lane { grid-template-columns: 58px 48px minmax(0,1fr); gap: 5px; }
    .fpm-input { padding: 6px 2px; font-size: 11px; }
    .fpm-route span { font-size: 8px; }
    .fpm-positions i { width: 18px; height: 18px; font-size: 9px; }
    .fpm-contribution b, .fpm-stored b, .fpm-query-bits b { height: 21px; font-size: 9px; }
    .fpm-stored-label, .fpm-query-label, .fpm-stored, .fpm-outcome, .fpm-figure > p { margin-left: 111px; }
    .fpm-outcome { flex-direction: column; gap: 1px; padding: 5px; }
    .fpm-merge span { max-width: 190px; }
  }
</style>
```

### 偽陽性率の式

偽陽性の確率は、「あるbitが1になる確率」を求め、その状態がQueryの$k$位置すべてで同時に起きる確率として組み立てる。

```html-embed
<div class="fpd-figure" role="img" aria-label="m bitのBitSet上でハッシュが特定bitを外す様子から、偽陽性率を導く図">
  <section class="fpd-stage">
    <div class="fpd-stage-title"><strong>1回のハッシュ</strong><small>m個から1位置を選ぶ</small></div>
    <div class="fpd-scene">
      <div class="fpd-grid fpd-picks"><span></span><span></span><i class="hash"><em>h(x)</em></i><span></span><span></span><span></span><span></span><span></span><span></span><span></span></div>
      <div class="fpd-grid fpd-bits">
        <b><small>0</small>0</b><b><small>1</small>0</b><b class="picked"><small>2</small>1</b><b>0</b><b>…</b><b>0</b><b class="target"><small>j</small>0</b><b>0</b><b>…</b><b><small>m−1</small>0</b>
      </div>
      <div class="fpd-bracket"><span>m bit</span><em>特定bit j</em></div>
    </div>
    <code>P(外れる) = (m−1)/m = 1−1/m</code>
  </section>

  <section class="fpd-stage">
    <div class="fpd-stage-title"><strong>n要素 × k回</strong><small>合計kn回の選択</small></div>
    <div class="fpd-scene">
      <div class="fpd-grid fpd-picks many"><i></i><span></span><i></i><span></span><i></i><span></span><span></span><span></span><i></i><span></span></div>
      <div class="fpd-grid fpd-bits">
        <b class="picked">1</b><b>0</b><b class="picked">1</b><b>0</b><b class="picked">1</b><b>0</b><b class="target"><small>j</small>0</b><b>0</b><b class="picked">1</b><b>0</b>
      </div>
      <div class="fpd-caption">kn回すべてがjを外す → jは0のまま</div>
    </div>
    <code>P(bit j = 0) = (1−1/m)<sup>kn</sup></code>
  </section>

  <section class="fpd-stage">
    <div class="fpd-stage-title"><strong>余事象</strong><small>1回以上当たれば1</small></div>
    <div class="fpd-scene">
      <div class="fpd-grid fpd-picks hit"><span></span><i></i><span></span><span></span><span></span><span></span><i class="target-hit"><em>hit</em></i><span></span><span></span><span></span></div>
      <div class="fpd-grid fpd-bits">
        <b>0</b><b class="picked">1</b><b>0</b><b>0</b><b>0</b><b>0</b><b class="target on"><small>j</small>1</b><b>0</b><b>0</b><b>0</b>
      </div>
      <div class="fpd-caption">「0のまま」ではない → jは1</div>
    </div>
    <code>q = P(bit j = 1) = 1−(1−1/m)<sup>kn</sup></code>
  </section>

  <section class="fpd-stage query">
    <div class="fpd-stage-title"><strong>未挿入要素をQuery</strong><small>計算したk位置を照合</small></div>
    <div class="fpd-scene">
      <div class="fpd-grid fpd-query-picks"><span></span><i>1</i><span></span><span></span><i>4</i><span></span><span></span><i>7</i><span></span><span></span></div>
      <div class="fpd-grid fpd-bits query-bits">
        <b>0</b><b class="on">1</b><b>0</b><b>0</b><b class="on">1</b><b>1</b><b>0</b><b class="on">1</b><b>0</b><b>0</b>
      </div>
      <div class="fpd-caption">k位置がすべて1 → 陽性（未挿入なら偽陽性）</div>
    </div>
    <code>p = q<sup>k</sup></code>
  </section>
</div>

<style>
  .fpd-figure { box-sizing: border-box; padding: 10px 18px; color: #1e293b; background: #fff; font-family: system-ui,sans-serif; }
  .fpd-stage { display: grid; grid-template-columns: 125px minmax(270px,1fr) 215px; align-items: center; gap: 13px; padding: 11px 0; border-bottom: 1px solid #cbd5e1; }
  .fpd-stage:last-child { border-bottom: 0; }
  .fpd-stage-title { display: grid; gap: 3px; }
  .fpd-stage-title strong { font-size: 13px; }
  .fpd-stage-title small { color: #475569; font-size: 10px; }
  .fpd-stage > code { padding: 6px; border-radius: 5px; color: #0369a1; background: #e0f2fe; font-size: 11px; text-align: center; }
  .fpd-scene { min-width: 0; }
  .fpd-grid { display: grid; grid-template-columns: repeat(10,minmax(0,1fr)); }
  .fpd-picks { height: 25px; color: #0284c7; }
  .fpd-picks i { position: relative; justify-self: center; width: 2px; height: 23px; background: currentColor; }
  .fpd-picks i::after { content: ""; position: absolute; left: -4px; bottom: 0; border-width: 7px 5px 0; border-style: solid; border-color: currentColor transparent transparent; }
  .fpd-picks em { position: absolute; right: 6px; bottom: 9px; width: max-content; font-size: 9px; font-style: normal; font-weight: 700; }
  .fpd-picks.hit .target-hit { color: #f97316; }
  .fpd-bits b { position: relative; display: grid; height: 29px; border: 1px solid #94a3b8; place-items: center; color: #64748b; background: #fff; font-size: 10px; }
  .fpd-bits small { position: absolute; top: 0; font-size: 7px; font-weight: 400; }
  .fpd-bits .picked { color: #fff; background: #0284c7; }
  .fpd-bits .target { border: 3px solid #f97316; color: #c2410c; }
  .fpd-bits .target.on, .fpd-bits .on { color: #fff; background: #7c3aed; }
  .fpd-bracket { position: relative; height: 16px; margin-top: 3px; border: solid #64748b; border-width: 0 1px 1px; }
  .fpd-bracket span { position: absolute; left: 50%; top: 3px; transform: translateX(-50%); color: #475569; font-size: 9px; }
  .fpd-bracket em { position: absolute; right: 20%; top: 3px; color: #c2410c; font-size: 8px; font-style: normal; }
  .fpd-caption { margin-top: 4px; color: #475569; font-size: 9px; text-align: center; }
  .fpd-query-picks { height: 29px; color: #f97316; }
  .fpd-query-picks i { position: relative; display: grid; justify-self: center; width: 21px; height: 21px; border: 2px solid currentColor; border-radius: 50%; place-items: center; font-size: 9px; font-style: normal; font-weight: 700; }
  .fpd-query-picks i::after { content: ""; position: absolute; left: 8px; top: 20px; width: 2px; height: 8px; background: currentColor; }
  .fpd-query-picks i::before { content: ""; position: absolute; left: 5px; top: 26px; border-width: 5px 4px 0; border-style: solid; border-color: currentColor transparent transparent; }
  .fpd-stage.query > code { color: #c2410c; background: #fff7ed; }
  [data-theme="dark"] .fpd-figure { color: #e2e8f0; background: #0f172a; }
  [data-theme="dark"] .fpd-stage { border-color: #334155; }
  [data-theme="dark"] .fpd-stage-title small, [data-theme="dark"] .fpd-caption, [data-theme="dark"] .fpd-bracket span { color: #cbd5e1; }
  [data-theme="dark"] .fpd-stage > code { color: #7dd3fc; background: #0c4a6e; }
  [data-theme="dark"] .fpd-bits b { border-color: #64748b; background: #1e293b; }
  [data-theme="dark"] .fpd-bits .picked { background: #0369a1; }
  [data-theme="dark"] .fpd-bits .target { color: #fdba74; }
  [data-theme="dark"] .fpd-bits .target.on, [data-theme="dark"] .fpd-bits .on { background: #6d28d9; }
  [data-theme="dark"] .fpd-bracket em { color: #fdba74; }
  [data-theme="dark"] .fpd-stage.query > code { color: #fdba74; background: #431407; }
  @media (max-width: 640px) {
    .fpd-figure { padding: 7px 11px; }
    .fpd-stage { grid-template-columns: 1fr auto; gap: 5px 8px; padding: 8px 0; }
    .fpd-stage-title { grid-column: 1; }
    .fpd-stage > code { grid-column: 2; max-width: 170px; font-size: 9px; }
    .fpd-scene { grid-column: 1 / -1; grid-row: 2; }
    .fpd-bits b { height: 24px; }
  }
</style>
```

1回のハッシュで、特定の1ビットが選ばれない確率は$1-1/m$である。$n$要素を$k$回ずつハッシュすると、選択は合計$kn$回行われる。したがって、そのビットが0のままである確率は次のようになる。

$$
\left(1-\frac{1}{m}\right)^{kn}
$$

この余事象を考えると、1ビットが1である確率は次のとおりである。

$$
1-\left(1-\frac{1}{m}\right)^{kn}
$$

未挿入要素に対するQueryが陽性になるのは、計算した$k$位置がすべて1だった場合である。そこで各位置の状態を独立とみなし、偽陽性率を次の式で近似する。

$$
p=\left(1-\left(1-\frac{1}{m}\right)^{kn}\right)^k
$$

$m$が十分大きいとき、$(1-1/m)^{kn}\simeq e^{-kn/m}$が成り立つため、次の漸近近似を得る。

$$
p\simeq\left(1-e^{-kn/m}\right)^k
$$

特定の1ビットが0である確率までは、独立なハッシュを仮定すれば直接計算できる。一方、最後に$k$乗する箇所では、Queryの位置や各ビットの状態を独立とみなす近似が入る。後半では、Double Hashingがこの独立性からどのように外れるかを調べる。

### 最適なハッシュ回数

$r=n/m$と置くと、漸近式は$p=(1-e^{-kr})^k$と書ける。これを$k$について最小化すると、最適値は次のようになる。

$$
k_{\mathrm{opt}}=\frac{m}{n}\ln 2=\frac{\ln 2}{r}
$$

最適点では、各ビットの1である確率はおよそ$1/2$になる。たとえば$r=0.1$なら$k_{\mathrm{opt}}\simeq6.93$なので、整数では$k=7$が候補である。

:::details 最適なハッシュ回数の導出

$p$を直接微分する代わりに、同じ点で極値を取る$\ln p$を微分する。

$$
\ln p=k\ln\left(1-e^{-kr}\right)
$$

$$
\frac{d}{dk}\ln p
=\ln\left(1-e^{-kr}\right)
+\frac{kr e^{-kr}}{1-e^{-kr}}
=0
$$

$x=e^{-kr}$と置く。このとき$kr=-\ln x$なので、次の式になる。

$$
(1-x)\ln(1-x)=x\ln x
$$

$0<x<1$にある解$x=1/2$を戻すと、最適点が得られる。

$$
e^{-kr}=\frac{1}{2}
\quad\Longrightarrow\quad
k_{\mathrm{opt}}=\frac{\ln 2}{r}
$$

このとき、あるビットが1である確率$1-e^{-kr}$も$1/2$になる。

:::

## 実験の全体像

まず実験1〜3で理論式と最適値を確認し、実験4で処理時間を測定する。その過程で、小さい$m$では実測値が理論値から外れることが分かった。そこで実験5と6を追加し、その原因を調べた。各実験の目的は次のとおりである。

| 実験 | 変更する値 | 確認すること |
|---|---|---|
| 1 | $k$ | 理論上の最適値と実測の最小値が一致するか |
| 2 | $r,k$ | 負荷率ごとに最適な$k$が変わるか |
| 3 | $m$ | 同じ$r$で理論値へ収束するか |
| 4 | $r,k$ | 最適パラメータを使ったときの処理時間 |
| 5 | ハッシュ方式 | unique位置数と入力ペア間のoverlap分布 |
| 6 | ハッシュ方式、$m$ | Bloom Filterの偽陽性率を直接比較 |

:::details 共通の実験条件と集計方法

- GoでBloom Filterと実験用CLIを実装した。
- ビット配列は`[]uint64`のBitSetで保持した。
- 通常のBloom FilterではDouble Hashingを使用した。
- MD5の128ビット出力を64ビットずつ$a,s$へ分割し、次の位置列を生成した。

$$
h_i(x)=a+i s\pmod m
$$

- 偶数$m$の場合は$s$を奇数とし、stepと$m$が2を共通因数として持たないようにした。
- Normal Hashingとの比較では、ハッシュ番号$i$を入力へ加えたMD5を毎回計算した。
- 挿入データと検索データには別の疑似乱数列を使用した。
- seedを指定して再現可能にした。
- 各seedで100万クエリを実行した。
- seedごとの偽陽性率から平均と95%信頼区間を計算した。

:::

## 理論値を実験で確かめる

### 実験1: $k=7$付近で偽陽性率が最小になる

$m=100000$、$n=10000$、$r=0.1$に固定し、$k$を1から16まで変化させた。この条件での理論上の最適値は$k_{\mathrm{opt}}\simeq6.93$である。実測でも$k=7$付近で偽陽性率が最小となり、理論曲線と実測値はほぼ重なった。

![kを変化させたときの偽陽性率](/images/20261215-bloom-filter-false-positive/exp-1.png)

### 実験2: 最適な$k$は$r$によって変わる

次に$m=100000$を固定し、$r$を$0.05$から$5.0$まで変化させた。各$r$では、理論上の$k_{\mathrm{opt}}$を丸めた整数を中心に前後2を調べている。ただし、ハッシュ回数なので$k\ge1$の範囲に限った。

$r$が小さいほど最適な$k$は大きくなり、逆に$r$が大きい条件では$k=1$が最適になった。これは$k_{\mathrm{opt}}=\ln 2/r$から予想される傾向と一致する。

![負荷率ごとのkと偽陽性率](/images/20261215-bloom-filter-false-positive/exp-2.png)

### 実験3: $m$を大きくすると理論値へ近づく

$r=0.1$、$k=7$を固定し、$m$を1000から1000000まで変化させた。$m=1000$では理論値より高い偽陽性率になった一方、$m=100000$以上では漸近理論値の近くへ収束した。

よく使われる「偽陽性率は$r$と$k$で決まる」という説明は、あくまで漸近的なものである。小さい$m$では、$m$そのものによる有限サイズ効果を無視できない。

![mを変化させたときの偽陽性率](/images/20261215-bloom-filter-false-positive/exp-3.png)

### 実験4: 最適パラメータを使った場合の処理時間

各$r$について$k_{\mathrm{opt}}$に近い整数を選び、`Add`、存在する要素の検索、存在しない要素の検索を計測した。$k$が大きい条件ほど処理時間が増える傾向は見えますが、MD5計算などの固定費があるため、処理時間は単純な$k$倍にはなりなかった。

したがって、この実験は純粋な計算量$O(k)$の証明ではなく、最適パラメータを選んだ場合の実用的な比較として扱う。

![最適パラメータでのベンチマーク](/images/20261215-bloom-filter-false-positive/exp-4.png)

## 小さい$m$で何が起きているのか

### $m=100$で理論値から大きく外れた

$r=0.1$、$k=7$での漸近理論値は約$0.819\%$である。しかし、$m=100$のDouble Hashingでは約$1.81\%$になった。seedを増やしてもこの差は残り、stepのゼロ回避や奇数化によって短い巡回周期を抑えても解消しなかった。

そこで、標準的な理論式が仮定する独立な$k$位置と、Double Hashingが生成する位置列の違いに注目した。

## 実験5: Double Hashingの位置集合を調べる

### 測定した値

- `unique positions`:
  - 同一入力から生成した7位置に、異なる位置が何個含まれるか。
  - 7未満なら、同じ入力内で位置が重複している。
- `overlap`:
  - 無関係な2入力$x,y$について、位置集合$H(x),H(y)$の共通要素数$|H(x)\cap H(y)|$。
  - 多数のランダムな入力ペアから分布を推定した。

### 結果

Normal Hashingでは、7個の独立な位置が偶然衝突するため、`unique positions`が複数の値へ広がった。対してDouble Hashingでは、多くの入力が7個すべて異なる位置を生成した。同じ入力内の重複だけを見れば、Double Hashingの方が良好に見える。

しかし、異なる入力間の`overlap`分布を見ると、Double Hashingでは裾が重くなった。平均的な重なり数は大きく変わらなくても、5〜7位置がまとめて一致するペアが増えている。

![Normal HashingとDouble Hashingの位置集合の比較](/images/20261215-bloom-filter-false-positive/exp-5.png)

## 7変数と2変数ではパターン空間が違う

### Normal Hashing

Normal Hashingの位置列は、$(h_1,\ldots,h_7)$という7個の独立変数から決まる。そのため、順序付きの位置列が完全一致する確率は概ね$m^{-7}$である。

ただし、実験では位置を集合として比較している。7位置がすべて異なる場合、$7!$通りの順序が同じ集合を作るため、集合の完全一致確率は漸近的に約$7!/m^7$となる。

:::details Normal Hashingの集合一致確率を厳密に数える

重複を含む厳密な一致確率は、第2種スターリング数$S(7,d)$を使って次のように書ける。

$$
P_{\mathrm{normal}}
=
\sum_{d=1}^{7}
\binom{m}{d}
\left(\frac{d!S(7,d)}{m^7}\right)^2
$$

$S(7,d)$は、7個のハッシュを$d$個の空でないグループへ分割する方法の数である。$d!S(7,d)$が、7個のハッシュから選んだ$d$位置への全射の数になる。第2種スターリング数と全射の関係は、[全射の個数の証明とベル数](https://manabitimes.jp/math/892)も参考になる。

:::

### Double Hashing

一方、Double Hashingの7位置は、開始位置$a$とstep$s$の2変数だけから決まる。現在の実装では、偶数$m$に対して$s$を奇数に限定している。このとき$(a,s)$の組は約$m^2/2$通りなので、順序付き位置列の一致確率は約$2/m^2$である。

さらに、集合として見れば正方向と逆方向が同じ位置集合を作る。この対称性を含めると、完全一致確率は概算で約$4/m^2$となる。

### 完全一致率の実測

| $m$ | Normal理論値 | Double概算 | Double実測 | 一致件数 |
|---:|---:|---:|---:|---:|
| 100 | $7.01\times10^{-11}$ | $4.0\times10^{-4}$ | $3.821\times10^{-4}$ | 3821 |
| 1000 | $5.25\times10^{-18}$ | $4.0\times10^{-6}$ | $4.3\times10^{-6}$ | 43 |

各$m$について1000万ペアを測定した。Double Hashingの実測値は$4/m^2$の概算に近くなっている。したがって、`(a,s)`の分布が大きく偏っているというより、7位置を2変数だけから生成する構造そのものが主要因だと考えられる。

### 部分一致にも重い裾が現れる

| $m$ | 方式 | $P(\mathrm{overlap}\ge3)$ |
|---:|---|---:|
| 100 | Normal | $0.55998\%$ |
| 100 | Double | $1.087\%$ |
| 1000 | Normal | $0.00074\%$ |
| 1000 | Double | $0.01084\%$ |

$m=1000$では、3位置以上の重なりがNormal Hashingの約14.6倍の確率で発生した。Double Hashingでは、stepと開始位置の関連により、複数の位置がまとめて一致する。この構造により、完全一致だけでなく部分一致の裾も重くなる。

## 実験6: Bloom FilterでNormal Hashingと直接比較する

実験5で見えた位置集合の違いが、Bloom Filterの偽陽性率にも現れるかを確認した。条件は次のとおりである。

条件:

  - $k=7$。
  - $r=0.1$。
  - $m=100,1000,10000$。
  - Normal/Doubleで同じseed、挿入データ、クエリを使用。

結果:

  - $m=100$: Normalは約$0.90\%$、Doubleは約$1.81\%$。
  - $m=1000$: Normalは約$0.83\%$、Doubleは約$0.91\%$。
  - $m=10000$: 両方式とも理論値の近くまで収束した。

$m=100$の95%信頼区間半幅は、Normalが$0.0533$ポイント、Doubleが$0.0652$ポイントであった。当初の目標半幅$0.05$をわずかに超えたが、両方式の信頼区間は大きく離れている。そのため、方式間に差があるという結論には影響しない。

![Normal HashingとDouble Hashingの偽陽性率](/images/20261215-bloom-filter-false-positive/exp-6.png)

## 結果をどう解釈するか

大きな$m$では、Double Hashingでも標準的な理論値へ近づいた。一方、小さい$m$では、$O(m^2)$個しかない構造化された位置集合の影響が現れた。stepを奇数にすれば短い巡回周期は抑えられるが、7位置を2変数から生成するという相関までは取り除けない。

実験5で測ったのは、ランダムな入力ペア単位の重なりである。$n$入力全体における高次の重なりを直接測定したものではない。それでも実験6では、ほかの条件を揃えてハッシュ方式だけを変えたとき、小さい$m$でDouble Hashingの偽陽性率が高くなった。この比較は、Double Hashingの構造的な相関が有限サイズで偽陽性率へ影響するという説明を強く支持する。

:::message
**制約と補足**

今回の実験では、標準ライブラリで安定した128ビット出力を得られ、64ビットずつ$a,s$へ分けやすいことからMD5を採用した。Normal HashingとDouble Hashingで基礎となるハッシュを揃える意図もある。

ただし、MD5は暗号学的に破られており、安全性が必要な用途や攻撃者が入力を選べる用途には使えない（[Go `crypto/md5` documentation](https://pkg.go.dev/crypto/md5)）。本実験はランダム入力に対する分布の比較であり、暗号用途ではない。実運用では、速度、衝突耐性、攻撃者が入力を制御できるかを踏まえてハッシュ関数を選ぶ必要がある。

また、MD5の128ビット出力の前半と後半が数学的に独立だとは仮定できない。ただし、実験5のDouble Hashingの完全一致率は一様分布からの概算$4/m^2$に近く、今回の範囲では目立つ分布の偏りは確認されなかった。

そのほか、結果を読む際には次の点に注意が必要である。

- 0件だった稀な事象は確率0を意味せず、今回の試行数では観測されなかったという意味である。
- 実験4は最適パラメータを使った実用ベンチマークであり、純粋な$O(k)$の検証ではない。
- Double Hashingの漸近的な性質と、小さい$m$での有限サイズ効果は区別する必要がある。
:::

## まとめ

Bloom Filterの標準的な偽陽性率の式は、$m$が十分大きい条件では実測値とよく一致した。また、最適なハッシュ回数は$k_{\mathrm{opt}}=\ln2/r$で予測できた。

一方、偽陽性率は$m,n,k$だけで決まるわけではない。$k$個の位置をどのように生成するかにも影響される。Double Hashingはハッシュ計算を減らせる一方で、生成可能な位置集合が$O(m^2)$に制限される。その構造的な相関は、大きな$m$では目立たなくても、小さい$m$では偽陽性率を押し上げる可能性がある。

したがって、小さいBloom Filterを使う場合は、独立ハッシュを仮定した理論値をそのまま保証値として扱わず、実際のハッシュ生成方法も含めて評価する必要がある。
