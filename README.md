# matsusakaBackstreet-demo

シドニー・ヘイマーケットの焼肉食べ放題店「Japanese BBQ Matsusaka Backstreet（松阪バックストリート）」の、ホームページ改良デモです。スマホから片手で見やすく、予約しやすいことを最優先に作っています。

> ⚠️ これは提案用のデモです。店舗の公式サイトではありません。料金・メニューは作成時点の資料をもとにしています。

**公開URL：** https://australiangirl.github.io/matsusakaBackstreet-demo/

---

## 主な機能

- **スマホファースト**：画面下部に「Call / Text」「Book Now」を常に表示します。表示はスマホ・タブレット・デスクトップに対応しています。
- **3言語に対応**：英語・日本語・中国語（簡体字）を、ヘッダーで切り替えられます。
  - 最初の言語は、ブラウザの言語設定で自動的に決まります。
  - `?lang=ja` / `?lang=zh` のように、URLで言語を指定できます。
- **予約への導線**：「Book Now」ボタンは、すべてオンライン予約ページ（washokulovers）を開きます。
- **営業中かどうかの表示**：シドニー時間で、営業中・ラストオーダー・次の開店時刻を自動で表示します。
- **メニュー**
  - **食べ放題**：スタンダード／プレミアムをボタンで切り替え、選んだコースの料金とメニューだけを表示します。
  - **単品**：「Build Your Own Udon」（ランチ限定）を掲載しています。
  - **ドリンク**：写真つきで84品を、8カテゴリに分けて掲載しています。
  - **言語による違い**：英語ではメニュー画像を、日本語・中国語では翻訳したメニュー一覧を表示します。
- **その他**：背景動画、Google マップ、Instagram・Facebookへのリンク、検索エンジン向けの構造化データ（JSON-LD）があります。
- **シンプルな構成**：`index.html` 1ファイルだけで動きます。ビルドも、パッケージのインストールも不要です。

## ファイル構成

```
index.html          ページ本体（HTML・CSS・JavaScript をすべて含む）
img/
  hero.mp4          トップの背景動画
  hero-poster.jpg   動画の読み込み中に表示する静止画
  logo-black.png    ヘッダーのロゴ
  favicon.png       ブラウザのタブに出るアイコン
  apple-touch-icon.png
  MatsuzakaBackStreet_AllYouCanEat.jpg   食べ放題のポスター
  Standard Menu.jpg / Premium Menu.jpg   コース別のメニュー画像
  Udon.jpg          うどんの写真
  drinks/           ドリンクの写真（84枚）
```

## ローカルで確認する

`index.html` をダブルクリックすれば、ブラウザでそのまま開けます。

- **スマホ表示の確認**：Chrome / Edge で F12 → Ctrl+Shift+M を押し、iPhone などの端末を選びます。
- **実機での確認**：フォルダ内で `python -m http.server` を実行し、スマホから `http://<PCのIPアドレス>:8000` を開きます。

## 編集方法

**文言・料金・営業時間・メニュー・画像は、すべて `index.html` の中にある `const RESTAURANT_DATA = { ... }` の1か所で管理しています。** HTML や CSS を触る必要はありません。

### 多言語の書き方

テキストは、次のどちらかの形で書きます。

```js
title: "Matsusaka Backstreet"                                   // 全言語で同じ文字列
title: { en: "Lunch", ja: "ランチ", zh: "午餐" }                  // 言語ごとに書き分ける
```

`ja` や `zh` を書かなかった項目は、英語で表示されます。

### よく変更する項目

| 変更したい内容 | `RESTAURANT_DATA` の項目 |
|---|---|
| 店名・コンセプト | `name`, `shortName`, `tagline`, `concept` |
| ヘッダーのロゴ | `logo` |
| トップの見出し・説明文・タグ | `hero.title`（`*語*` で金色の強調、`\|` で改行）, `hero.lead`, `hero.tags` |
| 背景動画・静止画 | `hero.video`, `hero.image` |
| 料金バー（Lunch / Dinner など） | `highlights` |
| ポスターのセクション | `promo`（`image: ""` にするとセクションごと非表示） |
| 予約リンク | `booking.url` |
| 電話番号・SMSの定型文 | `contact` |
| 住所・地図 | `address` |
| 営業時間・ラストオーダー | `hours`（`days`: 0=日〜6=土、時刻は24時間表記の `"HH:MM"`） |
| 「食べ放題／単品注文」の選択カード | `menuWays` |
| SNSのリンク | `social` |
| ボタンや見出しの文言 | `ui` |

### メニューの編集

メニューは `menu` の中で、タブごとに1つのオブジェクトとして書いています。

- **食べ放題コース**：`menu[0].courses`。コースごとに、料金（`prices`。子ども料金は `kids` / `under5`）、タグ（`tags`）、メニュー（`menu`）を設定します。
- **単品**：先頭のうどんの枠は `feature`、その下の一覧は `groups` で設定します。
- **ドリンク**：`groups` の中に、カテゴリごとの `items` を書きます。

```js
{ en: "Asahi Beer", ja: "アサヒビール", zh: "朝日啤酒", price: "$8.50", image: "img/drinks/asahi.jpg" }
{ en: "Coke", price: { glass: "$3.80", jug: "$12.60" }, image: "img/drinks/coke.jpg" }   // サイズ別の料金
```

- `detailLangs: ["ja", "zh"]`：この2言語では品目一覧を、それ以外の言語では `menuImage` の画像を表示します。この行を消すと、全言語で一覧を表示します。
- `compact: true`：品目名だけを2列で並べるコンパクトな表示にします。

### 画像の差し替え

1. 画像を `img/` フォルダに置きます。
2. `RESTAURANT_DATA` の該当する項目に、パス（例：`"img/wagyu.jpg"`）を書きます。

- 空欄（`""`）の項目には、デザイン済みの仮画像が表示されます。
- **GitHub Pages ではファイル名の大文字・小文字が区別されます。** データに書くパスは、実際のファイル名と完全に一致させてください。

### 色の変更

`<style>` の先頭にある `:root` の CSS 変数（`--ember`、`--gold` など）を変更します。

## 更新の公開手順

```bash
git add -A
git commit -m "変更内容"
git push
```

プッシュから1〜2分で、GitHub Pages の公開ページに反映されます。

GitHub Pages の設定は、Settings → Pages → Source「Deploy from a branch」→ Branch「`main`」/「`/ (root)`」です。

## 未確定・要確認の事項

- [ ] **プレミアムコースの料金と品数**：メニュー画像は $89.9・90種類、ページのデータは $89.8・85種類で、一致していません。
- [ ] **スタンダードの品数**：表示は「60種類」ですが、ポスターでは45種類、実際に書き起こした品目は57品です。
- [ ] **料金が不明なドリンク**：元のPDFで料金が途中で切れていたため、次の料金が入っていません。梅酒のボトル、焼酎のハーフボトル、ハウス酒・黄桜の Large です。
- [ ] **単品タブ**：うどん以外はサンプルの品目です。
- [ ] **翻訳の確認**：日本語・中国語の訳、特に肉の部位名は、ネイティブの方に確認してもらうのがおすすめです。
