libcurl
---
マルチプラットフォームにするためにlibcurl+ssl+oauthの利用を検討中

?:
http://curl.haxx.se/libcurl/c/

```c
#include <curl/curl.h>
#include <stdio.h>
#include <stdlib.h>
#include <oauth.h>
#include "keys/mykey.h"
#include <string.h>
#include "webclient.c"


static int wr_index = 0;

size_t
write_data (char *buffer, size_t size, size_t nmemb, void *res)
{
	printf("%zd,%zd\n",size, nmemb);
	*(buffer + size * nmemb) = '\0';
	alloc_strcat((char**)res,buffer);

	return size * nmemb;
}

int
main (void)
{
	CURL *curl;
	CURLcode ret;
	int wr_error = 0;

	char *post = NULL;
	char *res = NULL;
	char *request =
		oauth_sign_url2
		("https://api.twitter.com/1.1/statuses/update.json?status=Success",
		 &post, OA_HMAC, NULL, c_key, c_sec, t_key, t_sec);
	curl_global_init (CURL_GLOBAL_DEFAULT);
	curl = curl_easy_init ();
	if (curl)
		{
			curl_easy_setopt (curl, CURLOPT_URL, request);
			curl_easy_setopt (curl, CURLOPT_POSTFIELDS, (void *) post);
			curl_easy_setopt (curl, CURLOPT_SSL_VERIFYPEER, 0L);
			curl_easy_setopt (curl, CURLOPT_WRITEDATA, (void *) &res);
			curl_easy_setopt (curl, CURLOPT_WRITEFUNCTION, write_data);
			curl_easy_setopt (curl, CURLOPT_VERBOSE, 1L);

			/* Perform the request, res will get the return code */
			ret = curl_easy_perform (curl);
			/* Check for errors */
			if (ret != CURLE_OK)
	fprintf (stderr, "curl_easy_perform() failed: %s\n",
		 curl_easy_strerror (ret));

			/* always cleanup */
			printf ("%s\n", res);
			curl_easy_cleanup (curl);
		}

	curl_global_cleanup ();

	return 0;
}
```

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