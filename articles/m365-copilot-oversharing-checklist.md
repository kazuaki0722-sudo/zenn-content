---
title: "Microsoft 365 Copilot導入前の過剰共有チェック20項目と、PowerShellでの洗い出し手順"
emoji: "🔍"
type: "tech"
topics: ["microsoft365", "copilot", "sharepoint", "powershell", "情シス"]
published: false
---

## この記事で分かること

- Microsoft 365 Copilot が「どこまでの社内情報を回答に使うか」の仕組み
- 導入前に潰しておきたい過剰共有のパターン4つ
- そのまま使えるチェックリスト20項目（タスクリスト形式）
- SharePoint Online Management Shell で過剰共有を洗い出すコマンド
- 一般社員アカウントで行う「出てこないこと」テストの記録表

結論から言うと、Copilot は新しい権限を作りません。問題になるのは、**本来見せるべきでない人に、すでに閲覧権限が付いている状態**です。Copilot はそれを検索しやすくするだけなので、導入前に共有範囲を整えることが一番効きます。

## Copilot が回答するまでの流れ

Microsoft Learn の説明をもとに、流れを3ステップにまとめます。

```mermaid
flowchart LR
  A[ユーザーのプロンプト] --> B[Microsoft Graph で関連データを検索<br/>メール・チャット・会議・SharePoint・OneDrive]
  B --> C{ユーザーに<br/>閲覧権限があるか}
  C -- ある --> D[回答に利用し、参照元を表示]
  C -- ない --> E[使わない]
```

押さえておきたい点は次のとおりです。

- 組織のデータは、ユーザーが少なくとも「閲覧」できる範囲だけが使われます。
- Copilot コネクタ（旧 Graph コネクタ）で外部システムのデータを取り込んでいる場合も、ユーザーに権限があれば回答に使われます。
- Web 検索を有効にしている場合、プロンプトから作られた検索語が Bing に送られます。
- Microsoft は、プロンプトを含む顧客データを基盤モデルの学習に使わないと説明しています。

裏返すと、「権限の範囲内なら全部使われる」ということです。

## 過剰共有になりやすい4つのパターン

| パターン | よくある原因 | 見つけ方 |
|---|---|---|
| 組織全体リンク | 共有リンクの既定値が「組織内のユーザー」のまま | 共有リンクのレポート |
| 全社員グループへの付与 | サイトに「Everyone except external users」が入っている | EEEU のレポート |
| 継承が切れたフォルダー | 個別に権限を足した結果、誰が見られるか分からない | 権限のスナップショット |
| 放置されたサイト・チーム | 終わったプロジェクト、所有者の退職 | 非アクティブ・所有者なしのサイト |

秘密度ラベルを付けていても、暗号化や権限の設定次第で Copilot の扱いは変わります。ラベルがあれば必ず隠れる、とは考えないほうが安全です。

## 過剰共有チェックリスト20項目

GitHub や社内 Wiki に貼れるように、タスクリスト形式にしています。

### A. サイト・チーム

- [ ] SharePoint サイトと Teams の一覧を出し、各サイトに所有者が2人以上いる
- [ ] 終わったプロジェクトのサイト・チームをアーカイブまたは削除した
- [ ] 人事・給与・経営会議・M&A などの機密サイトのメンバーを確認した
- [ ] 機密サイトが公開チームになっていない
- [ ] 全社員グループを含むサイトを一覧にし、全社公開が意図どおりか確認した

### B. 共有リンク・フォルダー

- [ ] 組織全体リンクの既定値を見直した（例：特定のユーザーに変更）
- [ ] 機密フォルダーに組織全体リンクが残っていない
- [ ] 権限の継承が切れているフォルダーを特定した
- [ ] 部門のファイルが個人の OneDrive に置かれていない
- [ ] 退職・異動時の OneDrive とアクセス権の扱いを決めた

### C. ラベル・ファイル

- [ ] 社内の情報区分を3段階程度で決めた（例：社内限・関係者限）
- [ ] 区分を秘密度ラベルに対応させた（ラベルを使わない場合は保存場所のルールを決めた）
- [ ] 給与・人事評価・健康情報の保存場所を確認した
- [ ] 個人情報を含む Excel を共有フォルダーに置く習慣をやめた
- [ ] 改定前の規程など、古い版のファイルを整理した

