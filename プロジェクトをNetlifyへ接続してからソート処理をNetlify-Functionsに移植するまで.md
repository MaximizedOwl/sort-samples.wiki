# 手順
1. `create-react-app` でプロジェクトを作成する。
2. プロジェクトのルートディレクトリでGitリポジトリを初期化する。
3.  GitHubでリモートリポジトリを作成する。
4. (リモートリポジトリへPush)
5. Netlifyで新規プロジェクトを作成する。
6. GitHubリポジトリとNetlifyを紐付ける。
7. サイトをデプロイする。
8. サイトのFunctionsのタブを開き、案内に従ってNetlify CLIのインストール
9. Functionsの初期化 ←今ここ


# ハマりどころ
1. Netlifyデプロイ時の設定  
GitHub Pagesを使っていたならば、Netlifyへデプロイする前にGitHubにデプロイするための記述を消す。
これを怠っているとNetlifyでデプロイしても公開先URLにアクセスしても画面に何も表示されず真っ白になる。
2. 