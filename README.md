# Programming School Public Site

講師が管理する、活動紹介、生徒向け教材、ブラウザエディターの静的サイトです。講師用教材や運営資料が入った開発用ディレクトリとは分離して公開します。現在はGitHub Pagesで公開しており、このディレクトリをそのままCloudflare Pagesへ移行できます。

## 初回公開

1. GitHubで空の公開リポジトリ `programming-school` を作成する
2. このディレクトリで次を実行する。

```bash
git add .
git commit -m "Create programming school website"
git remote add origin https://github.com/OWNER/programming-school.git
git push -u origin main
```

3. GitHubの `Settings` → `Pages` を開く
4. `Source` を `Deploy from a branch` にする
5. Branchを `main`、フォルダを `/(root)` にして保存する
6. 発行されたURLを、外部ブラウザで確認する

## 生徒作品の扱い

- エディターはブラウザ内だけで動作し、生徒の入力をサーバーへ送信しない
- 作品のダウンロード機能は設けない
- 作品の外部公開機能は設けない
- 授業ではGoogle Meetの画面共有を使って作品を発表する
- タブを閉じたり再読み込みしたりすると編集内容は消えるため、授業中に完成と発表まで行う

## Cloudflare Pagesへの移行

Cloudflareへ移行するときは、この公開専用リポジトリをPagesプロジェクトへ接続する。フレームワークは不要で、ビルドコマンドは空欄、出力ディレクトリはリポジトリのルートを指定する。独自ドメインはPagesの表示確認後に接続する。

`_headers` はCloudflare Pagesで配信時に適用されるセキュリティヘッダーです。カメラ、マイク、位置情報、外部フォーム送信をこの教材サイトから利用できない設定にしています。

## 個人情報のルール

- 生徒のアカウント登録は不要
- 実名、学校名、住所、連絡先、顔写真、行動予定を入力しない
- 外部フォーム、アクセス解析、広告、ログイン機能を入れない
