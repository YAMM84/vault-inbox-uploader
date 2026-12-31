# Vault Inbox Uploader

ChatGPTやGeminiなどで生成したMarkdownを貼り付けて1タップで送信するだけで、指定したGitHubプライベートリポジトリの `99_AI作成下書き/` 配下に新規ファイルとしてコミット（`PUT`）できる、単一HTML（依存ライブラリなし）の軽量Webアプリです。

## 主な特徴
- **ゼロハードコード設計**：GitHub Owner名・Repository名・Personal Access Token（PAT）はソースコードに一切含まれず、各端末のブラウザの `localStorage` にのみ保存されます。
- **追記オンリー（Fail-Closed）**：GitHub Contents API への `PUT` 時に `sha` を送信しないため、万が一同名ファイルが存在する場合は上書きせずエラー（HTTP `422`）で安全に停止します。
- **ファイル名自動生成**：
  - 本文先頭行の `99_AI作成下書き/YYYYMMDD_HHMM_...md` を自動検出し、ファイル名抽出＆本文からの1行除去に対応。
  - YAMLフロントマターの `source:` / `title:` や先頭見出しから `YYYYMMDD_HHMM_{source}_{topic}.md`（JST）を自動生成。
- **UTF-8完全対応**：`TextEncoder` + `Uint8Array` によるBase64エンコードと、`encodeURIComponent` による日本語ディレクトリ名エンコードに対応。

---

## 1. GitHub Personal Access Token (PAT) の準備

セキュリティ上、対象Vaultリポジトリのみに権限を絞った **Fine-grained personal access token** の利用を推奨します。

1. GitHub の **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** を開く。
2. **Generate new token** をクリック。
3. **Repository access** で **Only select repositories** を選び、保存先のVaultリポジトリのみを選択。
4. **Permissions** → **Repository permissions** → **Contents** を **Read and write** に設定。
5. トークンを発行し、控えをとる。

---

## 2. GitHub Pages での公開手順

本アプリ自体には秘匿情報が含まれないため、公開用リポジトリの GitHub Pages で安全にホスティングできます（※保存先のプライベートVaultとは別のリポジトリでも構いません）。

1. GitHub 上で新規リポジトリを作成し、`index.html` と `README.md` をプッシュする。
2. リポジトリの **Settings** → **Pages** を開く。
3. **Build and deployment** の **Source** で **Deploy from a branch** を選択。
4. Branch に `main`、フォルダに `/ (root)` を指定して **Save** をクリック。
5. 数十秒〜数分後に発行される `https://<owner>.github.io/<app-repo>/` にアクセスして動作を確認する。

---

## 3. iPhone（Safari）ホーム画面への追加手順

ホーム画面に追加すると、フルスクリーンのPWA風アプリとしてワンタップで起動できます。

1. iPhone の **Safari** で公開した GitHub Pages のURLを開く。
2. 画面下部の **共有ボタン**（四角から上向き矢印のアイコン）をタップ。
3. メニューから **「ホーム画面に追加」** を選択し、名前（`Vault Inbox`）を確認して **「追加」** をタップ。
4. ホーム画面に追加された `Vault Inbox` アイコンから起動し、初回のみ **「GitHub 接続設定」** に Owner / Repository / PAT を入力して **「設定を保存」** をタップする。
   - ※iOSの仕様上、通常Safariと「ホーム画面に追加」したWebアプリでは `localStorage` が独立しているため、ホーム画面へ追加した後にアプリ側で設定を保存してください。
