---
title: "Copilotとエージェントを社内展開する前に情シスが決める4つのこと（データ・作成者・接続先・運用）"
emoji: "🧭"
type: "tech"
topics: ["copilot", "copilotstudio", "powerplatform", "情シス", "AIガバナンス"]
published: true
published_at: 2026-12-17 08:00
---

## この記事で分かること

- Microsoft 365 Copilot とエージェントを広げる前に決める4つの論点
- 「個人で試す → 部門で使う → 全社展開」の3段階ルール
- データポリシー（DLP）で Copilot Studio の何を止められるか
- そのまま使えるチェックリスト24項目

社内展開でつまずく原因は、AI の性能よりも**データの置き場所と権限**です。エージェントや自動化フローを誰でも作れるようになると、その影響はさらに広がります。

## 論点1：データ（どこまで見えてよいか）

### 決めておくこと

- 全社員に共有されているサイト・フォルダーを、誰がいつまでに洗い出すか
- 人事・給与・M&A・顧客の個人情報など、高リスク情報の置き場所
- 権限の見直しが終わるまで、高リスクサイトを Copilot の検索対象から外すか
- 秘密度ラベルを使うか。使うなら名前と基準

### 使える仕組み

| 仕組み | できること | 場所 |
|---|---|---|
| 制限付きコンテンツ検出 | 権限を変えずに、サイトを Copilot と組織全体の検索から外す | SharePoint 管理センター > Sites > Active sites > 各サイトの Settings |
| サイト アクセス レビュー | 過剰共有の見直しをサイト所有者に依頼する | データ アクセス ガバナンスのレポート |
| 「Everyone except external users」のレポート | 全社員グループが付いた場所を一覧にする | 同上 |
| 秘密度ラベル | 区分を付けて、暗号化や表示制御をかける | Microsoft Purview |

#### 制限付きコンテンツ検出を PowerShell で設定する

```powershell
Connect-SPOService -Url https://<tenant>-admin.sharepoint.com

# 高リスクサイトを Copilot と組織全体の検索から外す
Set-SPOSite -Identity https://<tenant>.sharepoint.com/sites/hr -RestrictContentOrgWideSearch $true

# サイト管理者にも設定を任せる場合（既定は SharePoint 管理者のみ）
Set-SPOTenant -DelegateRestrictedContentDiscoverabilityManagement $true

# 設定済みサイトの一覧レポートを作る
Start-SPORestrictedContentDiscoverabilityReport
Get-SPORestrictedContentDiscoverabilityReport
```

:::message
Microsoft Learn によると、この機能には Microsoft Copilot ライセンスと SharePoint Advanced Management が必要です。対象は SharePoint サイトのみで、OneDrive は対象外です。ユーザーがすでに開いている文書の要約などは止まりません。設定の変更は Purview の監査ログに残ります。
:::

## 論点2：作成者（誰が作ってよいか）

- 全社員に個人用エージェントの作成を許すか
- 部門で共有するエージェントの承認者は誰か
- Copilot Studio と Power Automate は研修を受けた人だけにするか
- 作成者向け研修の最低限の内容（入力してよい情報、共有範囲、所有者の登録）

## 論点3：接続先（どこにつないでよいか）

Power Platform のデータポリシーでは、コネクタを **Business / Non-business / Blocked** の3グループに分けます。異なるグループのコネクタ同士はデータを受け渡せません。

### 決めておくこと

- Business グループに入れる標準コネクタ
- Blocked にするコネクタ（個人向けクラウドストレージ、SNS への投稿など）
- 認証なしのエージェントを公開してよいか（推奨は「不可」）
- 例外申請の窓口と条件

### 設定場所と権限

- 場所：Power Platform 管理センター > **Security > Data and privacy > Data policy**（英語表示の場合）
- 作成できる人：テナント管理者、または環境管理者（Environment Admin）
- 対象範囲：全環境、選んだ環境、または一部を除く全環境

### Copilot Studio 固有のコネクタ

ここが note 版にない追加部分です。Copilot Studio の機能の多くは、データポリシー上ではコネクタとして扱われます。たとえば「認証なしの公開を禁止する」は、次のコネクタを Blocked にすることで実現します。

