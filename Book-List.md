<http://neos21.github.io/book-list.html>

- `.thumbnail`
    - [商品リンク](https://affiliate.amazon.co.jp/home/productlinks/search?ac-ms-src=ac-nav) の「画像のみ」を取得
- `.amazon`
    - [テキストリンク](https://affiliate.amazon.co.jp/home/textlink/general?ac-ms-src=ac-nav) の「検索結果へのリンク」を取得
- `.rakuten`
    - [検索結果](https://search.rakuten.co.jp/search/mall/Keyword/) URL を[基に](https://affiliate.rakuten.co.jp/)作成

```html
          <div class="book-item">
            <div class="book-buy-date">YYYY-MM 頃</div>
            <div class="book-title">★</div>
            <div class="book-meta">
              <ul>
                <li class="thumbnail"><a href="★" target="_blank"><img src="★" width="1" height="1" alt=""></li>
                <li class="book-link amazon"><a href="★" target="_blank">Amazon</a><img src="★" width="1" height="1" alt=""></li>
                <li class="book-link rakuten"><a href="★" target="_blank">楽天</a></li>
              </ul>
            </div>
          </div>
```