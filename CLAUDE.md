# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

非公式の PRODUCE 101 JAPAN 全シリーズ (JO1 / INI / ME:I / SHINSEKAI) ランキング横断閲覧サイト。GitHub Pages から `main` ブランチ直下を配信 (legacy の branch 配信、`build_type: legacy`、source `main` `/`)。**Pages 側のビルド工程なし** — ただしシーズン別ページ・トップのメタ・サイトマップは `scripts/build-pages.mjs` が書き出して **commit する** (§ページ生成)。

公開 URL は 5 つ: トップ `/produce101japan-ranking/` と、シーズン別 `/season1/` `/season2/` `/thegirls/` `/shinsekai/` (どれも末尾 `/`)。

## Dev / deploy commands

```bash
# data/*.json か index.html (全ページの型) を直したら必ず流す → 出力も commit
node scripts/build-pages.mjs            # index.html の build 区間 + season*/ thegirls/ shinsekai/ + sitemap.xml
node scripts/seo-check.mjs . https://satory074.github.io/produce101japan-ranking/ --require-backlink

# ローカル起動 (静的ファイル配信のみ)
python3 -m http.server -d . 8000        # → http://localhost:8000/ (相対パスなので / 直下でも動く)

# GitHub Pages へのデプロイ
git push origin main                     # main 直下が即 https://satory074.github.io/produce101japan-ranking/
gh api /repos/satory074/produce101japan-ranking/pages   # ビルド状態確認 (status: building / built)
gh api /repos/satory074/produce101japan-ranking/pages/builds/latest --jq '{status,commit}'  # 期待 commit が反映されたか確認
```

