# 追加講座 CSSフレームワーク入門 ― BootstrapとTailwind CSSを作り比べる

[目次](../student-workbook.md) · [共通手順](./common.md#local-git-workflow) · [前の回：DAY 9](./day09.md) · [次の回：DAY 10](./day10.md)

💾 **記録と提出：** [共通手順](common.md#local-git-workflow)に沿って、教材更新の前に必要な成果と証拠を保護します。  
この講座は追加講座です。他のDAYの受講や完成物は必要ありません。

### 📂 この講座のフォルダーを開く

VS Codeで`Documents/edu`を開き、`hht/extra-frameworks`のファイルを編集します。  
HTMLは、このフォルダーへ最初からコミットされています。  
再開するときも、同じフォルダーを開きます。

**今回の課題:** 同じ見た目のページを、BootstrapとTailwind CSSの2つのやり方で作り、違いを自分の言葉で説明できるようにします。  
作るのは、カフェのメニューカードが1枚ある小さなページです。DAY 3やDAY 9で作ったカフェサイトと同じ題材です。

**見る人：** 自分と、説明を聞くクラスメートです。

**今回の範囲：** 見た目を作る仕組みの違いだけを扱います。  
JavaScriptの部品（モーダルやドロップダウンなど）や、仕事で使う本格的な導入方法（ビルド）は扱いません。

**作業前に考えること:** これまでDAY 1〜9では、CSSを自分で書いてきました。  
「見た目の指定を、だれが用意するか」が変わると、書き方はどう変わりそうですか。

**今回学ぶこと:** CSSフレームワークとは何か、BootstrapとTailwind CSSの考え方の違い、同じページを両方で作る手順、使い分けの判断材料。

---

## 0. 先に全体の構造をつかむ

### CSSフレームワークとは

フレームワークは、**よく使う見た目の指定を、他人が先に用意してくれた集まり**です。  
自分でCSSを書く代わりに、用意された部品やクラス名を使って見た目を組み立てます。

料理にたとえると、こうなります。

| やり方 | たとえ | 見た目を決めるのは |
|---|---|---|
| 素のCSS（DAY 1〜9） | 材料から自分で作る | 自分で書いたCSS |
| Bootstrap | できあいの総菜を並べる | 用意された「部品」 |
| Tailwind CSS | 調味料と具材の小分けセットを組み合わせる | 用意された「小さい指定」の組み合わせ |

### 2つのフレームワークの考え方の違い

違いは、**用意されているものの大きさ**です。

**Bootstrap ― 部品（コンポーネント）中心**  
ボタン、カード、ナビゲーションバーといった「部品」が、見た目ごと用意されています。  
HTMLに部品の名前（クラス）を書くと、その部品の見た目になります。

```html
<button class="btn btn-primary">メニューを見る</button>
```

- `btn` … ボタンという部品
- `btn-primary` … その部品の色の種類

**Tailwind CSS ― ユーティリティ中心**  
「余白を付ける」「文字を大きくする」「色を付ける」といった**小さい指定が1つずつ**用意されています。  
部品は自分で組み合わせて作ります。

```html
<button class="px-4 py-2 bg-blue-600 text-white rounded">メニューを見る</button>
```

- `px-4` … 左右の余白
- `py-2` … 上下の余白
- `bg-blue-600` … 背景色
- `text-white` … 文字色
- `rounded` … 角を丸くする

### この後の進み方

同じページを3通りで作ります。

1. 素のCSS（復習）
2. Bootstrap
3. Tailwind CSS

最後に、3つのHTMLを見比べて「どこが違うか」を確認します。  
**作るページの見た目は3つとも同じ**です。違うのは書き方だけです。

---

## 1. 準備をする

1. VS Codeで`hht/extra-frameworks`フォルダーを開きます。
2. 中に`plain.html`、`bootstrap.html`、`tailwind.html`の3ファイルがあることを確認します。
3. 3ファイルとも、今は見出しと文章だけの最小のHTMLです。ブラウザで`plain.html`を開き、何も装飾がない表示を確認します。

> **完成イメージ**  
> 3ファイルとも、最終的には次の見た目になります。  
> ・上にカフェの名前（見出し）  
> ・その下に、写真の代わりの色の帯、メニュー名、説明、値段、ボタンがあるカードが1枚  
> ・カードは画面の真ん中に置かれ、周りに余白がある

**確認項目:**

- [ ] 3ファイルを開けた
- [ ] 装飾のない表示をブラウザで見た

💡 **ヒント：**
> この講座では、BootstrapとTailwind CSSをインターネットから読み込む方法（CDN）を使います。  
> ネットにつながっていないと見た目が付きません。表示が変わらないときは、まず接続を確認してください。

---

## 2. 素のCSSで作る（復習）

`plain.html`を開きます。  
DAY 1〜9でやったとおり、`style`要素の中に自分でCSSを書きます。

手順:

1. `plain.html`の`style`要素に、下のCSSを書きます（最初から書いてある部分はそのまま使います）。
2. `Ctrl + S`で保存し、ブラウザを再読み込みします。
3. カードの見た目になったことを確認します。

```css
body {
  background: #f5f1ea;
  font-family: sans-serif;
  margin: 0;
  padding: 24px;
}
.card {
  background: #ffffff;
  max-width: 360px;
  margin: 0 auto;
  border-radius: 8px;
  overflow: hidden;
}
.card-photo {
  background: #8a5a2b;
  height: 120px;
}
.card-body {
  padding: 16px;
}
.card-body h2 {
  margin: 0 0 8px;
  font-size: 20px;
}
.price {
  font-weight: bold;
}
.button {
  display: inline-block;
  background: #2563eb;
  color: #ffffff;
  padding: 8px 16px;
  border-radius: 4px;
  text-decoration: none;
}
```

**見る場所:** `.card`、`.card-body`、`.button`のように、**自分で名前を付けたクラス**に指定をまとめているところです。  
これがDAY 1〜9のやり方です。次の2つと見比べる基準にします。

---

## 3. Bootstrapで作る

`bootstrap.html`を開きます。  
このファイルでは、CSSを自分で書きません。代わりに、Bootstrapが用意したクラスをHTMLに書きます。

手順:

1. `head`の中に、BootstrapのCSSを読み込む行があることを確認します。

```html
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
```

2. `body`の中の各要素に、下の例と同じクラスを付けます。
3. 保存して再読み込みし、`plain.html`と同じ見た目になることを確認します。

```html
<body class="bg-body-tertiary">
  <main class="container py-4">
    <h1 class="text-center mb-4">カフェ・ひだまり</h1>
    <div class="card mx-auto" style="max-width: 360px;">
      <div style="background:#8a5a2b; height:120px;"></div>
      <div class="card-body">
        <h2 class="card-title h5">季節のブレンド</h2>
        <p class="card-text">香りを楽しむ、中煎りのブレンドです。</p>
        <p class="fw-bold">550円</p>
        <a href="#" class="btn btn-primary">メニューを見る</a>
      </div>
    </div>
  </main>
</body>
```

**見る場所（クラスの対応）:**

- **① 部品のクラス**：`card`、`card-body`、`card-title`、`btn btn-primary`  
  カードとボタンは、部品の名前を書くだけで見た目が決まります。
- **② 補助のクラス**：`py-4`（上下の余白）、`mb-4`（下の余白）、`text-center`（中央寄せ）、`fw-bold`（太字）  
  部品の周りの調整用に、小さい指定も用意されています。

💡 **ヒント：**
> `style="max-width: 360px;"`のように直接書いた部分は、Bootstrapに合う指定が見つからなかったときの書き方です。  
> まず部品と補助のクラスで探し、なければ直接書く、という順で考えます。

---

## 4. Tailwind CSSで作る

`tailwind.html`を開きます。  
このファイルでもCSSは書きませんが、Bootstrapと違い、**部品のクラスはありません**。小さい指定を組み合わせます。

手順:

1. `head`の中に、Tailwind CSSを読み込む行があることを確認します。

```html
<script src="https://cdn.tailwindcss.com"></script>
```

2. `body`の中の各要素に、下の例と同じクラスを付けます。
3. 保存して再読み込みし、同じ見た目になることを確認します。

```html
<body class="bg-[#f5f1ea] font-sans">
  <main class="p-6">
    <h1 class="text-center text-2xl font-bold mb-4">カフェ・ひだまり</h1>
    <div class="bg-white max-w-[360px] mx-auto rounded-lg overflow-hidden">
      <div class="bg-[#8a5a2b] h-[120px]"></div>
      <div class="p-4">
        <h2 class="text-xl font-bold mb-2">季節のブレンド</h2>
        <p class="mb-2">香りを楽しむ、中煎りのブレンドです。</p>
        <p class="font-bold mb-2">550円</p>
        <a href="#" class="inline-block px-4 py-2 bg-blue-600 text-white rounded">メニューを見る</a>
      </div>
    </div>
  </main>
</body>
```

**見る場所（クラスの対応）:**

- **① 全部が小さい指定**：`bg-white`（背景は白）、`p-4`（内側の余白）、`rounded-lg`（角を大きく丸く）、`text-xl`（文字の大きさ）  
  カードという部品はなく、指定を積み重ねてカードらしくしています。
- **② 値を直接書く書き方**：`max-w-[360px]`、`bg-[#8a5a2b]`のように、`[]`の中に自分の値を書けます。

💡 **ヒント：**
> Tailwind CSSのクラスは「CSSの指定を短くしたもの」です。  
> `p-4`は`padding: 1rem`、`mb-2`は`margin-bottom: 0.5rem`の代わりです。  
> DAY 1〜9で学んだCSSの言葉が、そのまま短くなっていると考えてください。

---

## 5. 3つを見比べる

3ファイルを並べて、次を確認します。

**確認項目:**

- [ ] 見た目が3つともほぼ同じになった
- [ ] 素のCSS版は、指定が`style`要素に集まっている
- [ ] Bootstrap版は、部品のクラス（`card`、`btn`）がHTMLにある
- [ ] Tailwind版は、小さい指定のクラスがHTMLにたくさん並んでいる
- [ ] 3つとも、HTMLの文章そのもの（見出し・説明・値段）は同じ

**違いのまとめ:**

|  | 素のCSS | Bootstrap | Tailwind CSS |
|---|---|---|---|
| 用意されているもの | なし（自分で書く） | 部品＋補助のクラス | 小さい指定のクラス |
| 指定を書く場所 | CSSファイル、`style`要素 | HTMLのクラス | HTMLのクラス |
| 見た目のそろえやすさ | 自分次第 | 部品を使うと自然にそろう | 組み合わせ次第で細かく変えられる |
| 学ぶことが多い点 | CSSそのもの | 部品の名前と使い方 | CSSの指定とクラスの対応 |
| 向いている場面 | 小さいページ、学習 | 形が決まった画面を速く作る | 独自の見た目を細かく作る |

**作業メモ:** 上の表を見ずに、「BootstrapとTailwind CSSの違い」を2〜3行で自分の言葉で書きます。

---

## 6. 片方を変えてみる

どちらか1ファイルを選び、ボタンの色とカードの角の丸さを変えます。

- Bootstrap版なら、`btn-primary`を`btn-success`に変えると色がどうなるか確認します。
- Tailwind版なら、`bg-blue-600`を`bg-green-600`に、`rounded`を`rounded-full`に変えて確認します。

変えたら、もう片方のファイルでも**同じ見た目の変更**をやってみます。  
どちらのほうが、変更のやり方が分かりやすかったかをメモします。

### 完成条件・証拠・発展課題

**入力:** `hht/extra-frameworks`の3ファイル

**完成物:** 3通りの方法で作った同じページ、違いを書いた作業メモ

**完成条件:**

- 3ファイルともブラウザで同じ見た目に表示される
- Bootstrapの部品のクラスと、Tailwindの小さい指定のクラスを、それぞれ1つずつ指して説明できる
- 「どちらが向いている場面」を、例を1つ挙げて言える
- 変更前のファイルへ戻せる（Gitの記録、またはコピー）

**証拠:** 3ファイルの画面（375px幅も1枚）、違いを書いた作業メモ

**困ったとき:**

- 見た目が付かない場合は、ネット接続と、読み込みの行（`link`／`script`）が`head`にあるかを確認する
- クラスを書いても変わらない場合は、クラス名のつづりと、半角スペースで区切っているかを確認する
- どうしても見た目がそろわない場合は、完成形（`hht/extra-frameworks/answers/`の3ファイル）と自分のファイルを並べて、クラスと指定の違いを探す
- どの方法でも「ブラウザで表示して確認すること」は省略しない

**発展課題:** DAY 10以降の自分の`portfolio`で使うならどちらがよいか、理由と一緒に書きます。  
実際に使う場合は、読み込み方法（CDNのままか、ファイルを置くか）を講師へ確認します。

---

[目次](../student-workbook.md) · [共通手順](./common.md#local-git-workflow) · [前の回：DAY 9](./day09.md) · [次の回：DAY 10](./day10.md)
