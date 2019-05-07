# News tests

1. Get-request to news index-page, [test_get_news_index](https://github.com/Datateknologerna-vid-Abo-Akademi/date-website/blob/master/news/tests.py#L16)
  - Testing basic functionality. Even if there are no news, the request should return HTTP 200.
2. Get-request to news detail-page, [test_get_news_detail](https://github.com/Datateknologerna-vid-Abo-Akademi/date-website/blob/master/news/tests.py#L21)
  - Testing basic functionality. Even if the article is not found, the request should return HTTP 200.
3. Requesting an article which is not published, [test_unpublished_news](https://github.com/Datateknologerna-vid-Abo-Akademi/date-website/blob/master/news/tests.py#L26)
 - Testing basic functionality. Even if the article is not published, the request should return HTTP 200. The template should not contain anything about the article
