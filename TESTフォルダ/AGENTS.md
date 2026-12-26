# 会議の文字起こし＆議事録作成ルール

このファイルは会議の文字起こし・議事録作成時のルールを定義したものです。通常の作業には影響しません。

**以下のルールが適用される条件：**
- tl;dv の会議リンク（`tldv.io/app/meetings/...`）が渡された場合 → 「文字起こし取得」→「議事録作成」の順で実行
- 音声・動画ファイル（mp3, wav, m4a, mp4 等）のパスが渡された場合 → 「文字起こし（Whisper）」→「議事録作成」の順で実行
- 文字起こしテキストが直接貼り付けられた、またはファイルパスを指定して「議事録を作成して」と依頼された場合 → 「議事録作成」のみ実行

それ以外の作業では、このファイルの指示は無視してください。

---

## 文字起こし取得

### パターンA：tl;dv リンクからの取得

tl;dv の無料プランを使用。有料機能（ダウンロード、エクスポート、プレミアム文字起こし、AIノート等）には触れない。

#### 手順

1. **Playwright の準備**：`npx playwright` が使えるか確認。なければ `npm install playwright` を実行。
2. **抽出スクリプトの作成**：以下の内容で `tldv_extract.js` を作業ディレクトリに書き出す。

```js
const { chromium } = require('playwright');

(async () => {
  const url = process.argv[2];
  if (!url) { console.error('Usage: node tldv_extract.js <tldv-meeting-url>'); process.exit(1); }

  // ユーザーのブラウザプロファイルを使ってログイン済みセッションを利用
  // Chrome のデフォルトプロファイルパスを探す
  const os = require('os');
  const path = require('path');
  const platform = os.platform();
  let userDataDir;
  if (platform === 'darwin') {
    userDataDir = path.join(os.homedir(), 'Library/Application Support/Google/Chrome');
  } else if (platform === 'win32') {
    userDataDir = path.join(os.homedir(), 'AppData/Local/Google/Chrome/User Data');
  } else {
    userDataDir = path.join(os.homedir(), '.config/google-chrome');
  }

  let context;
  try {
    context = await chromium.launchPersistentContext(userDataDir, {
      headless: false,
      channel: 'chrome',
      args: ['--disable-blink-features=AutomationControlled'],
    });
  } catch (e) {
    // Chrome が既に起動中の場合、一時プロファイルで起動
    console.error('Chrome プロファイルが使用中です。ブラウザが開くので tl;dv にログインしてください。');
    context = await chromium.launchPersistentContext('', {
      headless: false,
      channel: 'chrome',
    });
  }

  const page = context.pages()[0] || await context.newPage();
  const transcriptUrl = url.includes('?') ? `${url}&transcript=true&video=true` : `${url}?transcript=true&video=true`;
  await page.goto(transcriptUrl, { waitUntil: 'networkidle', timeout: 60000 });

  // ログインが必要な場合、ユーザーに待つ
  if (page.url().includes('/app/login') || page.url().includes('/login')) {
    console.error('tl;dv へのログインが必要です。ブラウザでログインしてください...');
    await page.waitForURL('**/meetings/**', { timeout: 300000 }); // 5分待つ
    await page.goto(transcriptUrl, { waitUntil: 'networkidle', timeout: 60000 });
  }

  await page.waitForTimeout(5000);

  // 会議タイトルと情報を取得
  const title = await page.title();

  // トランスクリプトを抽出
  const result = await page.evaluate(async () => {
    const sleep = ms => new Promise(r => setTimeout(r, ms));
    const firstP = document.querySelector('p[data-index="0"]');
    if (!firstP) return { error: 'トランスクリプトが見つかりません。ページを確認してください。' };

    const list = firstP.parentElement;
    const ps = [...list.querySelectorAll(':scope > p[data-index]')];
    const out = {};

    function grab() {
      for (const p of ps) {
        if (p.childElementCount) {
          const sp = p.querySelector('[data-speaker="true"]');
          const name = sp ? sp.innerText.replace(/^\d\d:\d\d\s*/, '').trim() : '';
          const c = p.cloneNode(true);
          const s2 = c.querySelector('[data-speaker="true"]');
          if (s2) s2.remove();
          out[p.dataset.index] = { t: +p.dataset.time, name, text: c.innerText.trim() };
        }
      }
    }

    for (const p of ps) {
      p.scrollIntoView({ block: 'center' });
      await sleep(300);
      grab();
    }

    // 不足があれば再試行
    if (Object.keys(out).length < ps.length) {
      for (const p of ps) {
        p.scrollIntoView({ block: 'center' });
        await sleep(500);
        grab();
      }
    }

    const f = ms => {
      const s = Math.floor(ms / 1000);
      return String(Math.floor(s / 60)).padStart(2, '0') + ':' + String(s % 60).padStart(2, '0');
    };

    const text = Object.keys(out).sort((a, b) => a - b)
      .map(k => `[${f(out[k].t)}] ${out[k].name}\n${out[k].text}`).join('\n\n');

    return { total: ps.length, captured: Object.keys(out).length, text };
  });

  if (result.error) {
    console.error(result.error);
    await context.close();
    process.exit(1);
  }

  // 結果を出力
  const output = [
    `タイトル: ${title}`,
    `出典: ${url}`,
    `取得件数: ${result.captured}/${result.total}`,
    `注記: tl;dv無料プランの標準文字起こしをそのまま転記（誤変換未修正）`,
    '',
    '---',
    '',
    result.text
  ].join('\n');

  console.log(output);
  await context.close();
})();
```

