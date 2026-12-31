# AIとアプリ保守 #2｜開発用リポジトリとAIの作業準備

**個人的なおすすめ度：★★☆（仮）**　別リポジトリに履歴を引き継ぎ、AI向けの指示書とworktree準備スキルを置いた記録です。

> このシリーズでは、完成したアプリの保守を題材に、Issueから修正・PRまでの流れをAIと一緒に試しています。きっかけと全体像は[第0回](https://github.com/tikomo/library-learning-app/blob/main/articles/maintenance-00-introduction.md)にまとめています。

[前回](https://github.com/tikomo/library-learning-app/blob/main/articles/11-development-workflow.md)は、リリース済みのアプリを保守する想定で、ブランチやworktreeを使った進め方を考えました。今回は、別のリポジトリを用意し、クローン後にAIがその進め方を参照できるところまで準備します。

## 学習記録と開発用リポジトリを分ける

元の [library-learning-app](https://github.com/tikomo/library-learning-app) は、これまでの記事とアプリを残す場所にします。新しく [library-app-maintenance-lab](https://github.com/tikomo/library-app-maintenance-lab) を作り、コミット済みのGit履歴を引き継ぎました。

新しい方では、これからの開発・保守を主題にしたいので、`develop` から記事フォルダを外しました。元のリポジトリや過去のGit履歴は残っています。過去の履歴から記事が完全に消えたわけではありません。

## AIが参照するものをリポジトリに置く

今回追加した主なファイルは次のような構成です。

```text
library-app-maintenance-lab/
├─ AGENTS.md
├─ .agents/
│  └─ skills/
│     └─ prepare-issue-worktree/
│        └─ SKILL.md
└─ docs/
   ├─ development-workflow-draft.md
   └─ project-status.md
```

| ファイル | 役割 |
| --- | --- |
| `AGENTS.md` | 作業開始時に読む資料や、worktree準備スキルへの入口 |
| `prepare-issue-worktree/SKILL.md` | Issueや変更の内容を確認し、ブランチとworktreeを準備するための手順 |
| `development-workflow-draft.md` | ブランチ運用や命名の候補、未決定事項をまとめた相談用の案 |
| `project-status.md` | 現在の状況や判断事項の引き継ぎ |

スキルには、既存の変更を保護し、基点・ブランチ名・作業フォルダを確認する流れを書いています。命名や配置はまだ決め切っていないので、候補を確定済みのルールとして扱わず、必要に応じて利用者と相談します。今回のスキルが扱うのは作業場所の準備までで、Issueの解決やテストの完了を意味するものではありません。

## developに取り込み、クローンを確認

準備した変更は[PR #1](https://github.com/tikomo/library-app-maintenance-lab/pull/1)から `develop` に取り込みました。新しく `develop` をクローンし、指示書とスキルが届くことも確認しています。検証用クローンからブランチとworktreeを作るGit操作も試しました。

ただし、**実際のIssueを新しいAIセッションに読ませ、相談から作業場所の準備まで通して試す確認はまだです**。ファイルが揃っていることと、AIが意図どおりに使えることは別なので、次に確認したいと思います。

現時点のGitHubの既定ブランチは `main` で、今回の指示書とスキルはまだ `main` に取り込んでいません。そのため、今試すなら `develop` を指定してクローンします。

```powershell
git clone --branch develop https://github.com/tikomo/library-app-maintenance-lab.git
```

クローンしたフォルダはVS Codeで開けます。CodexにはVS Code用の拡張機能もあるので、そこで相談しながら進めることも、CodexアプリとVS Codeを併用することもできます。外部MCPは必要ありません。

## このプロジェクト

- [学習記録とアプリ](https://github.com/tikomo/library-learning-app)
- [開発・保守を試すリポジトリのdevelop](https://github.com/tikomo/library-app-maintenance-lab/tree/develop)

---

**ここまでが今回のまとめです。** ここから先は、作業中のCodexとの会話ログを載せています。

## 作業中の会話ログ

話題に関係するやり取りを時系列で抜粋しました。記事作成の相談やツール呼び出しは省略しています。私の発言は、音声入力の言いよどみや明らかな誤変換を、意味を変えない範囲で整えています。Codexの発言はローカルのフォルダリンクを公開先に変更したほかは原文のままです。会話中の状態は発言時点のものです。

### 私

今、学習用のlibrary-learning-appを作っていますよね。今回の運用を試すときは、これとは別にリモートリポジトリを一つ作って、そこで作業していった方がいいですよね。

---

### Codex

別のリモートリポジトリを作る方法もありますが、**今回の目的なら、まずは今の `library-learning-app` をそのまま使うのがおすすめ**です。

理由は、すでにアプリのコード、要件・設計、テスト資料が一緒に入っていて、`main` と `develop` も用意できているからです。この状態でIssueを作れば、実際に「既存のアプリを修正し、資料とテストも更新する」という流れをそのまま試せます。

ただ、別リポジトリにしたい理由によっては、分ける方が合います。

| 進め方 | 向いている場合 |
| --- | --- |
| **今のリポジトリを使う** | これまでの履歴や資料を引き継いで、既存アプリの保守を体験したい |
| **別のリポジトリを作る** | 元のリポジトリを残したまま、設定やブランチ運用を気兼ねなく試したい |

別にする場合は、今の履歴を引き継ぐか、現在の状態を新しいプロジェクトの初版にするかも選ぶことになります。また、既存の記事には今のリポジトリへのリンクがあるので、記事を新しいリポジトリへ移すなら、その扱いも整理する必要があります。

今のリポジトリでも、**別フォルダにクローンして作業する**ことはできます。これなら、現在のローカル作業を保ったまま「開発者が初めてクローンするところ」から試せます。ただし、リモートは同じなので、作ったIssue・PR・プッシュしたブランチは今のGitHubリポジトリに残ります。

なので私は、まず**同じリモートを別フォルダにクローンして試す**ことを提案します。GitHub上の履歴も完全に分けて試したい、ということなら別リポジトリがよいです。

---

### 私

今までの履歴を引き継いでもいいと思ってます。

---

### Codex（作業中のメッセージ）

了解です。これまでのコミット履歴を引き継ぎ、元のリポジトリはそのまま残します。新しい方には、まずコミット済みの状態を移して `main` と `develop` を用意します。

---

### Codex（作業中のメッセージ）

新しいリポジトリが空であることを確認できました。ローカル間の履歴取得が環境の制限で失敗したため、公開済みの元リポジトリから同じコミット履歴を取得します。未コミットの変更は対象に含めません。

---

### Codex

これまでのGit履歴を引き継ぎ、新しいリポジトリに **`main` と `develop`** を作成しました。現在はどちらも、元のリポジトリで最後にコミットした同じ地点から始まっています。

- [新しいGitHubリポジトリ](https://github.com/tikomo/library-app-maintenance-lab)
- [新しいGitHubリポジトリ](https://github.com/tikomo/library-app-maintenance-lab)

元のリポジトリと未コミットの変更はそのまま残しています。未コミットの運用案などは、まだ新しいリポジトリには入っていません。

また、履歴だけでなく、現時点のファイル構成もそのまま引き継いだため、新しい方にも現在は `articles/` が含まれています。記事を元のリポジトリだけに残すか、開発用の資料をどう整理するかは、次に確認しながら進められます。

---

### 私

このスキルはGitHub上に全部公開したいんですけど、今そうなっていますか？ リポジトリを取得して作業を始めるときに、AGENTS.mdやスキルを使えるようにしたいんですよ。

---

### Codex（作業中のメッセージ）

GitHubのどのブランチに `AGENTS.md` とスキルが入っているか、クローン直後に必要な資料まで揃うかを確認します。

---

### Codex

**スキルと運用案はGitHub上に公開済みですが、普通にクローンしただけで使える状態には、まだなっていません。**

現在の状態は次のとおりです。

| ブランチ | 状態 |
| --- | --- |
| `main` | GitHubの既定ブランチ。新しいスキルはまだ入っていない |
| `develop` | 新しいスキルはまだ入っていない |
| `chore/setup-development-workflow` | 新しい `AGENTS.md`、スキル、運用案が入っている |

新しい内容は[作業ブランチ上で公開](https://github.com/tikomo/library-app-maintenance-lab/tree/chore/setup-development-workflow)されていて、[`develop` 宛ての下書きPR](https://github.com/tikomo/library-app-maintenance-lab/pull/1)で確認できます。

ご希望の状態にするには、まずこのPRを `develop` に取り込みます。その後、開発する人が **`develop` を指定してクローン**すれば、`AGENTS.md` とスキル、参照する運用案を一緒に取得できます。

なお、GitHubの「Download ZIP」でもファイルは取得できますが、Gitの履歴やブランチ情報は付かないため、今回の**ブランチ作成・worktree・プッシュ**まで試すには、ZIPではなく `git clone` が必要です。

また、現状のGitHubの既定ブランチは `main` です。`develop` にマージした後も、ブランチを指定せず普通にクローンすると、最初に表示されるのは `main` です。そのため、次に確認したいのは次の点です。

1. 今の運用案とスキルを確認して、PRを `develop` に取り込む。
2. `develop` を指定して別フォルダにクローンする。
3. 新しいセッションで、そのフォルダを開いてAIに依頼し、必要な質問やworktreeの作成ができるか試す。

**まだ実際のIssueを使ってスキルを試したわけではありません。** 公開とクローンでファイルが揃うこと、AIが期待どおりに使えることは、分けて確認します。

---

### 私

developを指定してクローンした後、プロジェクトをVS Codeで開いて作業する感じですか？ でも、CodexのVS Code用プラグインってないですよね。どうしよう。

---

### Codex（作業中のメッセージ）

はい、その流れで作業できます。CodexのVS Code用拡張機能が現在どうなっているかも含めて、選びやすい形に整理します。

---

### Codex

はい、**`develop` をクローンして、そのフォルダを VS Code で開く**流れで大丈夫です。

それと、Codex には **VS Code 用の公式拡張機能があります**。VS Code の拡張機能画面で「Codex」を検索して、OpenAI の拡張機能を入れると、VS Code の中で Codex に相談しながら作業できます。[OpenAI の案内](https://developers.openai.com/resources/videos)

今回の作業イメージは、こんな流れです。

1. `develop` を指定してリポジトリをクローンする。
2. クローンしたフォルダを VS Code で開く。
3. VS Code 内の Codex に「この Issue に対応したい」と相談する。
4. Codex が `AGENTS.md` やスキルを確認し、ブランチ名や worktree の場所を相談する。
5. 作成した worktree のフォルダを VS Code で開き、そこで修正・テストする。
6. 作業ブランチをプッシュし、`develop` に向けて PR を作る。

今回、確認用のクローンはすでに [library-maintenance-fresh](https://github.com/tikomo/library-app-maintenance-lab/tree/develop) に作ってあります。まずはこれを VS Code で開けば、もう一度クローンせずに試せます。

もう一つ、**今使っている Codex アプリで相談し、VS Code では同じフォルダのコードを確認する**使い方もできます。VS Code 内で会話を完結させたいなら拡張機能、今の操作に慣れているなら Codex アプリとの併用、という選び方ですね。どちらも今回の手順に MCP は必要ありません。

なお、前の回答でクローン先のリンクに誤りがありました。上記のリンクが正しい場所です。