| 制御したいこと | コネクタ名（Learn の表記） |
|---|---|
| 認証なしのチャット | Chat without Microsoft Entra ID authentication in Copilot Studio |
| 任意の HTTP 呼び出し | HTTP（エンドポイントのフィルタリングに対応） |
| Teams / Microsoft 365 への公開 | Microsoft Teams + Microsoft 365 Channel in Copilot Studio |
| Direct Line での公開 | Direct Line channels in Copilot Studio |
| SharePoint への公開 | SharePoint channel in Copilot Studio |
| 外部 SNS への公開 | Facebook channel in Copilot Studio / WhatsApp channel in Copilot Studio |
| テレメトリの外部送信 | Application Insights in Copilot Studio |

ナレッジソースに使う SharePoint や公開 Web サイトは、**Configure connector > Connector endpoints** で許可・拒否するエンドポイントを指定できます。

ポリシーはリアルタイムで適用され、違反があると作成者の画面にエラーが表示され、**Publish** ボタンが押せなくなります。以前あったエージェントの適用除外は、2025年初めからなくなっています。

:::message alert
2019年以降に追加されたコネクタの多くは既定で Non-business に入ります。Non-business を一律ブロックしている組織では、新しいコネクタが知らないうちに使えなくなっていることがあります。
:::

### 分類表の例（叩き台）

部門の代表に使っているサービスを聞いたうえで、次のような表を作って合意しておくと、例外申請の判断が速くなります。以下は例です。

| コネクタ | グループ | 理由 | 例外の条件 |
|---|---|---|---|
| SharePoint / OneDrive for Business | Business | 社内データの保存先 | なし |
| Office 365 Outlook / Teams | Business | 社内の連絡 | なし |
| 個人向けクラウドストレージ | Blocked | 会社のデータが私物に移る | 認めない |
| SNS への投稿 | Blocked | 誤投稿のリスク | 広報部門のみ審査のうえ |
| Chat without Microsoft Entra ID authentication in Copilot Studio | Blocked | 誰でも話しかけられる | 社外向け窓口のみ、情シスレビュー後 |

## 論点4：運用（誰が面倒を見るか）

- エージェントとフローごとに、正・副の所有者を必須にする
- 棚卸しの頻度と停止基準（例：90日使われていなければ停止）
- 退職・異動の手続きに、エージェントとフローの引き継ぎを入れる
- 問題があったときの連絡先と、一時停止できる人

## 3段階の環境ルール

```mermaid
flowchart LR
  S1["段階1：個人で試す<br/>承認不要・台帳に1行<br/>最も厳しいデータポリシー"] --> S2["段階2：部門で使う<br/>部門長の承認＋正副の所有者<br/>Business のコネクタのみ"]
  S2 --> S3["段階3：全社・社外向け<br/>情シスが知識源・認証・ログを確認<br/>四半期の棚卸し対象"]
```

| | 段階1 個人 | 段階2 部門 | 段階3 全社・社外 |
|---|---|---|---|
| 使う人 | 作成者本人 | 部門内 | 全社・複数部門・社外 |
| 入力してよい情報 | 社外秘未満 | 部門の業務情報 | 公開範囲に応じて審査 |
| 承認 | 不要（台帳に登録） | 部門長 | 情シスのレビュー |
| コネクタ | 外部は原則ブロック | Business のみ | 個別に審査 |

全面禁止にすると、社員は個人アカウントの AI に流れます。段階1の「安全に試せる場所」を先に用意するのがポイントです。

## チェックリスト24項目

### データ

- [ ] 全社員に共有されているサイト・フォルダーを一覧にした
- [ ] 人事・給与・個人情報・契約などの高リスク情報の場所を特定した
- [ ] 高リスクサイトの所有者に権限の確認を依頼した
- [ ] 見直しが終わるまで、Copilot の検索対象から外す方法を決めた
- [ ] 秘密度ラベルを使うか、使うなら名前と基準を決めた
- [ ] 古いサイトや使われていないファイルの整理方針を決めた

### 作成者

- [ ] 個人用エージェントを作ってよい人を決めた
- [ ] 部門共有の承認者を決めた
- [ ] 全社公開のレビュー担当を決めた
- [ ] Copilot Studio と Power Automate の作成者の条件を決めた
- [ ] 作成者向けの研修（30〜60分）を用意した
- [ ] 入力してよい情報の線引きを社内ルールに書いた

### 接続先

