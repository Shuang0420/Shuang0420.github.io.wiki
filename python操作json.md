用python操作json其实非常简单
首先，导入模块
<pre>import json</pre>

将字符串转化为json
<pre>s = json.loads('{"name":"jsontest", "type":{"name":"seq", "parameter":["1", "2"]}}')</pre>

相比于java, python获取json数据也很简单
<pre>
print s
print s.keys()
print s["name"]
print s["type"]["name"]
print s["type"]["parameter"][1]
</pre>
