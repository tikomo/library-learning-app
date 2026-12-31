# AIとアプリ開発 #0｜このシリーズで試したいこと

**個人的なおすすめ度：★★★**　シリーズを始めたきっかけと、全体の流れを知りたい方へ。

年末年始になって、Codexのクレジットが結構すぐに使える状態に戻っているような気がしています。せっかくなので、普段あまりやっていないことを試してみたくなりました。

今回は、他の人が公開しているAI向けのスキルを使いながら、一つのWebアプリを作ってみます。開発のどの段階で、どんなスキルを使い、実際にどう感じたかを記録するシリーズです。

## 最近はスキルをあまり使っていなかった

以前は、スキルを作ることが大切で、有効だと思っていました。ただ、最近はそこまで有用性を感じなくなり、あまり使っていませんでした。

AIには、自分のナレッジ、やってはいけないこと、プロジェクトのルールは入れるようにしています。それ以外のスキルはほぼ入れず、モデルをそのまま使うことが増えていました。

今回またスキルを試してみたくなりましたが、誰が作ったか分からないものを手当たり次第に動かすより、ある程度知られている人のものを使ってみたいと思いました。

実際に試して話しているうちに、コードの説明や変更の影響範囲の調査などは、これまでもAIにその都度頼んでいたことだと気づきました。そうした指示をスキルにまとめれば繰り返し使いやすくなりますが、今の自分の使い方では、スキルを使うこと自体の効果はまだあまり感じられていません。

スキルもAIへの指示なので、書かれた通りに毎回動く保証はありません。手順や判定を固定したい部分はスクリプトや自動テストにして、AIには調査や結果の解釈を任せる方法もあります。もっと複雑な作業や、長い手順を繰り返す場合には、スキルが役立つのかもしれません。そこも含めて試していきたいと思います。

## potetoさんのスキルを試してみる

Metaに関係するYouTube動画を見ていたときに知ったpotetoさんが、Cursor向けのスキルを公開しているのを見つけました。それが[pstack](https://github.com/cursor/plugins/tree/main/pstack)です。

紹介されている内容を見ると、AIを自動で動かすような、高度な使い方もあるようです。自分はそこまでたどり着いていないので、まずはスキルの中から、自分のやっていることに合いそうなものを選んで試してみることにしました。

題材は、図書館の貸出・返却を扱う学習用アプリです。最近使っているWebixと.NETを使い、要件定義から始めます。外部MCPは今回使いません。

## これまでに試したこと

ここはシリーズの途中経過です。スキルを使った結果と自分の感触を、各記事への入口としてまとめています。

| 段階 | 試したスキル | 試したこと | その時の結果・感想 |
| --- | --- | --- | --- |
| [#1 要件定義](https://github.com/tikomo/library-learning-app/blob/main/articles/01-requirements.md) | なし | Codexと相談して要件定義書を作成 | 図書館の貸出・返却を題材に決定 |
| [#2 要件のチェック](https://github.com/tikomo/library-learning-app/blob/main/articles/02-requirements-review.md) | [reframe](https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md)（調整して使用） | 要件チェック用の試作スキルを作成 | 意外な指摘は多くなかったが、設計に進む前の確認点を整理できた |
| [#3 基本設計](https://github.com/tikomo/library-learning-app/blob/main/articles/03-basic-design.md) | なし | 画面・データ・APIなどの基本設計書を作成 | 決めていないことを一覧に残し、後で一つずつ判断することにした |
| [#4 基本設計のチェック](https://github.com/tikomo/library-learning-app/blob/main/articles/04-basic-design-review.md) | [architect](https://github.com/cursor/plugins/blob/main/pstack/skills/architect/SKILL.md)（調整して使用） | 設計レビュー用の試作スキルを作成 | 条件によって起こりそうな点は挙がったが、致命的だと感じる指摘はなかった |
| 詳細設計 | なし | 独立した詳細設計の工程は設けず、実装へ | 必要な部分は実装時に仮置きし、後で見直せるようにした |
| [#5 実装](https://github.com/tikomo/library-learning-app/blob/main/articles/05-implementation.md) | [architect](https://github.com/cursor/plugins/blob/main/pstack/skills/architect/SKILL.md)（考え方を参考） | 図書館アプリを実装 | ログイン、蔵書管理、貸出・返却、通知まで動く初版ができた |
| [#6 動作確認](https://github.com/tikomo/library-learning-app/blob/main/articles/06-verification-skill.md) | [create-verification-skill](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md)（参考にして作成） | プロジェクト用の確認スキルとPlaywrightの操作を作成 | 主要な画面やダイアログの画像を17枚保存。すべての操作や見た目を保証するものではない |
| [#7 実装のレビュー](https://github.com/tikomo/library-learning-app/blob/main/articles/07-implementation-review.md) | [interrogate](https://github.com/cursor/plugins/blob/main/pstack/skills/interrogate/SKILL.md)（参考にして実施） | 貸出・返却の実装をレビュー | 貸出と利用停止が重なる場合の不整合を再現し、対応するかどうかを検討した |
| [#8 画面別テストケース](https://github.com/tikomo/library-learning-app/blob/main/articles/08-manual-test-cases.md) | [manual-testing](https://github.com/bmad-labs/skills/blob/main/skills/manual-testing/SKILL.md)（使用後、参考にして調整版を作成） | 人が読む画面別テストケースを作り、重複と権限を整理 | イメージに近い一覧ができた。ケースの採否や実行はこれから確認する |
| [#9 テスト項目書のExcel出力](https://github.com/tikomo/library-learning-app/blob/main/articles/09-excel-test-cases.md) | Codex環境のspreadsheets | YAMLを中間ファイルにし、Pythonで画面別のExcelを作成 | 共通の前提とケースごとの条件を分けた、イメージに近い項目書ができた |
| [#10 リリース前のシナリオテスト](https://github.com/tikomo/library-learning-app/blob/main/articles/10-release-scenario-tests.md) | [scenario-test-design](https://github.com/phatnguyen975/scenario-test-design/blob/main/SKILL.md)（本体を参照） | 基本の業務フローをシナリオにし、Playwrightで自動実行 | ３本が成功。詳細資料を取得できずスキル全体の適用は未確認。読み込み中の画面切り替えでエラーが一度発生 |
| [#11 開発・保守の進め方](https://github.com/tikomo/library-learning-app/blob/main/articles/11-development-workflow.md) | なし | Issue、ブランチ、worktreeを使った運用を相談 | アプリがリリース済みだと仮定し、継続開発を試す方針を整理 |
| [#12 開発用リポジトリとAIの作業準備](https://github.com/tikomo/library-learning-app/blob/main/articles/12-maintenance-repository.md) | prepare-issue-worktree（新規作成） | 別リポジトリに指示書・スキル・運用案を用意 | developへの取り込みとクローンを確認。実Issueを使ったAIでの通し確認はこれから |

pstackのスキルは、Cursor向けのものをCodexで使えるよう、その都度調整しています。#8では別の公開元のmanual-testingを参考に、プロジェクト用の調整版を作りました。また、スキルを使わない場合との比較はしていないので、どこまでスキル自体の効果なのかは分かりません。

## このプロジェクト

[tikomo/library-learning-app（GitHub）](https://github.com/tikomo/library-learning-app)