テスト・lint・型チェックなし (静的HTML/JS)。不変条件の検査は 2 つだけで、`.github/workflows/check-pages.yml` が PR と main への push で走る:
1. `node scripts/build-pages.mjs` を流し直して `git status` に差分が出ない (= ページが data/*.json とずれていない)
2. `scripts/seo-check.mjs` (原本は `satory074/basecamp/scripts/seo-check.mjs`、**中身は変えずにコピー**。直すなら原本を直してコピーし直す): title / description の重複なし、canonical = og:url = 自分の URL、サイトマップとページの一致、JSON-LD の作者 `https://satory074.com/#person`、サイト内リンク切れなし、戻りバー `app-backlink-bar` が静的 HTML にある

⚠️ **この workflow は deploy を止められない**。Pages は main への push でそのまま配信される (deploy workflow が無い) ので、赤い PR をマージすると壊れたまま公開される。止めたいなら Pages の source を GitHub Actions に切り替えて deploy job をこの検査の後ろに置く (未実施)。

**実装タスク完了時の wrap-up**: (1) `node scripts/build-pages.mjs` → seo-check → (2) ブラウザでの目視確認 (トップ・シーズン別ページ・タブ切替) → (3) 必要に応じて CLAUDE.md 更新 → (4) git commit。test runner を探す時間は不要。

## 編集ポイント早見表

| やりたいこと | 編集対象 | 該当箇所 |
|---|---|---|
| **data/*.json を何か直した** | `node scripts/build-pages.mjs` | シーズン別ページの順位表とトップの「シリーズ一覧」が JSON から書き直される。出力も commit (忘れると CI が落ちる) |
| 画像が大量に切れた | `data/<season>.json` | トップレベル `image_url_template` を新 CDN パスに更新 |
| 順位発表回を追加 | `data/<season>.json` | `ranking_milestones` 末尾に新エントリ追加 + 各 trainee の `rank_history` に値追記 + `trainees[].rank` を最新値に同期 |
| 類似度の重みを調整 | `assets/app.js` | `trajectoryDistance` のデフォルト引数 (`slopeAlpha` / `overlapPenalty` / `minOverlap` / `minRequired`) |
| 折れ線チャートの色を増やす | `assets/app.js` | `CHART_COLORS` 配列 (現状 6 色 × dash 2 = 12 通り) |
| 新シーズンタブを追加 | 4 ファイル | `data/<new>.json` 新設 + `index.html` のタブ (`<a href="./<new>/" id="tab-btn-<new>" data-tab="<new>" data-title="" …>`) と `.season-panel` (`<!-- build:panel:<new> --><!-- /build:panel:<new> -->` を中に置く) 追加 + Tailwind config の `s5` カラー定義 + `app.js` の `SEASON_FILES` / `SEASON_CONFIG` / `PROFILE_URL_TEMPLATE` + `scripts/build-pages.mjs` の `SEASONS` / `PROFILE_URL_TEMPLATE`。最後に `node scripts/build-pages.mjs` (`<new>/index.html` とサイトマップが増える) |
| 練習生 1 名だけ修正 | `data/<season>.json` | `trainees[]` 該当要素の必要フィールドだけ更新 (シーズンによりスキーマ差あり、§データスキーマ参照) |
| SHINSEKAI 毎週更新 | `data/shinsekai.json` | §SHINSEKAI 更新運用 参照 |
| デビュー人数を 11 以外に (例: SHINSEKAI=12) | `data/<season>.json` | トップレベル `debut_count` を追加 (省略時 11)。`app.js` 全体に `debutCap` として propagate される |
| 公式プロフィールリンクの URL を変更 | `assets/app.js` | `PROFILE_URL_TEMPLATE` (シーズン別テンプレ、`{image_id}` を差し替え) |
| 新しい評価ステージを追加 (例: 新世界の position battle) | 2 ファイル | `data/<season>.json` の trainees[] に optional フィールド追加 + `app.js` で `formatXxxLine()` + `FIXED_HISTORY_COLS` + `fixedHistoryRowCells()` 拡張 |
| グル / ポジ の team 表示ルールを変える | `assets/app.js` | `formatTeamLabel(team)` を編集 (現在: `^\d+$` のみ「N組」変換、他はパススルー) |
| カードのコンパクト/詳細グリッド列数を調整 | `assets/app.js` | `COMPACT_GRID_CLS` / `DETAILED_GRID_CLS` 定数 (それぞれ Tailwind grid-cols-* 文字列) |
| `app.js` 更新後にブラウザキャッシュを無効化 | `index.html` | 末尾の `<script src="./assets/app.js?v=...">` の `v=` を新値に更新 → `node scripts/build-pages.mjs` (シーズン別ページにも同じ値が入る) |
| ページの title / description / JSON-LD を変える | `scripts/build-pages.mjs` | トップは `ROOT_META`、シーズン別は `seasonTitle()` / `description()` / `seasonMeta()`。`index.html` の `<!-- build:meta -->` 区間は上書きされるので手で直さない |
| OG 画像 (`assets/og.png` 1200×630) を再生成 | `assets/og.png` | 軽微な書き換えなら直接 PNG を差し替え。レイアウト変更時は `uv run --no-project --with Pillow python3 …` で再描画する (生成スクリプト本体は commit c8a95cd の中身を参照)。`index.html` の `og:image` URL は固定なので画像差し替えだけで OK |
| favicon を変更 | `assets/favicon.svg` | グラデーション + テキストのインライン SVG。PNG フォールバックは置いていない (モダンブラウザのみ対象) |

## アーキテクチャ

3層構造で、各層が緩く分離されている:

1. **データ層 (`data/*.json`)**: シーズン1本につき1ファイル。`season1.json` / `season2.json` / `thegirls.json` / `shinsekai.json`。トップレベルに `image_url_template` を持ち、これが各シーズンで異なる公式CDNを指す (Season 1 は `web-m.webcdn.stream.ne.jp`、Season 2 は `2nd.produce101.jp`、THE GIRLS は `3rd.produce101.jp`、SHINSEKAI は `produce101.jp` 配下、ランダムトークン入りパスを含む)。**画像URLが切れた場合はこの template を更新するだけで全員分が直る。**

2. **ビュー層 (`index.html` = 全 5 ページの型)**: Tailwind CDN + Google Fonts (Noto Sans JP / Orbitron) のみで完結。タブ (`<a role="tab">`、各シーズンページへの本物のリンク) とパネル (`.season-panel`)、ヘッダのジャンプボタン (`[data-jump]`) を静的に配置し、中身は JS が描画し直す (§ページ生成)。Tailwind config は inline `<script>` で `s1`〜`s4` のシーズン別カラーを拡張定義 (SEASON 1=orange / SEASON 2=blue / THE GIRLS=pink / SHINSEKAI=purple)。末尾の `<script src="./assets/app.js?v=...">` の `?v=` はキャッシュバスタ — GitHub Pages の CDN とブラウザキャッシュが古い `app.js` を返すケースがあるため、`app.js` を変更した際はこの値も更新する (date ベース or 短いタグ)。
   - **アクセシビリティ不変条件** (これらが壊れていれば必ず直す): メインタブは `role="tab"` + `aria-controls` + `aria-selected` を持ち、`activateTab()` が状態を同期 (パネル側も `role="tabpanel"` + `aria-hidden`)。`#tab-list` には ArrowLeft/Right/Home/End キーナビが束ねられる。類似度モーダル (`.similar-modal-panel`) は `role="dialog" aria-modal="true" aria-labelledby="similar-modal-title"`、`openSimilarityModal()` が呼び出し元要素を保存し閉じる際に focus を戻す。`bindSimilarityModalEvents()` で Tab/Shift+Tab を panel 内ループに制約 (focus trap)、open 直後に `.modal-close` へ rAF + setTimeout で二重スケジュールし focus 移動。検索系 input には `aria-label` を必ず付ける。
   - **SEO/共有メタ**: `<head>` の `<!-- build:meta -->` 区間 (title・description・canonical・robots・JSON-LD・Open Graph 9 種・Twitter Card 4 種) は `scripts/build-pages.mjs` がページごとに書く。canonical = og:url = そのページの絶対 URL。`og:image` は全ページ共通の `assets/og.png` (1200×630)。JSON-LD はトップが `WebSite` (`@id …/#website`)、シーズン別が `WebPage` (`isPartOf` → `#website`)、どちらも `author` = `{"@type":"Person","@id":"https://satory074.com/#person",…}` (satory074.com 側で定義している Person)。トップのタイトル/説明はファンサイトの独自機能 (シーズン横断の軌跡比較) を明示する文言にしてあるため、改修時は機能訴求を残す。
   - `sitemap.xml` (5 URL、名前空間 `http://www.sitemaps.org/schemas/sitemap/0.9`) も `build-pages.mjs` が書く。以前は `sitemap.org` (s 抜け) で無効だった。`robots.txt` は手書きのまま (全許可 + Sitemap 行)。

3. **コントローラ層 (`assets/app.js`)**:
   - `init()` → 4本のJSONを `Promise.all` で並列fetch → `buildPanel()` で各タブのDOM生成。シーズン別ページでも 4 本とも読む (類似軌跡検索がシーズンを跨ぐため)。
   - **パスの起点**: `<body data-base="./">` (トップ) / `data-base="../"` (シーズン別) を `SITE_ROOT` (絶対 URL) にして、`SEASON_FILES` (data/*.json) とタブの href をそこから作る。`<base>` は `#` アンカーを壊すので使わない。タブ切替で URL を書き換えると相対パスの起点が変わるので、読み込み時点で絶対 URL にしている。
   - **表示するシーズン**: `<body data-season>` (シーズン別ページ) → トップなら旧形式の `#season2` などのハッシュ → どちらも無ければ `season1`。旧ハッシュで開かれたときは、そのシーズンに切り替えて URL を `/season2/` に書き換える (以前共有されたリンクを生かす)。
   - **タブ切替** (`activateTab()`): ページ遷移はせずパネルを切り替え、`history.replaceState` で URL を `/<season>/` に、`document.title` をタブの `data-title` (= そのシーズンページの `<title>`、build-pages.mjs が書く) にする。履歴は積まない (以前の `#season1` 書き換えと同じ)。Cmd/Ctrl/中クリックはブラウザに任せる (新しいタブでシーズンページが開く)。タブが `<a>` なので Space での選択は `#tab-list` の keydown で受ける。初期表示では URL も title も変えない。
   - トップの「シリーズ一覧」(`[data-static-summary]`) は `init()` が消す (JS が動く画面は以前と同じタブ表示)。
   - 画像URLは `buildImageUrl(template, trainee)` が `image_url_template` 優先、未定義なら `DEFAULT_IMAGE_TEMPLATE[panelId]` にフォールバック。
   - 画像読み込み失敗時は `<img onerror>` で `display:none` にし、親 div が描画する1文字イニシャルが代替表示される (Tailwindユーティリティのみで実装、CSSファイルなし)。
   - 検索・絞り込みは各カードの `data-name` / `data-rank` 属性を見て `style.display` を切り替えるだけのDOM操作。カードにはさらに `data-iid` / `data-season` も付与されており、`buildPanel()` 内の grid 委譲クリックハンドラがこれを読んで `openSimilarityModal()` を起動する (= 練習生一覧サブタブのカードクリックで類似度モーダルが開く)。`closest('a')` ガードで名前リンク (公式プロフィール) のクリックは除外。
   - 順位推移表サブタブは `buildPanel()` 内で `data.ranking_milestones` の有無を見て条件描画。`renderRankingHistoryTable()` がテーブルHTMLを生成し、`bindSubtabs()` / `bindHistorySorting()` でサブタブ切替・列ソートを束ねる。サブタブ切替は `.subpanel.hidden` トグルだけで状態管理なし。
   - 順位推移グラフサブタブ (`subpanel-chart`): `renderRankingChart()` がピュア SVG (折れ線 + 順位ラベル) を生成し、チェックボックスのトグルで `refreshChart()` が再描画。CDN ライブラリ不使用。
     - **デフォルト選択**: 全員。
     - **preset ボタン**: `デビュー組` / `全選択` / `全解除` の固定 3 つ + 各順位発表式時点の `RCn 生存` を `ranking_milestones` から動的生成。`RCn 生存` は `rank_history[key] != null` で判定 (= その回までに脱落していない練習生)。
     - **描画**: Paul Tol Bright 6色 + ダッシュパターンで色覚多様性対応、SVG/picker ホバーで他の線を半透明化 + ツールチップ表示、エンドポイント直接ラベル (右端に名前)、Top 11 デビュー圏を背景帯でハイライト、ラベル密度は選択数によって自動制御 (>5本時は ceremony 列と両端のみ)。
     - **サイズ**: `W=880 / H=936` 固定 (1 順位 ≈ 9.3px の縦比、ユーザー指示で意図的に縦長レイアウト)。安易に縮めると Top 11 ゾーンの線が判別不能になるため注意。
     - **モバイル対応**: SVG 自身に `style="min-width: min(880px, max(720px, 100%))"` を設定し、`<` 720px のときは外側の `.chart-svg-container` (`overflow-x-auto sm:overflow-visible`) で横スクロール。トレードオフとして携帯でも Y 軸ラベルが潰れない代わりに片手スクロールが必要。練習生 picker は `<details class="chart-picker-details">` で包み、`bindChartControls()` が `matchMedia('(min-width: 1024px)')` を見て `details.open` を切り替え (デスクトップ展開 / モバイル折り畳み)。
     - **エンドポイントラベル**: `idealY = yAt(lastRank) + 3` の正確な位置 (= 線終点と一致) に描画。重なりは許容済みのトレードオフ。
     - **deconflictLabels()**: メインチャートからは外したが、類似度オーバーレイチャートのエンドポイントラベル衝突回避で再活用中 (forward/backward pass 実装)。
     - **類似軌跡検索**: 各ピッカー行の「類似」ボタン または 練習生一覧カードのクリックでモーダル起動。実装詳細は §類似軌跡検索 参照。
   - **公式プロフィールリンク**: `PROFILE_URL_TEMPLATE` でシーズン別に URL テンプレを保持し、3 ビュー (カード / 順位推移表 / グラフ picker) から `buildProfileUrl(seasonId, imageId)` 経由で新タブリンクを生成。**シーズン毎に URL 構造が違う** (S1: `/profile/?id=…` / S2: `/profile/{image_id}` パスベース / THE GIRLS・SHINSEKAI: `/profile/detail/?id=…` SPA ルート)。新シーズン追加時は必ず公式サイトトップから個別ページに飛んで実際の URL を確認すること。

## ページ生成 (`scripts/build-pages.mjs`)

JavaScript を実行しないクローラー (GPTBot / ClaudeBot / PerplexityBot 等) にも順位表が読めるよう、シーズン別ページを静的 HTML で持つ。依存なしの Node スクリプトで、**index.html を型にして** 書き出す:

- `index.html` 自身の `<!-- build:meta -->` / `<!-- build:summary -->` 区間とタブの `data-title` / `aria-selected` を書き直す (区間の外は手書きのまま。区間の印が 1 組でなければ止まる)
- `season1/index.html` など 4 ページ: 型の `href="./` `src="./` を `../` にし、`<body data-base="../" data-season="…">`、そのシーズンのパネルだけ表示して中に **見出し + 全練習生の順位表** (`<!-- build:panel:<season> -->` 区間) を入れる。表の中身は JS の画面に出ている情報だけ (順位・名前・ローマ字・芸名・デビュー・最終得票数・クラス・課題曲 (勝ったときだけ WIN)・各評価/順位発表式の順位)。JS が動くとこの表はいつものカード一覧に置き換わる (`buildPanel()` がパネルを上書き)。JSON の読み込みに失敗したときは `[data-static-panel]` があれば表を残す
- 表の各行は `id="t-{image_id}"` (image_id の無い THE GIRLS の 3 名は id なし)。JS の画面ではそのシーズンページのカードに同じ id が付き、`#t-…` で開くとカードまでスクロールし直す。**練習生ごとのページは作らない** (中身が薄く公式プロフィールと重なる = 量産ページになるため)
- トップの「シリーズ一覧」: シーズンごとに放送年・人数・デビュー組とデビューメンバー (最終順位)、シーズンページへのリンク
- `sitemap.xml`: トップ + 4 シーズン

出力は決定的 (同じ入力なら同じバイト列) なので、CI は流し直して `git status` が空かで判定している。

## 類似軌跡検索

エントリポイントは 2 つ: (a) 順位推移グラフの各ピッカー行「類似」ボタン、(b) 練習生一覧サブタブの各カードクリック (`<a>` 除く)。どちらも `openSimilarityModal(seasonId, imageId)` を呼んでモーダル表示。**Landmark-based piecewise-linear warping** で異シーズン間の時系列をアライメントしてから距離計算する。

### Warping (時間軸アライメント)

- `seasonAnchors(season)`: `p1` + `ceremony: true` の milestone を抽出 (= 全シーズン共通の semantic landmark)。
- `buildBaseWarping(baseSeason)`: アンカーを `[0, 1]` に等間隔配置し、間の p-eval は区間内のインデックス比で warped x を割り振る。
- `buildCandidateWarping(candSeason, baseWarping)`: 基準と共通するアンカーを **基準と同じ canonical x** に配置。最後の共通アンカーより後ろの候補側アンカー (例: 基準=SHINSEKAI のときの S1/S2/TG `rcF` や TG `rc3`) は、共通範囲の最後 2 アンカーから求めた「基準軸ピッチ ÷ 候補軸ピッチ」比で **x > 1 へ線形外挿** (例: S1 `rcF` → 1.5, TG `rcF` → 2.0)。これにより候補シーズンの全期間がチャートに描画可能になる。

### 距離計算

- `buildAlignedTrajectory(trainee, season, warping)`: warped x × `(rank-1)/(total-1)` の点列を返す。各点は `status: 'observed' | 'final_pad'` を持つ:
  - `rank_history[key] == null` (= 脱落確定) の milestone は **最終順位** (`trainee.rank` → 最後の observed rank → `total_trainees` の優先順) で水平 padding され、`final_pad` 印が付く。
  - `rank_history` に key 自体が無い (進行中シーズンの未放送回など) milestone はスキップ。
- `resampleTrajectory()`: `N = max(32, 共通アンカー数 * 8)` 点に線形補間。
- `trajectoryDistance()`: **位置 MAE (重み 0.5) + 傾き MAE (`|Δa[i] - Δb[i]|` 平均, 重み 0.5)** を返す。デフォルト引数 `slopeAlpha=0.5`, `overlapPenalty=0`, `minOverlap=4`, `minRequired=4`。位置と形状を等価ブレンドする方針で、上昇/下降パターンの違いが明確に距離へ反映される。観測点数の少ない候補 (SHINSEKAI など 4 点組・早期脱落者) はペナルティ無しで等価扱い。距離計算は常に [0,1] グリッドで行うので、x>1 への外挿区間はチャート描画にのみ寄与する。
- `similarTrainees()` の距離同値タイブレークは observed 点数の多い候補を優先 (= padding 比率の低い、より確かな比較を上に)。

### モーダル UI

- 「全シーズン / このシーズン以外」トグル付き。**既定値は「このシーズン以外」** (異シーズン比較が機能の主目的のため、commit `1c41176`)。`openSimilarityModal` の `root.dataset.filter === 'all' ? 'all' : 'other'` フォールバックで実装。close 時に `dataset.filter` をクリアするため毎回既定にリセットされる。結果行のアクションは常に「`{シーズン短縮名}` を開く」ボタンで、同・別シーズン問わず `renderSimilarityModal` を新基準で再描画 (= モーダル内で基準切替)。
- **表示 ON/OFF トグル**: 結果リスト各行に ● ドット (`sim-toggle-dot`)、デフォルトで Top 5 が `chartOn=true`。クリックで描画 ON/OFF を切替、`refreshSimilarityChart()` が SVG だけ差し替える (`root._simState = { baseEntry, decorated, baseMilestones, baseWarping }` で状態保持)。
- **双方向 hover**: チャート線 hover ⇒ 対応するリスト行に ring、リスト行 hover ⇒ 該当線を強調 (`highlightSimLine` / `clearSimLineHighlight`)。ツールチップは `computeWorstMilestone()` が共通グリッド上の最大乖離 x を `baseWarping` で最近接 milestone に逆引きし `最大乖離: ② で 1位 vs 2位` のように両者の実順位を出す。

### オーバーレイチャート (`buildSimilarityChartSvg`)

- モーダル上部に基準軌跡 (黒太線 stroke=3.5) + 類似 Top N を `CHART_COLORS` で重ね描画。座標系は canonical 横軸 `[0, xMax]`、サイズ W=600 / H=260。
- `xAt(xn) = padL + (xn / xMax) * innerW` でスケール — 通常 xMax=1 だが、基準が SHINSEKAI など短いシーズンで候補が x>1 へ外挿される場合は xMax を自動拡張。基準終端 (x=1.0) を示すグレー破線縦線 + 「基準終端 →」ラベルが xMax>1 のとき出る。
- X軸 tick: (a) 基準シーズンの milestone を `baseWarping` 経由の warped x 位置に実線ピンクで配置 (例: Season 1 では RC1 が x=0.333, RC2 が x=0.667) + (b) **候補シーズン側の ceremony milestone のうち基準にないもの** をピンク破線 (`stroke-dasharray="3 3"` opacity 0.65) で描画。同じ x に複数キーが来た場合 (例: 基準=SHINSEKAI で S1 FINAL と TG RC3 が両方 x=1.5) はラベルを `/` で結合 (`FINAL/RC3`) して 1 本にまとめる。p-eval は ticks に含めない (混雑回避)。Top 11 帯は省略 (シーズン総数差で誤読リスクのため)。padding 区間 (`status='final_pad'`) は破線セグメント + 白抜き円 + 順位ラベル省略で観測値と視覚的に区別。
- **Y軸自動ズーム**: 描画する全軌跡から `yMin`/`yMax` を取り、上下 8% padding + 最低 0.18 の縦範囲を確保した上で、`yAt(yn) = padT + ((yn - yMin) / yRange) * innerH` でマッピング。軸ラベルは基準シーズンの `total_trainees` で実順位に逆変換し `↑10位` / `48位↓` のように表示。中間 tick は表示順位スパンから nice step (`[1,2,5,10,20,25,50]` のうち分割数 3〜7 を満たす最小値) を選び、dashed gridline + ラベルで描画 (例: 1〜19 → 5/10/15, 1〜50 → 10/20/30/40)。
- **エンドポイントラベル**: 右端に名前直書き (`deconflictLabels` を再利用 — メインチャートでは現在未使用だがここで活用)。基準は太字、類似は `#順位` プレフィックス付き。

## データスキーマの注意点

`data/*.json` は同じトップレベル構造だが、`trainees[]` 要素の形が **シーズンによって微妙に違う**:

- **Season 1 / 2 / THE GIRLS**: `{ rank, name_jp, name_romaji, image_id, votes_final, debuted, eliminated_at }` — 完結済みシーズン。`debuted: true` が Top 11 と一致。`image_id` は公式 CDN のファイル名 (拡張子無し) なので、新規追加時は curl で 200 を返すか必ず検証 (タイポは画像 404 と rank-graph API 空応答の両方を招く)。
- **SHINSEKAI**: `{ rank, name_jp, name_romaji, stage_name, image_id, debuted, ongoing_rank, global_ranker?, votes_final? }` — **完結 (FINAL 2026-06-06)**。`eliminated_at` なし。`votes_final` は FINAL で発表された Top 12 だけ (13〜22 位は未発表) で、**票数ではなく加重ポイント** (国内 70%・グローバル 30%)。トップレベル `votes_unit: "pt"` がそれを示し、カードは `pt`、静的ページの列見出しは「最終ポイント」になる (省略時は `votes` / 「最終得票数」)。代わりに `stage_name` (カード下部に小さく表示) と `ongoing_rank` (放送中のファイナル進出フラグ、現在は履歴的・app.js 未使用) を持つ。RC3 で Top 20 main + Global Ranker 2 名 = 22 人がファイナル進出し、FINAL で 1〜22 位に再採番された (Top 12 = `debuted: true`)。`ongoing_rank` / `global_ranker` は app.js では参照されないデータ専用フィールド。
  - **`rank` 復元ポリシー** (commits `106e8a3` / `112fe55`): 脱落者は **最終観測順位を `rank` に保持** する規約 — RC3 脱落者は `rank = rank_history.rc3`、RC2 脱落者は `rank = rank_history.rc2`、RC1 脱落者は `rank = rank_history.rc1`。これによりカードバッジに数字 (濃グレー帯) が出続け、`-` 表示にはならない。
  - **`rank: null` は辞退者のみ**: 唯一の例外は KINARI (`kenmotsukinari`)。コンセプト評価後 (2026-05-25) に辞退、`rc2=4` 時点で離脱したため最終観測順位を残すと「4位」と誤解させるので意図的に `rank: null` に。トップレベル `notes` に辞退の事実を追記する規約 (専用フィールドなし)。**新たな辞退者が出た場合は、その時点で上位にいたかどうかで `rank` を null にするか rc-N にするか判断する**。

`app.js` の `traineeCard()` はこれらの差分を意識して書かれているので、フィールドの過不足を想定したコードのまま保つこと。

### 評価アトリビュート (任意フィールド)

`trainees[]` 要素には optional で以下 7 種を追加可能 (キー欠落 = ダッシュ表示・無視)。番組進行順:

1. `level_test`: `"A" | "B" | "C" | "D" | "F"` — レベル分けテスト初期評価 (クラス)
2. `re_evaluation`: 同上 — 再評価結果 (クラス)
3. `level_test_team`: `{ song, team? }` — レベル分けテストで歌った課題曲。`team` はチーム名 (例: `"アオハル"`) で表示には使わない
4. `group_battle`: `{ song, team?, result? }` — グループバトル。**S2 / THE GIRLS / SHINSEKAI は Ep 3-4、S1 のみ Ep 6-7 (= position_battle の後)** に放送。`result: "win"|"lose"|null`。
   - **S2 / THE GIRLS / SHINSEKAI**: 2 チーム頭出し対戦形式、`team: "1"|"2"`。SHINSEKAI の旧コンセプト名 (`TO BE ENERGY`, `Heart Shakers`, `CREEEPY DEVILS` 等) は二重ラベルだったが commit `7543da1` で `"1"`/`"2"` のみに正規化 (根拠: kpop-oyaji.com)
   - **S1**: 10 曲 × 1 チーム 6 名のショーケース形式 (上位指名で 6 名チームを編成、得票順 1〜10 位を競う)。**番組内で「1組/2組」表記なし** (Wikipedia 確認済み)。`team: null` (曲名 = チーム識別子と見なし、順位推移表でも subtitle 表示しない)。`result: null`
5. `position_battle`: `{ song, team, result }` — ポジションバトル。**S1 のみ Ep 3-4 (= group_battle の前)、S2 / TG / SHINSEKAI は Ep 6-7 前後** に放送。
   - **S1**: 9 曲 × 2 チーム (1組 vs 2組) × V/D/R カテゴリ (V=4/R=1/D=4)。team は `"Vocal N組"|"Dance N組"|"Rap N組"` の併記形式 (commit `cccf455`、根拠: Wikipedia + imokorori.com)。`result: "win"|"lose"` で勝者判定
   - **S2**: 9 曲単独チーム (V=3/R=2/D=3/**HIDDEN=1**)。team は `Vocal|Dance|Rap|Hidden` のいずれか。Dynamite が HIDDEN 曲 (= 当初 Dance 扱いだったが Wikipedia 確認後修正)。`result: "win"` のみ勝者
   - **THE GIRLS**: 10 曲単独チーム (V=4/D=4/**Rap&Vocal=2**)。番組はテーマ別チーム名 (ヒーローズ / Shines / peony / Track Beat / ウチら 等) と V/D/R/Rap&Vocal の併記が標準。team は `"{theme} ({V/D/R | Rap&Vocal})"` 形式 (例: `"ヒーローズ (Vocal)"`, `"peony (Dance)"`, `"ウチら (Rap&Vocal)"`, `"Track Beat (Rap&Vocal)"`)。`result: "win"` のみ勝者。出典: Wikipedia
   - **SHINSEKAI**: OPEN ROUND 形式 (V/D/R 撤廃)。team は番組内のコンセプト名 (`"LOVE MANUAL"`, `"SEVENKING"`, `"101交響楽団"`, `"PUNCH LINERS"`, `"Nature Self"`, `"MVR"`, `"TEAMきらふわ"`, `"FOR:ever"`, `"チアトレーニーズ"`)。`result: "win"` で 9 曲の各チーム勝者を識別 (= 番組内ランキング)。根拠: kpop-oyaji.com + chomoand-1.com
6. `concept_battle`: `{ song, team, result }` — コンセプト評価。S1 は勝敗あり (`result:"win"|"lose"`)、S2 は全員 `result:null` (脱落なし)、THE GIRLS / SHINSEKAI は 1 位チームのみ `result:"win"`、それ以外 `null`
7. `debut_evaluation`: `{ song, team?, result? }` — デビュー評価 (FINAL) 課題曲 (Episode 11-12)。Top 20-21 圏内のみ。`result` は通常 `null` (全員ファイナリスト)、team も使わないが、スキーマ統一のため battle 系と同じ object 形式

`app.js` 側は `LEVEL_BADGE_CLASS` / `formatLevelLine` / `formatLevelTestLine` / `formatGroupBattleLine` / `formatPositionLine` / `formatConceptLine` / `formatDebutEvalLine` で描画。汎用セル生成: `battleHistoryCell(battle, {showTeam})` / `levelHistoryCell(letter)`。

**カード下部**: レベル行 (`[A] → [A]`) + 評価系最大 5 行 (初/グル/ポジ/コンセ/FINAL)、合計最大 6 行。ラベル (`Lv:` / `初:` 等) は付けない (ユーザー指示で削除済み — バッジの色とコンテキストで判別)。各行は `truncate` で 1 行固定、`title` 属性に full text。

**順位推移表**: 名前列直後に **7 固定列**: `Lv / 再 / 初曲 / グル / ポジ / コンセ / FINAL`。ソートキーは `__level__` / `__reeval__` / `__lvtest__` / `__grpb__` / `__posb__` / `__conb__` / `__debut__` (`FIXED_HISTORY_COLS` 参照)。**列順は S2/TG/SHINSEKAI のデフォルト時系列 (グループ→ポジション) に固定**。S1 のみ実放送順 (ポジション → グループ) と表示順が逆になるが、列順自体は不変としユーザーは内容で判別する方針 (= スキーマと UI の単純さを優先)。

- **クラスバッジ色** (番組準拠): A=ピンク / B=オレンジ / C=黄 / D=緑 / F=灰 (PRODUCE X 101 系統)。`LEVEL_BADGE_CLASS` を編集すれば調整可。確認ソース: Amazon の公式系グッズ「Aクラス ピンク Tシャツ」「Bクラス オレンジ Tシャツ」。
- **勝敗バッジ**: `WIN` (緑) のみを `battleResultBadge()` で生成。`result: "lose"` や `null` はバッジ非表示 (LOSE バッジは敗北を強調しすぎるためユーザー指示で削除済み)。
- **全 7 固定列で team を非表示**: `fixedHistoryRowCells()` 内で `battleHistoryCell(*, {showTeam:false})` を全列で渡しており、`group_battle.team` (1組/2組) も `position_battle.team` (Vocal/Dance/Rap/concept name 等) も曲名の下に表示されない。データは保持されているが UI 上は曲名 + WIN バッジのみ (= 「曲名のみで表示」の不変条件、全列共通)。
- **`formatTeamLabel()` は dead code 化**: 純粋数字 (`/^\d+$/`) を `"N組"` に変換するヘルパー (app.js) は現在 `showTeam:false` のため呼ばれない。将来 team subtitle を復活させる場合の保険として残存。
- **`concept_battle.song` は曲名、`team` はチーム名** を厳守 (例: THE GIRLS は `&ME` 曲を `NALALA` チームが担当 = `{"song": "&ME", "team": "NALALA"}`)。team 名を song に入れないこと。データ取り込み時は cakcp.com の歌詞 URL 等が `<曲名>（<チーム名>）` の形式で publish しているため照合可能。
- **`level_test_team.song` の表記**: アーティスト名プレフィックス (`Artist - Title` / `Artist「Title」` / `Artist：Title`) はすべて剥がして曲名のみ保存する不変条件。データ取り込みスクリプトを書く際は `Da-iCE`/`w-inds.`/`m-flo` のように artist 名に `-` を含むケースに注意 (正規表現で素朴に剥がせない)。

## 表示モード (コンパクト / 詳細)

`.subpanel-grid` 内の「詳細表示」チェックボックス (`.filter-detailed`) で 2 モードを切替:

- **デフォルト = コンパクト** (`COMPACT_GRID_CLS`): 元の高密度グリッド `grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-6 xl:grid-cols-7`。各カードの `.eval-block` を `display:none` で隠す。
- **詳細** (`DETAILED_GRID_CLS`): 横長グリッド `grid-cols-2 sm:grid-cols-3 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5`。`.eval-block` を表示。

状態は `localStorage('display-mode')` で永続化。`applyDisplayMode(mode)` がすべての `.season-panel` に伝播 → どのパネルでチェックしても全 4 タブが同期する。新パネルを追加するときも `.filter-detailed` 要素と `.eval-block` のクラス名を保てば自動で機能する。

### 順位推移 (`ranking_milestones` + `rank_history`)

任意フィールド。トップレベルの `ranking_milestones` は順序付き配列で、要素は `{ key, label, short, official, ceremony?, episode? }`。各 trainee の `rank_history` は `{ <milestone.key>: number | null }` の辞書 (キー省略 = データなしでダッシュ表示)。
- 存在すれば「順位推移表」サブタブが自動表示される。無いシーズンは履歴タブ非表示 (後方互換)。
- 描画順 = 配列順。新 milestone は配列末尾に push する規約 (過去ファイルを汚さない)。
- key 命名: 中間評価=`p<n>` (例 `p1` 初期評価, `p2` グループバトル, …)、順位発表式=`rc<n>` (Final は `rcF`)。
- 表のデフォルトソート列は `ranking_milestones` の最後の要素 = 最新 milestone。
- 既存の `trainee.rank` (最新順位) は最新 milestone の値と一致させる規約 (既存コードが `trainee.rank` を多用するため冗長性を許容)。
- `rank_history[key]` が `null` または未定義 ⇔ その milestone 時点で脱落済み。`buildChartSvg()` の折れ線生成や preset `RCn 生存` の判定はこのイディオム (`r != null`) を共通で使う。

**出典: 公式サイトの「ランクグラフ」API** (シリーズごとに URL とポイント数が違う):
- SEASON 1 (9 points): `https://1st.produce101.jp/profile/data.php?id={image_id}` → `p1 / p2 / p3 / rc1 / p4 / rc2 / p5 / p6 / rcF`
- SEASON 2 (8 points): `https://2nd.produce101.jp/profile/data2021.php?id={image_id}` → `p1 / p2 / rc1 / p3 / p4 / rc2 / p5 / rcF`
- THE GIRLS (7 points): `https://3rd.produce101.jp/profile/data/?id={image_id}` → `p1 / p2 / rc1 / p3 / rc2 / rc3 / rcF`
- SHINSEKAI (6 points, 完結): `https://produce101.jp/profile/data/?id={image_id}` → `p1 / p2 / rc1 / rc2 / rc3 / rcF` (rcF = FINAL 2026-06-06。非ファイナリストは `NULL`)

API はプレーンテキストで「1行目に image_id、2行目以降に各ポイントの順位 (圏外は `NULL`)」を返す。専用スクリプトは未整備だが、以下の手順で取り込み可能 (アドホック実行):
1. `data/<season>.json` の `trainees[].image_id` を抽出。
2. 各 image_id について上記 API URL を `curl -s` で取得 (`xargs -P` 等で並列化可)。**Season 1 の `1st.produce101.jp/profile/data.php` は `Referer: https://1st.produce101.jp/profile/?id=<image_id>` と `User-Agent: Mozilla/5.0` 系のヘッダが無いと 200 で空ボディを返す**ので注意 (Season 2 / THE GIRLS / SHINSEKAI はヘッダなしでも応答する)。
3. レスポンスの 2 行目以降を `ranking_milestones` の `key` 配列とジップ。`NULL` は JSON `null` に置換。
4. 各 trainee の `rank_history` 辞書を組み立て、既存 `data/<season>.json` にマージ → 上書き保存。

## デビュー組の判定 / `debutCap` の伝播

`debuted: true` のカードは黄色枠 + DEBUT バッジ + 順位バッジが黄色 (Top `debutCap` まで一律 `bg-yellow-400 text-yellow-900`) になる。`debuted` が全員 false の放送中シーズン (= 過去の SHINSEKAI RC3 時点) でも Top `debutCap` の暫定枠は同様にハイライトされる (全 4 シーズン完結済みの現在は実デビュー組がハイライトされる)。

`debutCap` は `buildPanel()` で `data.debut_count ?? 11` を解決し、`traineeCard` / `rankColorClass` / `buildChartSvg` (TOP {N} デビュー圏帯 + legend) / 順位推移表 / 順位推移グラフ preset (`デビュー組` ボタン) すべてに propagate される。シリーズごとに違う場合 (SEASON 1〜THE GIRLS=11, SHINSEKAI=12) は `data/<season>.json` トップレベルに `debut_count` を明示すること。

(注: 旧来の「デビュー組のみ」絞り込みチェックボックスはユーザー指示で削除済み = commit `08c68ac`。`debutCap` はチャート / バッジ / 色判定のみで使う。)

## SHINSEKAI 更新運用

**完結済み (FINAL 2026-06-06、デビュー組 KO1KEYZ)**。`ongoing: false`、`rank`/`rank_history.rcF` は最終順位 1〜22、Top 12 が `debuted: true`。以下は放送中だった当時の更新手順 (アーカイブ目的で保持。完結後の追記候補だった FINAL の `votes_final` (Top 12) と `debut_evaluation` は 2026-12-04 に反映済み)。

放送中は毎週更新が必要だった。`data/shinsekai.json` のみ書き換えれば良い:
- `last_updated_episode` を更新 (例: `"Episode 9 (2026-05-15)"`)
- `trainees[].rank` を最新の順位発表式の結果で並び替え
- 新規脱落した練習生は `ongoing_rank: false` にし、`rank` は **その回の `rank_history` 値を残す** (= 最終観測順位を保持する規約、§データスキーマの注意点 参照)。`rank: null` にするのは辞退者のみ (KINARI のような例外ケース)

新しい順位発表回が放送された場合 (順位推移表に列を増やす):
1. `ranking_milestones` 末尾に新エントリ追加 (例: `{ "key": "rc3", "label": "第3回順位発表式", "short": "RC3", "official": true, "ceremony": true, "episode": 11 }`)
2. 該当 trainees の `rank_history` に `"rc3": <rank>` を追記。圏外なら省略 (ダッシュ表示)
3. `trainees[].rank` を最新値に同期
4. 公式サイトの API (`https://produce101.jp/profile/data/?id={image_id}`) を再取得すれば、データポイント数が増えて自動的に最新化される (現状 4 点、最終回後は SEASON 2 と同程度の 8 点になる想定)

最終回後 (実施済み): `ongoing: false` に変更し、22 人のファイナリストに `rank_history.rcF` (最終順位) を追記して `rank` を同期、`debuted: true` を Top `debut_count` (12) にセット、`debut_group: "KO1KEYZ"` を記入。**順位重複の解消**: ファイナリストが 1〜22 を占めるため、RC3 脱落で `rank=22` だった tanakamaki を 23 に繰り上げ (小清水蓮が Global Ranker で勝ち上がり最終 20 位 → 23 位が空く)。完結済み 3 シーズン共通の「順位重複なし」不変条件を維持するための判断 (commit はこの更新)。`votes_final` はランクグラフ API が票数を返さないので、2026-12-04 に Lemino 公式レポートの FINAL 発表値 (Top 12、加重ポイント) を手で入れた。英語版 Wikipedia は 9 位 (飯塚亮賀) を 404,999 としているが、Lemino・日本語版 Wikipedia・Seventeen が 404,949 で一致するのでそちらを採用。FINAL の `debut_evaluation` は `Go Go` / `BORN TO BE` の 11 人ずつ (utaten と日本語版 Wikipedia で一致)。

## 既知のリスク

- **画像ホットリンク**: 公式CDNの画像URLを直接参照しているため、提供元のCDN構成変更で大量に画像が切れる可能性がある。その場合は対応シーズンの `image_url_template` を新パスに更新する。
- **THE GIRLS は 99名**: 名前付きで番組に登場した実数。`total_trainees: 99` で正しく、`101` に直さないこと。3名は番組開始前に辞退 (`eliminated_at: "left"`)、2名は匿名のため除外。
- **公式 API レスポンス形式依存**: ランクグラフ取り込みは `data.php` / `data2021.php` / `data/?id=…` がプレーンテキストで「1行目=image_id、以降=順位 (圏外は `NULL`)」を返す前提。提供元がフォーマットを変えると `rank_history` 更新スクリプトが壊れる。
- **チャート色のサイクリング**: 折れ線色は `CHART_COLORS` 6 色 × dash パターン 2 = 12 通りでサイクル。デフォルトが全員選択になったため、13 名以上で色 + ダッシュが重複する。これは仕様上のトレードオフ (絞り込み前提)。
- **公式プロフィールページの URL 構造変更**: `PROFILE_URL_TEMPLATE` の 4 シーズン分の URL は公式サイト改修で個別に壊れる可能性がある (実例: `3rd.produce101.jp` と `produce101.jp` は `/profile/?id=…` を 403 で拒否し、`/profile/detail/?id=…` のみ受ける)。**検証は必ず Chrome 等のブラウザで実機 navigate すること** — 新サイト (3rd / produce101.jp) は curl / Python の HTTP クライアントには一律 403 を返す SPA で、サーバーサイドレンダリングしないため、HTTP ステータスだけでは有効性を判定できない。実機検証では SPA レンダリング完了まで数秒待ち、`document.body.innerText` に練習生名が含まれているかで確認する。
- **評価アトリビュートは AI 自動取り込み**: `level_test_team` / `group_battle` / `position_battle` / `concept_battle` / `debut_evaluation` は番組放送と fan blog (shironana.com, imokorori.com, ameblo, oshi-2.com, starworldtrend, ainomura, globalpop-trend, cakcp.com 等) から AI 並列ジョブで取り込んだ。**チーム名 ↔ 曲名の取り違えが過去に発生した実例あり** (e.g., 当初 THE GIRLS のコンセプト評価で `song` フィールドにチーム名 `NALALA` が入っていた)。新規取り込み時は cakcp.com 等の歌詞 URL の `<曲名>（<チーム名>）` 表記で照合するのが最も確実。各シーズンの正本ソース URL は `git log -- data/<season>.json` で当時のコミットメッセージから辿れる。

- **SHINSEKAI の 94 位は 2 人 (児島歩夢・関敬次郎) で正しい**: 第 1 回順位発表 (2026-04-23) の公式発表が同率 94 位で、95 位は欠番 (モデルプレスの全順位で確認、2026-11-22)。重複に見えても直さない。表の行 id は `image_id` なので同率でも重複しない
