---
title: "Copilot・Agent Builder・Copilot Studio・Power Automateの使い分け（ライセンス整理と判断フロー付き）"
emoji: "🧩"
type: "tech"
topics: ["copilot", "copilotstudio", "powerautomate", "AIエージェント", "AIガバナンス"]
published: true
published_at: 2026-12-18 08:00
---

## 結論

**「何をしたいか」で選びます。** 機能の一覧で比べると違いが分からなくなるので、まずは次の4つに分けて考えます。

| ツール | ひとことで | 作る人 | 作る難しさ |
|---|---|---|---|
| Microsoft 365 Copilot（Copilot Chat） | その場の作業の相棒 | 作らない（全員が使う） | なし |
| Agent Builder | 社内情報に答える専用の Copilot を作る | 業務担当者 | 低い（会話で設定） |
| Copilot Studio | 本格的なエージェントの開発環境 | 作成者・情シス | 中〜高 |
| Power Automate | 決まった手順の自動化 | 研修を受けた業務担当者 | 中 |

## 判断フロー

```mermaid
flowchart TD
  A[やりたい業務] --> B{1回きりの作業?}
  B -- はい --> C[Copilot で十分]
  B -- いいえ --> D{人の判断が要らない<br/>決まった手順?}
  D -- はい --> E[Power Automate]
  D -- いいえ --> F{社内文書から<br/>同じ種類の質問に答える?}
  F -- はい --> G[Agent Builder]
  F -- いいえ --> H{社外向け・外部システム連携・<br/>開発/本番の環境管理が要る?}
  H -- はい --> I[Copilot Studio]
  H -- いいえ --> C
  G -. 足りなくなったら .-> I
```

始めるときの順番の目安です。

1. **まず Copilot で試す（1日程度）**：プロンプトだけで解決するか確かめます。1回きりの作業はここで終わることが多いです。
2. **同じプロンプトを繰り返し書くようになったら（1週間程度）**：同じ資料から答えるなら Agent Builder、決まった手順なら Power Automate です。
3. **それでも足りなければ（1か月以上）**：Copilot Studio を情シスと一緒に検討します。

大きな開発から始めないことで、費用と管理の手間を抑えられます。

## 比較の4つの観点

| 観点 | Copilot | Agent Builder | Copilot Studio | Power Automate |
|---|---|---|---|---|
| 何をするか | その場の下書き・要約・分析 | 決めた目的と知識源の範囲で答える | 会話・処理・システム連携を組み合わせる | 決まった手順を自動で実行 |
| 誰が使うか | 全員 | 本人・少人数・社内 | 部門・全社・社外 | 部門内 |
| ガバナンスで見る点 | 社内データの共有範囲 | 知識源とエージェントの共有範囲 | 認証・公開チャネル・コネクタとデータポリシー | 使うコネクタ・所有者のいないフロー |

Microsoft Learn では、社内のユーザー向けで、指示と Microsoft 365 の知識源で足りるなら Agent Builder から始めるよう勧めています。また、**複数部門で使うこと自体は Copilot Studio が必要な理由にならない**とも書かれています。Copilot Studio に進むのは、次のような場合です。

- 社外のユーザーやチャネル（顧客向けの Web サイトなど）に、必要な認証をかけて公開したい
- 外部サービスの操作や業務フローのロジックが要る
- 開発・テスト・本番の環境、アプリのライフサイクル管理、分析が要る
- Power Platform の環境やコネクタの単位で統制したい

## ライセンスの整理

ここが note 版から一番加筆した部分です。Microsoft Learn の「Requirements for Copilot extensibility options」（2026年11月16日更新）をもとに整理しました。

| やりたいこと | 必要なもの |
|---|---|
| Copilot Chat を使う | Microsoft 365 の契約があれば利用可能。エージェント関連はテナントの設定で制限されることがある |
| 指示と Web だけを使うエージェント | Copilot ライセンスも従量課金も不要 |
| SharePoint や Copilot コネクタなど社内データを使うエージェント | Microsoft 365 Copilot ライセンス、または従量課金（Copilot Credits） |
| メール・人・Teams のメッセージや会議を使うエージェント | Microsoft 365 Copilot ライセンス |
| Copilot Studio で社内データを使う | 従量課金、または Copilot Studio ライセンス |
| 従量課金を有効にする | Azure サブスクリプションと、Microsoft 365 管理センターでの課金ポリシー設定 |

:::message alert
同じ Learn のページの中でも、Copilot Studio の作成に Microsoft 365 Copilot ライセンスが要るかどうかの記載が分かれています。自社の契約でどうなるかは、管理者に確認してから展開してください。従量課金は GCC / GCCH では使えません。
:::

## 業務別の早見表（10例）

| 業務 | おすすめ | 理由 |
|---|---|---|
| 会議メモの要約とフォローメールの下書き | Copilot | その場の1回きりの作業 |
| Word で提案書の初稿 | Copilot | アプリ内ですぐ下書き |
| 売上表から傾向を見る | Copilot | その場の分析 |
| 社内規程の質問に答える | Agent Builder | 社内文書をもとに答えたい |
| 研修資料で新人をサポート | Agent Builder | 特定の資料に絞った相談役 |
| 営業向け商品 FAQ | Agent Builder で始める | 小さく始めて、統制が要るようになったら移す |
| 受講生・顧客向けの問い合わせ窓口 | Copilot Studio | 社外公開には認証とチャネル設計が要る |
| 問い合わせを分類して基幹システムに起票 | Copilot Studio | システム連携と複数手順の処理 |
| フォームの回答を毎日集めて Teams に通知 | Power Automate | 決まった繰り返し |
| 請求書の添付をフォルダーに保存して担当者に通知 | Power Automate | 決まった手順を確実に実行 |

