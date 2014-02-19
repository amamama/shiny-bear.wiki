libcurl
---
マルチプラットフォームにするためにlibcurl+ssl+oauthの利用を検討中.
using-libcurl-verにブランチした．
windowsでも使用可能か誰かに確認してもらう．

?:
http://curl.haxx.se/libcurl/c/

oauth_sign_array2
---

気が向いたらoauth_sign_url2からoauth_sign_array2に変える．
でもそうするとadd_.*の実装が意味なくなって全部書きなおし．
しかもargcとargvをいちいちreallocするの面倒

リクエストの引数の付け方は議論の予知あり．
しかしlibに引数用の関数があるのだからそれを使ったほうがいいか？

いい実装ないかな

?:
http://d.hatena.ne.jp/sugyan/20100816/1281898747