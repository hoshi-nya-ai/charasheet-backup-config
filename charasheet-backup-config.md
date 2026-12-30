# キャラシバックアップ 構成ファイル

このファイルは、Museのスペース（Webアプリ）「キャラシバックアップ」を、見た目・色・要素・文言・動作まで同じに再現するための構成ファイルです。単なる要望メモではありません。後半に、実際に動いているアプリのソースコード全文を収録しています。

## Museへの指示（このファイルを渡されたら、そのまま実行すること）

1. スペース名は「キャラシバックアップ」、説明は「クトゥルフ神話TRPGのキャラクターシートを閲覧URLから読み込んでバックアップ・絞り込み・出力できるツール」で新規作成すること。slugとアイコンは自動生成でよい。
2. 後半の各ファイルを、パスどおり・一字も変えずにそのまま配置すること。デザインの再解釈、色の変更、要素の追加・削除、文言の言い換え、機能の省略はしないこと。既存のテンプレート側に同名ファイルがある場合は、このファイルの内容で上書きすること。
3. データベースは「drizzleマイグレーション」節のSQLで `sheets` テーブルだけを作ること。初期データは入れないこと（登録済み0件で開始し、下部のサンプルURLから試しに読み込める状態が正しい）。
4. 公開リンク・共有相手向けの閲覧専用モード、オーナー判定による入力・編集・削除の制限は、一切実装しないこと。このアプリは本人が自分のスペースで使う前提で、URL読み込み・分類編集・完全削除は常に表示・実行できること。
5. サンプルURLは収録コード内の4件（確認用に作成された「サンプル探索者」）だけを使うこと。第三者のキャラシをサンプルとして追加・差し替えしないこと。
6. 完成後、末尾の「完成チェック」を全部確認してから報告すること。確認できなかった項目は、できなかったと明記すること。

## アプリの仕様（コードが正。ここは読み取り用の要約）

### 対応サイトと読み込み

- 対応は5サイト：いあきゃら／キャラクター保管所／キャラエノ／キャラッシュ／ナコタス。閲覧URLのホスト名で自動判定する。
- 一覧画面上部「キャラシを控えておく」の下に、説明文「いあきゃら／キャラクター保管所／キャラエノ／キャラッシュ／ナコタスの閲覧URLを貼ると、内容をここに保存します。元のサイトが落ちていても確認できます。」を表示する。
- 「閲覧URL（複数行でまとめて読み込み可）」のテキストエリア（2行、プレースホルダ `https://iachara.com/view/12345678`）に複数行貼ると、1行ずつ順に読み込む。
- 読み込み前に分類「自分／他人」をチップで選べる（初期値「自分」）。右端に丸い「読み込む」ボタン。読み込み中は「読み込み中…」で無効化。
- その下に注釈を小さく表示する：「※他人のキャラシ読み込みについては、KP時にPLのキャラシをローカルで確認することを目的としています。卓が終了したら削除しましょう。悪意を持った使用はお控えください。」
- 読み込み結果は1件ごとにメッセージ表示（例：「○○」を読み込みました／「○○」を更新しました／失敗理由）。
- 同じURLを再読み込みすると新規追加ではなく上書き更新（成長反映）。ただしロストの手動設定は再読み込みで上書きしない。
- 立ち絵は画像URLだけ保存してサムネ表示する（画像ファイル自体は保存しない）。読み込みに失敗した画像は、名前の頭文字を大きく表示するプレースホルダに切り替える。
- いあきゃらは閲覧ページのHTML解析では取得できない（JS描画のため名前等がHTMLに入っていない）。公式API `apiv3.iachara.com` 経由で取得する：`POST /v3/auth/guestToken` でゲストトークンを取り、Firebase Auth（identitytoolkit `accounts:signInWithCustomToken`）でIDトークンに交換し、`GET /v3/charasheet/<id>` をBearer認証で読む。FirebaseのWeb APIキーは閲覧ページのJSバンドルから実行時に取得し、IDトークンと一緒にキャッシュする。プロフィール・能力値・技能（初期値＋職業／興味／成長／その他の振り分けポイント）・派生値・武器・持ち物・メモ・アイコン・テーマカラーを取り込む。
- いあきゃらが障害・到達不可のときは、その旨のエラーメッセージを返す（コード内の文言どおり）。
- 作成日・更新日・読み仮名の取得：いあきゃらは作成日・更新日・読み仮名（profile.furi）、キャラッシュは更新日時・読み仮名（shared.nameKana）、ナコタスは更新日（「最終更新」表示）と読み仮名（名前の下に表示されるもの。RSC内のキーと表示テキストの両方から拾う）を取得する。ナコタスで読み仮名が無い場合は「なし確認済み」として記録し、取得ボタンを残さない。キャラエノとキャラクター保管所は日付取得不可で、日付なしとして並び替えでは最後に置く。
- サーバーアクション `importSheetsBulk` で複数URLをまとめて読み込める（最大500件、ownerType既定self、同時6件まで並行取得、同じURLは上書き更新、重複URLは1回だけ処理）。結果は successCount と failedUrls だけを返し、シート全文は返さない。
- 既存シートの日付・読み仮名が未取得の場合は、一覧の「作成日・更新日・読み仮名を取得」ボタン（サーバーアクション `refreshSheetDates`）で元サイトから補完する。対象はいあきゃら／キャラッシュ／ナコタスのみ。

### 一覧・検索・絞り込み

- 検索欄（丸型、プレースホルダ「名前・職業で検索」）と、その下にドロップダウン5個をコンパクトに1段（スマホでは2列×3段）で並べる：分類（すべて／自分／他人）、性別（すべて／男／女／その他）、年代（すべて／10代／20代／30代／その他）、ロスト（すべて／ロストのみ／ロスト以外）、サイト（すべて＋5サイト）。絞り込み中だけ「クリア」ボタンが出る。
- 年代は年齢から自動判定（10〜19歳＝10代、20〜29歳＝20代、30〜39歳＝30代、それ以外・不明＝その他）。性別は文字列に「女／男」を含むかで判定し、それ以外は「その他」。
- 件数表示「○件 / 全○件」。0件時は破線枠で「まだキャラシがありません」「上の欄に閲覧URLを貼って読み込んでください。下のサンプルでも試せます。」、絞り込み結果0件時は「絞り込みに合うキャラシがありません（全○件）」。
- カードはグリッド表示（スマホ2列、sm 3列、lg 4列）。カード上部は立ち絵を縦長3:4枠に全身が収まるよう `object-contain` で表示（切り取らない）。下に名前（明朝系フォント）、ロスト時は赤バッジ「ロスト」、職業・年齢・性別、サイト名バッジ（サイトごとの色）、自分／他人・版（6版／7版）。
- 一覧は並び替えできる：「50音順（あ→ん）」「50音順（ん→あ）」「作成日（新しい順／古い順）」「更新日（新しい順／古い順）」「読み込み順」。初期表示は50音順（あ→ん）で、選択は localStorage（キー `charasheet-sort`）に保持して次回も使う。50音順は読み仮名がある場合は読みで、無い場合は名前で判別する（カタカナはひらがなに寄せる）。日付なしのシートは作成日・更新日順では向きによらず最後。
- 並び替えセレクトの横に案内文「50音順は読み仮名（いあきゃら・キャラッシュ・ナコタス）がある場合は読みで並びます」を表示する。未取得の日付・読み仮名がある場合だけ「作成日・更新日・読み仮名を取得」ボタンを出す。
- カードには読み仮名がある場合に名前の下へ小さく表示し、作成日順／更新日順のときは「作成 YYYY/M/D」「更新 YYYY/M/D」も表示する。

### 詳細画面

- 「← 一覧へ戻る」ボタン、立ち絵（高さh-56・`object-contain`）、名前（明朝系・大）、ロストバッジ、サイト名＋版バッジ、自分／他人バッジ、職業・年齢・性別。
- 「元のキャラシを開く」（別タブ）と「再読み込み（成長反映）」ボタン。
- プロフィール項目、能力値・派生値（SAN／HP／MP等）、技能（初期表示は習得技能を値の高い順、「すべての技能」への切り替えあり）、武器、持ち物、メモを表示する。
- 「分類の編集」：自分／他人チップ、ロストのチェックボックス、性別・年齢の入力欄と「保存」ボタン。
- 「このキャラシを完全削除」ボタン。押すと「サーバーから完全に消します。元に戻せません。いいですか？」と確認が出て、「完全削除する／やめる」を選ぶ。削除したら一覧に戻る。削除したデータはサーバーに残さない（論理削除にしない）。

### 出力（詳細画面内）

- 項目チェック「キャラクター情報／能力値／技能／武器／持ち物／メモ」はデフォルト全選択。「テキスト出力」を押すと、選んだ項目だけのテキストがテキストボックスに出て、「コピー」ボタンでコピーできる。
- 「チャパレ出力」と「ココフォリア駒出力」は、技能範囲を「習得技能だけ／すべての技能」から選べる（初期値「習得技能だけ」）。出力表示中に切り替えると、その場で出し直す。
- 「すべての技能」には初期値のままの技能も含める。取り込み元に振り分けた技能しかないサイト（キャラッシュ・ナコタス等）は、版ごとの標準技能（6版60件・7版48件）の不足分を初期値で補う。既存の保存済みシートにも、再読み込みなしで効く。
- チャパレは7版が `CC<=値 【技能名】`、6版が `CCB<=値 【技能名】` 形式。先頭にSANチェックと能力値ロール（6版は能力値×5）を含み、技能の前に `// 技能（習得技能）` または `// 技能（すべて）` の見出し行を入れる。
- ココフォリア駒出力は、ココフォリアに貼り付けられる駒JSON（名前・メモ・イニシアティブ0・外部URL・アイコンURL・HP/MP/SANステータス・能力値と技能のパラメータ・サイズ4×4・カラー・チャパレ埋め込み）。

### サンプルURL（画面下部）

- 見出し「サンプルURL」、説明「各サイトの見た目確認用に作った自作サンプルです。リンクを開くか、「試しに読み込む」でこのツールに取り込めます。」。
- キャラエノ／キャラッシュ／ナコタス／キャラクター保管所の「サンプル探索者」4件を、ラベル・注記（自作サンプル（7版）等）・「試しに読み込む」ボタン・URLリンクで並べる。URLはコード内の `SAMPLES` 定数どおり。

## 見た目・色（コードが正。ここは確認用の抜粋）

- 全体は生成り色の紙のような配色。ライト：背景 `#ece7da`、面 `#f7f3e8`、面2 `#e2dbc8`、文字 `#23202a`、薄文字 `#6d675a`、枠 `#cfc6ad`、アクセント（ボタン・選択チップ）`#9a6b1e`、アクセント上の文字 `#fff8e6`、角丸12px。
- ダーク（OS設定に追従）：背景 `#141a26`、面 `#1d2433`、面2 `#262f42`、文字 `#e8e4d8`、薄文字 `#8b93a7`、枠 `#333d52`、アクセント `#d9a441`、アクセント上の文字 `#1c1607`。
- サイトバッジ色：いあきゃら `#8b5cf6`、キャラクター保管所 `#a16207`、キャラエノ `#059669`、キャラッシュ `#2563eb`、ナコタス `#0f766e`。文字は白。
- ロストバッジは濃赤背景（`bg-red-900`）に薄赤文字。完全削除ボタンは赤枠・赤文字、確認後の「完全削除する」は濃赤背景・白文字。
- 見出し・名前は明朝系（Hiragino Mincho ProN／YuMincho／Noto Serif JP）、本文は system-ui／Hiragino Sans／Noto Sans JP。
- 本文幅は最大5xl、左右パディング16px。ボタン・チップ・検索欄は丸型（rounded-full）が基本。カードと各セクションは角丸12px＋1px枠線。
- ボタン・セレクト・入力欄の最小高さは2.25rem（チェックボックス・ラジオ除く）。

## データモデル

`sheets` テーブル1つだけ。列はマイグレーションSQLどおり：id、source（iachara／hokanjo／charaeno／charash／nakotas）、source_url（ユニーク）、owner_type（self／other）、name、occupation、age、gender、lost、edition、image_url、color、reading_kana（読み仮名）、reading_kana_checked（読み仮名なし確認済みフラグ）、source_created_at（元サイトの作成日）、source_updated_at（元サイトの更新日）、data_json（プロフィール・能力値・派生値・技能・武器・持ち物・メモ）、raw_text、imported_at、updated_at。

サーバーアクションは6つ：`listSheets`（全件。並び替えはクライアント側）、`importSheet`（URL判定→取得・解析→初期値技能補完→同じURLは上書き）、`importSheetsBulk`（複数URL最大500件・同時6件並行・結果は successCount と failedUrls のみ）、`refreshSheetDates`（既存シートの作成日・更新日・読み仮名を元サイトから補完）、`updateSheetMeta`（自分／他人・ロスト・性別・年齢）、`deleteSheet`（完全削除）。いずれも閲覧者による制限は付けない。

---

## ソースコード全文（このとおりに配置すること）

### `client/index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, user-scalable=no" />
    <meta name="color-scheme" content="light dark" />
    <!-- Empty inline icon: stops the browser fetching /favicon.ico, which
         lives outside the space's routes and fails auth. -->
    <link rel="icon" href="data:," />
    <title>キャラシバックアップ</title>
    <script src="./src/main.tsx" type="module"></script>
  </head>
  <body>
    <div
      data-generated-space-root=""
    ></div>
  </body>
</html>
```

### `client/src/main.tsx`

```tsx
import { spaceQueryClient } from "@hatch/space-sdk/client";
import { QueryClientProvider } from "@tanstack/react-query";
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { App } from "./App";
import "./theme.css";

const rootEl = document.querySelector<HTMLElement>("[data-generated-space-root]");
if (!rootEl) {
  throw new Error("missing generated space root element");
}

// If you edit this file: keep `<QueryClientProvider client={spaceQueryClient}>`
// wrapping the app (every space shares the SDK's QueryClient), and keep
// BOTH the `hatch-space-root` class AND the `data-hatch-space-root`
// attribute on the outer div. The SDK styles select on
// `.hatch-space-root[data-hatch-space-root]` to apply mobile safe-area
// insets (notches, gesture bars, etc.), correct viewport sizing, and the
// hosting header/chrome offsets — dropping either breaks layout silently.
createRoot(rootEl).render(
  <StrictMode>
    <QueryClientProvider client={spaceQueryClient}>
      <div className="hatch-space-root" data-hatch-space-root>
        <App />
      </div>
    </QueryClientProvider>
  </StrictMode>,
);
```

### `client/src/api.ts`

```ts
// Typed RPC client. Types come straight from `server/src/actions.ts` — no
// codegen. `createActionClient` returns a proxy that POSTs `{action, args}`
// to `./actions` and returns the typed response.
//
// `import type { Actions }` is type-only by design: the client bundle never
// pulls in any server runtime (bun:sqlite, file APIs, etc.). With
// `verbatimModuleSyntax: true`, dropping `type` is a compile error.

import type { Actions } from "../../server/src/actions";
import { createActionClient } from "@hatch/space-sdk/client";

export const api = createActionClient<typeof Actions>();

// Re-exported for convenience so client code can do
//
//     import { api, type ApiResponse } from "./api";
//     type Article = ApiResponse<typeof api, "listArticles">["articles"][number];
//
// They are also available directly from "@hatch/space-sdk/client".
export type { ApiRequest, ApiResponse } from "@hatch/space-sdk/client";
```

### `client/src/theme.css`

```css
@import "tailwindcss";
@import "tailwindcss-safe-area";

@theme {
  --text-xs: 12px;
  --text-xs--line-height: 16px;
  --text-sm: 14px;
  --text-sm--line-height: 20px;
  --text-base: 16px;
  --text-base--line-height: 24px;
  --text-lg: 18px;
  --text-lg--line-height: 28px;
  --text-xl: 20px;
  --text-xl--line-height: 28px;
  --text-2xl: 24px;
  --text-2xl--line-height: 32px;
  --text-3xl: 30px;
  --text-3xl--line-height: 36px;
}

