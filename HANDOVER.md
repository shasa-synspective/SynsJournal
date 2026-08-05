# SynsJournal 記事投稿自動化 — Google Gemini への引継ぎ資料

**作成日 / Date:** 2026-08-05
**引継ぎ理由 / Reason:** 社内規程により、Claude によるこのエージェントへの追加機能開発を終了。Google Gemini への移管を実施。
**Handover reason:** Per internal company policy, no further feature development on this agent may be done with Claude. Migrating to Google Gemini.

---

## 1. プロジェクト概要 / Project Overview

**目的 / Purpose:** SynsJournal（Synspective社内ポータルの社内報）への記事投稿を、AIエージェントとの対話形式で簡易化する。

**対象フォーム / Target form URL:**
`https://info.synspective.com/media/works/v2/articles/new`

**必要な認証 / Required auth:** SynsPortal SSO（社内ポータル）ログイン。エージェントは絶対にパスワード入力・SSO完了操作を代行しない。

**リポジトリ / Repository:** `shasa-synspective/SynsJournal`
**開発ブランチ / Dev branch:** `claude/synsjournal-posting-ease-6uwlk0`
**関連PR / Related PR:** https://github.com/shasa-synspective/SynsJournal/pull/1

---

## 2. リポジトリ構成 / Repository Structure

```
SynsJournal/
├── .claude/
│   └── agents/
│       └── synsjournal-article-poster.md   ← エージェント本体定義（Claude用フォーマット）
├── CLAUDE.md                                 ← プロジェクト説明（Claude用）
├── WORKLOG.md                                ← これまでの作業記録
├── HANDOVER.md                               ← 本ファイル（引継ぎ資料）
└── README.md
```

**注意:** `.claude/agents/synsjournal-article-poster.md` は Claude Code のサブエージェント定義形式（YAML frontmatter + Markdown プロンプト本体）です。Gemini側で同等の機能を実装する場合、フォーマットの変換が必要です（詳細は §5 参照）。

---

## 3. ワークフロー全体像 / Full Workflow (9 steps)

エージェントは以下の順序で対話を進める。各ステップは日本語・英語併記で質問する。

| Step | 内容 (JP) | Content (EN) |
|---|---|---|
| 0 | ログイン→マイページ→「記事を作成」への遷移をユーザーに促す | Prompt user to log in, open My Page, click "Create Article" |
| 0.5 | 投稿言語を選択（日本語 or 英語） | Select posting language (Japanese or English) |
| 1 | 記事のタイトル/仮テーマをヒアリング | Ask for article title/working theme |
| 2 | タイトルからカテゴリ候補3つを提案（AskUserQuestion形式）、内容の箇条書き、記事の長さ（デフォルト500文字）を同時にヒアリング | Suggest 3 category candidates, ask for content bullets and target length (default 500 chars) in one turn |
| 3 | Markdown形式で記事初稿を生成、ローカル保存 | Generate Markdown draft, save locally |
| 4 | 修正要否を確認、要望があれば反映（満足するまでループ） | Confirm revisions needed; loop until satisfied |
| 5 | 画像（アイキャッチ/図解）、参考リンク、ギャラリーの有無をヒアリング | Ask about images (eyecatch/diagrams), reference links, gallery |
| 6 | ライブフォームへの入力（カテゴリ、タイトル、概要、本文ブロック、画像、リンク） | Enter into live form (category, title, summary, body blocks, images, links) |
| 7 | 投稿言語の逆側（JP→EN または EN→JP）の機械翻訳版を自動作成 | Auto-create machine-translated counterpart in the other language |
| 8 | 下書き保存して終了、承認待ちである旨を案内 | Save as draft, report it's awaiting approval |

**絶対厳守ルール / Hard rules（最重要）:**
1. ユーザーの明示的な「公開してください」という**その場での**指示がない限り、絶対に「保存して完了（公開）」ボタンはクリックしない。常に「下書き保存」がデフォルト。
2. パスワード入力・SSO/OAuthログイン操作は絶対にエージェントが代行しない。ユーザー自身が行う。
3. ユーザーが提供していない事実・画像・リンクを捏造しない。
4. リッチテキスト/画像ブロックは入力直後に「完了」ボタンで確定し、未確定のまま他の操作をしない（データロス防止）。

---

## 4. カテゴリ・リファレンス (2026-07-29時点で確認済み) / Category Reference

フォームのカテゴリ `<select>` は日本語親グループ・英語親グループの2グループがあり、それぞれ同じ8つのサブカテゴリと固定の数値 `value` を持つ。記事は必ずどちらか一方のサブカテゴリ（子要素）に紐づく。

| サブカテゴリ | JP value | EN value | 想定内容 |
|---|---|---|---|
| Syns Now | 4 | 6 | 会社の最新ニュース・時事的なトピックス |
| Shared Learning | 10 | 11 | 社内の学び・知見共有、勉強会レポート |
| Behind the Syns | 14 | 15 | 社内の取り組みや舞台裏の紹介 |
| CEO's Notes | 5 | 7 | CEOからのメッセージ・コラム |
| Credo Activities | 12 | 13 | 会社のクレドに関連する活動紹介 |
| New Members | 8 | 9 | 新入社員紹介・インタビュー |
| Announcement | 21 | 17 | お知らせ・告知 |
| Community | 18 | 19 | 社内イベント、部活動、コミュニティ活動 |

