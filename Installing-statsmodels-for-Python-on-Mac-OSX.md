install patsy:

<pre>pip install --upgrade patsy</pre>

then install statsmodels
<pre>pip install statsmodels</pre>

if following error
<pre>ReadTimeoutError: HTTPSConnectionPool(host='pypi.python.org', port=443): Read timed out.</pre>

then try
<pre>pip --default-timeout=100 install -U pip</pre>

>References

http://gnperdue.github.io/yak-shaving/osx/python/2014/05/10/statsmodels.html

http://angelzou.github.io/06-08-2015-update-pip-with-read-timeout-error.html