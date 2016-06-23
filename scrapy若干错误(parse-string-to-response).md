## 获取 response 内容
<pre>response.body</pre>

## parse string to response
### 错误代码
<pre>
response = response.body.decode('gbk','ignore').replace("<em>", "").replace("</em>", "")
html = HtmlXPathSelector(response)
</pre>

### 错误
<pre>
TypeError: cannot create weak reference to 'str' obj
</pre>

<pre>
/Users/sure/Desktop/python/Crawler/tieba/tieba/spiders/TiebaSpider.py:7: ScrapyDeprecationWarning: Module `scrapy.spider` is deprecated, use `scrapy.spiders` instead
</pre>

### 正确代码
<pre>
from scrapy.selector import Selector

response = response.body.decode('gbk','ignore').replace("<em>", "").replace("</em>", "")
html = Selector(text=response)
</pre>