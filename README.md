# ai-dev-workflow-template

人が決めて、AIが回す。そのための、工程別スキルと規約のテンプレートです。

AIに計画、実装、レビューを任せるときの、工程別の手順書（スキル）と規約です。実際の個人開発で使いながら直してきたものを、ほかのプロジェクトでも使える形にしました。

要求を決めるのと、最後に受け入れるのは人です。その間の工程をAIに任せます。

## 入っているもの

| 工程 | スキル |
|---|---|
| 事前調査 | `pre-investigation` |
| 実装計画 | `implementation-planning` |
| 計画レビュー | `plan-review` |
| 計画からIssueを作る | `task-expansion` |
| 実装 | `implementation` |
| コードレビュー | `code-review` |
| 結合テスト | `integration-test` |
| セキュリティ監査（定期） | `security-audit` |

スキルは `.agents/skills/` にあります。`.claude/skills` は、`.agents/skills/` へのリンクです。

ほかに、共通ルール（`AGENTS.md`）、規約（`docs/`）、IssueとPRのひな形（`.github/`）、計画JSONの検査とIssue生成のスクリプト（`tools/development-workflow/`）が入っています。

## レビューを終わらせるための決まり

`code-review` と `docs/coding-guidelines.md` には、レビューが終わらなくなった経験から足した決まりがあります。

- 製品コード、残り続けるテスト、一度きりの手順で、差し戻す基準を変える
- 信頼する範囲を先に宣言し、範囲の外を前提にした指摘では差し戻さない
- 再レビューで見るのは、前回の指摘と、修正の影響が及ぶ範囲にする
- 差し戻すなら、再現する根拠を付ける
- 修正と指摘が続くときは、もう一度差し戻さずに人を呼ぶ

これらは見落としを減らすものではありません。大事なPRは、新しいセッションで初回からもう一度レビューするか、別の工程で確かめてください。

## 使い方

### 新しいリポジトリで始める

1. このページの「Use this template」から、自分のリポジトリを作る
2. `.agents/project.md` の［ ］を埋める。**特に「5. 信頼境界」は必ず決める**
3. `README.md` を自分のプロジェクトのものに書き換える
4. 工程のIssueを作り、AIにスキル名とIssue番号を渡す

```text
Issue #12 を、code-review スキルでレビューしてください。
```

`LICENSE` はこのテンプレートのものです。自分のコードを別のライセンスにする場合は、MITの条件に従い、テンプレート由来の部分の著作権表示と許諾文を残してください。

ラベルは、テンプレートからは引き継がれません。次のラベルを先に作ってください（`bug` は最初からあります）。

- 要求: `feature`、`bug`
- 工程: `pre-investigation`、`implementation-planning`、`implementation`、`integration-test`
- 難易度: `difficulty:low`、`difficulty:medium`、`difficulty:high`

### 今あるリポジトリに入れる

必要なファイルだけをコピーします。全部を入れる必要はありません。レビューだけ試すなら、次のファイルから始められます。

- `.agents/skills/code-review/`
- `.agents/references/cause-categories.md`
- `.agents/project.md`
- `docs/coding-guidelines.md`

計画JSONの検査には、Python 3 と `jsonschema` が必要です。

## 知っておいてほしいこと

- 個人開発で、実装とレビューを別々のAIに任せ、判断は人がする前提で書いています。人数の多いチームでは、重すぎるか、合わないところがあるはずです
- 工程を自動でつなぐ仕組みは入っていません。次の工程へ進めるのは、人か、別に用意する仕組みです
- 効果をまとまった数では測っていません

## ライセンス

[MIT License](LICENSE)
