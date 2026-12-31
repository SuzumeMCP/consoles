<p align="center">
  <img src="https://raw.githubusercontent.com/SuzumeMCP/.github/main/assets/suzumemcp-banner.png" width="100%" alt="SuzumeMCP" />
</p>

# consoles

<p align="center"><b>🖥️ consoles — SuzumeMCP 管理コンソールのカタログ：console-web と console-cli</b></p>

<p align="center">
  <a href="https://suzumemcp.dttjp.com">🌐 公式サイト</a> ・
  <a href="https://github.com/SuzumeMCP">♡ GitHub Organization</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/releases">🎁 Releases</a> ・
  <a href="https://github.com/SuzumeMCP/nodes">🧩 Nodes</a>
</p>

<p align="center">
  <a href="README.md">English</a> ・ <b>日本語</b>
</p>

> 🖥️ **consoles** は **SuzumeMCP 管理コンソールのカタログリポジトリ** です。公式コンソールの `console-web`（ブラウザ向け WebUI / PWA）と `console-cli`（GUI 依存ゼロの `suzumectl`）を並べて紹介し、[`registry.json`](registry.json) に記録します。[`nodes`](https://github.com/SuzumeMCP/nodes) と対をなす構成です。

## ✨ コンソール一覧

| コンソール | 形態 | 特徴 | リポジトリ |
| :--- | :--- | :--- | :--- |
| **console-web** | 管理者 WebUI / PWA | Console Profile（`/console/v0`）向けの同一オリジン UI。Web Locks API / `BroadcastChannel` によるトークン更新のシングルフライト。WebAuthn / Passkey ＋ TOTP ＋ ECDSA P-256 端末鍵のパスワードレス認証 | [`SuzumeMCP/console-web`](https://github.com/SuzumeMCP/console-web) |
| **console-cli** | `suzumectl`（管理者 CLI） | GUI 依存ゼロ。1 リポジトリをクロスコンパイルして全 OS に対応。SSH 経由の復旧と常時 2 ステップの OAuth 承認。`/run/suzumemcp/console.sock` によるローカル管理 | [`SuzumeMCP/console-cli`](https://github.com/SuzumeMCP/console-cli) |

- 🔐 どちらのコンソールも SuzumeMCP Server の **Console Profile**（`/console/v0`）を操作し、パスワードレスな Console 認証を共有します。
- 📱 将来 Android / iOS などのネイティブアプリを作る予定です。各コンソールは接続時に Server の API 版・機能（`GET /api/v0/meta` の `api_version`・`features`）を確認します。
- 🧭 `console-web` は同一オリジン配信のブラウザ体験を、`console-cli` はローカル復旧・OAuth コード／DCR 承認・SSH 経由のリモート管理を担います。

## 📒 registry.json

```json
{
  "schema_version": 1,
  "consoles": [
    {
      "id": "console-web",
      "name": "console-web",
      "description": "Administrator WebUI / PWA (Console Profile)",
      "kind": "official",
      "repo": "https://github.com/SuzumeMCP/console-web"
    },
    {
      "id": "console-cli",
      "name": "console-cli",
      "description": "suzumectl — GUI-free administrator CLI",
      "kind": "official",
      "repo": "https://github.com/SuzumeMCP/console-cli"
    }
  ]
}
```

## 🔗 関連リポジトリ

- 🖥️ Server: [`SuzumeMCP/server`](https://github.com/SuzumeMCP/server)
- 🫧 WebUI / PWA: [`SuzumeMCP/console-web`](https://github.com/SuzumeMCP/console-web)
- ⌨️ CLI（`suzumectl`）: [`SuzumeMCP/console-cli`](https://github.com/SuzumeMCP/console-cli)
- 🧩 Nodes カタログ: [`SuzumeMCP/nodes`](https://github.com/SuzumeMCP/nodes)
- 🏠 統括: [`SuzumeMCP/suzumemcp`](https://github.com/SuzumeMCP/suzumemcp)
---

## 🐦 SuzumeMCP について

**SuzumeMCP** は、*MCP を、どの端末からでも。* を掲げるオープンソース・セルフホストの MCP（Model Context Protocol）エコシステムです。1 つの **Server**、外向き接続だけで動く **Suzume Node Protocol**（`v0.2.0`）、管理用の **コンソール**、あらゆる端末やサービスを安全に Server へつなぐ **Nodes** で構成されます。

### 🏠 リポジトリ

| リポジトリ | 役割 |
| :--- | :--- |
| [`SuzumeMCP/.github`](https://github.com/SuzumeMCP/.github) | Organization プロフィールと全リポジトリ共通のコミュニティファイル（Issue / PR テンプレート・セキュリティポリシー・コントリビューションガイド） |
| [`SuzumeMCP/server`](https://github.com/SuzumeMCP/server) | SuzumeMCP Server — Go 製エンジン、4 Profile（MCP / Console / API / Board）、`docs/` の正本仕様 |
| [`SuzumeMCP/suzume-node-protocol`](https://github.com/SuzumeMCP/suzume-node-protocol) | Suzume Node Protocol 公式仕様書・機械可読スキーマバンドル（`v0.2.0`） |
| [`SuzumeMCP/nodes`](https://github.com/SuzumeMCP/nodes) | 公式＆コミュニティ Nodes のカタログレジストリ（`registry.json`） |
| [`SuzumeMCP/consoles`](https://github.com/SuzumeMCP/consoles) | 管理コンソールのカタログ — `console-web` と `console-cli` をまとめて紹介 |
| [`SuzumeMCP/console-web`](https://github.com/SuzumeMCP/console-web) | 管理者 WebUI / PWA（Console Profile） |
| [`SuzumeMCP/console-cli`](https://github.com/SuzumeMCP/console-cli) | `suzumectl` — GUI 依存ゼロの管理者 CLI、クロスコンパイルで全 OS 対応 |
| [`SuzumeMCP/suzumemcp`](https://github.com/SuzumeMCP/suzumemcp) | 総合案内・リリース／配布アーキテクチャ・統合 Stable / PreRelease リリースの umbrella リポジトリ |
| [`SuzumeMCP/suzumemcp.github.io`](https://github.com/SuzumeMCP/suzumemcp.github.io) | ランディングページ・ドキュメントサイト・自動更新 JSON（`/update/stable.json`, `/update/prerelease.json`） |
| [`SuzumeMCP/apt`](https://github.com/SuzumeMCP/apt) | Debian / Ubuntu 向け APT リポジトリのメタデータ＆公開鍵（`/apt/`） |
| [`SuzumeMCP/rpm`](https://github.com/SuzumeMCP/rpm) | Fedora / RHEL 向け DNF/RPM リポジトリのメタデータ＆公開鍵（`/rpm/`） |

### 🌐 配信・ドキュメント

- 公式サイト: <https://suzumemcp.dttjp.com> ・ Organization: <https://github.com/SuzumeMCP>
- Releases: <https://github.com/SuzumeMCP/suzumemcp/releases>
- 自動更新 JSON: `https://suzumemcp.dttjp.com/update/stable.json` / `https://suzumemcp.dttjp.com/update/prerelease.json`
- パッケージリポジトリ: `https://suzumemcp.dttjp.com/apt/`（APT）・`https://suzumemcp.dttjp.com/rpm/`（DNF/RPM）
- 共通規約: [`REPOSITORY_LAYOUT.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/REPOSITORY_LAYOUT.md) ・ [`CONVENTIONS.md`](https://github.com/SuzumeMCP/.github/blob/main/docs/CONVENTIONS.md)

### 🤝 コントリビューション

- [コントリビューションガイド](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md)（Apache License 2.0 ＋ DCO 署名）
- [サポート](https://github.com/SuzumeMCP/.github/blob/main/SUPPORT.md) ・ [セキュリティポリシー](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md) ・ [行動規範](https://github.com/SuzumeMCP/.github/blob/main/CODE_OF_CONDUCT.md)

## 🐤 セルフホスト専用

SuzumeMCP は **セルフホストのソフトウェア** です。SuzumeMCP に **公式のクラウド版・ホスト版・マネージド SaaS 版はありません**。SuzumeMCP Organization は、SuzumeMCP の名前を使う第三者のホスティングサービスを運営しておらず、推奨もしていません。

- ✅ 自前のサーバーでの運用、改修、自社製品への組み込み、自社の顧客や従業員への提供は、Apache License 2.0 の下で歓迎します（良識ある企業の利用も歓迎）。
- ⚠️ SuzumeMCP を使ったサービスを運用する場合でも、SuzumeMCP 公式のサービスであるかのように表示したり、公式の推奨・提携・関連があると示唆したりしないでください。
- 🚫 **Apache License 2.0 第6条** に基づき、事前の書面による許可なく、「SuzumeMCP」の名称・ワードマーク・ロゴを、ホスティングサービスの名称・ドメイン・ブランディングや、公式の推奨・提携の宣伝に使用することはできません。詳しくは [TRADEMARK.md](https://github.com/SuzumeMCP/.github/blob/main/TRADEMARK.md) と [NOTICE](NOTICE) を見てね。

## 📜 ライセンス

**Apache License 2.0** — Copyright 2026 SuzumeMCP Contributors。詳しくは [LICENSE](LICENSE) と [NOTICE](NOTICE) を見てね。
