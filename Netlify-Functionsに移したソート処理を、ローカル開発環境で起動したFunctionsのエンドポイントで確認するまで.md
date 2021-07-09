# 前提
[プロジェクトをNetlifyへ接続してからソート処理をNetlify Functionsに移植するまで](https://github.com/MaximizedOwl/sort-samples/wiki/%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%82%92Netlify%E3%81%B8%E6%8E%A5%E7%B6%9A%E3%81%97%E3%81%A6%E3%81%8B%E3%82%89%E3%82%BD%E3%83%BC%E3%83%88%E5%87%A6%E7%90%86%E3%82%92Netlify-Functions%E3%81%AB%E7%A7%BB%E6%A4%8D%E3%81%99%E3%82%8B%E3%81%BE%E3%81%A7) の後の話。

# 結果
無事にレスポンスが返ってくるものを作成できた。

## リクエスト
```
http://localhost:8888/.netlify/functions/sort-samples?name=takashi
```

## レスポンス
```json
{"message":"Hello takashi","bubbleSort":"OK! 2975.0019780397415 (ms)","selectionSort":"OK! 648.8134200572968 (ms)","insertSort":"OK! 68.95218896865845 (ms)"}
```

# ハマりどころ
1. 外部ファイルとの連携方法の変更  
フロント側でEJSのimportで行っていた場合、Node.jsを利用するにあたってCJSのrequire方式に変換する必要があった。

# 参考文献