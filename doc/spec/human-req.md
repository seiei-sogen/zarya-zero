参考：
@doc/spec/sankou.md

## 概要
要件定義、実装計画をシステマティックに行うためのagent-pluginsを作りたい。
Claude Codeのプラグインとしても使えるようにしたい。

https://agent-plugins.org/

現在は、
grilling/SKILL.md（ doc/spec/grilling_SKILL.md ）

を使って、問答を通して、要件定義や実装計画を立てているが、
事前のClaude sonnetによる調査や、
ERAS記法、gherkinなど、出力のフォーマットの質を上げ、
実装は、Claude sonnetでも問題なくできるくらいの質の高い実装計画などのドキュメント群を作るようにしたい。

要件定義、実装計画は、fableなどの高機能モデルで行う想定。

## 入れたいもの

Claude sonnetによる事前調査スキル(関係ファイル一覧・現状の責務・制約・既存パターン」の調査レポートを生成)
ERAS記法
gherkin
`spec.md`、`design.md`、`plan.md`の生成
docs/cyrillic/チケット名/配下にまとめて出力
docs/cyrillic/チケット名/配下にjsonを置いて、チケットにuuid v7を作る。