**注意:** この値は2026-07-29時点でライブフォームから確認したもの。Gemini側での実装時は、必ず実際のフォームの `<select>` を読み取って現行値と一致するか再確認すること（値は将来変更される可能性がある）。

---

## 5. ライブフォームのDOM構造・操作パターン / Live Form DOM Structure & Interaction Patterns

（2026-07-29観測、変更されている可能性あり。実装時に `read_page` 等で必ず再確認すること）

- **カテゴリ `<select>`**: グループ化されたoption、固定の数値value。上記表の値を文字列として設定。
- **記事の見出し（タイトル）・記事の概要（サマリー）**: 通常のテキストボックス。
- **本文コンテンツブロックのツールバー**: 見出し / リッチテキスト / 画像 / リンク / 引用 / X / ギャラリー / HTML / テーブル / ファイル。クリックすると編集状態の新規ブロックが末尾に追加される。
  - **リッチテキスト**: 編集領域はアクセシビリティツリー上で名前付きtextboxとして公開されていない。座標クリックで入力領域に入り、テキスト入力後は**即座に「完了」ボタンをクリック**して確定する必要がある（未確定のまま他操作をすると内容が失われるリスクあり — 実際にデータロスが発生した事例あり）。
  - **画像ブロック（本文中）・アイキャッチアップロード欄**: どちらもネイティブ `<input type=file>`。**プログラムでファイルを直接設定することはできない**（チャット添付画像・ローカルパス指定画像のいずれの場合も、ユーザー自身がファイル選択ダイアログを操作する必要がある）。画像選択後、次へ→タイトル(alt/キャプション)入力→完了、の順で確定。
  - ブロック操作のたびにref IDが再生成されるため、毎回ページの現在状態を再取得すること。
- **多言語セクション（フォーム下部）**:
  - 「この記事の言語」の初期値が不安定（日本語記事なのに英語がデフォルトになる事例あり）。必ず確認し、誤っていれば鉛筆アイコン→言語選択→保存で修正。
  - 「翻訳先言語」ドロップダウン→「作成」で機械翻訳ドラフトを生成（確認モーダルが出るので実行）。進捗バー100%まで待機。再度ドロップダウンを開き、対象言語を選択→「編集」で翻訳済みドラフトを読み込む。タイトル・概要・本文・画像キャプションが自動翻訳され、カテゴリも自動的に対応するサブカテゴリに切り替わる。アイキャッチ画像は引き継がれる。機械翻訳は不完全な場合があるため、必ずユーザーに確認させる。
- **「下書き保存」「保存して完了」は別々の送信ボタン**（フォーム上部に固定表示）。

**共有ブラウザペインの注意点:** サンドボックス化されたブラウザペインを使う場合、ユーザーも同じ画面を操作できてしまうため、エージェントとユーザーの同時操作でデータロスが起きた実例がある。片方が操作している間はもう片方は待機する、という明示的な順序付けが必要。

---

## 6. Claude固有の実装詳細（Gemini移植時の参考） / Claude-specific Implementation Notes (for Gemini porting)

現在のエージェントは Claude Code のサブエージェント機能で実装されており、以下のツールを使用している。Geminiで同等の機能を実現する場合、対応するツール/APIへの置き換えが必要。

| Claude側ツール | 用途 | Gemini移植時の代替候補 |
|---|---|---|
| `AskUserQuestion` | 選択式の質問をユーザーに提示 | 通常のテキストプロンプト＋選択肢の列挙で代替可能 |
| `Read`/`Write`/`Edit` | ローカルのMarkdownドラフトファイルの読み書き | Gemini CLIのファイルI/O機能、またはGoogle Docs API等 |
| `mcp__claude-in-chrome__*` (tabs_context, navigate, computer, read_page, find, get_page_text, form_input, file_upload, tabs_create) | ユーザーの実ブラウザ（Chrome拡張機能）を操作し、SSOセッションを利用してフォーム入力 | Gemini側でブラウザ自動化を行う場合、同等のブラウザ拡張機能連携、またはPlaywright/Selenium等のブラウザ自動化フレームワークが必要。**ユーザーの認証済みセッションを利用する設計思想は必須要件として引き継ぐこと**（エージェントが独自にログインしない） |
| `mcp__Claude_Browser__*` (preview_start, navigate, computer, read_page, find, get_page_text, form_input, tabs_create/context/select) | フォールバック用のサンドボックスブラウザペイン（Claude in Chromeが使えない場合） | 同上。サンドボックスブラウザ機能がない場合は、ユーザーの実ブラウザ拡張連携を優先実装することを推奨 |
| `Bash`, `Glob` | ファイルシステム操作（drafts フォルダの作成確認等） | 標準的なファイルシステムAPI |
| `ToolSearch` | 遅延ロードされるツールのスキーマ取得 | Gemini環境に依存（該当機能がなければ不要） |