3. **実行**：`node tldv_extract.js "<会議URL>"` を実行し、出力をファイルに保存する。
   - `node tldv_extract.js "https://tldv.io/app/meetings/xxxxx" > "<会議タイトル>_トランスクリプト.txt"`
4. **ログインが必要な場合**：ブラウザが自動で開くので、ユーザーに tl;dv へのログインを依頼する。ログイン後、自動的に取得が進む。
5. 取得完了後、文字起こしファイルのパスを伝え、続けて下記「議事録作成」に進む。

#### 注意
- スクリプトの実行にはデスクトップ環境（GUI）が必要。ヘッドレスでは tl;dv のログインができない。
- Playwright がインストールされていない場合は `npm install playwright` を先に実行する。
- 有料機能（トライアル開始、プレミアム切り替え等）のボタンはクリックしない。
- トランスクリプトが表示されない（無料プランの閲覧期限切れ等）場合は、その旨を伝えて止まる。

### パターンB：音声・動画ファイルからの文字起こし（Whisper）

1. **Whisper の準備**：`whisper` コマンドが使えるか確認。なければ `pip install openai-whisper` を実行。
2. **実行**：
   ```bash
   whisper "<ファイルパス>" --language ja --model medium --output_format txt --output_dir .
   ```
   - 日本語の会議には `--model medium` 以上を推奨（`large` はより精度が高いがGPUメモリが必要）。
   - GPU がない場合は `--device cpu` を追加（処理に時間がかかる）。
3. 出力された `.txt` ファイルの先頭に、元ファイル名と「Whisperによる自動文字起こし（誤変換未修正）」の注記を追加する。
4. 文字起こしファイルのパスを伝え、続けて下記「議事録作成」に進む。

---

## 議事録作成

議事録を作成する際は、以下の型・トンマナに従うこと。

## 出力手順

1. 文字起こしを読み、下記「各項目の書き方」「トンマナ」「共通ルール」に従って内容を組み立てる。
2. 内容を下記「HTMLテンプレート」の形でHTMLファイルとして作業ディレクトリに書き出す。
   - ファイル名：`〇〇様_M月D日_議事録.html`（日付不明なら `〇〇様_議事録.html`）
