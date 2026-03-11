# 日本語脚本エディター — 設計仕様書

> **対象**: Claude Code (VS Code) での再実装・拡張開発  
> **原型**: `screenplay-editor.html`（単一HTMLファイル、1268行）  
> **参照テンプレート**: P-YMK脚本フォーマットVer04.template（Apple Pages形式）  
> **参考ソフト**: O's Editor 3

---

## 1. プロジェクト概要

Mac/Windows両対応のブラウザベース日本語脚本エディター。  
主な用途は**縦書き台本の作成・印刷**。コンピュータ不慣れなユーザーでも使えるシンプルなUIを目指す。

### 主要機能

| 機能 | 説明 |
|------|------|
| テキスト編集 | 左ペイン：行タイプを自動判定しながらリアルタイム編集 |
| 縦書きプレビュー | 右ペイン：台本印刷形式（右→左、ページ分割） |
| 横書きプレビュー | 右ペイン：原稿チェック用 |
| Wordファイル読込 | `.docx` → 自動整形インポート（mammoth.js） |
| PDF出力 | ブラウザ印刷（縦書き・横書き両対応） |
| 表紙生成 | タイトル・稿番号・脚本家名を台本表紙として自動生成 |

---

## 2. ファイル構成（現状：単一HTML）

```
screenplay-editor.html   ← すべてを含む単一ファイル
  ├── <style>            CSS（横書き・縦書き・印刷）
  ├── <body>             HTML構造
  └── <script>           JavaScript（約600行）
```

### Claude Codeでの推奨分割構成

```
screenplay-editor/
  ├── index.html
  ├── css/
  │   ├── base.css       変数・共通スタイル
  │   ├── editor.css     左ペイン（編集エリア）
  │   ├── yoko.css       横書きプレビュー
  │   ├── tate.css       縦書きプレビュー（メイン）
  │   └── print.css      @media print
  └── js/
      ├── settings.js    定数 S、D()
      ├── detect.js      行タイプ判定
      ├── format.js      fmtNm, fmtNmTate, tcy, esc
      ├── layout.js      annotate, colCost, layoutPages
      ├── render.js      renderElem, buildPage, buildCover
      ├── preview.js     updPreview, setMode
      ├── editor.js      updG, onInput, applyType, Tab処理
      ├── import.js      procDoc, fmtImport, isLoc（mammoth使用）
      └── ui.js          modal, toast, help, settings panel
```

---

## 3. 行タイプ（LineType）

スクリプト本文の各行はこの6種類に自動分類される。

| タイプ | 識別子 | 判定条件 | 表示色（ガター） |
|--------|--------|----------|-----------------|
| 柱（場面ヘッダー） | `hashira` | 行頭が `○` または `〇` | 黄色系 |
| 話数 | `episode` | `【...】` パターン | 紫系 |
| 転換 | `break` | `×` だけで構成される行 | 紫系 |
| 台詞 | `dialogue` | `「` が存在し、`」` の後に文字がない | 緑系 |
| ト書き | `stage` | 上記以外の有内容行 | 青系 |
| 空行 | `empty` | 空文字またはスペースのみ | — |

### `detect(line)` の判定順序

```javascript
function detect(line) {
  const t = line.trim();
  if (!t) return 'empty';
  if (/^【[^】]+】/.test(t)) return 'episode';
  if (/^[×ｘＸ\s]+$/.test(t) && t.includes('×')) return 'break';
  if (/^[○〇]/.test(t)) return 'hashira';
  const ki = t.indexOf('「');
  if (ki > 0) {
    const ko = t.lastIndexOf('」');
    // 」の後に文字がある → ト書き（台詞が括弧内に含まれる地の文）
    if (ko > -1 && ko < t.length - 1 && t.slice(ko + 1).trim()) return 'stage';
    return 'dialogue';
  }
  return 'stage';
}
```

---

## 4. 縦書きレイアウト設計

### 4.1 基本設定オブジェクト `S`

```javascript
const S = {
  charsPerLine: 30,   // 縦1列の文字数（列の高さを決める）
  linesPerPage: 17,   // 1ページの列数（ページ幅を決める）
  fontSize:     13,   // px
  lineHeight:   1.9,  // colW = fontSize × lineHeight ≈ 25px
  memoHeight:   260,  // px（各ページ上部のメモ欄高さ）
};
```

