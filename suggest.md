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

ライブラリの初期化、解放
---
written by @__pandaman64__

依存ライブラリの初期化、解放処理はライブラリ内に隠蔽されるべきでしょう.  
隠蔽することでユーザーコードの依存度を減らせますし変更にも強くなります.  
初期化、解放関数の命名はInitialize/Finalize,Begin/End,Start/End...と沢山あるのでお好みでどうぞ.  
C言語ライブラリなのでそれらの関数には適切なプレフィックスが必要でしょう,ただハイフンが識別子に使えないのが辛いですね.（ex:bear_init/shiny_bear_begin...）

###問題点
curl_global_init()を呼ぶのをライブラリ側でやっちゃうとライブラリを使用している側が自分でcurl_global_init()を呼べなくなってしまう恐れあり．
二重にcurl_global_init()を呼んでしまっても大丈夫なのかがわからない．
今はeasy（同期）なので使用者側がcurlオブジェクトを作るときどうなるかわからないし，twitter側でstream APIに対応するときにmulti(非同期)にする必要が出てくるかも．