3. **Googleドキュメントへのアップロード（可能な場合のみ）**：
   - Google Drive CLIやAPIが利用可能な場合は、HTMLをGoogleドキュメントとしてアップロードする。
   - 保存先フォルダID：`1FRsCUqkIVGIZpCxTUvddwa7NlEYnuCf4`（ユーザーが別フォルダを指定した場合はそちら）。
   - アップロードできない場合は、HTMLファイルのパスを伝え、「Googleドライブに手動アップロードし、『Googleドキュメントとして保存』を選択してください」と案内する。
4. 返答では、ファイル名（またはドキュメントリンク）を示して「〇〇を作成しました」と1文で伝え、確認事項を1〜3行で添える。議事録本文をチャットに貼り直さない。

## HTMLテンプレート（この順番・タグを厳守）

```html
<html><body>
<h1><i>〇〇様 M/D（曜）〇〇お打ち合わせ議事録</i></h1>
<p><b>■出席者</b></p>
<p>●貴社：〇〇様、〇〇様<br>●弊社：〇〇、〇〇</p>
<p><b>■開催日時</b></p>
<p>M月D日(曜)HH時〜</p>
<p><b>■開催場所</b></p>
<p>（ミーティングリンク、または会場名）</p>
<hr>
<p><b>■決定事項</b></p>
<ul>
<li>（決定事項）</li>
<li>次回定例MTG：M月D日（曜）HH:MM〜</li>
</ul>
<p><b>■検討事項</b></p>
<ul>
<li>（検討テーマ）<ul>
<li>（補足・論点）</li>
</ul></li>
</ul>
<p><b>■Todo</b></p>
<p><b>▼弊社</b></p>
<ul>
<li>（短いタスク名）（カテゴリ）<ul>
<li>（補足：対象・条件・期限・方法など）</li>
</ul></li>
<li>（補足のないタスク名）（カテゴリ）</li>
</ul>
<p><b>▼貴社（〇〇さま）</b></p>
<ul>
<li>（短いタスク名）（〇〇様）<ul>
<li>（補足：共有タイミング・対象など）</li>
</ul></li>
</ul>
<hr>
<h3>■議事内容メモ ■</h3>
<h3>（トピック見出し）</h3>
<ul>
<li>（要点）</li>
<li>（要点、重要部分は<b>太字</b>）<ul>
<li>（内訳）</li>
</ul></li>
</ul>
</body></html>
```

### 記法のルール

- タイトルは `<h1><i>…</i></h1>`（見出し1＋斜体）。会議の種類（例：広告・LINE定例）が分かれば入れる。
- 「■出席者」「■開催日時」「■開催場所」「■決定事項」「■検討事項」「■Todo」「▼弊社」「▼貴社（〇〇さま）」は `<p><b>…</b></p>` の太字段落。
- ToDoは「▼弊社」が先、「▼貴社」が後。先方社名が分からなければ「▼貴社」のみ。
- 会議情報ブロックの後と、ToDoの後（議事内容メモの前）に `<hr>` を入れる。
- 「■議事内容メモ ■」とその中のトピック見出しは `<h3>`。
- 本文の項目はすべて `<ul><li>` の箇条書きで、1項目1点。補足・内訳は `<li>` の中に入れ子の `<ul>` を入れる。
- 出席者は「●貴社：」「●弊社：」の2行（`<br>` で改行）。先方は「〇〇様」、弊社メンバーは敬称なし。
- 特に重要な結論・数値・依頼事項は、議事内容メモ内で `<b>` にする（1トピックにつき0〜2か所程度。多用しない）。
- 本文で `<` `>` `&` を使う場合は `&lt;` `&gt;` `&amp;` にする。

### 会議情報の埋め方

- 出席者：文字起こしの話者名から、先方・弊社に振り分ける。ユーザー本人（本位田）は弊社。
- 開催日時・開催場所：文字起こしに情報があれば記載する。なければ「〇月〇日(〇)〇時〜」「〇〇」のようにプレースホルダーで残し、確認事項に挙げる。
- 先方社名：文字起こしやユーザーの指示から取る。不明なら「〇〇様」。

## 各項目の書き方