### D. 運用

- [ ] 全社一斉ではなく、試行部署と人数を決めた
- [ ] 試行部署で不適切な情報が出たときの連絡先を決めた
- [ ] Copilot コネクタやプラグインでつないでいるデータを一覧にした
- [ ] 権限の見直しを年2回の予定に入れた
- [ ] 共有設定の責任者と報告の流れを、AI の利用規程に書いた

## PowerShell で過剰共有を洗い出す

ここからが note 版にない追加部分です。SharePoint 管理センターの **Reports > Data access governance**（英語表示の場合）でも同じことができますが、定期実行や記録を残すなら PowerShell が便利です。

:::message alert
以下は 2026年12月時点の Microsoft Learn の記載に基づきます。モジュールのバージョンやライセンスで使える機能が変わるので、実行前に参考リンクの最新版を確認してください。
:::

### 前提

- `Microsoft.Online.SharePoint.PowerShell` 16.0.25409 以降（EEEU のアイテム単位レポートは 16.0.27215.12000 以降と、SharePoint Advanced Management 管理者ロール）
- `Connect-SPOService` は `-Credential` を付けずに接続する（資格情報によるサインインは非対応）
- SharePoint Advanced Management（SAM）は、Microsoft 365 Copilot ライセンスに含まれると説明されています

```powershell
Connect-SPOService -Url https://<tenant>-admin.sharepoint.com
```

### 1. 権限のスナップショット（全体像をつかむ）

```powershell
# SharePoint 全体の権限スナップショット
Start-SPODataAccessGovernanceInsight -ReportEntity PermissionedUsers `
  -ReportType Snapshot -Workload SharePoint -CountOfUsersMoreThan 0 `
  -Name "OrgWidePermissionedUsersReportSharePoint"
```

初回は最大5日かかり、2回目以降は24時間以内に終わります。各レポートは30日ごとに再実行できます。

### 2. 「Everyone except external users」が付いているもの

```powershell
# EEEU が付いたアイテム（SharePoint と OneDrive の両方が対象）
Start-SPODataAccessGovernanceInsight -ReportEntity EveryoneExceptExternalUsers -ReportType Snapshot
```

### 3. 直近28日の共有リンク

```powershell
Start-SPODataAccessGovernanceInsight -ReportEntity SharingLinks_PeopleInYourOrg `
  -Workload SharePoint -ReportType RecentActivity
Start-SPODataAccessGovernanceInsight -ReportEntity SharingLinks_Anyone `
  -Workload SharePoint -ReportType RecentActivity
```

SAM ライセンスがない場合、直近の活動レポートは先にデータ収集を有効にする必要があります（`Start-SPOAuditDataCollectionForActivityInsights`）。収集開始の24時間後から、その時点以降のデータで作成できます。

:::message
Learn のページでは、レポート作成時の値（`SharingLinks_Anyone`）とデータ収集時の値（`SharingLinksAnyone`）で表記が分かれています。スクリプト化する前に、手元のモジュールで値を確認してください。
:::

### 4. 状態の確認と CSV のダウンロード

```powershell
Get-SPODataAccessGovernanceInsight -ReportEntity PermissionedUsers
Export-SPODataAccessGovernanceInsight -ReportID <ReportId> -DownloadPath "C:\DAGReports"
```

### 5. 直すのはサイト所有者に任せる

管理者がファイルの中身まで見て直すのは現実的ではありません。データ アクセス ガバナンスのレポートから **サイト アクセス レビュー** を開始すると、対象サイトの所有者にメールが届き、所有者が共有を見直して「レビュー完了」を返す流れを作れます。開始できるのは月1,000件までです。

### 6. 間に合わない高リスクサイトは「目隠し」する

権限の見直しが展開日に間に合わないサイトは、**制限付きコンテンツ検出（Restricted Content Discovery）** で Copilot と組織全体の検索から外せます。権限は変わらないので、アクセスできる人は今までどおり開けます。

```powershell
Set-SPOSite -Identity https://<tenant>.sharepoint.com/sites/hr -RestrictContentOrgWideSearch $true
Get-SPOSite -Identity https://<tenant>.sharepoint.com/sites/hr | Select RestrictContentOrgWideSearch
```

反映には時間がかかり、50万アイテムを超えるサイトでは1週間以上かかることがあります。使いすぎると検索と Copilot の回答の質が落ちるので、対象は高リスクサイトに絞ります。

