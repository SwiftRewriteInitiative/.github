# Swift Rewrite Initiative への参加方法

[English](JOINING.md) · [Русский](JOINING.ru.md) · [简体中文](JOINING.zh-CN.md) · [Español](JOINING.es.md) · [Português](JOINING.pt-BR.md) · **日本語** · [한국어](JOINING.ko.md) · [Deutsch](JOINING.de.md)

参加方法は二つあります。**メンバー**（個人）として参加するか、**プロジェクト**（組織に移管される、または組織の一覧に掲載されるリポジトリ）とともに参加するかです。どちらの場合も、メンテナーが以下のチェックリストに基づいて審査します。

## メンバーになる

[`.github`](https://github.com/SwiftRewriteInitiative/.github/issues) に `Membership: <あなたの GitHub ユーザー名>` というタイトルで issue を作成し、以下を確認してください。

- [ ] [マニフェスト](https://github.com/SwiftRewriteInitiative)を読み、その目標に共感している。
- [ ] 行動規範（[Contributor Covenant](https://www.contributor-covenant.org/)）に従うことに同意する。
- [ ] イニシアチブのプロジェクトに、マージされた pull request、レビュー、ベンチマーク、記事のいずれかを少なくとも一つ貢献した、**または**以下のチェックリストを満たすプロジェクトを持ち込む。
- [ ] GitHub で二要素認証を有効にしている。

## プロジェクトを持ち込む

`Project: <リポジトリ名>` というタイトルで、リポジトリへのリンクと簡単な説明を添えて issue を作成してください。プロジェクトは以下を満たす必要があります。

### 必須

- [ ] **目的。** プロジェクトがマニフェストに合致していること：Apple プラットフォームの外でエコシステムを成長させる Swift のライブラリ、ツール、または書き直しであること。
- [ ] **ライセンス。** Apache 2.0 または MIT。すべてのコードがそのライセンスの下で再配布可能であること。
- [ ] **安全性。** `unsafe` API は最小限かつ隔離されており、各使用箇所に正当な理由がコメントされていること。Swift 6 言語モード（strict concurrency）でデータ競合の警告なしにビルドできること。
- [ ] **Linux。** Linux でビルドでき、テストが通ること。
- [ ] **CI。** すべての pull request でビルドとテストが自動実行されること。
- [ ] **テスト。** 公開 API がテストでカバーされていること。
- [ ] **ドキュメント。** 目的、インストール方法、最小限の例、対応プラットフォームを記載した README があること。公開 API が文書化されていること（DocC）。
- [ ] **Swift Package Manager。** プロジェクトが SwiftPM パッケージであること。
- [ ] **メンテナー。** issue や pull request に対応するアクティブなメンテナーが少なくとも一人いること。

### 推奨

- [ ] 意味がある場合は Windows、Android、WebAssembly、または Embedded Swift をサポートしている。
- [ ] パフォーマンスに関する主張が再現可能なベンチマークで裏付けられている。理想的には、置き換え対象の C、C++、Rust ライブラリとの比較で。
- [ ] [Swift Package Index](https://swiftpackageindex.com) に掲載されている。
- [ ] 新しいコントリビューター向けの「good first issue」タスクがある。
- [ ] `CONTRIBUTING.md` とセキュリティポリシー（`SECURITY.md`）がある。

## 審査

1. メンテナーがチェックリストに基づいて issue を審査します。通常は 2 週間以内です。
2. 不足している項目は issue に記載されます。修正した上で再審査を依頼できます。
3. 承認されると、リポジトリは組織に移管されます（ご自身のアカウントに残したい場合は、組織からリンクのみ掲載することもできます）。メンテナー権限はそのまま保持されます。

12 か月間メンテナンスされていないプロジェクトは「アーカイブ済み」ステータスに移されることがあります。元の作者は常にクレジットされます。