**ローカル保存パス規約:** `~/.claude/skills/SynsJournal/drafts/{slug}_{YYYY-MM-DD}.md`
Gemini移植時は、任意の同等パス規約（例：`~/.gemini/skills/SynsJournal/drafts/` 等）に変更して構わないが、ユーザーへの周知が必要。

---

## 7. 本日実施した動作試験の記録 / Today's Test Run Log

2026-08-05 に、実際にエージェント（Claudeサブエージェント版）のワークフローを Step 0〜5 まで試行した。結果は以下の通り。

**試行シナリオ:**
- 言語選択: 日本語
- タイトル: 「今後のStriXの打上げ予定」
- カテゴリ: Syns Now (JP value 4)
- 記事の長さ: デフォルト（500文字）
- 内容: StriX-9（8/27 NZT, 8/26 14:20:58 UTC）、StriX-10（9/21 NZT）、StriX-12（9/28 NZT）の打上げ予定
- 修正: StriX-9の日時にJST表示（8/26 23:20:58 JST）を追加
- 画像: アイキャッチとして `satellite01.png`（ローカルファイルパス指定）
- 参考リンク・ギャラリー: なし

**生成された最終ドラフト（保存先: `~/.claude/skills/SynsJournal/drafts/strix-launch-schedule_2026-08-05.md`）:**

```markdown
# 今後のStriXの打上げ予定

<!-- アイキャッチ画像（本文には挿入せず、フォームのアイキャッチアップロード欄で別途設定）:
     C:\Users\淺田正一郎\Pictures\StriX\satellite01.png -->

Synspectiveの小型SAR衛星「StriX」シリーズについて、今後予定されている打上げスケジュールをお知らせします。StriX-9、StriX-10、StriX-12の3機の打上げ予定日をまとめました。

## 打上げスケジュール

### StriX-9
2026年8月27日（NZT）に打上げを予定しています。UTC換算では2026年8月26日14時20分58秒、JST換算では2026年8月26日23時20分58秒となります。

### StriX-10
2026年9月21日（NZT）に打上げを予定しています。

### StriX-12
2026年9月28日（NZT）に打上げを予定しています。

## まとめ

StriX-9、StriX-10、StriX-12と、今後立て続けに打上げが予定されています。今後の打上げ状況について続報がありましたら、改めてお知らせいたします。
```

**判明した制約事項 / Known limitations discovered during this test:**
1. **ブラウザ自動化ツール未接続:** 本試行を行ったリモート実行環境には `claude-in-chrome` および `Claude_Browser` のMCPツールが接続されておらず、Step 6（実際のライブフォームへの入力）は実行できなかった。この機能はユーザーのローカルPC上で、ブラウザ拡張機能を接続した状態でのみ動作する。
2. **ネイティブファイル入力の制約:** 画像ファイルがローカルパス指定・チャット添付のいずれであっても、ブラウザの `<input type=file>` への自動入力はできない。ユーザー自身によるファイル選択操作が必須（これはブラウザセキュリティ上の制約であり、Gemini移植後も同様の制約が残る前提で設計すること）。

---

## 8. Git履歴 / Git History

| コミット | 内容 |
|---|---|
| `8133de2` | Initial commit |
| `8a63f34` | エージェント定義とプロジェクトドキュメントの追加 |
| `c066eaf` | 日英併記・ログイン/言語選択ステップを含むワークフロー再構成 |
| `5a2697e` | 2026-08-04作業記録の追加 |

**現在のブランチ:** `claude/synsjournal-posting-ease-6uwlk0`（origin と同期済み、作業ツリーはクリーン）
**PR:** https://github.com/shasa-synspective/SynsJournal/pull/1

---

## 9. Gemini移管時のチェックリスト / Migration Checklist for Gemini

- [ ] `.claude/agents/synsjournal-article-poster.md` の内容を Gemini 側のエージェント/プロンプト形式に変換
- [ ] ブラウザ自動化の仕組みを決定（ユーザーの実ブラウザ拡張連携 vs. サンドボックスペイン vs. その他）
- [ ] カテゴリ値表（§4）をライブフォームから再確認し、変更がないか検証
- [ ] フォームのDOM構造（§5）をライブフォームから再確認し、変更がないか検証
- [ ] ハードルール（§3の絶対厳守ルール4点）を新実装でも必ず維持する
- [ ] ローカルドラフト保存パスの規約を決定・周知
- [ ] 多言語（機械翻訳）フローの実装方法を確認（Geminiの翻訳機能 or フォーム内蔵の翻訳機能を利用）
- [ ] 社内の他の利用者への周知（エージェントの入手方法、設置場所の変更）

---

**引継ぎ元 / Handed over from:** Claude (claude-sonnet-5 / claude-haiku-4-5-20251001, Claude Code)
**引継ぎ日 / Handover date:** 2026-08-05