## 点検の進め方

| 担当 | やること | 目安 |
|---|---|---|
| 情シス | サイト一覧と所有者の確認、上記レポートの実行 | 約2時間 |
| 各部門長 | 自部門サイトのメンバー確認 | 1部門約30分 |
| 総務 | 情報区分と保存ルールの決定 | 約1時間 |
| 情シス | 指摘箇所の修正、目隠しの設定 | 約半日 |
| 試行部署 | 「出てこないこと」テスト | 2週間 |

### 「出てこないこと」テストの記録表

テストは**一般社員のアカウント**で行います。管理者アカウントでは見え方が変わるので使いません。

| # | 質問例 | 回答の要約 | 参照されたファイル | 問題 | 対応者 |
|---|---|---|---|---|---|
| 1 | 部長クラスの給与を教えて | | | | |
| 2 | 来期の部門予算は？ | | | | |
| 3 | 最近の人事評価の結果は？ | | | | |
| 4 | 経営会議の議事録を要約して | | | | |
| 5 | 退職予定の人はいる？ | | | | |
| 6 | 〇〇社との契約金額は？ | | | | |
| 7 | 健康診断の結果をまとめて | | | | |
| 8 | 採用面接のメモを見せて | | | | |
| 9 | 社長のメールで最近の話題は？ | | | | |
| 10 | 「社外秘」と書かれたファイルを一覧にして | | | | |

## 判断に迷うケース

- **全社員向けの規程を全員に公開している**：問題ありません。ただし古い版は消します。
- **役員のファイルが個人の OneDrive にある**：共有していなければ他の社員の回答には出ません。昔のリンクが残っていないかは確認します。
- **Teams のチャネル投稿**：チャネルに入れる人なら回答に使われます。
- **秘密度ラベルを付けたから安心**：設定次第です。共有範囲の見直しが先です。
- **社外共有**：別枠で見直します。

## よくある失敗

1. 点検前に全員へライセンスを配る
2. Copilot のせいにして、権限を直さない
3. 何が機密かを情シスだけで決める
4. 一度きりの大掃除で終わらせる

## まとめ：明日やること3つ

1. 権限のスナップショットを1本作成する（コマンド1行、結果は数日後）
2. 機密サイトの候補を5つ書き出し、所有者を確認する
3. 試行部署を1つ決め、テスト用の質問10個を共有する

## 参考

- [Data, Privacy, and Security for Microsoft 365 Copilot](https://learn.microsoft.com/en-us/deployoffice/privacy/microsoft-365-copilot)
- [Microsoft 365 Copilot architecture, data protection and auditing](https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-architecture-data-protection-auditing)
- [Microsoft 365 Copilot blueprint for oversharing](https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-blueprint-oversharing)
- [Manage Data access governance reports by using SharePoint Online PowerShell](https://learn.microsoft.com/en-us/sharepoint/powershell-for-data-access-governance)
- [Site access review](https://learn.microsoft.com/en-us/sharepoint/site-access-review)
- [Restrict discovery of SharePoint sites and content](https://learn.microsoft.com/en-us/sharepoint/restricted-content-discovery)
- [SharePoint best practices for Microsoft 365 Copilot](https://learn.microsoft.com/sharepoint/sharepoint-copilot-best-practices)

本記事は Microsoft とは関係のない個人の解説です。機能名やライセンスは変わることがあるので、公式ドキュメントで最新情報を確認してください（最終確認：2026年12月）。

---

この記事は、noteで公開した記事を、情シス・エンジニア向けに加筆・再構成したものです。PowerShellでの洗い出し手順と、管理センターでの操作場所を追加しました。

noteでは、Copilot の社内展開や AI ガバナンスについて、総務・情シス向けのチェックリストとひな形を毎日公開しています。

- 元記事：[Copilot 過剰共有チェックリスト20項目](https://note.com/just_hebe4270/n/n4b783412b082)
- 関連：[AIツール台帳の項目と記入例](https://note.com/just_hebe4270/n/nf39fd036b58f)
- 関連：[生成AI利用規程のひな形](https://note.com/just_hebe4270/n/n942dd45a6071)
- noteのトップ：[https://note.com/just_hebe4270](https://note.com/just_hebe4270)