### 4.2 寸法計算 `D()`

```javascript
function D() {
  const fs   = S.fontSize;
  const lh   = S.lineHeight;
  const colH = S.charsPerLine * fs;    // 列の高さ（文字が流れる長さ）
  const colW = Math.round(fs * lh);    // 列の幅（1スロット）
  const cntW = S.linesPerPage * colW;  // コンテンツ総幅
  const hPad = 18;                     // 水平パディング
  const pgW  = cntW + hPad * 2;        // ページ幅
  const pgH  = colH + S.memoHeight + 38; // ページ高さ（+38はフッター）
  return { fs, lh, colH, colW, cntW, hPad, pgW, pgH };
}
```

**デフォルト値での寸法例（30文字×17列、fontSize=13、lineHeight=1.9）:**
- `colW` = 25px, `colH` = 390px, `pgW` ≈ 461px, `pgH` ≈ 688px
- ページ比率 ≈ 1.49（縦長A4近似）

### 4.3 ページ構造

```
┌─────────────────────────────────────────────┐
│  MEMO AREA（メモ欄）    memoHeight=260px [N] │  ← ページ番号（右上）
├═════════════════════════════════════════════╡  ← 罫線 2px solid
│  CONTENT BODY（本文）                        │
│  flex-direction: row-reverse（右→左）        │
│  ┌───┬───┬───┬  …  ┬───┬───┐               │
│  │c17│c16│c15│     │c02│c01│ ← 右端から読む │
│  └───┴───┴───┴     ┴───┴───┘               │
├─────────────────────────────────────────────┤
│  ― N ―（フッター）                          │
└─────────────────────────────────────────────┘
```

**メモ欄** = 純白の書き込みスペース（実際の台本で審査員がメモする領域）

### 4.4 カラム（列）アーキテクチャ

**核心設計**: 1要素 = 1カラム（または複数カラムにスパン）

```
各カラムの CSS:
  writing-mode: vertical-rl
  flex-shrink: 0
  height: 100%   ← colH に統一
  width: spanCols × colW  ← JSでインライン設定
```

複数カラムにスパンする要素：
- 長い台詞: `ceil((name.length + text.length) / charsPerLine)` カラム
- 長い柱: `ceil(body.length / charsPerLine)` カラム
- 転換: 固定3カラム
- 話数: 固定1カラム

---

## 5. ページネーションエンジン

### 5.1 `colCost(item)` — 列数コスト計算

```javascript
function colCost(item) {
  const t   = item.line.trim();
  const cpl = S.charsPerLine;
  switch (item.type) {
    case 'empty':   return 0;
    case 'break':   return 3;
    case 'episode': return 1;          // 話数は常に1列
    case 'hashira': {
      const body = t.replace(/^[○〇]\s*/, '');
      return Math.max(1, Math.ceil((body.length + 2) / cpl)); // +2はシーンNo.ボックス
    }
    case 'dialogue': {
      const ki    = t.indexOf('「');
      const rawNm = ki > 0 ? t.slice(0, ki).trim() : '';
      const tx    = ki > 0 ? t.slice(ki) : t;
      const nm    = fmtNm(rawNm);
      return Math.max(1, Math.ceil((nm.length + tx.length) / cpl));
    }
    case 'stage': {
      const clean = t.replace(/^[\s　]+/, '');
      return Math.max(1, Math.ceil(clean.length / cpl));
    }
  }
}
```

### 5.2 `layoutPages(annotated)` — ページ分割

- 各要素のコスト（列数）を積算
- `used + spans > linesPerPage` になったら新ページ開始
- 空行はスキップ（縦書きでは改行カラムは不要）
- 話数（episode）は**ページをまたがず**、前の話の続きのページに配置（ページ強制改行なし）

---

## 6. 行フォーマット

### 6.1 名前3文字整形

O's Editor3 方式：実スペース文字を挿入せずCSSで整形。

#### 横書き用 `fmtNm(raw)`
全角スペースを実際に挿入：
```
1文字 "太" → "　太　"
2文字 "太郎" → "太　郎"
3文字以上 → そのまま
接尾語 "Ｍ","Ｎ","の声","（声）","声" は整形対象外
```

