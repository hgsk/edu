# 追加講座 CSSフレームワーク入門 ― BootstrapとTailwind CSSを作り比べる

[目次](../student-workbook.md) · [共通手順](./common.md#local-git-workflow) · [前の回：DAY 9](./day09.md) · [次の回：DAY 10](./day10.md)

💾 **記録と提出：** [共通手順](common.md#local-git-workflow)に沿って、教材更新の前に必要な成果と証拠を保護します。  
この講座は追加講座です。他のDAYの受講や完成物は必要ありません。

### 📂 この講座のフォルダーを開く

VS Codeで`Documents/edu`を開き、`hht/extra-frameworks`のファイルを編集します。  
HTMLは、このフォルダーへ最初からコミットされています。  
再開するときも、同じフォルダーを開きます。

**今回の課題:** 同じ見た目のページを、BootstrapとTailwind CSSの2つのやり方で作り、違いを自分の言葉で説明できるようにします。  
作るのは、学生ポータルの管理ダッシュボードです。学校の学生ポータルを管理する人が、学生の数や出席の様子をひと目で見るための画面です。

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
ボタン、カード、表、バッジといった「部品」が、見た目ごと用意されています。  
HTMLに部品の名前（クラス）を書くと、その部品の見た目になります。

```html
<button class="btn btn-primary">お知らせを書く</button>
```

- `btn` … ボタンという部品
- `btn-primary` … その部品の色の種類

**Tailwind CSS ― ユーティリティ中心**  
「余白を付ける」「文字を大きくする」「色を付ける」といった**小さい指定が1つずつ**用意されています。  
部品は自分で組み合わせて作ります。

```html
<button class="px-4 py-2 bg-blue-600 text-white rounded">お知らせを書く</button>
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

作るダッシュボードは、次の4つの部分でできています。

1. **サイドバー** ― 画面の左に置くメニュー。ダッシュボード、学生一覧、課題、お知らせ、設定が縦に並び、今いる場所（ダッシュボード）に色が付きます
2. **見出しバー** ― 画面の名前と「管理者用」の表示
3. **件数カード** ― 在籍学生数、未提出の課題、新しいお知らせの3枚
4. **学生一覧の表** ― 氏名、学籍番号、出席率、状態のバッジ

サイドバーの右側に、見出しバー、件数カード、学生一覧の表を置きます。  
どのやり方でも、この順番で1つずつ組み立てます。

---

## 1. 準備をする

1. VS Codeで`hht/extra-frameworks`フォルダーを開きます。
2. 中に`plain.html`、`bootstrap.html`、`tailwind.html`の3ファイルがあることを確認します。
3. 3ファイルとも、今はサイドバー、見出しバー、件数、表の文章だけが入った最小のHTMLです。ブラウザで`plain.html`を開き、何も装飾がない表示を確認します。

> **完成イメージ**  
> 3ファイルとも、最終的には次の見た目になります。  
> ・左に、白いサイドバー（メニューが縦に並び、「ダッシュボード」だけ濃い色になって今いる場所が分かる）  
> ・右側の一番上に、濃い色の見出しバー（左に「学生ポータル 管理ダッシュボード」、右に「管理者用」）  
> ・その下に、件数のカードが3枚横並び（在籍学生数、未提出の課題、新しいお知らせ）  
> ・一番下に、学生一覧の表（氏名、学籍番号、出席率、状態のバッジ）  
> ・全体は幅1080pxで画面の真ん中に置かれ、周りに余白がある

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
部品ごとに4回に分けて書きます。

手順:

1. まず土台と、サイドバーと本体を横に並べるレイアウト、サイドバーのCSSを書きます（最初から書いてある部分はそのまま使います）。
2. `Ctrl + S`で保存し、ブラウザを再読み込みして、サイドバーが左に表示され、「ダッシュボード」に色が付いたことを確認します。
3. 次に見出しバーと件数カードのCSSを書き足し、保存して再読み込みします。
4. 最後に表とバッジのCSSを書き足し、ダッシュボードの見た目になったことを確認します。

**手順1 ― 土台、レイアウト、サイドバー:**

```css
body {
  background: #f3f4f6;
  font-family: sans-serif;
  margin: 0;
  padding: 24px;
}
.dashboard {
  max-width: 1080px;
  margin: 0 auto;
}
.layout {
  display: flex;
  gap: 16px;
  align-items: flex-start;
}
.sidebar {
  width: 200px;
  box-sizing: border-box;
  flex-shrink: 0;
  background: #ffffff;
  border-radius: 8px;
  padding: 16px;
}
.sidebar a {
  display: block;
  padding: 8px 12px;
  margin-bottom: 4px;
  border-radius: 6px;
  color: #374151;
  text-decoration: none;
}
.sidebar a:last-child {
  margin-bottom: 0;
}
.sidebar a.active {
  background: #1f2937;
  color: #ffffff;
}
.content {
  flex: 1;
  min-width: 0;
}
```

**手順2 ― 見出しバー:**

```css
.site-header {
  background: #1f2937;
  color: #ffffff;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 20px;
  border-radius: 8px;
}
.site-header h1 {
  font-size: 20px;
  margin: 0;
}
```

**手順3 ― 件数カード:**

```css
.stats {
  display: flex;
  gap: 16px;
  margin: 16px 0;
}
.stat-card {
  background: #ffffff;
  border-radius: 8px;
  padding: 16px;
  flex: 1;
}
.stat-label {
  color: #6b7280;
  font-size: 14px;
  margin: 0 0 4px;
}
.stat-number {
  font-size: 28px;
  font-weight: bold;
  margin: 0;
}
```

**手順4 ― 表とバッジ:**

```css
.panel {
  background: #ffffff;
  border-radius: 8px;
  padding: 16px;
}
.panel h2 {
  font-size: 18px;
  margin: 0 0 12px;
}
table {
  width: 100%;
  border-collapse: collapse;
}
th, td {
  text-align: left;
  padding: 8px;
  border-bottom: 1px solid #e5e7eb;
}
th {
  color: #6b7280;
  font-weight: normal;
}
.badge {
  display: inline-block;
  padding: 2px 10px;
  border-radius: 999px;
  font-size: 12px;
  color: #ffffff;
}
.badge-ok {
  background: #16a34a;
}
.badge-warn {
  background: #d97706;
}
.badge-danger {
  background: #dc2626;
}
```

**見る場所:** `.sidebar a.active`、`.stat-card`、`.panel`、`.badge-ok`のように、**自分で名前を付けたクラス**に指定をまとめているところです。  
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

2. `body`の中の各要素に、下の例と同じクラスを付けます。付ける順番は、①サイドバーと横並びのレイアウト、②見出しバー、③件数カード、④表とバッジの順が分かりやすいです。
3. 保存して再読み込みし、`plain.html`と同じ見た目になることを確認します。

```html
<body class="bg-body-tertiary">
  <div class="container py-4" style="max-width: 1080px;">
    <div class="d-flex gap-3 align-items-start">
      <aside class="bg-white rounded p-3 flex-shrink-0" style="width: 200px;">
        <nav class="nav flex-column nav-pills gap-1">
          <a class="nav-link active text-white" style="background:#1f2937;" href="#" aria-current="page">ダッシュボード</a>
          <a class="nav-link text-dark" href="#">学生一覧</a>
          <a class="nav-link text-dark" href="#">課題</a>
          <a class="nav-link text-dark" href="#">お知らせ</a>
          <a class="nav-link text-dark" href="#">設定</a>
        </nav>
      </aside>
      <main class="flex-grow-1" style="min-width: 0;">
        <header class="d-flex justify-content-between align-items-center text-white rounded px-4 py-3 mb-3" style="background:#1f2937;">
          <h1 class="h5 mb-0">学生ポータル 管理ダッシュボード</h1>
          <span class="small">管理者用</span>
        </header>
        <div class="row g-3 mb-3">
          <div class="col">
            <div class="card h-100">
              <div class="card-body">
                <p class="text-secondary mb-1">在籍学生数</p>
                <p class="h3 fw-bold mb-0">128人</p>
              </div>
            </div>
          </div>
          <div class="col">
            <div class="card h-100">
              <div class="card-body">
                <p class="text-secondary mb-1">未提出の課題</p>
                <p class="h3 fw-bold mb-0">12件</p>
              </div>
            </div>
          </div>
          <div class="col">
            <div class="card h-100">
              <div class="card-body">
                <p class="text-secondary mb-1">新しいお知らせ</p>
                <p class="h3 fw-bold mb-0">3件</p>
              </div>
            </div>
          </div>
        </div>
        <div class="card">
          <div class="card-body">
            <h2 class="h5 mb-3">学生一覧</h2>
            <table class="table mb-0">
              <thead>
                <tr>
                  <th>氏名</th>
                  <th>学籍番号</th>
                  <th>出席率</th>
                  <th>状態</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td>山田 太郎</td>
                  <td>S2026001</td>
                  <td>96%</td>
                  <td><span class="badge text-bg-success">順調</span></td>
                </tr>
                <tr>
                  <td>佐藤 花</td>
                  <td>S2026002</td>
                  <td>82%</td>
                  <td><span class="badge text-bg-warning">注意</span></td>
                </tr>
                <tr>
                  <td>鈴木 一郎</td>
                  <td>S2026003</td>
                  <td>100%</td>
                  <td><span class="badge text-bg-success">順調</span></td>
                </tr>
                <tr>
                  <td>高橋 美咲</td>
                  <td>S2026004</td>
                  <td>67%</td>
                  <td><span class="badge text-bg-danger">要確認</span></td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </main>
    </div>
  </div>
</body>
```

**見る場所（クラスの対応）:**

- **① 部品のクラス**：`card`、`card-body`、`table`、`badge`、`nav-link`  
  カード、表、バッジは、部品の名前を書くだけで見た目が決まります。サイドバーのメニューも、`nav`と`nav-pills`と`nav-link`という部品で作り、今いる場所のリンクには`active`を付けます。バッジの色は`text-bg-success`（緑）、`text-bg-warning`（黄）、`text-bg-danger`（赤）で付けます。
- **② 配置のクラス**：`d-flex`と`gap-3`、`row`と`col`、`justify-content-between`  
  サイドバーと本体の横並びは`d-flex`と`gap-3`、件数カードの横並びは`row`の中に`col`を3つ置く形、見出しバーの両端寄せは`d-flex`と`justify-content-between`で作ります。
- **③ 補助のクラス**：`py-4`（上下の余白）、`mb-3`（下の余白）、`g-3`（カードの間隔）、`text-secondary`（うすい文字色）、`fw-bold`（太字）  
  部品の周りの調整用に、小さい指定も用意されています。

💡 **ヒント：**
> `style="background:#1f2937;"`や`style="max-width: 1080px;"`のように直接書いた部分は、Bootstrapに合う指定が見つからなかったときの書き方です。  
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

2. `body`の中の各要素に、下の例と同じクラスを付けます。付ける順番は、①サイドバーと横並びのレイアウト、②見出しバー、③件数カード、④表とバッジの順が分かりやすいです。
3. 保存して再読み込みし、同じ見た目になることを確認します。

```html
<body class="bg-gray-100 font-sans">
  <div class="max-w-[1080px] mx-auto p-6">
    <div class="flex gap-4 items-start">
      <aside class="bg-white rounded-lg p-4 w-[200px] shrink-0">
        <nav>
          <a href="#" class="block px-3 py-2 mb-1 rounded-md bg-[#1f2937] text-white">ダッシュボード</a>
          <a href="#" class="block px-3 py-2 mb-1 rounded-md text-gray-700">学生一覧</a>
          <a href="#" class="block px-3 py-2 mb-1 rounded-md text-gray-700">課題</a>
          <a href="#" class="block px-3 py-2 mb-1 rounded-md text-gray-700">お知らせ</a>
          <a href="#" class="block px-3 py-2 rounded-md text-gray-700">設定</a>
        </nav>
      </aside>
      <main class="flex-1 min-w-0">
        <header class="flex justify-between items-center bg-[#1f2937] text-white rounded-lg px-5 py-3 mb-4">
          <h1 class="text-xl font-bold">学生ポータル 管理ダッシュボード</h1>
          <span class="text-sm">管理者用</span>
        </header>
        <div class="flex gap-4 mb-4">
          <div class="bg-white rounded-lg p-4 flex-1">
            <p class="text-sm text-gray-500 mb-1">在籍学生数</p>
            <p class="text-3xl font-bold">128人</p>
          </div>
          <div class="bg-white rounded-lg p-4 flex-1">
            <p class="text-sm text-gray-500 mb-1">未提出の課題</p>
            <p class="text-3xl font-bold">12件</p>
          </div>
          <div class="bg-white rounded-lg p-4 flex-1">
            <p class="text-sm text-gray-500 mb-1">新しいお知らせ</p>
            <p class="text-3xl font-bold">3件</p>
          </div>
        </div>
        <div class="bg-white rounded-lg p-4">
          <h2 class="text-lg font-bold mb-3">学生一覧</h2>
          <table class="w-full text-left">
            <thead>
              <tr>
                <th class="border-b border-gray-200 px-2 py-2 text-gray-500 font-normal">氏名</th>
                <th class="border-b border-gray-200 px-2 py-2 text-gray-500 font-normal">学籍番号</th>
                <th class="border-b border-gray-200 px-2 py-2 text-gray-500 font-normal">出席率</th>
                <th class="border-b border-gray-200 px-2 py-2 text-gray-500 font-normal">状態</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td class="border-b border-gray-200 px-2 py-2">山田 太郎</td>
                <td class="border-b border-gray-200 px-2 py-2">S2026001</td>
                <td class="border-b border-gray-200 px-2 py-2">96%</td>
                <td class="border-b border-gray-200 px-2 py-2"><span class="inline-block px-2.5 py-0.5 rounded-full text-xs text-white bg-green-600">順調</span></td>
              </tr>
              <tr>
                <td class="border-b border-gray-200 px-2 py-2">佐藤 花</td>
                <td class="border-b border-gray-200 px-2 py-2">S2026002</td>
                <td class="border-b border-gray-200 px-2 py-2">82%</td>
                <td class="border-b border-gray-200 px-2 py-2"><span class="inline-block px-2.5 py-0.5 rounded-full text-xs text-white bg-amber-600">注意</span></td>
              </tr>
              <tr>
                <td class="border-b border-gray-200 px-2 py-2">鈴木 一郎</td>
                <td class="border-b border-gray-200 px-2 py-2">S2026003</td>
                <td class="border-b border-gray-200 px-2 py-2">100%</td>
                <td class="border-b border-gray-200 px-2 py-2"><span class="inline-block px-2.5 py-0.5 rounded-full text-xs text-white bg-green-600">順調</span></td>
              </tr>
              <tr>
                <td class="border-b border-gray-200 px-2 py-2">高橋 美咲</td>
                <td class="border-b border-gray-200 px-2 py-2">S2026004</td>
                <td class="border-b border-gray-200 px-2 py-2">67%</td>
                <td class="border-b border-gray-200 px-2 py-2"><span class="inline-block px-2.5 py-0.5 rounded-full text-xs text-white bg-red-600">要確認</span></td>
              </tr>
            </tbody>
          </table>
        </div>
      </main>
    </div>
  </div>
</body>
```

**見る場所（クラスの対応）:**

- **① 全部が小さい指定**：`flex gap-4`（横並びと間隔）、`bg-white`（背景は白）、`p-4`（内側の余白）、`rounded-lg`（角を大きく丸く）、`text-3xl`（数字の大きさ）  
  カードやバッジという部品はなく、指定を積み重ねてカードらしく、バッジらしくしています。サイドバーのメニューも同じ考え方で、今いる場所のリンクにだけ`bg-[#1f2937]`と`text-white`を付けて色を変えています。
- **② 値を直接書く書き方**：`max-w-[1080px]`、`w-[200px]`、`bg-[#1f2937]`のように、`[]`の中に自分の値を書けます。

💡 **ヒント：**
> Tailwind CSSのクラスは「CSSの指定を短くしたもの」です。  
> `p-4`は`padding: 1rem`、`gap-4`は`gap: 1rem`、`flex-1`は`flex: 1`の代わりです。  
> DAY 1〜9で学んだCSSの言葉が、そのまま短くなっていると考えてください。

---

## 5. 3つを見比べる

3ファイルを並べて、次を確認します。

**確認項目:**

- [ ] 見た目が3つともほぼ同じになった
- [ ] サイドバーが3つとも左に表示され、「ダッシュボード」にだけ色が付いている
- [ ] 素のCSS版は、指定が`style`要素に集まっている
- [ ] Bootstrap版は、部品のクラス（`card`、`table`、`badge`）がHTMLにある
- [ ] Tailwind版は、小さい指定のクラスがHTMLにたくさん並んでいる
- [ ] 3つとも、HTMLの文章そのもの（メニューの項目・見出し・件数・学生の氏名）は同じ

**違いのまとめ:**

|  | 素のCSS | Bootstrap | Tailwind CSS |
|---|---|---|---|
| 用意されているもの | なし（自分で書く） | 部品＋補助のクラス | 小さい指定のクラス |
| 指定を書く場所 | CSSファイル、`style`要素 | HTMLのクラス | HTMLのクラス |
| 見た目のそろえやすさ | 自分次第 | 部品を使うと自然にそろう | 組み合わせ次第で細かく変えられる |
| 学ぶことが多い点 | CSSそのもの | 部品の名前と使い方 | CSSの指定とクラスの対応 |
| 向いている場面 | 小さいページ、学習 | ダッシュボードなど形が決まった画面を速く作る | 独自の見た目を細かく作る |

**作業メモ:** 上の表を見ずに、「BootstrapとTailwind CSSの違い」を2〜3行で自分の言葉で書きます。

---

## 6. 片方を変えてみる

どちらか1ファイルを選び、状態バッジの色と、件数カードの角の丸さを変えます。

- Bootstrap版なら、`text-bg-success`を`text-bg-danger`に変えるとバッジの色がどうなるか、件数カードの`card`に`rounded-0`を付けると角がどうなるか確認します。
- Tailwind版なら、バッジの`bg-green-600`を`bg-red-600`に、件数カードの`rounded-lg`を`rounded-none`に変えて確認します。

変えたら、もう片方のファイルでも**同じ見た目の変更**をやってみます。  
どちらのほうが、変更のやり方が分かりやすかったかをメモします。

余裕があれば、サイドバーで色が付いている項目を「ダッシュボード」から「学生一覧」に移し、現在地の示し方がどう変わるかも確認します。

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
