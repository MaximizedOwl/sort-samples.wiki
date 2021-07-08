# 手順
1. `create-react-app` でプロジェクトを作成する。
2. プロジェクトのルートディレクトリでGitリポジトリを初期化する。
3.  GitHubでリモートリポジトリを作成する。
4. (リモートリポジトリへPush)
5. Netlifyで新規プロジェクトを作成する。
6. GitHubリポジトリとNetlifyを紐付ける。
7. サイトをデプロイする。
8. サイトのFunctionsのタブを開き、案内に従ってNetlify CLIのインストール
9. Functionsの初期化
10. 変更をコミット、リモートリポジトリにpush(つまりNetlifyへのデプロイ)
11. FunctionsのURLが表示されるので確認。
12. ローカルで開発していくために`netlify dev`でローカル開発環境を立ち上げる。

# ハマりどころ
1. Netlifyデプロイ時の設定  
GitHub Pagesを使っていたならば、Netlifyへデプロイする前にGitHubにデプロイするための記述を消す。
これを怠っているとNetlifyでデプロイしても公開先URLにアクセスしても画面に何も表示されず真っ白になる。
2. ローカル開発環境でのFunctionsのアクセス先  
http://localhost:8888/.netlify/functions/sort-samples になる。