:root {
  color-scheme: light dark;
  --bg: #ece7da;
  --surface: #f7f3e8;
  --surface2: #e2dbc8;
  --text: #23202a;
  --dim: #6d675a;
  --border: #cfc6ad;
  --accent: #9a6b1e;
  --on-accent: #fff8e6;
  --radius: 12px;
  --space-surface: var(--surface);
  --space-surface-alt: var(--surface2);
  --space-muted: var(--dim);
  --space-border: var(--border);
  --space-accent: var(--accent);
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #141a26;
    --surface: #1d2433;
    --surface2: #262f42;
    --text: #e8e4d8;
    --dim: #8b93a7;
    --border: #333d52;
    --accent: #d9a441;
    --on-accent: #1c1607;
  }
}

@layer base {
  button, [role="button"], select, summary, input:not([type="checkbox"], [type="radio"]) {
    min-height: 2.25rem;
  }
  body {
    font-family: system-ui, "Hiragino Sans", "Noto Sans JP", sans-serif;
  }
  .font-display {
    font-family: "Hiragino Mincho ProN", "YuMincho", "Noto Serif JP", serif;
  }
}
```

### `client/src/App.tsx`

```tsx
import { useEffect, useMemo, useState } from "react";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { SafeAreaTopScrim } from "@hatch/space-sdk/client";
import { actionFields } from "@hatch/space-sdk/fields" with { type: "macro" };
import type { Actions } from "../../server/src/actions";
import { api, type ApiResponse } from "./api";

const FIELDS = actionFields<typeof Actions>();

type Sheet = ApiResponse<typeof api, "listSheets">["sheets"][number];

const SOURCE_LABEL: Record<Sheet["source"], string> = {
  iachara: "いあきゃら",
  hokanjo: "キャラクター保管所",
  charaeno: "キャラエノ",
  charash: "キャラッシュ",
  nakotas: "ナコタス",
};
const SOURCE_COLOR: Record<Sheet["source"], string> = {
  iachara: "#8b5cf6",
  hokanjo: "#a16207",
  charaeno: "#059669",
  charash: "#2563eb",
  nakotas: "#0f766e",
};

// ---------- 並び替え ----------
type SortKey =
  | "kana-asc" | "kana-desc"
  | "created-desc" | "created-asc"
  | "updated-desc" | "updated-asc"
  | "imported";
const SORT_OPTIONS: { value: SortKey; label: string }[] = [
  { value: "kana-asc", label: "50音順（あ→ん）" },
  { value: "kana-desc", label: "50音順（ん→あ）" },
  { value: "created-desc", label: "作成日（新しい順）" },
  { value: "created-asc", label: "作成日（古い順）" },
  { value: "updated-desc", label: "更新日（新しい順）" },
  { value: "updated-asc", label: "更新日（古い順）" },
  { value: "imported", label: "読み込み順" },
];
/** 50音判別用キー：読み仮名があれば読み、無ければ名前。カタカナはひらがなに寄せる */
function kanaKey(s: Sheet): string {
  return (s.readingKana || s.name)
    .replace(/[\s　]/g, "")
    .replace(/[ァ-ヶ]/g, (c) => String.fromCharCode(c.charCodeAt(0) - 0x60));
}
function sortSheets(list: Sheet[], sort: SortKey): Sheet[] {
  const byKana = (a: Sheet, b: Sheet) =>
    kanaKey(a).localeCompare(kanaKey(b), "ja") || a.name.localeCompare(b.name, "ja");
  // 日付なし（キャラエノ・保管所等）は向きによらず最後
  const byDate = (get: (s: Sheet) => string | null, dir: 1 | -1) =>
    (a: Sheet, b: Sheet) => {
      const da = get(a), db = get(b);
      if (!da && !db) return byKana(a, b);
      if (!da) return 1;
      if (!db) return -1;
      return dir * (Date.parse(da) - Date.parse(db)) || byKana(a, b);
    };
  const cmp: Record<SortKey, (a: Sheet, b: Sheet) => number> = {
    "kana-asc": byKana,
    "kana-desc": (a, b) => -byKana(a, b),
    "created-desc": byDate((s) => s.sourceCreatedAt, -1),
    "created-asc": byDate((s) => s.sourceCreatedAt, 1),
    "updated-desc": byDate((s) => s.sourceUpdatedAt, -1),
    "updated-asc": byDate((s) => s.sourceUpdatedAt, 1),
    imported: byDate((s) => s.importedAt, -1),
  };
  return [...list].sort(cmp[sort]);
}
function fmtDate(iso: string | null): string {
  if (!iso) return "";
  const d = new Date(iso);
  return `${d.getFullYear()}/${d.getMonth() + 1}/${d.getDate()}`;
}

// サンプルはすべて、このツールの確認用に作成した「サンプル探索者」。
// 第三者のシートをサンプルとして載せないこと。
const SAMPLES: { label: string; url: string; note: string }[] = [
  {
    label: "キャラエノ サンプル探索者",
    url: "https://charaeno.com/7th/XmM1QiPLTWnagYKzFE2Uc",
    note: "自作サンプル（7版）",
  },
  {
    label: "キャラッシュ サンプル探索者",
    url: "https://charash.jp/view/-9BlizU08jwg/coc7",
    note: "自作サンプル（7版）",
  },
  {
    label: "ナコタス サンプル探索者",
    url: "https://nakotas.app/c/5MAUpLCnrvsU-H1dCiQTB",
    note: "自作サンプル（7版）",
  },
  {
    label: "キャラクター保管所 サンプル探索者",
    url: "https://charasheet.vampire-blood.net/5592581",
    note: "自作サンプル（6版）",
  },
];

function genderGroup(g: string): "male" | "female" | "other" {
  if (/女|female/i.test(g)) return "female";
  if (/男|male/i.test(g)) return "male";
  return "other";
}
function ageGroup(age: number | null): string {
  if (age == null) return "その他";
  if (age >= 10 && age < 20) return "10代";
  if (age >= 20 && age < 30) return "20代";
  if (age >= 30 && age < 40) return "30代";
  return "その他";
}

async function copyText(text: string): Promise<boolean> {
  try {
    await navigator.clipboard.writeText(text);
    return true;
  } catch {
    return false;
  }
}

// ---------- 出力テキスト生成 ----------
type ExportParts = {
  info: boolean;
  abilities: boolean;
  skills: boolean;
  weapons: boolean;
  items: boolean;
  memo: boolean;
};

function learnedSkills(sheet: Sheet) {
  const learned = sheet.data.skills.filter(
    (s) => s.learned || (s.base != null && s.value != null && s.value > s.base),
  );
  return (learned.length ? learned : sheet.data.skills)
    .slice()
    .sort((a, b) => (b.value ?? 0) - (a.value ?? 0));
}

function buildText(sheet: Sheet, parts: ExportParts): string {
  const lines: string[] = [];
  if (parts.info) {
    lines.push(`【${sheet.name}】`);
    const head = [
      sheet.occupation && `職業：${sheet.occupation}`,
      sheet.age != null && `年齢：${sheet.age}`,
      sheet.gender && `性別：${sheet.gender}`,
      sheet.edition && `版：${sheet.edition}`,
      sheet.lost && "ロスト",
    ].filter(Boolean);
    if (head.length) lines.push(head.join("　"));
    for (const p of sheet.data.profile) lines.push(`${p.label}：${p.value}`);
    lines.push(`キャラシURL：${sheet.sourceUrl}`);
  }
  if (parts.abilities) {
    lines.push("", "■能力値■");
    lines.push(
      sheet.data.abilities
        .map((a) => `${a.label} ${a.value ?? "-"}`)
        .join("　"),
    );
    if (sheet.data.derived.length)
      lines.push(
        sheet.data.derived.map((d) => `${d.label} ${d.value}`).join("　"),
      );
  }
  if (parts.skills) {
    lines.push("", "■技能■");
    const skills = sheet.data.skills
      .filter((s) => s.value != null)
      .slice()
      .sort((a, b) => (b.value ?? 0) - (a.value ?? 0));
    lines.push(skills.map((s) => `${s.name} ${s.value}%`).join("　"));
  }
  if (parts.weapons && sheet.data.weapons.length) {
    lines.push("", "■武器■");
    for (const w of sheet.data.weapons)
      lines.push(
        [w.name, w.value && `成功率${w.value}`, w.damage && `ダメージ${w.damage}`, w.detail]
          .filter(Boolean)
          .join("　"),
      );
  }
  if (parts.items && sheet.data.items.length) {
    lines.push("", "■持ち物■");
    for (const it of sheet.data.items)
      lines.push(
        [it.name, it.count && `×${it.count}`, it.detail].filter(Boolean).join("　"),
      );
  }
  if (parts.memo && sheet.data.memo.trim()) {
    lines.push("", "■メモ■", sheet.data.memo.trim());
  }
  return lines.join("\n").trim();
}

type SkillScope = "learned" | "all";

function skillsForScope(sheet: Sheet, scope: SkillScope) {
  if (scope === "all") {
    return sheet.data.skills
      .slice()
      .sort((a, b) => (b.value ?? 0) - (a.value ?? 0));
  }
  return learnedSkills(sheet);
}

function buildPalette(sheet: Sheet, scope: SkillScope = "learned"): string {
  const is7 = sheet.edition === "7版";
  const cmd = is7 ? "CC" : "CCB";
  const lines: string[] = [`// ${sheet.name} チャットパレット`];
  const san = sheet.data.derived.find((d) => d.label === "SAN");
  const sanNow = san?.value.match(/\d+/)?.[0];
  if (sanNow) lines.push(`${cmd}<=${sanNow} 【SANチェック】`);
  for (const a of sheet.data.abilities) {
    if (a.value == null) continue;
    lines.push(
      is7
        ? `${cmd}<=${a.value} 【${a.label}】`
        : `${cmd}<=${a.value * 5} 【${a.label}×5】`,
    );
  }
  lines.push(scope === "all" ? "// 技能（すべて）" : "// 技能（習得技能）");
  for (const s of skillsForScope(sheet, scope)) {
    if (s.value == null) continue;
    lines.push(`${cmd}<=${s.value} 【${s.name}】`);
  }
  return lines.join("\n");
}

function buildPawnJson(sheet: Sheet, scope: SkillScope = "learned"): string {
  const derivedNum = (label: string) => {
    const v = sheet.data.derived.find((d) => d.label === label)?.value;
    const n = v?.match(/\d+/)?.[0];
    return n ? Number(n) : 0;
  };
  const status = ["HP", "MP", "SAN"]
    .map((label) => ({ label, value: derivedNum(label), max: derivedNum(label) }))
    .filter((s) => s.value > 0);
  const params = [
    ...sheet.data.abilities
      .filter((a) => a.value != null)
      .map((a) => ({ label: a.label, value: String(a.value) })),
    ...skillsForScope(sheet, scope)
      .filter((s) => s.value != null)
      .map((s) => ({ label: s.name, value: String(s.value) })),
  ];
  return JSON.stringify({
    kind: "character",
    data: {
      name: sheet.name,
      memo: [sheet.occupation, sheet.age != null && `${sheet.age}歳`, sheet.gender]
        .filter(Boolean)
        .join(" / "),
      initiative: 0,
      externalUrl: sheet.sourceUrl,
      iconUrl: sheet.imageUrl ?? "",
      status,
      params,
      faces: [],
      x: 0,
      y: 0,
      angle: 0,
      width: 4,
      height: 4,
      color: sheet.color ?? "#888888",
      secret: false,
      invisible: false,
      hideStatus: false,
      commands: buildPalette(sheet, scope),
    },
  });
}

// ---------- 小物 ----------
function Chip({
  active,
  onClick,
  children,
  label,
}: {
  active: boolean;
  onClick: () => void;
  children: React.ReactNode;
  label: string;
}) {
  return (
    <button
      type="button"
      aria-label={label}
      aria-pressed={active}
      onClick={onClick}
      className={`rounded-full px-3 py-1 text-sm border transition-colors ${
        active
          ? "bg-[var(--accent)] text-[var(--on-accent)] border-transparent font-bold"
          : "bg-[var(--surface)] text-[var(--text)] border-[var(--border)]"
      }`}
    >
      {children}
    </button>
  );
}

function Thumb({ sheet, size }: { sheet: Sheet; size: "card" | "detail" }) {
  const [failed, setFailed] = useState(false);
  const cls =
    size === "card"
      ? "aspect-[3/4] w-full bg-[var(--surface2)] object-contain"
      : "h-56 w-full object-contain";
  if (sheet.imageUrl && !failed) {
    return (
      <img
        src={sheet.imageUrl}
        alt={`${sheet.name}の立ち絵`}
        className={cls}
        loading="lazy"
        onError={() => setFailed(true)}
      />
    );
  }
  return (
    <div
      className={`${size === "card" ? "aspect-[3/4]" : "h-56"} w-full flex items-center justify-center font-display text-4xl`}
      style={{ background: "var(--surface2)", color: SOURCE_COLOR[sheet.source] }}
      aria-hidden="true"
    >
      {sheet.name.slice(0, 1) || "?"}
    </div>
  );
}

