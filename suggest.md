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

user_idとscreen_name，その他
---
user_idとscrren_nameはセットで扱われるべき．
Twitter APIにおいて，このどちらかのみを引数とするAPIは存在しないため，
```C
struct USER {
    tweet_id_t user_id;
    char *screen_name;
}
```
とすべきか．
しかもAPIの個別ページによって，user_idが先かscreen_nameが先かの表記揺れがあるため，対応することが望ましい．

その場合，char[]型を使う際に手間がかかるし，いちいちalloc/freeするのが面倒だ．

同様に，since_idとmax_idも
```C
union SINCE_AND_MAX {
    struct {
        tweet_id_t since_id;
        tweet_id_t max_id;
    }
    tweet_id_t since_and_max[2];
}
```
のようにできる．

add_()系とfree()
---
add_()系はdefineマクロでまとめられるんじゃなイカ？
しかもaddじゃなくてappendじゃなイカ？
free(p);p=NULL;もマクロでまとめた方がいいじゃなイカ？

ソース分割
---
http_request()を編集しただけでmakeすると無駄に時間かかるから分割しなイカ？
できればAPIのprefixごとに分割すべきじゃなイカ？

エラー時の返り値
---
正常終了していないのに0が帰るのはおかしくなイカ？とりあえず，return 001や0001みたいに後で変更できるようなユニークな0以外の値にすべきじゃなイカ？

alloc_strcat
---
strncatの定義が
```c
#include <string.h>
char *strncat(char * restrict s1, const char * restrict s2, size_t n);
```
となっているんだからalloc_strcatもrestrict修飾子をつけるべきじゃなイカ？

文字列型
---
```c
struct bear_string {
char *str;
int length_byte;
int length_utf8;
char *lastchar_p;
```
みたいな文字列型を導入すればいいんじゃなイカ？strcatやstrlenも早くなるから高速化にもなるんじゃなイカ？

enum vs const
---
現状ヘッダにenumで定数を定義しているが，ソースファイルにconstで定義して，externする方法も考えられる．
enumの利点
- コンパイラは定数の範囲を知っているので，それを期待したコードを書くことができる ex．``````
-
-