#### 縦書き用 `fmtNmTate(raw)`
`data-nmlen` 属性を付与、CSSで字間制御：
```javascript
// 1文字 → data-nmlen="1" → padding-inline-start:1em + letter-spacing:1em
// 2文字 → data-nmlen="2" → letter-spacing:0.5em
// 3文字以上 → data-nmlen="3" → そのまま
```

**CSS実装（vertical-rl内での物理対応）:**
```css
/* vertical-rl では inline方向 = 物理的な上下 */
.tate-col .p-nm[data-nmlen="1"] {
  padding-inline-start: 1em;  /* 物理: 名前の前に1文字分の余白 */
  letter-spacing: 1em;         /* 物理: 名前の後ろに1文字分の余白 */
}
.tate-col .p-nm[data-nmlen="2"] {
  letter-spacing: 0.5em;       /* 物理: 2文字間に0.5em + 末尾0.5em */
}
```

### 6.2 縦中横 `tcy(html)`
1〜2桁の数字を `text-combine-upright: all` でくるむ：
```javascript
function tcy(h) {
  return h.replace(/([0-9０-９]{1,2})/g, '<span class="tcy">$1</span>');
}
```

---

## 7. HTML要素マッピング

### 7.1 縦書き（tate mode）

| LineType | CSS class | 構造 |
|----------|-----------|------|
| `hashira` | `.tate-col.col-ha` | `<div class="p-ha"><span class="snbox-t">N</span><span class="ha-body-t">本文</span></div>` |
| `episode` | `.tate-col.col-ep` | `<div class="p-ep">【N話】</div>` |
| `dialogue` | `.tate-col` | `<div class="p-dl"><span class="p-nm" data-nmlen="N">名前</span><span class="p-tx">「セリフ」</span></div>` |
| `stage` | `.tate-col` | `<div class="p-st">ト書き本文</div>` |
| `break` | `.tate-col` | `<div class="p-br">×　　×　　×</div>` |
| `empty` | — | スキップ（縦書きでは出力しない） |

### 7.2 柱（hashira）の特殊レイアウト

```css
/* CSS grid でシーンNo.を上部に固定、本文を残り空間の中央に */
.tate-col .p-ha {
  display: grid;
  grid-template-columns: auto 1fr;  /* 物理上下方向に分割 */
  height: 100%;
}
.tate-col .snbox-t {
  grid-column: 1;  /* 物理: 上端 */
  text-combine-upright: all;  /* 数字を横組み */
}
.tate-col .ha-body-t {
  grid-column: 2;  /* 物理: 残り空間 */
  text-align: center;  /* 物理: 上下中央 */
}
```

**注意**: `display:grid` は `writing-mode:vertical-rl` 内でも機能するが、  
`grid-template-columns` が物理的な上下方向（inline方向）に対応する点に注意。

### 7.3 ト書きのインデント

```css
.tate-col .p-st {
  padding-inline-start: 2em;  /* vertical-rl: 物理的な padding-top */
}
```
→ 列頭から2文字分下がり、セリフ（頭から始まる）と視覚的に区別。

---

## 8. ページHTML構造

```html
<!-- 表紙（タイトル・稿・作者が入力されている場合のみ生成） -->
<div class="tate-cover" style="width:Xpx; height:Ypx;">
  <div class="cover-title" style="font-size:Npx;">タイトル</div>
  <div class="cover-draft" style="font-size:Npx;">第N稿</div>
  <div class="cover-author" style="font-size:Npx;">脚本：名前</div>
</div>

<!-- 本文ページ（N枚） -->
<div class="tate-page" style="width:Wpx;">
  <!-- メモ欄（上部） -->
  <div class="tate-memo" style="height:260px;">
    <span class="tate-pgnum">1</span>  <!-- 右上ページ番号 -->
  </div>
  <!-- 本文（右→左カラム） -->
  <div class="tate-body" style="height:390px; font-size:13px; line-height:1.9;">
    <!-- flex row-reverse: 最後のカラムが右端に来る -->
    <div class="tate-col col-ha" style="width:25px;">...</div>
    <div class="tate-col" style="width:25px;">...</div>
    <!-- ... -->
  </div>
  <!-- フッター -->
  <div class="tate-foot">― 1 ―</div>
</div>
```

---

## 9. UIレイアウト

