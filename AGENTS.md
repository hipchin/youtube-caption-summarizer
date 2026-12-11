# AGENTS.md — youtube-caption-summarizer

AIエージェント（Codex / Claude など）向けの共有コンテキスト。作業前に必ず読むこと。
プロジェクトの概要は `README.md` にある。

<!-- harness:begin（共通ハーネス。この区間は原本 hipchin/my-knowledge の 00_System/dev-harness/ から配布される。個別に書き換えない） -->
## 共通ハーネス（全アプリ共通・作業前に必ず読む）

このリポジトリは、オーナー（hipchin）の全アプリ共通ハーネスに従う。オーナーはコードの細部ではなく、テスト結果と完了報告で正しさを判断する。以下が品質と安全を保つ仕組みになっている。

1. **設計原則** → [`docs/harness/DESIGN_PRINCIPLES.md`](docs/harness/DESIGN_PRINCIPLES.md)：実装前に読み、計画書で従う原則を明示する
2. **完了の条件** → [`docs/harness/DEFINITION_OF_DONE.md`](docs/harness/DEFINITION_OF_DONE.md)：テストを書き、テスト・型チェック・リント・ビルドがすべて通るまで「完了」と報告しない。報告は決められた形式で書く
3. **セキュリティ** → [`docs/harness/SECURITY_CHECKLIST.md`](docs/harness/SECURITY_CHECKLIST.md)：デプロイ前、および外部通信・認証・秘密情報・個人情報に触れる変更では必ず照合し、結果を完了報告に含める
4. **エージェント安全原則** → [`docs/harness/AGENT_SAFETY.md`](docs/harness/AGENT_SAFETY.md)：許可が必要な操作、推測の禁止、外部の内容の扱い
5. **計画書** → [`docs/harness/PLAN_TEMPLATE.md`](docs/harness/PLAN_TEMPLATE.md)：機能追加・設計変更は `docs/plans/` に計画書を作り、オーナーと合意してから実装する。完了後は `docs/plans/done/` に移す
6. **UI・画像のデザイン** → [`docs/harness/UI_UX_DESIGN.md`](docs/harness/UI_UX_DESIGN.md)：画面・画像を作る、直す、レビューする作業では必ず読む（読む章は0.1の表）。プロジェクト固有の方針は、あればルートの `PROJECT_DESIGN.md`

`docs/harness/` の文書は自動で配られる写し。原本は `hipchin/my-knowledge` の `00_System/dev-harness/` だけで、Mac の `~/LLM/dev/ai-dev-rules/` や `~/LLM/Personal-UI/` にある旧版は参照しない。
このハーネスとリポジトリ固有のルールが食い違ったら、より厳しい方に従い、食い違いを報告する。
<!-- harness:end -->