## 判断に迷うケース

- **毎週同じレポートを Copilot に作らせている**：データ集めは Power Automate で自動化し、文章は Copilot に任せます。
- **1部門で作った規程 Q&A エージェントを他部門でも使いたい**：Agent Builder のまま共有範囲を広げられます。開発・本番の環境分けやコネクタ単位の統制が必要になったら、Copilot Studio にコピーします。コピーは同期ではなく別物のスナップショットになり、知識源や機能の一部は再設定が必要です。公開前にテストします。
- **Copilot ライセンスのない社員が、社内ファイルを使うエージェントを使えるか**：上のライセンス表のとおり、Copilot ライセンスか従量課金が必要です。費用を情シスと確認してから広げます。
- **Power Automate と Copilot Studio はどちらも「自動化」に見える**：会話から始まるなら Copilot Studio、メールの受信や時刻などのイベントから始まるなら Power Automate です。
- **Agent Builder で社外向けのチャットボットを作りたい**：Agent Builder は社内向けです。社外公開は認証とチャネルの設定が要るので Copilot Studio の領域です。
- **これらを使わず、無料の外部 AI サービスで済ませたい**：先に、入力してよい情報を決めます。

## 開発者向け：もう2つの選択肢

note 版では触れなかった、エンジニア向けの選択肢です。

| 選択肢 | 向いている人 | 特徴 |
|---|---|---|
| Microsoft 365 Agents Toolkit | プロコードの開発者 | 宣言型エージェントを、ソース管理されたプロジェクトとして作る。マニフェストや API 連携を直接制御でき、VS Code やコマンドラインで検証・パッケージ化・公開できる |
| Microsoft 365 Agents SDK | 独自のオーケストレーションやモデルを使いたい開発者 | カスタム エンジン エージェントを作る。オーケストレーション、モデル、ホスティングを自分で用意し、Microsoft 365 Copilot や Teams など複数のチャネルで動かせる |

Agent Builder・Copilot Studio・Agents Toolkit で作るのは、Microsoft 365 の管理されたランタイムで動く**宣言型エージェント**です。Agents SDK で作る**カスタム エンジン エージェント**は別の分類になります。

ソース管理やコードレビューの流れに乗せたいチームは、Agents Toolkit を候補に入れておくとよいと思います。

## よくある失敗

1. 最初から Copilot Studio で大きく作ろうとして止まる → Agent Builder で試作し、使われることを確かめてから移す
2. 作成者の退職で Power Automate のフローが止まる → 正・副の所有者を登録し、台帳で管理する
3. 広く共有されたフォルダーを知識源にする → 知識源にする前に、誰が見られるかを確認する
4. 機能一覧で研修して覚えられない → 業務で分ける4分類と早見表だけを教える

## 社内説明用の一文

> 当社では、その場の作業は Copilot、社内文書の Q&A は Agent Builder、システム連携や社外公開は Copilot Studio、繰り返しの作業は Power Automate を使います。迷ったらまず Copilot で試し、繰り返しになったら情シスに相談してください。

## まとめ：明日やること3つ

1. 毎週やっている作業を3つ書き出す（10分）
2. それぞれを上の早見表の4分類に当てはめる（10分）
3. 1つを Copilot Chat で試す（30分）

## 参考

- [Choose between Microsoft 365 Copilot and Copilot Studio to build your agent](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/copilot-studio-experience)
- [Choose the right tool to build your declarative agent](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/declarative-agent-tool-comparison)
- [Requirements for Copilot extensibility options](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/prerequisites)
- [Microsoft 365 Copilot Chat overview](https://learn.microsoft.com/en-gb/copilot/overview)
- [Data Loss Prevention (DLP) policies (Power Platform)](https://learn.microsoft.com/power-platform/admin/wp-data-loss-prevention)

本記事は Microsoft とは関係のない個人の解説です。機能名やライセンスは変わることがあるので、公式ドキュメントで最新情報を確認してください（最終確認：2026年12月）。

---

この記事は、noteで公開した記事を、情シス・エンジニア向けに加筆・再構成したものです。判断フローの図、ライセンスの整理表、開発者向けの選択肢（Microsoft 365 Agents Toolkit / Agents SDK）を追加しました。

noteでは、Copilot の社内展開や AI ガバナンスについて、総務・情シス向けのチェックリストとひな形を毎日公開しています。

- 元記事：[Copilot・Agent Builder・Copilot Studio・Power Automateの違い](https://note.com/just_hebe4270/n/n38489fd66255)
- 関連：[Copilot 社内展開の前に情シスと決める4つのこと](https://note.com/just_hebe4270/n/nee67307ff429)
- 関連：[AIガバナンス入門](https://note.com/just_hebe4270/n/n000327c0dcc7)
- noteのトップ：[https://note.com/just_hebe4270](https://note.com/just_hebe4270)