- [ ] Business グループに入れるコネクタを決めた
- [ ] ブロックするコネクタを決めた
- [ ] 認証なしエージェントの公開を禁止した
- [ ] 公開 Web サイトを知識源にしてよいか決めた
- [ ] 例外申請の窓口と条件を決めた
- [ ] データポリシーの変更履歴を残す場所を決めた

### 運用

- [ ] 所有者（正・副）の登録を必須にした
- [ ] エージェントとフローの台帳の置き場所を決めた
- [ ] 棚卸しの頻度と担当者を決めた
- [ ] 停止基準（例：90日使われていない）を決めた
- [ ] 退職・異動時の引き継ぎを人事の手続きに入れた
- [ ] 問題が起きたときの連絡先と一時停止の権限者を決めた

## 判断に迷うケース

- **営業部が顧客対応のエージェントを部門で共有したい**：段階2です。知識源のフォルダーが部門内に限られているか確認し、所有者を登録してから共有します。知識源の共有範囲がそのまま回答できる範囲になるからです。
- **自分しか見られない人事評価ファイルを個人用エージェントに入れたい**：原則不可です。あとでエージェントを共有した時点で範囲が広がります。
- **受信メールの添付を個人のクラウドストレージに自動保存したい**：不可です。個人向けストレージのコネクタは Blocked にし、会社の OneDrive で代わりにします。
- **取引先にも使ってもらう FAQ エージェントを作りたい**：段階3です。認証方式、知識源、ログを情シスがレビューします。
- **作成者が退職したが、部門では毎日そのフローを使っている**：副の所有者を正に切り替え、台帳を更新します。副がいなければ、まず一時停止を判断できる人を決めます。
- **全社配布までに権限の見直しが間に合わない**：高リスクサイトだけ先に制限付きコンテンツ検出で外し、権限の整理は所有者レビューで並行して進めます。

## 規模別の進め方

- **10〜30人（総務が兼任）**：データと運用を優先。データポリシーは標準的な分類から始める。
- **50〜100人（情シス1〜2名）**：3段階ルールを文書にし、部門長を承認者にする。作成者研修は年2回。
- **300人以上（情シスの専任チーム）**：部門ごとに環境を分け、全社公開のレビューを定型化。四半期ごとにレポートで棚卸しする。

## まとめ：明日やること3つ

1. 全社員に共有されているサイト・フォルダーの一覧を作る（約30分）
2. エージェントとフローの台帳の置き場所を決める（約15分）
3. このチェックリストを情シスと総務の打ち合わせの議題に入れる（約5分）

## 参考

- [Microsoft 365 Copilot blueprint for oversharing](https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-blueprint-oversharing)
- [SharePoint best practices for Microsoft 365 Copilot](https://learn.microsoft.com/sharepoint/sharepoint-copilot-best-practices)
- [Restrict discovery of SharePoint sites and content](https://learn.microsoft.com/en-us/sharepoint/restricted-content-discovery)
- [Configure data security for Microsoft 365 Copilot](https://learn.microsoft.com/en-us/copilot/microsoft-365/configure-data-security-copilot)
- [Configure data policies for agents (Copilot Studio)](https://learn.microsoft.com/microsoft-copilot-studio/admin-data-loss-prevention)
- [Choose between Microsoft 365 Copilot and Copilot Studio to build your agent](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/copilot-studio-experience)

本記事は Microsoft とは関係のない個人の解説です。機能名やライセンスは変わることがあるので、公式ドキュメントで最新情報を確認してください（最終確認：2026年12月）。

---

この記事は、noteで公開した記事を、情シス・エンジニア向けに加筆・再構成したものです。Power Platform のデータポリシーの設定場所、Copilot Studio 固有のコネクタ、制限付きコンテンツ検出のコマンドを追加しました。社内通知文のひな形は note 版に載せています。

noteでは、Copilot の社内展開や AI ガバナンスについて、総務・情シス向けのチェックリストとひな形を毎日公開しています。

- 元記事：[Copilot 社内展開の前に情シスと決める4つのこと](https://note.com/just_hebe4270/n/nee67307ff429)
- 関連：[AIツールの申請・承認フロー](https://note.com/just_hebe4270/n/nbcb3a75746c0)
- 関連：[AIツール台帳の項目と記入例](https://note.com/just_hebe4270/n/nf39fd036b58f)
- noteのトップ：[https://note.com/just_hebe4270](https://note.com/just_hebe4270)
