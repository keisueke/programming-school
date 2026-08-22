# Programming School Public Site

講師が管理する、活動紹介、生徒向け教材、ブラウザエディター、作品ギャラリーの静的サイトです。講師用教材や運営資料が入った開発用ディレクトリとは分離して公開します。現在はGitHub Pagesで公開し、同じ公開ファイルをCloudflareへ移行できる構成にしています。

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

## 作品の追加

1. 生徒が出力したHTMLを講師が確認する
2. `works/creator-01/index.html` のように、本人を特定しないフォルダへ置く
3. トップページの作品一覧にリンクを追加する
4. ローカルで表示確認する
5. コミットしてpushする

```bash
git add works/creator-01/index.html index.html
git commit -m "Add creator-01 work"
git push
```

公開の取り消しは、対象フォルダとトップページのリンクを削除してpushする。Gitの履歴には過去の内容が残るため、個人情報を一度でもコミットしないこと。

## 公開ルール

- 公開は希望者のみ
- 保護者同意と講師レビュー後に掲載
- 生徒のGitHubアカウントは不要
- 実名、学校名、住所、連絡先、顔写真、行動予定を掲載しない
- 外部フォーム、アクセス解析、広告、ログイン機能を入れない
- 作者表示とフォルダ名はニックネームまたは作品番号にする

詳しくは `PUBLISHING-CHECKLIST.md` を確認する。