// ---------- 詳細 ----------
function Detail({
  sheet,
  onBack,
}: {
  sheet: Sheet;
  onBack: () => void;
}) {
  const queryClient = useQueryClient();
  const invalidate = () =>
    queryClient.invalidateQueries({ queryKey: ["sheets"] });
  const [parts, setParts] = useState<ExportParts>({
    info: true,
    abilities: true,
    skills: true,
    weapons: true,
    items: true,
    memo: true,
  });
  const [output, setOutput] = useState("");
  const [outputKind, setOutputKind] = useState<"text" | "palette" | "pawn">(
    "text",
  );
  const [notice, setNotice] = useState("");
  const [confirmDelete, setConfirmDelete] = useState(false);
  const [showAllSkills, setShowAllSkills] = useState(false);
  const [skillScope, setSkillScope] = useState<SkillScope>("learned");
  const [genderInput, setGenderInput] = useState(sheet.gender);
  const [ageInput, setAgeInput] = useState(
    sheet.age != null ? String(sheet.age) : "",
  );

  const meta = useMutation({
    mutationFn: (args: Parameters<typeof api.updateSheetMeta>[0]) =>
      api.updateSheetMeta(args),
    onSuccess: invalidate,
    onError: () => setNotice("保存に失敗しました"),
  });
  const reimport = useMutation({
    mutationFn: () =>
      api.importSheet({ url: sheet.sourceUrl, ownerType: sheet.ownerType }),
    onSuccess: (r) => {
      setNotice(r.message);
      invalidate();
    },
    onError: () => setNotice("再読み込みに失敗しました"),
  });
  const del = useMutation({
    mutationFn: () => api.deleteSheet({ id: sheet.id }),
    onSuccess: () => {
      invalidate();
      onBack();
    },
    onError: () => setNotice("削除に失敗しました"),
  });

  const skillsToShow = (
    showAllSkills
      ? sheet.data.skills.slice().sort((a, b) => (b.value ?? 0) - (a.value ?? 0))
      : learnedSkills(sheet)
  ).filter((s) => s.value != null);

  const runOutput = (
    kind: "text" | "palette" | "pawn",
    scope: SkillScope = skillScope,
  ) => {
    setOutputKind(kind);
    setOutput(
      kind === "text"
        ? buildText(sheet, parts)
        : kind === "palette"
          ? buildPalette(sheet, scope)
          : buildPawnJson(sheet, scope),
    );
  };

  const changeSkillScope = (scope: SkillScope) => {
    setSkillScope(scope);
    // チャパレ／駒を表示中なら、その場で選び直した範囲で出し直す
    if (output && outputKind !== "text") runOutput(outputKind, scope);
  };

  const partLabels: [keyof ExportParts, string][] = [
    ["info", "キャラクター情報"],
    ["abilities", "能力値"],
    ["skills", "技能"],
    ["weapons", "武器"],
    ["items", "持ち物"],
    ["memo", "メモ"],
  ];

  return (
    <div className="pb-10">
      <button
        type="button"
        onClick={onBack}
        className="mb-3 rounded-full border border-[var(--border)] bg-[var(--surface)] px-4 py-1 text-sm"
      >
        ← 一覧へ戻る
      </button>

      <div className="overflow-hidden rounded-[var(--radius)] border border-[var(--border)] bg-[var(--surface)]">
        <Thumb sheet={sheet} size="detail" />
        <div className="p-4">
          <div className="flex flex-wrap items-center gap-2">
            <h2 className="font-display text-2xl font-bold">{sheet.name}</h2>
            {sheet.lost && (
              <span className="rounded bg-red-900 px-2 py-0.5 text-xs font-bold text-red-100">
                ロスト
              </span>
            )}
            <span
              className="rounded px-2 py-0.5 text-xs font-bold text-white"
              style={{ background: SOURCE_COLOR[sheet.source] }}
            >
              {SOURCE_LABEL[sheet.source]}
              {sheet.edition ? ` ${sheet.edition}` : ""}
            </span>
            <span className="rounded border border-[var(--border)] px-2 py-0.5 text-xs">
              {sheet.ownerType === "self" ? "自分" : "他人"}
            </span>
          </div>
          <p className="mt-1 text-[var(--dim)]">
            {[sheet.occupation, sheet.age != null && `${sheet.age}歳`, sheet.gender]
              .filter(Boolean)
              .join("　")}
          </p>
          <div className="mt-3 flex flex-wrap gap-2">
            <a
              href={sheet.sourceUrl}
              target="_blank"
              rel="noreferrer"
              className="inline-flex min-h-9 items-center rounded-full border border-[var(--border)] px-4 text-sm"
            >
              元のキャラシを開く
            </a>
            <button
                type="button"
                onClick={() => reimport.mutate()}
                disabled={reimport.isPending}
                className="rounded-full border border-[var(--border)] px-4 text-sm disabled:opacity-50"
              >
                {reimport.isPending ? "読み込み中…" : "再読み込み（成長反映）"}
            </button>
          </div>
          {notice && (
            <p role="status" className="mt-2 text-sm text-[var(--accent)]">
              {notice}
            </p>
          )}

          {sheet.data.profile.length > 0 && (
            <dl className="mt-4 space-y-1 text-sm">
              {sheet.data.profile.map((p) => (
                <div key={p.label} className="flex gap-2">
                  <dt className="shrink-0 font-bold text-[var(--dim)]">{p.label}</dt>
                  <dd className="whitespace-pre-wrap">{p.value}</dd>
                </div>
              ))}
            </dl>
          )}

          <h3 className="font-display mt-5 text-lg font-bold">能力値</h3>
          <div className="mt-2 grid grid-cols-4 gap-2 text-center">
            {sheet.data.abilities.map((a) => (
              <div
                key={a.label}
                className="rounded-lg bg-[var(--surface2)] py-2"
              >
                <div className="text-xs text-[var(--dim)]">{a.label}</div>
                <div className="text-lg font-bold">{a.value ?? "-"}</div>
              </div>
            ))}
          </div>
          {sheet.data.derived.length > 0 && (
            <div className="mt-2 flex flex-wrap gap-2 text-sm">
              {sheet.data.derived.map((d) => (
                <span
                  key={d.label}
                  className="rounded-full border border-[var(--border)] px-3 py-1"
                >
                  {d.label} <b>{d.value}</b>
                </span>
              ))}
            </div>
          )}

          <div className="mt-5 flex items-center gap-3">
            <h3 className="font-display text-lg font-bold">技能</h3>
            <button
              type="button"
              onClick={() => setShowAllSkills((v) => !v)}
              className="rounded-full border border-[var(--border)] px-3 text-xs"
            >
              {showAllSkills ? "習得技能だけ" : "全技能を表示"}
            </button>
          </div>
          <div className="mt-2 grid grid-cols-2 gap-x-4 gap-y-1 text-sm sm:grid-cols-3">
            {skillsToShow.map((s) => (
              <div key={s.name} className="flex justify-between gap-2">
                <span className="truncate">{s.name}</span>
                <b>{s.value ?? "-"}%</b>
              </div>
            ))}
            {skillsToShow.length === 0 && (
              <p className="text-[var(--dim)]">技能データがありません</p>
            )}
          </div>

          {sheet.data.weapons.length > 0 && (
            <>
              <h3 className="font-display mt-5 text-lg font-bold">武器</h3>
              <ul className="mt-1 space-y-1 text-sm">
                {sheet.data.weapons.map((w, i) => (
                  <li key={`${w.name}-${i}`}>
                    {w.name}
                    {w.value && `　成功率${w.value}`}
                    {w.damage && `　ダメージ${w.damage}`}
                    {w.detail && `　${w.detail}`}
                  </li>
                ))}
              </ul>
            </>
          )}

          {sheet.data.items.length > 0 && (
            <>
              <h3 className="font-display mt-5 text-lg font-bold">持ち物</h3>
              <ul className="mt-1 space-y-1 text-sm">
                {sheet.data.items.map((it, i) => (
                  <li key={`${it.name}-${i}`}>
                    {it.name}
                    {it.count && ` ×${it.count}`}
                    {it.detail && `（${it.detail}）`}
                  </li>
                ))}
              </ul>
            </>
          )}

          {sheet.data.memo.trim() && (
            <>
              <h3 className="font-display mt-5 text-lg font-bold">メモ</h3>
              <p className="mt-1 whitespace-pre-wrap text-sm">{sheet.data.memo}</p>
            </>
          )}
        </div>
      </div>

      {/* 出力 */}
      <section className="mt-4 rounded-[var(--radius)] border border-[var(--border)] bg-[var(--surface)] p-4">
        <h3 className="font-display text-lg font-bold">テキスト出力</h3>
        <div className="mt-2 flex flex-wrap gap-x-4 gap-y-2">
          {partLabels.map(([key, label]) => (
            <label key={key} className="flex min-h-9 items-center gap-2 text-sm">
              <input
                type="checkbox"
                checked={parts[key]}
                onChange={(e) =>
                  setParts((p) => ({ ...p, [key]: e.target.checked }))
                }
                className="h-5 w-5"
              />
              {label}
            </label>
          ))}
        </div>
        <div className="mt-3 flex flex-wrap items-center gap-2">
          <span className="text-sm text-[var(--dim)]">
            チャパレ・駒に含める技能:
          </span>
          <Chip
            label="チャパレと駒に習得技能だけ含める"
            active={skillScope === "learned"}
            onClick={() => changeSkillScope("learned")}
          >
            習得技能だけ
          </Chip>
          <Chip
            label="チャパレと駒にすべての技能を含める"
            active={skillScope === "all"}
            onClick={() => changeSkillScope("all")}
          >
            すべての技能
          </Chip>
        </div>
        <div className="mt-3 flex flex-wrap gap-2">
          <button
            type="button"
            onClick={() => runOutput("text")}
            className="rounded-full bg-[var(--accent)] px-5 font-bold text-[var(--on-accent)]"
          >
            出力
          </button>
          <button
            type="button"
            onClick={() => runOutput("palette")}
            className="rounded-full border border-[var(--border)] px-5"
          >
            チャパレ出力
          </button>
          <button
            type="button"
            onClick={() => runOutput("pawn")}
            className="rounded-full border border-[var(--border)] px-5"
          >
            ココフォリア駒出力
          </button>
        </div>
        {output && (
          <>
            <label htmlFor="export-output" className="mt-3 block text-sm text-[var(--dim)]">
              {outputKind === "text"
                ? "このままコピーできます"
                : outputKind === "palette"
                  ? `ココフォリアのチャットパレットに貼れます（${skillScope === "all" ? "すべての技能" : "習得技能だけ"}）`
                  : `コピーしてココフォリアの部屋で貼り付け（右クリック→貼り付け／${skillScope === "all" ? "すべての技能" : "習得技能だけ"}）`}
            </label>
            <textarea
              id="export-output"
              readOnly
              value={output}
              rows={10}
              className="mt-1 w-full rounded-lg border border-[var(--border)] bg-[var(--bg)] p-3 text-sm"
              onFocus={(e) => e.target.select()}
            />
            <button
              type="button"
              onClick={async () =>
                setNotice(
                  (await copyText(output)) ? "コピーしました" : "コピーできませんでした（長押しで選択してください）",
                )
              }
              className="mt-2 rounded-full bg-[var(--accent)] px-5 font-bold text-[var(--on-accent)]"
            >
              コピー
            </button>
          </>
        )}
      </section>

      {/* 分類の編集・完全削除 */}
      <section className="mt-4 rounded-[var(--radius)] border border-[var(--border)] bg-[var(--surface)] p-4">
        <h3 className="font-display text-lg font-bold">分類の編集</h3>
        <div className="mt-3 flex flex-wrap items-center gap-2">
          <Chip
            label="自分に分類"
            active={sheet.ownerType === "self"}
            onClick={() => meta.mutate({ id: sheet.id, ownerType: "self" })}
          >
            自分
          </Chip>
          <Chip
            label="他人に分類"
            active={sheet.ownerType === "other"}
            onClick={() => meta.mutate({ id: sheet.id, ownerType: "other" })}
          >
            他人
          </Chip>
          <label className="ml-2 flex min-h-9 items-center gap-2 text-sm">
            <input
              type="checkbox"
              checked={sheet.lost}
              onChange={(e) => meta.mutate({ id: sheet.id, lost: e.target.checked })}
              className="h-5 w-5"
            />
            ロスト
          </label>
        </div>
        <div className="mt-3 flex flex-wrap items-end gap-3">
          <div>
            <label htmlFor="edit-gender" className="block text-xs text-[var(--dim)]">
              性別
            </label>
            <input
              {...FIELDS.updateSheetMeta.gender}
              id="edit-gender"
              value={genderInput}
              onChange={(e) => setGenderInput(e.target.value)}
              className="w-28 rounded-lg border border-[var(--border)] bg-[var(--bg)] px-3"
              placeholder="男 / 女 など"
            />
          </div>
          <div>
            <label htmlFor="edit-age" className="block text-xs text-[var(--dim)]">
              年齢
            </label>
            <input
              {...FIELDS.updateSheetMeta.age}
              id="edit-age"
              value={ageInput}
              onChange={(e) => setAgeInput(e.target.value.replace(/[^0-9]/g, ""))}
              inputMode="numeric"
              className="w-24 rounded-lg border border-[var(--border)] bg-[var(--bg)] px-3"
              placeholder="28"
            />
          </div>
          <button
            type="button"
            onClick={() =>
              meta.mutate({
                id: sheet.id,
                gender: genderInput.trim(),
                age: ageInput ? Number(ageInput) : null,
              })
            }
            className="rounded-full border border-[var(--border)] px-5"
          >
            保存
          </button>
        </div>

        <div className="mt-6 border-t border-[var(--border)] pt-4">
          {!confirmDelete ? (
            <button
              type="button"
              onClick={() => setConfirmDelete(true)}
              className="rounded-full border border-red-800 px-5 text-red-500"
            >
              このキャラシを完全削除
            </button>
          ) : (
            <div className="flex flex-wrap items-center gap-2">
              <p className="text-sm">
                サーバーから完全に消します。元に戻せません。いいですか？
              </p>
              <button
                type="button"
                onClick={() => del.mutate()}
                disabled={del.isPending}
                className="rounded-full bg-red-800 px-5 font-bold text-white disabled:opacity-50"
              >
                完全削除する
              </button>
              <button
                type="button"
                onClick={() => setConfirmDelete(false)}
                className="rounded-full border border-[var(--border)] px-5"
              >
                やめる
              </button>
            </div>
          )}
        </div>
      </section>
    </div>
  );
}