```
┌──────────────────────────────────────────────────────────────────┐
│ ヘッダー: 🎬 脚本エディター | [タイトル][作者][稿] | [新規][Word読込][PDF出力] │
├────────────────────────────────────────────────────────────────│
│ ツールバー: [○柱][ト書き][「台詞][【話数][×転換]  書式ガイド         │
├─────────────────────────┬────────────────────────────────────────┤
│  ✏️ 編集エリア (50%)       │  プレビュー (50%)                    │
│                           │  [横書き][縦書き] ⚙️ 設定            │
│  行番号ガター | textarea   │  <縦書きプレビュー / 横書きプレビュー>  │
│                           │                                      │
├─────────────────────────┴────────────────────────────────────────┤
│ ステータスバー: 現在行タイプ | 合計行数 | 文字数                     │
└──────────────────────────────────────────────────────────────────┘
```

### ヘッダー入力フィールド

| ID | 幅 | placeholder | 用途 |
|----|-----|-------------|------|
| `mi-title` | 180px | 作品タイトル | 表紙タイトル |
| `mi-author` | 115px | 脚本家名 | 表紙「脚本：」 |
| `mi-draft` | 75px | 第〇〇稿 | 表紙稿番号 |

---

## 10. 設定パネル（⚙️）

| 設定ID | ラベル | デフォルト | 範囲 |
|--------|--------|-----------|------|
| `s-chars` | 1行の文字数 | **30** | 10〜60 |
| `s-lines` | 1ページの行数 | **17** | 5〜40 |
| `s-fs` | 文字サイズ(px) | **13** | 9〜24 |
| `s-lh` | 列間隔（行送り）| **1.9** | 1.5〜3.0 |
| `s-memo` | メモエリア高さ(px) | **260** | 40〜400 |

`applySettings()` → `S` オブジェクトを更新 → `updPreview()` で即時反映。

---

## 11. Wordファイルインポート

mammoth.js（CDN）を使用。

```javascript
// procDoc(file) の処理フロー:
// 1. mammoth.extractRawText({ arrayBuffer }) でテキスト抽出
// 2. fmtImport(rawText) で自動整形
// 3. editor.value に設定
// 4. onInput() → プレビュー更新

function fmtImport(raw) {
  // 各行を処理:
  // - isLoc(t) = true かつ ○〇【 で始まらない → 先頭に「○」を付与（柱として認識）
  // - 連続空行は1行に圧縮
}

function isLoc(t) {
  // 場所判定:
  // - 40文字以内
  // - ○〇同 で始まる、または
  // - （朝|昼|夕|夜|早朝|深夜|日中|夕方|翌|当日）で終わる
}
```

---

## 12. フォント設計

| 用途 | フォント | 備考 |
|------|----------|------|
| UI全般 | `Noto Sans JP` | Google Fonts CDN |
| 縦書き本文 | `Noto Sans JP` | ヒラギノ角ゴシックPro N W3 の近似 |
| 表紙テキスト | `Noto Sans JP` | |
| ~~横書きプレビュー~~ | ~~Noto Serif JP~~ | 現在はSans JPに統一 |

**P-YMK テンプレートでの指定フォント**: `HiraKakuProN-W3`（Mac標準）  
→ Webフォントでは `Noto Sans JP` が最も近似。

---

## 13. カラーパレット

```css
:root {
  --navy:  #1b2540;   /* ヘッダー背景、ボタン強調 */
  --gold:  #c8a84b;   /* ヘッダーアクセント */
  --cream: #f9f7f2;   /* ページ背景 */
  --ink:   #111;      /* 本文テキスト */
  --muted: #888;      /* 補助テキスト */
  --bd:    #ddd8cc;   /* ボーダー */
}
/* 縦書きスクロール背景（台本を机に置いたイメージ） */
#pscroll.tate { background: #8a8078; }
```

---

## 14. 印刷CSS（PDF出力）

```css
@media print {
  /* UIを非表示 */
  #hdr, #toolbar, #ep, #pp-hdr, #setpanel { display: none !important; }
  #pp { width: 100% !important; background: white !important; }

  /* 縦書き: 1ページずつ改ページ */
  #pscroll.tate {
    overflow: visible;
    background: white !important;
    flex-direction: column;
    gap: 0;
    align-items: stretch;
  }
  .tate-cover, .tate-page { page-break-after: always; box-shadow: none; }
  .tate-body { overflow: visible; }
}
```

---

## 15. キーボードショートカット

| キー | 動作 |
|------|------|
| `Tab` | 全角スペース（`\u3000`）挿入 |
| その他 | ブラウザデフォルト |

