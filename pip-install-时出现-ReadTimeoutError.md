错误
<pre>ReadTimeoutError: HTTPSConnectionPool(host='pypi.python.org', port=443): Read timed out.</pre>

解决
<pre>pip --default-timeout=100 install -U pip</pre>