// ---------- 一覧 ----------
export function App() {
  const queryClient = useQueryClient();
  const sheetsQuery = useQuery({
    queryKey: ["sheets"],
    queryFn: () => api.listSheets({}),
  });
  const sheets = sheetsQuery.data?.sheets ?? [];

  const [urlInput, setUrlInput] = useState("");
  const [ownerType, setOwnerType] = useState<"self" | "other">("self");
  const [messages, setMessages] = useState<string[]>([]);
  const [importing, setImporting] = useState(false);
  const [selectedId, setSelectedId] = useState<number | null>(null);

  const [search, setSearch] = useState("");
  const [fOwner, setFOwner] = useState<"all" | "self" | "other">("all");
  const [fGender, setFGender] = useState<"all" | "male" | "female" | "other">(
    "all",
  );
  const [fAge, setFAge] = useState("all");
  const [fLost, setFLost] = useState<"all" | "lost" | "alive">("all");
  const [fSource, setFSource] = useState<"all" | Sheet["source"]>("all");
  const [sort, setSort] = useState<SortKey>(() => {
    const saved = localStorage.getItem("charasheet-sort");
    return SORT_OPTIONS.some((o) => o.value === saved)
      ? (saved as SortKey)
      : "kana-asc";
  });
  useEffect(() => {
    localStorage.setItem("charasheet-sort", sort);
  }, [sort]);
  const [refreshing, setRefreshing] = useState(false);
  const needsMeta = sheets.some(
    (s) =>
      (s.source === "iachara" || s.source === "charash" || s.source === "nakotas") &&
      (!s.sourceUpdatedAt ||
        (s.source === "iachara" && !s.sourceCreatedAt) ||
        !s.readingKanaChecked),
  );
  const doRefreshDates = async () => {
    setRefreshing(true);
    try {
      const r = await api.refreshSheetDates({});
      setMessages([
        `作成日・更新日・読み仮名を${r.updatedCount}件取得しました` +
          (r.failedUrls.length ? `（失敗${r.failedUrls.length}件）` : ""),
      ]);
      queryClient.invalidateQueries({ queryKey: ["sheets"] });
    } catch {
      setMessages(["作成日・更新日・読み仮名の取得に失敗しました"]);
    }
    setRefreshing(false);
  };

  const filtered = useMemo(
    () =>
      sortSheets(sheets.filter((s) => {
        if (fOwner !== "all" && s.ownerType !== fOwner) return false;
        if (fGender !== "all" && genderGroup(s.gender) !== fGender) return false;
        if (fAge !== "all" && ageGroup(s.age) !== fAge) return false;
        if (fLost === "lost" && !s.lost) return false;
        if (fLost === "alive" && s.lost) return false;
        if (fSource !== "all" && s.source !== fSource) return false;
        if (
          search.trim() &&
          !`${s.name} ${s.occupation}`.includes(search.trim())
        )
          return false;
        return true;
      }), sort),
    [sheets, fOwner, fGender, fAge, fLost, fSource, search, sort],
  );

  const selected = sheets.find((s) => s.id === selectedId) ?? null;

  const doImport = async (urls: string[]) => {
    const list = urls.map((u) => u.trim()).filter(Boolean);
    if (!list.length) {
      setMessages(["閲覧URLを貼ってください"]);
      return;
    }
    setImporting(true);
    const results: string[] = [];
    for (const url of list) {
      try {
        const r = await api.importSheet({ url, ownerType });
        results.push(r.message);
      } catch {
        results.push(`読み込みに失敗しました: ${url}`);
      }
    }
    setMessages(results);
    setImporting(false);
    queryClient.invalidateQueries({ queryKey: ["sheets"] });
  };

  return (
    <div className="min-h-screen bg-[var(--bg)] text-[var(--text)]">
      <SafeAreaTopScrim backgroundColor="var(--bg)" />
      <main className="mx-auto max-w-5xl px-4 pb-10">
        {selected ? (
          <div className="pt-4">
            <Detail
              key={selected.id}
              sheet={selected}
              onBack={() => setSelectedId(null)}
            />
          </div>
        ) : (
          <>
            <section className="pt-5">
              <h1 className="font-display text-2xl font-bold">
                キャラシを控えておく
              </h1>
              <p className="mt-1 text-sm text-[var(--dim)]">
                いあきゃら／キャラクター保管所／キャラエノ／キャラッシュ／ナコタスの閲覧URLを貼ると、内容をここに保存します。元のサイトが落ちていても確認できます。
              </p>
              <label htmlFor="import-url" className="mt-4 block text-sm font-bold">
                閲覧URL（複数行でまとめて読み込み可）
              </label>
              <textarea
                id="import-url"
                value={urlInput}
                onChange={(e) => setUrlInput(e.target.value)}
                rows={2}
                placeholder="https://iachara.com/view/12345678"
                className="mt-1 w-full rounded-lg border border-[var(--border)] bg-[var(--surface)] p-3 text-sm"
              />
              <div className="mt-2 flex flex-wrap items-center gap-2">
                <span className="text-sm text-[var(--dim)]">分類:</span>
                <Chip
                  label="分類を自分にする"
                  active={ownerType === "self"}
                  onClick={() => setOwnerType("self")}
                >
                  自分
                </Chip>
                <Chip
                  label="分類を他人にする"
                  active={ownerType === "other"}
                  onClick={() => setOwnerType("other")}
                >
                  他人
                </Chip>
                <button
                  type="button"
                  onClick={() => doImport(urlInput.split("\n"))}
                  disabled={importing}
                  className="ml-auto rounded-full bg-[var(--accent)] px-6 font-bold text-[var(--on-accent)] disabled:opacity-50"
                >
                  {importing ? "読み込み中…" : "読み込む"}
                </button>
              </div>
              <p className="mt-2 text-xs leading-relaxed text-[var(--dim)]">
                ※他人のキャラシ読み込みについては、KP時にPLのキャラシをローカルで確認することを目的としています。卓が終了したら削除しましょう。悪意を持った使用はお控えください。
              </p>
              {messages.length > 0 && (
                <ul role="status" className="mt-2 space-y-1 text-sm">
                  {messages.map((m, i) => (
                    <li key={i}>{m}</li>
                  ))}
                </ul>
              )}
            </section>

            <section className="mt-4" aria-label="絞り込み">
              <div className="flex gap-2">
                <input
                  aria-label="名前・職業で検索"
                  value={search}
                  onChange={(e) => setSearch(e.target.value)}
                  placeholder="名前・職業で検索"
                  className="min-w-0 flex-1 rounded-full border border-[var(--border)] bg-[var(--surface)] px-4 text-sm"
                />
                {(search.trim() ||
                  fOwner !== "all" ||
                  fGender !== "all" ||
                  fAge !== "all" ||
                  fLost !== "all" ||
                  fSource !== "all") && (
                  <button
                    type="button"
                    aria-label="絞り込みをクリア"
                    onClick={() => {
                      setSearch("");
                      setFOwner("all");
                      setFGender("all");
                      setFAge("all");
                      setFLost("all");
                      setFSource("all");
                    }}
                    className="shrink-0 rounded-full border border-[var(--border)] bg-[var(--surface)] px-3 text-sm"
                  >
                    クリア
                  </button>
                )}
              </div>
              <div className="mt-2 grid grid-cols-2 gap-2 sm:grid-cols-3 lg:grid-cols-5">
                <select
                  aria-label="分類で絞り込み"
                  value={fOwner}
                  onChange={(e) =>
                    setFOwner(e.target.value as "all" | "self" | "other")
                  }
                  className="min-w-0 rounded-lg border border-[var(--border)] bg-[var(--surface)] px-2 text-sm"
                >
                  <option value="all">分類：すべて</option>
                  <option value="self">自分</option>
                  <option value="other">他人</option>
                </select>
                <select
                  aria-label="性別で絞り込み"
                  value={fGender}
                  onChange={(e) =>
                    setFGender(
                      e.target.value as "all" | "male" | "female" | "other",
                    )
                  }
                  className="min-w-0 rounded-lg border border-[var(--border)] bg-[var(--surface)] px-2 text-sm"
                >
                  <option value="all">性別：すべて</option>
                  <option value="male">男</option>
                  <option value="female">女</option>
                  <option value="other">その他</option>
                </select>
                <select
                  aria-label="年代で絞り込み"
                  value={fAge}
                  onChange={(e) => setFAge(e.target.value)}
                  className="min-w-0 rounded-lg border border-[var(--border)] bg-[var(--surface)] px-2 text-sm"
                >
                  <option value="all">年代：すべて</option>
                  <option value="10代">10代</option>
                  <option value="20代">20代</option>
                  <option value="30代">30代</option>
                  <option value="その他">その他</option>
                </select>
                <select
                  aria-label="ロスト有無で絞り込み"
                  value={fLost}
                  onChange={(e) =>
                    setFLost(e.target.value as "all" | "lost" | "alive")
                  }
                  className="min-w-0 rounded-lg border border-[var(--border)] bg-[var(--surface)] px-2 text-sm"
                >
                  <option value="all">ロスト：すべて</option>
                  <option value="lost">ロストのみ</option>
                  <option value="alive">ロスト以外</option>
                </select>
                <select
                  aria-label="サイトで絞り込み"
                  value={fSource}
                  onChange={(e) =>
                    setFSource(e.target.value as "all" | Sheet["source"])
                  }
                  className="col-span-2 min-w-0 rounded-lg border border-[var(--border)] bg-[var(--surface)] px-2 text-sm sm:col-span-1"
                >
                  <option value="all">サイト：すべて</option>
                  {(Object.keys(SOURCE_LABEL) as Sheet["source"][]).map(
                    (s) => (
                      <option key={s} value={s}>
                        {SOURCE_LABEL[s]}
                      </option>
                    ),
                  )}
                </select>
              </div>
            </section>

            <div className="mt-2 flex flex-wrap items-center gap-2">
              <label htmlFor="sort" className="text-sm text-[var(--dim)]">
                並び替え
              </label>
              <select
                id="sort"
                aria-label="並び替え"
                value={sort}
                onChange={(e) => setSort(e.target.value as SortKey)}
                className="rounded-lg border border-[var(--border)] bg-[var(--surface)] px-2 text-sm"
              >
                {SORT_OPTIONS.map((o) => (
                  <option key={o.value} value={o.value}>
                    {o.label}
                  </option>
                ))}
              </select>
              {needsMeta && (
                <button
                  type="button"
                  onClick={doRefreshDates}
                  disabled={refreshing}
                  className="rounded-full border border-[var(--border)] bg-[var(--surface)] px-3 text-sm disabled:opacity-50"
                >
                  {refreshing ? "取得中…" : "作成日・更新日・読み仮名を取得"}
                </button>
              )}
              <span className="text-xs text-[var(--dim)]">
                50音順は読み仮名（いあきゃら・キャラッシュ・ナコタス）がある場合は読みで並びます
              </span>
            </div>

            <section className="mt-3" aria-label="キャラシ一覧">
              {sheetsQuery.isPending ? (
                <p className="text-[var(--dim)]">読み込み中…</p>
              ) : sheets.length === 0 ? (
                <div className="rounded-[var(--radius)] border border-dashed border-[var(--border)] p-6 text-center">
                  <p className="font-display text-lg font-bold">
                    まだキャラシがありません
                  </p>
                  <p className="mt-1 text-sm text-[var(--dim)]">
                    上の欄に閲覧URLを貼って読み込んでください。下のサンプルでも試せます。
                  </p>
                </div>
              ) : filtered.length === 0 ? (
                <p className="text-[var(--dim)]">
                  絞り込みに合うキャラシがありません（全{sheets.length}件）
                </p>
              ) : (
                <>
                  <p className="mb-2 text-sm text-[var(--dim)]">
                    {filtered.length}件 / 全{sheets.length}件
                  </p>
                  <div className="grid grid-cols-2 gap-3 sm:grid-cols-3 lg:grid-cols-4">
                    {filtered.map((s) => (
                      <button
                        key={s.id}
                        type="button"
                        onClick={() => setSelectedId(s.id)}
                        aria-label={`${s.name}の詳細を開く`}
                        className="overflow-hidden rounded-[var(--radius)] border border-[var(--border)] bg-[var(--surface)] text-left"
                      >
                        <Thumb sheet={s} size="card" />
                        <div className="p-3">
                          <div className="flex items-center gap-1">
                            <span className="truncate font-display font-bold">
                              {s.name}
                            </span>
                            {s.lost && (
                              <span className="shrink-0 rounded bg-red-900 px-1.5 py-0.5 text-[10px] font-bold text-red-100">
                                ロスト
                              </span>
                            )}
                          </div>
                          {s.readingKana && (
                            <p className="truncate text-xs text-[var(--dim)]">
                              {s.readingKana}
                            </p>
                          )}
                          <p className="truncate text-xs text-[var(--dim)]">
                            {[s.occupation, s.age != null && `${s.age}歳`, s.gender]
                              .filter(Boolean)
                              .join("　") || "　"}
                          </p>
                          <p className="mt-1 flex items-center gap-1 text-xs">
                            <span
                              className="rounded px-1.5 py-0.5 font-bold text-white"
                              style={{ background: SOURCE_COLOR[s.source] }}
                            >
                              {SOURCE_LABEL[s.source]}
                            </span>
                            <span className="text-[var(--dim)]">
                              {s.ownerType === "self" ? "自分" : "他人"}
                              {s.edition ? `・${s.edition}` : ""}
                            </span>
                          </p>
                          {(sort.startsWith("created") && s.sourceCreatedAt) ||
                          (sort.startsWith("updated") && s.sourceUpdatedAt) ? (
                            <p className="mt-0.5 text-xs text-[var(--dim)]">
                              {sort.startsWith("created")
                                ? `作成 ${fmtDate(s.sourceCreatedAt)}`
                                : `更新 ${fmtDate(s.sourceUpdatedAt)}`}
                            </p>
                          ) : null}
                        </div>
                      </button>
                    ))}
                  </div>
                </>
              )}
            </section>

            <section className="mt-8 rounded-[var(--radius)] border border-[var(--border)] bg-[var(--surface)] p-4">
              <h2 className="font-display text-lg font-bold">サンプルURL</h2>
              <p className="mt-1 text-sm text-[var(--dim)]">
                各サイトの見た目確認用に作った自作サンプルです。リンクを開くか、「試しに読み込む」でこのツールに取り込めます。
              </p>
              <ul className="mt-3 space-y-3">
                {SAMPLES.map((sample) => (
                  <li key={sample.url} className="text-sm">
                    <div className="flex flex-wrap items-center gap-2">
                      <b>{sample.label}</b>
                      <span className="text-[var(--dim)]">{sample.note}</span>
                      <button
                          type="button"
                          onClick={() => doImport([sample.url])}
                          disabled={importing}
                          className="rounded-full border border-[var(--border)] px-3 text-xs disabled:opacity-50"
                        >
                          試しに読み込む
                      </button>
                    </div>
                    <a
                      href={sample.url}
                      target="_blank"
                      rel="noreferrer"
                      className="break-all text-[var(--accent)] underline"
                    >
                      {sample.url}
                    </a>
                  </li>
                ))}
              </ul>
            </section>
          </>
        )}
      </main>
    </div>
  );
}
```

### `server/src/schema.ts`

```ts
import { integer, sqliteTable, text } from "drizzle-orm/sqlite-core";

export const sheets = sqliteTable("sheets", {
  id: integer("id").primaryKey({ autoIncrement: true }),
  source: text("source", {
    enum: ["iachara", "hokanjo", "charaeno", "charash", "nakotas"],
  }).notNull(),
  sourceUrl: text("source_url").notNull().unique(),
  ownerType: text("owner_type", { enum: ["self", "other"] })
    .notNull()
    .default("self"),
  name: text("name").notNull(),
  occupation: text("occupation").notNull().default(""),
  age: integer("age"),
  gender: text("gender").notNull().default(""),
  lost: integer("lost").notNull().default(0),
  edition: text("edition").notNull().default(""),
  imageUrl: text("image_url"),
  color: text("color"),
  readingKana: text("reading_kana"),
  readingKanaChecked: integer("reading_kana_checked").notNull().default(0),
  sourceCreatedAt: integer("source_created_at", { mode: "timestamp_ms" }),
  sourceUpdatedAt: integer("source_updated_at", { mode: "timestamp_ms" }),
  dataJson: text("data_json").notNull(),
  rawText: text("raw_text").notNull().default(""),
  importedAt: integer("imported_at", { mode: "timestamp_ms" })
    .notNull()
    .$defaultFn(() => new Date()),
  updatedAt: integer("updated_at", { mode: "timestamp_ms" })
    .notNull()
    .$defaultFn(() => new Date()),
});
```

### `server/src/actions.ts`

```ts
// キャラシバックアップ: 5サービスの閲覧URLからキャラシを読み込んで保存する。
// いあきゃら / キャラクター保管所 / キャラエノ(Charaeno) / キャラッシュ(CHARASH) / ナコタス
import { defineAction, z, type ActionsModule } from "@hatch/space-sdk";
import { desc, eq } from "drizzle-orm";
import * as schema from "./schema";

// ---------- 正規化データ ----------
const skillSchema = z.object({
  name: z.string(),
  value: z.number().nullable(),
  base: z.number().nullable(),
  learned: z.boolean(),
});
const sheetDataSchema = z.object({
  profile: z.array(z.object({ label: z.string(), value: z.string() })),
  abilities: z.array(
    z.object({ label: z.string(), value: z.number().nullable() }),
  ),
  derived: z.array(z.object({ label: z.string(), value: z.string() })),
  skills: z.array(skillSchema),
  weapons: z.array(
    z.object({
      name: z.string(),
      value: z.string(),
      damage: z.string(),
      detail: z.string(),
    }),
  ),
  items: z.array(
    z.object({ name: z.string(), count: z.string(), detail: z.string() }),
  ),
  memo: z.string(),
});
type SheetData = z.infer<typeof sheetDataSchema>;
type Skill = z.infer<typeof skillSchema>;

const sheetSchema = z.object({
  id: z.number(),
  source: z.enum(["iachara", "hokanjo", "charaeno", "charash", "nakotas"]),
  sourceUrl: z.string(),
  ownerType: z.enum(["self", "other"]),
  name: z.string(),
  occupation: z.string(),
  age: z.number().nullable(),
  gender: z.string(),
  lost: z.boolean(),
  edition: z.string(),
  imageUrl: z.string().nullable(),
  color: z.string().nullable(),
  readingKana: z.string().nullable(),
  readingKanaChecked: z.boolean(),
  sourceCreatedAt: z.string().nullable(),
  sourceUpdatedAt: z.string().nullable(),
  importedAt: z.string(),
  data: sheetDataSchema,
  updatedAt: z.string(),
});
type SheetRow = typeof schema.sheets.$inferSelect;

function toSheet(row: SheetRow): z.infer<typeof sheetSchema> {
  let data: SheetData;
  try {
    data = sheetDataSchema.parse(JSON.parse(row.dataJson));
  } catch {
    data = emptyData();
  }
  // ナコタスのクイックスタートは7版系。旧データの版表記と派生値を読み替え、
  // 初期値の技能補完も既存シートにそのまま効くよう読み込み時に行う
  const edition = row.edition === "quickstart" ? "7版" : row.edition;
  if (row.edition === "quickstart") {
    const ab: Record<string, number | null> = {};
    for (const a of data.abilities) ab[a.label] = a.value;
    const san = num(
      data.derived.find((d) => d.label === "SAN")?.value.match(/\d+/)?.[0],
    );
    const mythos =
      data.skills.find((s) => s.name.startsWith("クトゥルフ神話"))?.value ??
      null;
    data = { ...data, derived: derived7(ab, san, mythos, null) };
  }
  data = fillInitialSkills(data, edition);
  return {
    id: row.id,
    source: row.source,
    sourceUrl: row.sourceUrl,
    ownerType: row.ownerType,
    name: row.name,
    occupation: row.occupation,
    age: row.age,
    gender: row.gender,
    lost: row.lost === 1,
    edition,
    imageUrl: row.imageUrl,
    color: row.color,
    readingKana: row.readingKana,
    readingKanaChecked: row.readingKanaChecked === 1,
    sourceCreatedAt: row.sourceCreatedAt?.toISOString() ?? null,
    sourceUpdatedAt: row.sourceUpdatedAt?.toISOString() ?? null,
    importedAt: row.importedAt.toISOString(),
    data,
    updatedAt: row.updatedAt.toISOString(),
  };
}