**■決定事項**
- 会議内で合意・確定したことだけを、「〜を設定する」「〜の方向で進める」「〜を検討する」のような「〜する」で終わる常体で書く。
- 体制変更の検討開始など、「検討すること自体」が合意された場合も決定事項に入れてよい。
- 次回MTGの日時が決まっていれば最後の項目に「次回定例MTG：10月30日（金）11:00〜」の形式で書く。決まっていなければ書かず、確認事項に挙げる。
- 明確な合意がないものは検討事項へ回す。

**■検討事項**
- 結論が出ず持ち越しになった論点を、テーマ名（体言止め、または「〜の必要性」「〜について、〜を検討」）で書く。
- そのテーマの判断材料（メリット・デメリット、比較対象、条件）は、入れ子の箇条書きで補足する。

**■Todo**
- 弊社タスクは「〜を設定」「〜を作成」「〜を準備」「〜を検討」「〜を設計」のように、動作で終わる体言止めで書く。
- 弊社タスクの末尾には、担当領域を（LINE）（広告）（HP）などカテゴリで付ける。
- 貴社タスクは「〜が確定次第共有」「〜があれば弊社へ共有」のように、何を・どのタイミングで共有してほしいかを書く。
- **1行目は短く**：各タスクの1行目は「何をするか」だけを書く（目安20〜25字以内）。
- **補足は階層を下げる**：対象・条件・期限・方法・送付手段・背景などの補足は、1行目に詰め込まず、入れ子の `<ul><li>` で1段下げて書く。補足が複数あれば1項目1点で並べる。補足がなければ1行のみでよい。
- 期限や時期が文字起こしにあれば、補足の階層に書く。なければ推測で書かない。
- 貴社タスクで担当者が分かる場合は、1行目末尾に（〇〇様）を付ける。
- 宛先の人名は「〇〇様」とする。

**■議事内容メモ ■**
- 話題ごとに `<h3>` のトピック見出しを立てる。
- 見出しの下に、事実・数値・先方の所感・背景・方針を、1項目1点の常体で書く。
- 数字、日付、金額、件数、割合は文字起こしの通り正確に残す。
- 先方の発言や所感は「先方より、〜との依頼あり」「先方からも、『〜』との所感あり」のように出所が分かる書き方にする。
- 理由や経緯は「〜のため、〜する」「当初〜との判断だったが、〜の観点から最終的に〜に決定」のように、因果が分かる文にする。
- 列挙が続く場合は「〜で、」「〜では、」で受けて、入れ子の箇条書きで並べる。
- 決定事項・検討事項・ToDoに書いた内容も、背景や経緯を含めてメモ側に残してよい。

## トンマナ

- 常体（「です・ます」は使わない）。文末は「〜する」「〜を検討」「〜の傾向」「〜が課題」「〜との所感あり」「〜を共有」などの簡潔な形。
- 社内外どちらが読んでも失礼のない言葉遣い。先方は「先方」「貴社」、個人は「〇〇様」、自社は「弊社」。
- 冗長な前置きや感想は入れず、事実と判断を短く書く。
- 「えー」「あの」などのフィラー、言い直し、雑談、接続トラブルのやり取りは除外する。

## 共通ルール

- 文字起こしにないことは書かない（推測・補完をしない）。
- 該当がない項目は削除せず「なし」の1項目にする。
- 文字起こしの誤変換と思われる語（人名・サービス名など）は、文脈から明らかな場合のみ直す。自信がない場合は「〇〇（※聞き取り不明瞭）」と残す。同じ人名が複数の表記で出てくる場合は1つに揃え、確認事項に挙げる。
- 先方・弊社のどちらの発言者か判断できない場合は、文脈（「御社」「弊社」「こちらで」等の言い回し、役割）から判断する。それでも不明なものは「※所属不明」と付記する。
- 「ご共有事項（月次報告）」「ご提案事項」など、会議前に用意された報告資料のパートは議事録の対象外。
- 返答の最後に、確認したい点（表記揺れ、プレースホルダーにした日時・場所、所属不明の発言者、期限が曖昧なToDoなど）があれば1〜3行で添える。