---

## 16. 主要な実装上の知見

### 16.1 `writing-mode: vertical-rl` の特性

`writing-mode: vertical-rl` の中では物理軸とCSS論理軸が入れ替わる：

| CSS論理プロパティ | 物理的な方向（vertical-rl） |
|------------------|---------------------------|
| `padding-inline-start` | 上端からのパディング（物理 padding-top） |
| `padding-inline-end` | 下端からのパディング |
| `text-align: center` | 上下中央寄せ |
| `grid-template-columns` | 物理的な上→下に分割 |
| `letter-spacing` | 文字の下（物理）にスペース追加 |

### 16.2 台詞の役名+セリフを同一列に収める仕組み

```css
.tate-col .p-dl { display: block; }  /* 1列スロットを占有 */
.tate-col .p-nm { display: inline; } /* inline → 列頭から流れる */
.tate-col .p-tx { display: inline; } /* 役名の直後に続く */
```
`inline` 要素が `writing-mode: vertical-rl` の中で自然に上→下へ流れることを利用。

### 16.3 柱の罫線（レイアウトに影響しない方法）

```css
.tate-col.col-ha {
  box-shadow: 2px 0 0 0 var(--ink), -1px 0 0 0 rgba(0,0,0,.35);
}
```
`border` ではなく `box-shadow` を使うことで列幅を変えずに罫線を描画。

### 16.4 話数はページをまたがない設計

`colCost('episode') = 1`（固定1列）で、`layoutPages` でページ強制改行なし。  
前の話の最後のシーンの続きのページに自然に配置される。

### 16.5 シーンNo.の自動採番

```javascript
function annotate(lines) {
  let sn = 0;
  return lines.map(line => {
    const type = detect(line);
    if (type === 'hashira') sn++;
    return { line, type, sn: type === 'hashira' ? sn : null };
  });
}
```

---

## 17. 外部依存ライブラリ

| ライブラリ | バージョン | 用途 | 読込方法 |
|-----------|-----------|------|---------|
| Noto Sans JP | — | UI・本文フォント | Google Fonts CDN |
| Noto Serif JP | — | （現在未使用） | Google Fonts CDN |
| mammoth.js | 1.7.1 | .docx → テキスト変換 | cdnjs CDN |

---

## 18. 今後の拡張候補

| 優先度 | 機能 | 備考 |
|--------|------|------|
| 高 | ローカルファイル保存（`.txt`）| `Blob` + `<a download>` |
| 高 | ページネーション精度向上 | 実際のレンダリング高さをベースに計算 |
| 中 | 登場人物リスト管理 | DataList.iwa の「役者名・役の紹介文」構造参考 |
| 中 | 複数話タブ管理 | 話数ごとにテキストを分離保存 |
| 中 | Ctrl+Z / Redo | `textarea` の履歴活用 or カスタム実装 |
| 低 | クラウド保存 | Anthropic API / Firebase等 |
| 低 | ルビ対応 | `<ruby>` タグの縦書き表示 |
| 低 | フォント切替UI | ヒラギノ / 游明朝 / Noto切替 |

---

## 19. P-YMKテンプレート解析結果（参考）

`P-YMK脚本フォーマットVer04.template`（Apple Pages形式、Zipアーカイブ）から抽出した情報：

- **フォーマット仕様**: 1ページ = 20行 × 20文字（テンプレート記述より）
- **使用フォント**: `HiraKakuProN-W3`（ヒラギノ角ゴシック Pro N W3）
- **スタイル名**: `柱`, `柱番`, `ト書き`, `ト書き1`, `セリフ`, `役名`, `人物`, `人物タイトル`
- **ページ設定**: A4（`iso-a4`）、`Canon_TS6330_series` プリンター設定
- **柱番連番**: F1/F2ショートカットで自動連番
- **文書識別子**: `TSWPVerticalText`（縦書きテキスト）
- **稿番号形式**: `第００稿`
- **タイトル形式**: `【作品のタイトル】`
- **登場人物**: 表組みで「役者名・役の紹介文」管理（`　登　場　人　物　`）
- **SNS**: `https://x.com/yamaken77`（テンプレート制作者）
- **ライセンス**: 個人・商業問わず無料利用可

---

*最終更新: screenplay-editor.html v6系（1268行）時点*