function emptyData(): SheetData {
  return {
    profile: [],
    abilities: [],
    derived: [],
    skills: [],
    weapons: [],
    items: [],
    memo: "",
  };
}

interface Parsed {
  source: SheetRow["source"];
  sourceUrl: string;
  name: string;
  occupation: string;
  age: number | null;
  gender: string;
  lost: boolean;
  edition: string;
  imageUrl: string | null;
  color: string | null;
  readingKana: string | null;
  // 読み仮名が無いことを確認済みか（ナコタス等で取得ボタンを残さないため）
  readingKanaChecked: boolean;
  sourceCreatedAt: Date | null;
  sourceUpdatedAt: Date | null;
  data: SheetData;
  rawText: string;
}

// ---------- 共通ヘルパー ----------
const UA =
  "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0 Safari/537.36";

async function fetchText(url: string): Promise<{ status: number; text: string }> {
  const res = await fetch(url, {
    headers: { "user-agent": UA, "accept-language": "ja" },
    signal: AbortSignal.timeout(25000),
  });
  return { status: res.status, text: await res.text() };
}

function num(v: unknown): number | null {
  if (typeof v === "number" && Number.isFinite(v)) return v;
  if (typeof v === "string" && v.trim() !== "") {
    const n = Number(v.replace(/[^0-9.\-]/g, ""));
    return Number.isFinite(n) ? n : null;
  }
  return null;
}
function str(v: unknown): string {
  return typeof v === "string" ? v : v == null ? "" : String(v);
}
function obj(v: unknown): Record<string, unknown> {
  return v && typeof v === "object" && !Array.isArray(v)
    ? (v as Record<string, unknown>)
    : {};
}
function arr(v: unknown): unknown[] {
  return Array.isArray(v) ? v : [];
}
function parseDateValue(v: unknown): Date | null {
  if (typeof v === "number" && v > 0) {
    const d = new Date(v < 1e12 ? v * 1000 : v);
    return Number.isNaN(d.getTime()) ? null : d;
  }
  if (typeof v !== "string" || !v.trim()) return null;
  const s = v.trim().replace(/\//g, "-").replace(" ", "T");
  const d = new Date(/T/.test(s) && !/[zZ]|[+-]\d{2}:?\d{2}$/.test(s) ? `${s}+09:00` : s);
  return Number.isNaN(d.getTime()) ? null : d;
}
/** オブジェクト群からキー名パターンに合う日付を探す */
function findDate(objs: Record<string, unknown>[], re: RegExp): Date | null {
  for (const o of objs)
    for (const [k, v] of Object.entries(o))
      if (re.test(k)) { const d = parseDateValue(v); if (d) return d; }
  return null;
}
const CREATED_RE = /creat|作成/i;
const UPDATED_RE = /updat|modified|更新/i;

function parseAge(v: unknown): number | null {
  const n = num(v);
  return n != null && n >= 0 && n <= 999 ? Math.floor(n) : null;
}
function decodeEntities(s: string): string {
  return s
    .replace(/&amp;/g, "&")
    .replace(/&lt;/g, "<")
    .replace(/&gt;/g, ">")
    .replace(/&quot;/g, '"')
    .replace(/&#39;/g, "'")
    .replace(/&nbsp;/g, " ");
}
function ogContent(html: string, prop: string): string | null {
  const m =
    html.match(
      new RegExp(`property="og:${prop}"[^>]*content="([^"]*)"`),
    ) ??
    html.match(new RegExp(`content="([^"]*)"[^>]*property="og:${prop}"`));
  return m?.[1] ? decodeEntities(m[1]) : null;
}
function visibleText(html: string): string {
  return decodeEntities(
    html
      .replace(/<script[\s\S]*?<\/script>/gi, " ")
      .replace(/<style[\s\S]*?<\/style>/gi, " ")
      .replace(/<br\s*\/?>/gi, "\n")
      .replace(/<\/(p|div|tr|li|h[1-6]|section|article)>/gi, "\n")
      .replace(/<[^>]+>/g, " "),
  )
    .split("\n")
    .map((l) => l.replace(/[ \t　]+/g, " ").trim())
    .filter(Boolean)
    .join("\n");
}

/** 6版の派生値 */
function derived6(
  ab: Record<string, number | null>,
  san: number | null,
  mythos: number | null,
  dbOverride?: string,
): { label: string; value: string }[] {
  const g = (k: string) => ab[k] ?? null;
  const hp =
    g("CON") != null && g("SIZ") != null
      ? Math.ceil(((g("CON") as number) + (g("SIZ") as number)) / 2)
      : null;
  const strSiz =
    g("STR") != null && g("SIZ") != null
      ? (g("STR") as number) + (g("SIZ") as number)
      : null;
  const db =
    dbOverride && dbOverride.trim()
      ? dbOverride.trim()
      : strSiz == null
        ? ""
        : strSiz <= 12
          ? "-1D6"
          : strSiz <= 16
            ? "-1D4"
            : strSiz <= 24
              ? "±0"
              : strSiz <= 32
                ? "+1D4"
                : strSiz <= 40
                  ? "+1D6"
                  : `+${Math.ceil((strSiz - 40) / 16) + 1}D6`;
  const out: { label: string; value: string }[] = [];
  if (hp != null) out.push({ label: "HP", value: String(hp) });
  if (g("POW") != null) out.push({ label: "MP", value: String(g("POW")) });
  if (san != null)
    out.push({
      label: "SAN",
      value: `${san} / ${99 - (mythos ?? 0)}`,
    });
  if (g("INT") != null)
    out.push({ label: "アイデア", value: String((g("INT") as number) * 5) });
  if (g("POW") != null)
    out.push({ label: "幸運", value: String((g("POW") as number) * 5) });
  if (g("EDU") != null)
    out.push({
      label: "知識",
      value: String(Math.min(99, (g("EDU") as number) * 5)),
    });
  if (db) out.push({ label: "DB", value: db });
  return out;
}

/** 7版の派生値（能力値は%表記） */
function derived7(
  ab: Record<string, number | null>,
  san: number | null,
  mythos: number | null,
  luck: number | null,
): { label: string; value: string }[] {
  const g = (k: string) => ab[k] ?? null;
  const out: { label: string; value: string }[] = [];
  if (g("CON") != null && g("SIZ") != null)
    out.push({
      label: "HP",
      value: String(
        Math.floor(((g("CON") as number) + (g("SIZ") as number)) / 10),
      ),
    });
  if (g("POW") != null)
    out.push({ label: "MP", value: String(Math.floor((g("POW") as number) / 5)) });
  if (san != null)
    out.push({ label: "SAN", value: `${san} / ${99 - (mythos ?? 0)}` });
  if (luck != null) out.push({ label: "幸運", value: String(luck) });
  return out;
}

const ABILITY_KEYS = ["STR", "CON", "POW", "DEX", "APP", "SIZ", "INT", "EDU"];
function abilityList(
  ab: Record<string, number | null>,
): { label: string; value: number | null }[] {
  return ABILITY_KEYS.map((k) => ({ label: k, value: ab[k] ?? null }));
}

// ---------- 標準技能の初期値補完 ----------
// キャラッシュ/ナコタスは振り分けた技能しかデータに含まないため、
// 「すべての技能」出力に初期値の技能が入らない。版ごとの標準技能リストで
// 不足分を初期値で補う（保管所/キャラエノは全技能入りなのでほぼ変化なし）。
// 初期値が能力値依存のものは "DEX2"（回避・6版）"DEXhalf"（回避・7版）
// "EDU5"（母国語・6版）"EDU"（母国語・7版）で表す。
type SkillBase = number | "DEX2" | "DEXhalf" | "EDU5" | "EDU";
const STANDARD_SKILLS_6: [string, SkillBase][] = [
  ["回避", "DEX2"], ["キック", 25], ["組み付き", 25], ["こぶし（パンチ）", 50],
  ["頭突き", 10], ["投擲", 25], ["マーシャルアーツ", 1], ["拳銃", 20],
  ["サブマシンガン", 15], ["ショットガン", 30], ["マシンガン", 15], ["ライフル", 25],
  ["応急手当", 30], ["鍵開け", 1], ["隠す", 15], ["隠れる", 10],
  ["聞き耳", 25], ["忍び歩き", 10], ["写真術", 10], ["精神分析", 1],
  ["追跡", 10], ["登攀", 40], ["図書館", 25], ["目星", 25],
  ["運転", 20], ["機械修理", 20], ["重機械操作", 1], ["乗馬", 5],
  ["水泳", 25], ["製作", 5], ["操縦", 1], ["跳躍", 25],
  ["電気修理", 10], ["ナビゲート", 10], ["変装", 1],
  ["言いくるめ", 5], ["信用", 15], ["説得", 15], ["値切り", 5],
  ["母国語", "EDU5"], ["ほかの言語", 1],
  ["医学", 5], ["オカルト", 5], ["化学", 1], ["クトゥルフ神話", 0],
  ["芸術", 5], ["経理", 10], ["考古学", 1], ["コンピューター", 1],
  ["心理学", 5], ["人類学", 1], ["生物学", 1], ["地質学", 1],
  ["電子工学", 1], ["天文学", 1], ["博物学", 10], ["物理学", 1],
  ["法律", 5], ["薬学", 1], ["歴史", 20],
];
const STANDARD_SKILLS_7: [string, SkillBase][] = [
  ["威圧", 15], ["言いくるめ", 5], ["医学", 1], ["運転", 20],
  ["応急手当", 30], ["オカルト", 5], ["隠密", 20], ["回避", "DEXhalf"],
  ["科学", 1], ["鍵開け", 1], ["鑑定", 5], ["機械修理", 10],
  ["聞き耳", 20], ["近接戦闘（格闘）", 25], ["クトゥルフ神話", 0],
  ["芸術／製作", 5], ["経理", 5], ["考古学", 1], ["コンピューター", 5],
  ["サバイバル", 10], ["自然", 10], ["射撃（拳銃）", 20],
  ["射撃（ライフル／ショットガン）", 25], ["重機械操作", 1], ["乗馬", 5],
  ["信用", 0], ["心理学", 10], ["人類学", 1], ["水泳", 20],
  ["精神分析", 1], ["説得", 10], ["操縦", 1], ["跳躍", 20],
  ["追跡", 10], ["手さばき", 10], ["電気修理", 10], ["電子工学", 1],
  ["投擲", 20], ["登攀", 20], ["図書館", 20], ["ナビゲート", 10],
  ["変装", 5], ["法律", 5], ["ほかの言語", 1], ["母国語", "EDU"],
  ["魅惑", 15], ["目星", 25], ["歴史", 5],
];

const SKILL_ALIASES: Record<string, string> = {
  "こぶし／パンチ": "こぶし（パンチ）",
  "こぶし/パンチ": "こぶし（パンチ）",
  こぶし: "こぶし（パンチ）",
  組みつき: "組み付き",
  "芸術/製作": "芸術／製作",
  他の言語: "ほかの言語",
  "射撃（ライフル）": "射撃（ライフル／ショットガン）",
  "射撃（ショットガン）": "射撃（ライフル／ショットガン）",
};
function normalizeSkillName(name: string): string {
  const n = name.trim();
  return SKILL_ALIASES[n] ?? n;
}
/** 芸術（点字）→芸術 のように細分化の括弧を落とした名前 */
function skillBaseName(name: string): string {
  return normalizeSkillName(name).replace(/[（(][^）)]*[）)]$/, "").trim();
}

function resolveSkillBase(
  base: SkillBase,
  ab: Record<string, number | null>,
): number | null {
  if (typeof base === "number") return base;
  if (base === "DEX2") return ab.DEX == null ? null : ab.DEX * 2;
  if (base === "DEXhalf") return ab.DEX == null ? null : Math.floor(ab.DEX / 2);
  if (base === "EDU5") return ab.EDU == null ? null : ab.EDU * 5;
  return ab.EDU ?? null;
}

/** 標準技能のうちシートに無いものを初期値で追加する（既存の技能は変えない） */
function fillInitialSkills(data: SheetData, edition: string): SheetData {
  const master =
    edition === "6版"
      ? STANDARD_SKILLS_6
      : edition === "7版"
        ? STANDARD_SKILLS_7
        : null;
  if (!master) return data;
  const ab: Record<string, number | null> = {};
  for (const a of data.abilities) ab[a.label] = a.value;
  const presentExact = new Set<string>();
  const presentBase = new Set<string>();
  const presentGeneric = new Set<string>();
  for (const s of data.skills) {
    if (s.value == null) continue;
    const name = normalizeSkillName(s.name);
    presentExact.add(name);
    presentBase.add(skillBaseName(s.name));
    if (name === skillBaseName(s.name)) presentGeneric.add(name);
  }
  const added: Skill[] = [];
  for (const [name, base] of master) {
    const baseName = skillBaseName(name);
    const subdivided = name !== baseName;
    const present = subdivided
      ? // 近接戦闘（格闘）等: 同名か、細分化なしの同技能（キャラッシュ/ナコタス）があれば足りる
        presentExact.has(name) || presentGeneric.has(baseName)
      : // 芸術（点字）等、細分化された同技能があれば汎用名は足さない
        presentBase.has(baseName);
    if (present) continue;
    const initial = resolveSkillBase(base, ab);
    added.push({ name, value: initial, base: initial, learned: false });
  }
  if (!added.length) return data;
  const addedBase = new Set(added.map((s) => skillBaseName(s.name)));
  // 補完した技能と重なる、値なしのカテゴリ見出し（キャラエノの「近接戦闘」等）は落とす
  const kept = data.skills.filter(
    (s) => !(s.value == null && addedBase.has(skillBaseName(s.name))),
  );
  return { ...data, skills: [...kept, ...added] };
}

/** 標準技能なら初期値を返す（いあきゃらの習得判定用） */
function standardSkillBase(
  name: string,
  edition: string,
  ab: Record<string, number | null>,
): number | null {
  const master =
    edition === "6版"
      ? STANDARD_SKILLS_6
      : edition === "7版"
        ? STANDARD_SKILLS_7
        : null;
  if (!master) return null;
  const normalized = normalizeSkillName(name);
  const baseName = skillBaseName(name);
  const entry =
    master.find(([n]) => n === normalized) ??
    master.find(([n]) => skillBaseName(n) === baseName);
  return entry ? resolveSkillBase(entry[1], ab) : null;
}

// ---------- キャラクター保管所 ----------
async function parseHokanjo(url: URL): Promise<Parsed> {
  let id = url.pathname.match(/^\/(\d+)/)?.[1] ?? null;
  if (!id) {
    // mから始まる長いURL: ページ内の ID: を拾う
    const page = await fetchText(url.toString());
    id = page.text.match(/ID[:：]\s*(\d+)/)?.[1] ?? null;
    if (!id) throw new Error("保管所のキャラシIDが見つかりませんでした");
  }
  const { status, text } = await fetchText(
    `https://charasheet.vampire-blood.net/${id}.txt`,
  );
  if (status !== 200 || !text.includes("キャラクター名"))
    throw new Error(
      "保管所のキャラシを読み込めませんでした（非公開・削除・他システムの可能性）",
    );
  const t = text.replace(/^﻿/, "");
  const field = (label: string) =>
    t.match(new RegExp(`^${label}：(.*)$`, "m"))?.[1]?.trim() ?? "";
  const name = field("キャラクター名") || field("タイトル");
  const ageGender = t.match(/^年齢：\s*(\d*)\s*\/\s*性別：(.*)$/m);
  const data = emptyData();
  const profilePairs: [string, string][] = [
    ["出身", field("出身")],
    ["身長", field("身長")],
    ["体重", field("体重")],
  ];
  const hair = t.match(/^髪の色：(.*)\/\s*瞳の色：(.*)\/\s*肌の色：(.*)$/m);
  if (hair) {
    profilePairs.push(
      ["髪の色", (hair[1] ?? "").trim()],
      ["瞳の色", (hair[2] ?? "").trim()],
      ["肌の色", (hair[3] ?? "").trim()],
    );
  }
  data.profile = profilePairs.filter(([, v]) => v).map(([label, value]) => ({ label, value }));

  const totalRow = t.match(/^=合計=[\s　]*(.*)$/m)?.[1] ?? "";
  const nums = totalRow.match(/-?\d+/g)?.map(Number) ?? [];
  const ab: Record<string, number | null> = {};
  ABILITY_KEYS.forEach((k, i) => (ab[k] = nums[i] ?? null));
  data.abilities = abilityList(ab);

  const skills: Skill[] = [];
  for (const m of t.matchAll(/(●)?\s*《([^》]*)》[\s　]*(\d*)％/g)) {
    const sname = (m[2] ?? "").trim();
    if (!sname || sname.endsWith("()") || sname.endsWith("（）")) continue;
    skills.push({
      name: sname,
      value: m[3] ? Number(m[3]) : null,
      base: null,
      learned: m[1] === "●",
    });
  }
  data.skills = skills;
  const mythos = skills.find((s) => s.name.startsWith("クトゥルフ神話"))?.value ?? null;
  const san = num(t.match(/^SAN：\s*(\d+)/m)?.[1]);
  data.derived = derived6(ab, san, mythos, t.match(/ダメージボーナス：(.*)/)?.[1]);
  const hpTxt = num(t.match(/^HP：\s*(\d+)/m)?.[1]);
  const mpTxt = num(t.match(/^MP：\s*(\d+)/m)?.[1]);
  if (hpTxt != null) {
    const hp = data.derived.find((d) => d.label === "HP");
    if (hp) hp.value = String(hpTxt);
  }
  if (mpTxt != null) {
    const mp = data.derived.find((d) => d.label === "MP");
    if (mp) mp.value = String(mpTxt);
  }

  const section = (from: string, to: string) => {
    const a = t.indexOf(from);
    if (a < 0) return "";
    const b = t.indexOf(to, a + from.length);
    return t.slice(a + from.length, b < 0 ? undefined : b);
  };
  for (const line of section("■戦闘■", "■所持品■").split("\n")) {
    const parts = line.split(/[\s　]+/).filter(Boolean);
    if (parts.length < 3 || parts[0] === "名称" || line.includes("ダメージボーナス"))
      continue;
    data.weapons.push({
      name: parts[0] ?? "",
      value: parts[1] ?? "",
      damage: parts[2] ?? "",
      detail: parts.slice(3).join(" "),
    });
  }
  for (const line of section("■所持品■", "■その他■").split("\n")) {
    const parts = line.split(/[\s　]+/).filter(Boolean);
    if (
      parts.length < 2 ||
      parts[0] === "名称" ||
      /^\d+$/.test(parts[0] ?? "") ||
      line.includes("所持品合計") ||
      line.startsWith("所持金") ||
      line.startsWith("預金")
    )
      continue;
    data.items.push({
      name: parts[0] ?? "",
      count: parts[2] ?? parts[1] ?? "",
      detail: parts.slice(4).join(" "),
    });
  }
  const memoRaw = section("メモ：", "■簡易用■").trim();
  data.memo = memoRaw;
  const money = [field("所持金"), field("預金・借金")].filter(Boolean);
  if (money.length) data.profile.push({ label: "所持金・預金", value: money.join(" / ") });

  return {
    source: "hokanjo",
    sourceUrl: `https://charasheet.vampire-blood.net/${id}`,
    name,
    occupation: field("職業"),
    age: parseAge(ageGender?.[1]),
    gender: (ageGender?.[2] ?? "").trim(),
    lost: false,
    edition: "6版",
    imageUrl: null,
    color: null,
    readingKana: null,
    readingKanaChecked: true,
    sourceCreatedAt: null,
    sourceUpdatedAt: null,
    data,
    rawText: t.slice(0, 60000),
  };
}

// ---------- キャラエノ ----------
async function parseCharaeno(url: URL): Promise<Parsed> {
  const m = url.pathname.match(/^\/(6th|7th)\/([\w-]+)/);
  if (!m) throw new Error("キャラエノのURL形式が分かりませんでした");
  const edition = m[1] === "7th" ? "7版" : "6版";
  const { status, text } = await fetchText(
    `https://charaeno.com/${m[1]}/${m[2]}`,
  );
  const nd = text.match(/id="__NEXT_DATA__"[^>]*>([\s\S]*?)<\/script>/)?.[1];
  if (status !== 200 || !nd)
    throw new Error("キャラエノのキャラシを読み込めませんでした");
  const f = obj(obj(obj(JSON.parse(nd)).props).pageProps).fetchedData as Record<
    string,
    unknown
  >;
  if (!f || !str(f.name)) throw new Error("キャラエノのキャラシが見つかりませんでした");

  const data = emptyData();
  const chars = obj(f.characteristics);
  const ab: Record<string, number | null> = {};
  for (const k of ABILITY_KEYS) {
    const c = obj(chars[k.toLowerCase()]);
    const base = num(c.base);
    ab[k] =
      base == null
        ? null
        : base + (num(c.ageAdjust) ?? 0) + (num(c.addition) ?? 0);
  }
  data.abilities = abilityList(ab);

  const toSkill = (raw: unknown): Skill | null => {
    const s = obj(raw);
    const sname = str(s.name).trim();
    if (!sname) return null;
    const base = num(s.base);
    const points =
      (num(s.occupation) ?? 0) +
      (num(s.interest) ?? 0) +
      (num(s.growth) ?? 0) +
      (num(s.other) ?? 0);
    const sub = arr(s.subdivision)
      .map((x) => str(obj(x).name).trim())
      .filter(Boolean);
    return {
      name: sub.length ? `${sname}（${sub.join("・")}）` : sname,
      value: base == null ? points || null : base + points,
      base,
      learned: points > 0 || s.checked === true,
    };
  };
  const seen = new Set<string>();
  for (const raw of [...arr(f.skills), ...arr(f.melees), ...arr(f.firearms)]) {
    const s = toSkill(raw);
    if (!s || seen.has(s.name)) continue;
    seen.add(s.name);
    data.skills.push(s);
  }
  const mythos =
    data.skills.find((s) => s.name.startsWith("クトゥルフ神話"))?.value ?? null;
  const attr = obj(f.attribute);
  const san = num(attr.san);
  data.derived =
    edition === "7版"
      ? derived7(ab, san, mythos, num(obj(attr.luck).value) ?? num(attr.luck))
      : derived6(ab, san, mythos, str(obj(attr.db).value));

  for (const raw of arr(f.wapons)) {
    const w = obj(raw);
    if (!str(w.name)) continue;
    data.weapons.push({
      name: str(w.name),
      value: str(w.value),
      damage: str(w.damage),
      detail: [str(w.range), str(w.attacks) && `${str(w.attacks)}回`, str(w.ammo)]
        .filter(Boolean)
        .join(" / "),
    });
  }
  for (const raw of arr(f.possessions)) {
    const it = obj(raw);
    if (!str(it.name)) continue;
    data.items.push({
      name: str(it.name),
      count: str(it.count),
      detail: str(it.detail),
    });
  }
  const pd = obj(f.personalData);
  const profilePairs: [string, string][] = [
    ["出身", str(f.birthplace)],
    ["学位", str(f.degree)],
    ["容姿・描写", str(pd.description)],
    ["家族", str(pd.family)],
    ["不定の狂気", str(pd.insanity)],
    ["負傷", str(pd.injuries)],
    ["傷跡", str(pd.scar)],
    ["神話的魔道書", str(f.mythosTomes)],
    ["呪文・アーティファクト", str(f.artifactsAndSpells)],
    ["遭遇した存在・シナリオ履歴", str(f.encounters)],
  ];
  data.profile = profilePairs
    .filter(([, v]) => v.trim())
    .map(([label, value]) => ({ label, value: value.trim() }));
  data.memo = str(f.note);

  return {
    source: "charaeno",
    sourceUrl: `https://charaeno.com/${m[1]}/${m[2]}`,
    name: str(f.name),
    occupation: str(f.occupation),
    age: parseAge(f.age),
    gender: str(f.sex),
    lost: false,
    edition,
    imageUrl: str(f.portraitURL) || ogContent(text, "image"),
    color: null,
    readingKana: null,
    readingKanaChecked: true,
    sourceCreatedAt: null,
    sourceUpdatedAt: null,
    data,
    rawText: JSON.stringify(f).slice(0, 60000),
  };
}

// ---------- キャラッシュ ----------
const CHARASH_SKILLS_6: Record<string, [string, number]> = {
  dodge: ["回避", 0], throw: ["投擲", 25], kick: ["キック", 25],
  grapple: ["組みつき", 25], fist: ["こぶし／パンチ", 50], headbutt: ["頭突き", 10],
  martial_arts: ["マーシャルアーツ", 1], handgun: ["拳銃", 20], smg: ["サブマシンガン", 15],
  shotgun: ["ショットガン", 30], machine_gun: ["マシンガン", 15], rifle: ["ライフル", 25],
  first_aid: ["応急手当", 30], locksmith: ["鍵開け", 1], conceal: ["隠す", 15],
  hide: ["隠れる", 10], listen: ["聞き耳", 25], sneak: ["忍び歩き", 10],
  photography: ["写真術", 10], psychoanalysis: ["精神分析", 1], track: ["追跡", 10],
  climb: ["登攀", 40], library_use: ["図書館", 25], spot_hidden: ["目星", 25],
  drive_auto: ["運転", 20], mechanical_repair: ["機械修理", 20],
  operate_heavy_machinery: ["重機械操作", 1], ride: ["乗馬", 5], swim: ["水泳", 25],
  craft: ["製作", 5], pilot: ["操縦", 1], jump: ["跳躍", 25],
  electrical_repair: ["電気修理", 10], navigate: ["ナビゲート", 10], disguise: ["変装", 1],
  fast_talk: ["言いくるめ", 5], credit_rating: ["信用", 15], persuade: ["説得", 15],
  bargain: ["値切り", 5], language_own: ["母国語", 0], language_other: ["ほかの言語", 1],
  medicine: ["医学", 5], occult: ["オカルト", 5], chemistry: ["化学", 1],
  cthulhu_mythos: ["クトゥルフ神話", 0], art: ["芸術", 5], accounting: ["経理", 10],
  archaeology: ["考古学", 1], computer_use: ["コンピューター", 1], psychology: ["心理学", 5],
  anthropology: ["人類学", 1], biology: ["生物学", 1], geology: ["地質学", 1],
  electronics: ["電子工学", 1], astronomy: ["天文学", 1], natural_history: ["博物学", 10],
  physics: ["物理学", 1], law: ["法律", 5], pharmacy: ["薬学", 1], history: ["歴史", 20],
  fencing: ["フェンシング", 20], sabre: ["サーベル", 15], knife: ["ナイフ", 25],
  katana: ["日本刀", 15], dao: ["青竜刀", 10], naginata: ["薙刀", 10], staff: ["杖", 25],
  kusarigama: ["鎖鎌", 5], nunchaku: ["節棍", 5], whip: ["ムチ", 5], iai: ["居合", 1],
  bow: ["ボウ", 10], kyudo: ["弓（弓道）", 10], sport_archery: ["競技用アーチェリー", 20],
  budo: ["武道", 1], artillery: ["砲", 1], grenade_launcher: ["グレネード・ランチャー", 25],
  matchlock: ["火縄銃", 15], heavy_weapons: ["重火器", 10],
};
const CHARASH_SKILLS_7: Record<string, [string, number]> = {
  dodge: ["回避", 0], fighting: ["近接戦闘", 25], throw: ["投擲", 20],
  firearms: ["射撃", 0], demolitions: ["爆破", 1], artillery: ["砲", 1],
  first_aid: ["応急手当", 30], locksmith: ["鍵開け", 1], sleight_of_hand: ["手さばき", 10],
  listen: ["聞き耳", 20], stealth: ["隠密", 20], psychoanalysis: ["精神分析", 1],
  track: ["追跡", 10], climb: ["登攀", 20], library_use: ["図書館", 20],
  spot_hidden: ["目星", 25], appraise: ["鑑定", 5], read_lips: ["読唇術", 1],
  drive_auto: ["運転", 20], mechanical_repair: ["機械修理", 10],
  operate_heavy_machinery: ["重機械操作", 1], ride: ["乗馬", 5], swim: ["水泳", 20],
  art_craft: ["芸術/製作", 5], pilot: ["操縦", 1], jump: ["跳躍", 20],
  electrical_repair: ["電気修理", 10], navigate: ["ナビゲート", 10], disguise: ["変装", 5],
  diving: ["ダイビング", 1], animal_handling: ["動物使い", 5], fast_talk: ["言いくるめ", 5],
  credit_rating: ["信用", 0], persuade: ["説得", 10], language_own: ["母国語", 0],
  language_other: ["ほかの言語", 1], intimidate: ["威圧", 15], charm: ["魅惑", 15],
  medicine: ["医学", 1], occult: ["オカルト", 5], cthulhu_mythos: ["クトゥルフ神話", 0],
  accounting: ["経理", 5], archaeology: ["考古学", 1], computer_use: ["コンピューター", 5],
  science: ["科学", 1], psychology: ["心理学", 10], anthropology: ["人類学", 1],
  electronics: ["電子工学", 1], natural_world: ["自然", 10], law: ["法律", 5],
  history: ["歴史", 5], survival: ["サバイバル", 10], lore: ["伝承", 1],
  hypnosis: ["ヒプノーシス", 1], parachute: ["パラシュート", 1],
};

async function parseCharash(url: URL): Promise<Parsed> {
  const m = url.pathname.match(/^\/view\/([\w-]+)(?:\/(\w+))?/);
  if (!m) throw new Error("キャラッシュのURL形式が分かりませんでした");
  const id = m[1] as string;
  const { status, text } = await fetchText(`https://charash.jp/api/sheets/${id}`);
  if (status !== 200)
    throw new Error("キャラッシュのキャラシを読み込めませんでした（非公開の可能性）");
  const root = obj(JSON.parse(text));
  const doc = obj(root.data);
  const shared = obj(doc.shared);
  const system = str(root.system) || m[2] || "coc6";
  const sys = obj(obj(doc.systems)[system]);
  const is7 = system === "coc7";
  const edition = system === "coc6" ? "6版" : system === "coc7" ? "7版" : system;

  const data = emptyData();
  const abilities = obj(sys.abilities);
  const bonus = obj(sys.abilityBonus);
  const ageBonus = obj(sys.abilityAgeBonus);
  const ab: Record<string, number | null> = {};
  for (const k of ABILITY_KEYS) {
    const base = num(abilities[k.toLowerCase()]);
    ab[k] =
      base == null
        ? null
        : base + (num(bonus[k.toLowerCase()]) ?? 0) + (num(ageBonus[k.toLowerCase()]) ?? 0);
  }
  data.abilities = abilityList(ab);

  const master = is7 ? CHARASH_SKILLS_7 : CHARASH_SKILLS_6;
  for (const raw of arr(sys.skills)) {
    const s = obj(raw);
    const skillId = str(s.skillId);
    const entry = master[skillId];
    const customName = str(s.customName);
    const note = str(s.note);
    let sname = customName || entry?.[0] || skillId;
    if (note && !customName) sname = `${sname}（${note}）`;
    let base = num(s.customInitial) ?? entry?.[1] ?? null;
    if (skillId === "dodge" && ab.DEX != null)
      base = is7 ? Math.floor(ab.DEX / 2) : ab.DEX * 2;
    if (skillId === "language_own" && ab.EDU != null)
      base = is7 ? ab.EDU : ab.EDU * 5;
    const points =
      (num(s.occupation) ?? 0) +
      (num(s.interest) ?? 0) +
      (num(s.growth) ?? 0) +
      (num(s.other) ?? 0);
    data.skills.push({
      name: sname,
      value: base == null ? points : base + points,
      base,
      learned: points > 0,
    });
  }
  const mythos =
    data.skills.find((s) => s.name.startsWith("クトゥルフ神話"))?.value ?? null;
  const sanBonus = num(sys.sanBonus) ?? 0;
  const san =
    ab.POW == null ? null : (is7 ? ab.POW : ab.POW * 5) + sanBonus;
  data.derived = is7
    ? derived7(ab, san, mythos, num(sys.luck))
    : derived6(ab, san, mythos, str(sys.dbOverride));

  for (const raw of arr(sys.weapons)) {
    const w = obj(raw);
    if (!str(w.name)) continue;
    data.weapons.push({
      name: str(w.name),
      value: str(w.value ?? w.skillValue),
      damage: str(w.damage),
      detail: [str(w.range), str(w.attacks), str(w.ammo), str(w.note)]
        .filter(Boolean)
        .join(" / "),
    });
  }
  const belongings = arr(shared.belongings);
  for (const raw of [...arr(sys.items), ...belongings]) {
    const it = typeof raw === "string" ? { name: raw } : obj(raw);
    if (!str(it.name)) continue;
    data.items.push({
      name: str(it.name),
      count: str(it.count ?? it.quantity),
      detail: str(it.detail ?? it.note),
    });
  }
  const profilePairs: [string, string][] = [
    ["読み", str(shared.nameKana).trim()],
    ["出身", str(shared.origin)],
    ["容姿", str(shared.appearance)],
    ["性格", str(shared.personality)],
    ["背景", str(shared.background)],
    ["人間関係", str(shared.relations)],
    ["好きなもの", str(shared.likes)],
    ["身長", str(shared.height)],
    ["体重", str(shared.weight)],
    ["血液型", str(shared.bloodType)],
    ["髪の色", str(shared.hairColor)],
    ["瞳の色", str(shared.eyeColor)],
    ["一人称", str(shared.firstPerson)],
    ["口調", str(shared.speechStyle)],
    ["趣味", str(shared.hobbies)],
    ["テーマソング", str(shared.themeSong)],
    ["タグ", arr(shared.tags).map(str).filter(Boolean).join("、")],
  ];
  data.profile = profilePairs
    .filter(([, v]) => v.trim())
    .map(([label, value]) => ({ label, value: value.trim() }));
  const memos = arr(shared.memos)
    .map((raw) => {
      const mm = obj(raw);
      return [str(mm.title), str(mm.body)].filter(Boolean).join("\n");
    })
    .filter(Boolean);
  data.memo = memos.join("\n\n");

  return {
    source: "charash",
    sourceUrl: `https://charash.jp/view/${id}/${system}`,
    name: str(shared.name) || "名前未設定",
    occupation: str(shared.occupation),
    age: parseAge(shared.age),
    gender: str(shared.gender),
    lost: shared.lost === true,
    edition,
    imageUrl: `https://charash.jp/api/sheets/${id}/image`,
    color: str(shared.imageColor) || null,
    readingKana: str(shared.nameKana).trim() || null,
    readingKanaChecked: true,
    sourceCreatedAt: null,
    sourceUpdatedAt: findDate([root, doc, shared, sys], UPDATED_RE),
    data,
    rawText: text.slice(0, 60000),
  };
}

// ---------- ナコタス ----------
/** RSCペイロード（エスケープ済みJSON文字列）から key の値を括弧対応で取り出す */
function extractJsonValue(src: string, key: string): unknown {
  let from = 0;
  for (;;) {
    const i = src.indexOf(`"${key}":`, from);
    if (i < 0) return null;
    let j = i + key.length + 3;
    while (src[j] === " ") j++;
    const open = src[j];
    if (open === "{" || open === "[") {
      const close = open === "{" ? "}" : "]";
      let depth = 0;
      let inStr = false;
      let esc = false;
      for (let k = j; k < src.length; k++) {
        const c = src[k] as string;
        if (inStr) {
          if (esc) esc = false;
          else if (c === "\\") esc = true;
          else if (c === '"') inStr = false;
          continue;
        }
        if (c === '"') inStr = true;
        else if (c === open) depth++;
        else if (c === close) {
          depth--;
          if (depth === 0) {
            try {
              return JSON.parse(src.slice(j, k + 1));
            } catch {
              break;
            }
          }
        }
      }
    }
    from = i + 1;
  }
}

async function parseNakotas(url: URL): Promise<Parsed> {
  const m = url.pathname.match(/^\/(?:en\/)?c\/([\w-]+)/);
  if (!m) throw new Error("ナコタスのURL形式が分かりませんでした");
  const id = m[1] as string;
  const { status, text } = await fetchText(`https://nakotas.app/c/${id}`);
  if (status !== 200) throw new Error("ナコタスのキャラシを読み込めませんでした");
  const unescaped = text.replace(/\\"/g, '"').replace(/\\\\/g, "\\");
  const character = obj(extractJsonValue(unescaped, "character"));
  const identity = obj(extractJsonValue(unescaped, "identity"));
  const characteristics = obj(extractJsonValue(unescaped, "characteristics"));
  const skillsRaw = arr(extractJsonValue(unescaped, "skills"));
  const possessions = arr(extractJsonValue(unescaped, "possessions"));
  const weaponsRaw = arr(extractJsonValue(unescaped, "weapons"));
  const name =
    str(character.name) ||
    (ogContent(text, "title") ?? "").replace(/\s*[—-]\s*ナコタス$/, "");
  if (!name) throw new Error("ナコタスのキャラシが見つかりませんでした");
  const ruleset = str(character.ruleset);
  // クイックスタートは7版系（能力値は%表記）
  const is7 = ruleset.includes("7") || ruleset.includes("quickstart");
  const edition = is7 ? "7版" : ruleset.includes("6") ? "6版" : ruleset;

  const data = emptyData();
  const ab: Record<string, number | null> = {};
  for (const k of ABILITY_KEYS) {
    const c = obj(characteristics[k]);
    const v = num(c.value);
    ab[k] = v == null ? null : v + (num(c.fixedDiff) ?? 0);
  }
  data.abilities = abilityList(ab);
  for (const raw of skillsRaw) {
    const s = obj(raw);
    if (!str(s.name) || s.total == null) continue;
    const points = (num(s.occupation) ?? 0) + (num(s.interest) ?? 0);
    data.skills.push({
      name: str(s.name),
      value: num(s.total),
      base: num(s.base),
      learned: points > 0,
    });
  }
  const mythos =
    data.skills.find((s) => s.name.startsWith("クトゥルフ神話"))?.value ?? null;
  const derivedRaw = obj(extractJsonValue(unescaped, "derived"));
  const sanObj = obj(derivedRaw.san);
  const san = num(sanObj.current) ?? num(sanObj.value) ?? (ab.POW == null ? null : is7 ? ab.POW : ab.POW * 5);
  const luck = num(obj(characteristics.luck).value);
  data.derived = is7
    ? derived7(ab, san, mythos, luck)
    : derived6(ab, san, mythos);
  const hpObj = obj(derivedRaw.hp);
  const hpNow = num(hpObj.current) ?? num(hpObj.value);
  if (hpNow != null) {
    const hp = data.derived.find((d) => d.label === "HP");
    if (hp) hp.value = String(hpNow);
  }
  const seenWeapons = new Set<string>();
  for (const raw of weaponsRaw) {
    const w = obj(raw);
    if (!str(w.name)) continue;
    const wkey = `${str(w.name)}|${str(w.damage)}`;
    if (seenWeapons.has(wkey)) continue;
    seenWeapons.add(wkey);
    data.weapons.push({
      name: str(w.name),
      value: str(w.total ?? w.value ?? w.skill_value),
      damage: str(w.damage),
      detail: [str(w.range), str(w.attacks), str(w.ammo), str(w.detail)]
        .filter(Boolean)
        .join(" / "),
    });
  }
  for (const raw of possessions) {
    const it = obj(raw);
    if (!str(it.name)) continue;
    data.items.push({
      name: str(it.name),
      count: str(it.count),
      detail: str(it.detail) === str(it.name) ? "" : str(it.detail),
    });
  }
  const profilePairs: [string, string][] = [
    ["出身", str(identity.birthplace)],
    ["居住地", str(identity.residence)],
    ["誕生日", str(identity.birthday)],
    ["肌の色", str(identity.skin)],
    ["プレイヤー", str(identity.player_name)],
  ];
  data.profile = profilePairs
    .filter(([, v]) => v.trim())
    .map(([label, value]) => ({ label, value: value.trim() }));
  // バックストーリー・メモは表示テキストから拾う
  const vis = visibleText(text);
  const memoStart = vis.indexOf("バックストーリー・メモ");
  if (memoStart >= 0) {
    let memo = vis.slice(memoStart, memoStart + 4000);
    for (const cut of ["\n探索者 技能", "\n最終更新", "\nルール早見"]) {
      const ci = memo.indexOf(cut);
      if (ci > 0) memo = memo.slice(0, ci);
    }
    data.memo = memo.trim();
  }

  // 読み仮名は名前の下に表示される。RSC内のキーと表示テキスト両方から拾い、
  // 無い場合は「なし確認済み」として記録する（取得ボタンを残さない）
  const kanaFromJson =
    str(character.nameKana) || str(character.kana) || str(character.furigana) ||
    str(identity.nameKana) || str(identity.kana) || str(identity.furigana) ||
    unescaped.match(/"(?:nameKana|name_kana|furigana|kana)":"([^"]+)"/)?.[1] || "";
  const visLines = vis.split("\n").map((l) => l.trim()).filter(Boolean);
  const nameIdx = visLines.indexOf(name);
  const kanaLine = nameIdx >= 0 ? visLines[nameIdx + 1] ?? "" : "";
  const readingKana =
    kanaFromJson.trim() ||
    (/^[ぁ-んァ-ヶー\s]+$/.test(kanaLine) ? kanaLine.replace(/\s+/g, "") : "") ||
    null;
  if (readingKana && !data.profile.some((p) => p.label === "読み"))
    data.profile.unshift({ label: "読み", value: readingKana });
  const updatedMatch = vis.match(/最終更新[^0-9]*(\d{4})[\/-](\d{1,2})[\/-](\d{1,2})/);
  const sourceUpdatedAt = updatedMatch
    ? parseDateValue(`${updatedMatch[1]}-${updatedMatch[2]}-${updatedMatch[3]}`)
    : findDate([character, identity], UPDATED_RE);
  return {
    source: "nakotas",
    sourceUrl: `https://nakotas.app/c/${id}`,
    name,
    occupation: str(character.occupation),
    age: parseAge(obj(identity.age).value ?? identity.age),
    gender: str(identity.gender),
    lost: false,
    edition,
    imageUrl: ogContent(text, "image"),
    color: null,
    readingKana,
    readingKanaChecked: true,
    sourceCreatedAt: null,
    sourceUpdatedAt,
    data,
    rawText: vis.slice(0, 60000),
  };
}

// ---------- いあきゃら ----------
// 閲覧ページはJS描画でHTMLにキャラシ内容が入っていないため、公式API
// apiv3.iachara.com 経由で取得する。ゲストトークンを取り、Firebase Authで
// IDトークンに交換して GET /v3/charasheet/<id> を読む。
let iacharaTokenCache: { idToken: string; expiresAt: number } | null = null;

async function fetchJson(
  url: string,
  init?: RequestInit,
): Promise<{ status: number; json: Record<string, unknown> }> {
  const res = await fetch(url, {
    ...init,
    headers: {
      "user-agent": UA,
      "content-type": "application/json",
      ...(init?.headers ?? {}),
    },
    signal: AbortSignal.timeout(25000),
  });
  let json: Record<string, unknown> = {};
  try {
    json = obj(await res.json());
  } catch {
    json = {};
  }
  return { status: res.status, json };
}

/** FirebaseのWeb APIキーを閲覧ページのJSバンドルから取得する */
async function iacharaFirebaseApiKey(id: string): Promise<string> {
  const page = await fetchText(`https://iachara.com/view/${id}`);
  const chunk = page.text.match(
    /\/_next\/static\/chunks\/pages\/_app-[^"]+\.js/,
  )?.[0];
  if (!chunk) throw new Error("iachara bundle not found");
  const bundle = await fetchText(`https://iachara.com${chunk}`);
  const key = bundle.text.match(/AIza[0-9A-Za-z_-]{20,}/)?.[0];
  if (!key) throw new Error("iachara firebase key not found");
  return key;
}

async function iacharaIdToken(id: string): Promise<string> {
  if (iacharaTokenCache && iacharaTokenCache.expiresAt > Date.now() + 60000)
    return iacharaTokenCache.idToken;
  const guest = await fetchJson(
    "https://apiv3.iachara.com/v3/auth/guestToken",
    { method: "POST", body: "{}" },
  );
  const customToken = str(guest.json.token);
  if (guest.status < 200 || guest.status >= 300 || !customToken)
    throw new Error("iachara guest token failed");
  const apiKey = await iacharaFirebaseApiKey(id);
  const auth = await fetchJson(
    `https://identitytoolkit.googleapis.com/v1/accounts:signInWithCustomToken?key=${apiKey}`,
    {
      method: "POST",
      body: JSON.stringify({ token: customToken, returnSecureToken: true }),
    },
  );
  const idToken = str(auth.json.idToken);
  if (auth.status < 200 || auth.status >= 300 || !idToken)
    throw new Error("iachara firebase auth failed");
  const expiresIn = num(auth.json.expiresIn) ?? 3600;
  iacharaTokenCache = {
    idToken,
    expiresAt: Date.now() + expiresIn * 1000,
  };
  return idToken;
}

async function parseIachara(url: URL): Promise<Parsed> {
  const m = url.pathname.match(/^\/view\/(\d+)/);
  if (!m) throw new Error("いあきゃらのURL形式が分かりませんでした（/view/数字）");
  const id = m[1] as string;
  let root: Record<string, unknown>;
  try {
    const idToken = await iacharaIdToken(id);
    const res = await fetchJson(
      `https://apiv3.iachara.com/v3/charasheet/${id}`,
      { headers: { authorization: `Bearer ${idToken}` } },
    );
    if (res.status === 503)
      throw new Error(
        "いあきゃらは現在サーバー障害中で読み込めません。復旧したらこのURLでもう一度読み込んでください",
      );
    if (res.status !== 200) throw new Error("iachara api error");
    root = obj(res.json.data);
  } catch (e) {
    if (e instanceof Error && e.message.includes("サーバー障害")) throw e;
    throw new Error(
      "いあきゃらは現在サーバー障害中で読み込めません。復旧したらこのURLでもう一度読み込んでください",
    );
  }
  const sheet = obj(root.data);
  const profile = obj(sheet.profile);
  const name = str(profile.name) || str(root.name);
  if (!name) throw new Error("いあきゃらのキャラシが見つかりませんでした");
  const is7 = str(sheet.version).startsWith("7");
  const edition = is7 ? "7版" : "6版";
  const data = emptyData();
  const abilities = obj(sheet.abilities);
  const ab: Record<string, number | null> = {};
  for (const k of ABILITY_KEYS) {
    const a = obj(abilities[k.toLowerCase()]);
    const v = num(a.value);
    ab[k] = v == null ? null : v + (num(a.fixedDiff) ?? 0);
  }
  data.abilities = abilityList(ab);
  // 技能：カテゴリごとの static + additional。値は
  // 初期値（defaultPoint、無ければ標準初期値）＋振り分けポイント合計
  const skills: Skill[] = [];
  for (const cat of [
    "battleSkills",
    "searchSkills",
    "actionSkills",
    "negotiationSkills",
    "knowledgeSkills",
  ]) {
    const group = obj(sheet[cat]);
    for (const raw of [...arr(group.static), ...arr(group.additional)]) {
      const s = obj(raw);
      let sname = str(s.name).trim();
      if (!sname) continue;
      const additionalName = str(s.additionalName).trim();
      if (additionalName && !sname.includes(additionalName))
        sname = `${sname}（${additionalName}）`;
      const base =
        num(s.defaultPoint) ?? standardSkillBase(sname, edition, ab) ?? 0;
      const points =
        (num(s.professionPoint) ?? 0) +
        (num(s.interestPoint) ?? 0) +
        (num(s.growthPoint) ?? 0) +
        (num(s.otherPoint) ?? 0);
      const value = num(s.sumPoint) ?? base + points;
      skills.push({ name: sname, value, base, learned: points > 0 || value > base });
    }
  }
  data.skills = skills;
  const san = num(abilities.sanCurrent);
  const mythos =
    skills.find((s) => s.name.startsWith("クトゥルフ神話"))?.value ?? null;
  const luck = num(obj(abilities.luck).value);
  data.derived = is7
    ? derived7(ab, san, mythos, luck)
    : derived6(ab, san, mythos, str(abilities.userDB) || undefined);
  data.weapons = arr(sheet.battle)
    .map((raw) => {
      const w = obj(raw);
      const detail = [
        str(w.range) && `射程${str(w.range)}`,
        str(w.time) && `回数${str(w.time)}`,
        str(w.ammoAmount) && `装弾数${str(w.ammoAmount)}`,
        str(w.endurance) && `耐久力${str(w.endurance)}`,
        str(w.failure) && `故障${str(w.failure)}`,
        str(w.detail),
      ]
        .filter(Boolean)
        .join(" / ");
      return {
        name: str(w.name),
        value: str(w.probability),
        damage: str(w.damage),
        detail,
      };
    })
    .filter((w) => w.name);
  data.items = arr(sheet.belongings)
    .map((raw) => {
      const it = obj(raw);
      return {
        name: str(it.name),
        count: str(it.quantity),
        detail: str(it.detail),
      };
    })
    .filter((it) => it.name);
  data.profile = (
    [
      ["読み", str(profile.furi)],
      ["身長", str(profile.height)],
      ["体重", str(profile.weight)],
      ["出身", str(profile.from)],
      ["髪の色", str(profile.hairColor)],
      ["瞳の色", str(profile.eyeColor)],
      ["肌の色", str(profile.skinColor)],
      ["タグ", str(profile.tag) || str(root.tag)],
    ] as [string, string][]
  )
    .filter(([, v]) => v)
    .map(([label, value]) => ({ label, value }));
  data.memo = str(sheet.memo);
  const icons = arr(profile.icons);
  const imageUrl = icons.length ? str(obj(icons[0]).url) || null : null;
  const color =
    str(obj(sheet.theme).themeColor) || str(profile.themeColor) || null;
  return {
    source: "iachara",
    sourceUrl: `https://iachara.com/view/${id}`,
    name,
    occupation: str(profile.profession),
    age: parseAge(profile.age),
    gender: str(profile.sex),
    lost: profile.isLost === true,
    edition,
    imageUrl,
    color,
    readingKana: str(profile.furi).trim() || null,
    readingKanaChecked: true,
    sourceCreatedAt: findDate([root, sheet, profile], CREATED_RE),
    sourceUpdatedAt: findDate([root, sheet, profile], UPDATED_RE),
    data,
    rawText: JSON.stringify(sheet).slice(0, 60000),
  };
}

async function parseByUrl(rawUrl: string): Promise<Parsed> {
  let url: URL;
  try {
    url = new URL(rawUrl.trim());
  } catch {
    throw new Error("URLの形式が正しくありません");
  }
  const host = url.hostname.replace(/^www\./, "");
  if (host === "iachara.com") return parseIachara(url);
  if (host === "charasheet.vampire-blood.net") return parseHokanjo(url);
  if (host === "charaeno.com") return parseCharaeno(url);
  if (host === "charash.jp") return parseCharash(url);
  if (host === "nakotas.app") return parseNakotas(url);
  throw new Error(
    "対応していないサイトです（いあきゃら／キャラクター保管所／キャラエノ／キャラッシュ／ナコタス）",
  );
}


// ---------- 保存（単体・一括共通） ----------
// ctx は defineAction のハンドラ引数（db() だけ使う）
// eslint-disable-next-line @typescript-eslint/no-explicit-any
type Ctx = { db: <T>() => any };
async function saveParsed(ctx: Ctx, parsed: Parsed, ownerType: "self" | "other") {
  parsed.data = fillInitialSkills(parsed.data, parsed.edition);
  const db = ctx.db<typeof schema>();
  const existing = await db.select().from(schema.sheets)
    .where(eq(schema.sheets.sourceUrl, parsed.sourceUrl)).limit(1);
  const now = new Date();
  const values = {
    source: parsed.source, sourceUrl: parsed.sourceUrl, ownerType,
    name: parsed.name, occupation: parsed.occupation, age: parsed.age,
    gender: parsed.gender,
    lost: existing[0] ? existing[0].lost : parsed.lost ? 1 : 0,
    edition: parsed.edition, imageUrl: parsed.imageUrl, color: parsed.color,
    readingKana: parsed.readingKana,
    readingKanaChecked: parsed.readingKanaChecked ? 1 : 0,
    sourceCreatedAt: parsed.sourceCreatedAt,
    sourceUpdatedAt: parsed.sourceUpdatedAt,
    dataJson: JSON.stringify(parsed.data), rawText: parsed.rawText, updatedAt: now,
  };
  let row: SheetRow | undefined;
  if (existing[0]) {
    [row] = await db.update(schema.sheets).set(values)
      .where(eq(schema.sheets.id, existing[0].id)).returning();
  } else {
    [row] = await db.insert(schema.sheets)
      .values({ ...values, importedAt: now }).returning();
  }
  return { row, existed: !!existing[0] };
}

// ---------- Actions ----------
export const Actions = {
  listSheets: defineAction({
    description: "保存済みのキャラシ一覧を新しい順に返す",
    request: z.object({}),
    response: z.object({
      sheets: z.array(sheetSchema),
    }),
    async handler(ctx) {
      const db = ctx.db<typeof schema>();
      const rows = await db
        .select()
        .from(schema.sheets)
        .orderBy(desc(schema.sheets.updatedAt));
      return { sheets: rows.map(toSheet) };
    },
  }),

  importSheet: defineAction({
    description:
      "閲覧URL（いあきゃら/保管所/キャラエノ/キャラッシュ/ナコタス）からキャラシを読み込んで保存する。同じURLは上書き更新",
    request: z.object({
      url: z.string().trim().min(1).max(2000),
      ownerType: z.enum(["self", "other"]),
    }),
    response: z.object({
      ok: z.boolean(),
      message: z.string(),
      sheet: sheetSchema.nullable(),
    }),
    async handler(ctx, args) {
      let parsed: Parsed;
      try {
        parsed = await parseByUrl(args.url);
      } catch (e) {
        return {
          ok: false,
          message: e instanceof Error ? e.message : "読み込みに失敗しました",
          sheet: null,
        };
      }
      const { row, existed } = await saveParsed(ctx, parsed, args.ownerType);
      ctx.invalidateQueries();
      return {
        ok: true,
        message: existed
          ? `「${parsed.name}」を更新しました`
          : `「${parsed.name}」を読み込みました`,
        sheet: row ? toSheet(row) : null,
      };
    },
  }),

  importSheetsBulk: defineAction({
    description:
      "複数の閲覧URLをまとめて読み込んで保存する（同じURLは上書き更新）。結果は成功数と失敗したURLだけを返す",
    request: z.object({
      urls: z.array(z.string().trim().min(1).max(2000)).min(1).max(500),
      ownerType: z.enum(["self", "other"]).default("self"),
    }),
    response: z.object({
      successCount: z.number(),
      failedUrls: z.array(z.string()),
    }),
    async handler(ctx, args) {
      const urls = [...new Set(args.urls.map((u) => u.trim()).filter(Boolean))];
      const failedUrls: string[] = [];
      let successCount = 0;
      let i = 0;
      // 同時6件まで並行取得。シート全文は返さず成功数と失敗URLだけ返す
      await Promise.all(
        Array.from({ length: Math.min(6, urls.length) }, async () => {
          while (i < urls.length) {
            const url = urls[i++] as string;
            try {
              const parsed = await parseByUrl(url);
              await saveParsed(ctx, parsed, args.ownerType);
              successCount++;
            } catch {
              failedUrls.push(url);
            }
          }
        }),
      );
      ctx.invalidateQueries();
      return { successCount, failedUrls };
    },
  }),

  refreshSheetDates: defineAction({
    description:
      "作成日・更新日・読み仮名が未取得のキャラシについて、元サイトから取得して保存する",
    request: z.object({}),
    response: z.object({
      updatedCount: z.number(),
      failedUrls: z.array(z.string()),
    }),
    async handler(ctx) {
      const db = ctx.db<typeof schema>();
      const rows = await db.select().from(schema.sheets);
      // 日付・読み仮名が取れるのは いあきゃら／キャラッシュ／ナコタス のみ。
      // キャラエノ・キャラクター保管所は日付取得不可なので対象にしない
      const targets = rows.filter(
        (r) =>
          (r.source === "iachara" || r.source === "charash" || r.source === "nakotas") &&
          (!r.sourceUpdatedAt ||
            (r.source === "iachara" && !r.sourceCreatedAt) ||
            r.readingKanaChecked !== 1),
      );
      const failedUrls: string[] = [];
      let updatedCount = 0;
      let i = 0;
      await Promise.all(
        Array.from({ length: Math.min(6, targets.length) }, async () => {
          while (i < targets.length) {
            const row = targets[i++] as SheetRow;
            try {
              const parsed = await parseByUrl(row.sourceUrl);
              let dataJson = row.dataJson;
              if (parsed.readingKana) {
                try {
                  const data = sheetDataSchema.parse(JSON.parse(row.dataJson));
                  if (!data.profile.some((p) => p.label === "読み")) {
                    data.profile.unshift({ label: "読み", value: parsed.readingKana });
                    dataJson = JSON.stringify(data);
                  }
                } catch { /* 既存データが壊れていればそのまま */ }
              }
              await db.update(schema.sheets).set({
                readingKana: parsed.readingKana,
                readingKanaChecked: parsed.readingKanaChecked ? 1 : 0,
                sourceCreatedAt: parsed.sourceCreatedAt ?? row.sourceCreatedAt,
                sourceUpdatedAt: parsed.sourceUpdatedAt ?? row.sourceUpdatedAt,
                dataJson,
              }).where(eq(schema.sheets.id, row.id));
              updatedCount++;
            } catch {
              failedUrls.push(row.sourceUrl);
            }
          }
        }),
      );
      ctx.invalidateQueries();
      return { updatedCount, failedUrls };
    },
  }),

  updateSheetMeta: defineAction({
    description: "自分/他人・ロスト・性別・年齢などの手動編集を保存する",
    request: z.object({
      id: z.number().int(),
      ownerType: z.enum(["self", "other"]).optional(),
      lost: z.boolean().optional(),
      gender: z.string().max(20).optional(),
      age: z.number().int().min(0).max(999).nullable().optional(),
    }),
    response: z.object({ ok: z.boolean() }),
    async handler(ctx, args) {
      const db = ctx.db<typeof schema>();
      const set: Partial<SheetRow> = {};
      if (args.ownerType) set.ownerType = args.ownerType;
      if (args.lost !== undefined) set.lost = args.lost ? 1 : 0;
      if (args.gender !== undefined) set.gender = args.gender;
      if (args.age !== undefined) set.age = args.age;
      await db.update(schema.sheets).set(set).where(eq(schema.sheets.id, args.id));
      ctx.invalidateQueries();
      return { ok: true };
    },
  }),

  deleteSheet: defineAction({
    description: "キャラシを完全削除する（サーバーに残さない）",
    request: z.object({ id: z.number().int() }),
    response: z.object({ ok: z.boolean() }),
    async handler(ctx, args) {
      const db = ctx.db<typeof schema>();
      await db.delete(schema.sheets).where(eq(schema.sheets.id, args.id));
      ctx.invalidateQueries();
      return { ok: true };
    },
  }),
} satisfies ActionsModule;
```

### `drizzle/0001_sheets.sql`（マイグレーション）

```sql
CREATE TABLE sheets (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  source TEXT NOT NULL,
  source_url TEXT NOT NULL UNIQUE,
  owner_type TEXT NOT NULL DEFAULT 'self',
  name TEXT NOT NULL,
  occupation TEXT NOT NULL DEFAULT '',
  age INTEGER,
  gender TEXT NOT NULL DEFAULT '',
  lost INTEGER NOT NULL DEFAULT 0,
  edition TEXT NOT NULL DEFAULT '',
  image_url TEXT,
  color TEXT,
  reading_kana TEXT,
  reading_kana_checked INTEGER NOT NULL DEFAULT 0,
  source_created_at INTEGER,
  source_updated_at INTEGER,
  data_json TEXT NOT NULL,
  raw_text TEXT NOT NULL DEFAULT '',
  imported_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);
```

---

## 完成チェック（全部確認してから報告すること）

- [ ] スペース名「キャラシバックアップ」で作成され、初期表示が登録済み0件＋サンプルURL4件である
- [ ] 見出し「キャラシを控えておく」、説明文、注釈文がこのファイルの文言どおり表示される
- [ ] 分類「自分／他人」を選んでURLを読み込め、複数行まとめて読み込みもできる
- [ ] いあきゃらの閲覧URL（例：https://iachara.com/view/16001841）が公式API経由で読み込め、名前・能力値・技能・持ち物・メモ・アイコン・テーマカラーが入る
- [ ] サンプル4件が「試しに読み込む」で取り込め、カードに立ち絵が全身収まって表示される（保管所サンプルは立ち絵なしで頭文字プレースホルダ）
- [ ] 検索とドロップダウン5個（分類・性別・年代・ロスト・サイト）で絞り込め、「クリア」で戻る。スマホ幅でも横にはみ出さない
- [ ] 詳細で能力値・技能・武器・持ち物・メモが見え、「再読み込み（成長反映）」で同じURLが上書き更新される
- [ ] テキスト出力の項目チェック（デフォルト全選択）とコピーが動く
- [ ] チャパレ出力／ココフォリア駒出力で「習得技能だけ／すべての技能」を切り替えられ、「すべての技能」に初期値技能（例：登攀40、ショットガン30等）が含まれる
- [ ] 分類の編集（自分／他人・ロスト・性別・年齢）が保存できる
- [ ] 完全削除で確認が出て、削除後は一覧から消える
- [ ] ライト／ダーク両方で、このファイルの色指定どおりの配色になっている
- [ ] 並び替え（50音順あ→ん／ん→あ・作成日・更新日・読み込み順）ができ、初期表示が50音順で、選択が再読み込み後も保持される。読み仮名があるシートは読みで並ぶ
- [ ] いあきゃらは作成日・更新日・読み仮名、キャラッシュは更新日時・読み仮名、ナコタスは更新日・読み仮名が取得でき、キャラエノ・保管所は日付なしで日付順の最後に並ぶ。読み仮名が無いナコタスでは取得ボタンが残らない
- [ ] 未取得の日付・読み仮名がある既存シートで「作成日・更新日・読み仮名を取得」ボタンが出て、押すと補完される
- [ ] `importSheetsBulk` で複数URL（重複含む）をまとめて読み込め、結果が successCount と failedUrls だけである
- [ ] 公開リンク・閲覧専用モード・オーナー判定の制限がどこにも入っていない
