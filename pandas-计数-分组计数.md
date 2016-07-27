# 分组计数 - pandas Series
<pre>
>>> import pandas as pd
>>> df=pd.Series(['foo', 'bar', 'foo', 'bar','foo', 'bar', 'foo', 'foo'])
>>> df.value_counts()
foo    5
bar    3
dtype: int64
>>> max(df.value_counts())
5
</pre>

# 分组计数 - pandas DataFrame
<pre>
>>> import pandas as pd
>>> df = pd.DataFrame({'A' : ['foo', 'bar', 'foo', 'bar','foo', 'bar', 'foo', 'foo']})
>>> groups = df.groupby('A')
>>> groups['A'].count()
A
bar    3
foo    5
Name: A, dtype: int64
>>> max(groups['A'].count())
5
</pre>


# 如果没有装 pandas
<pre>
data=['foo', 'bar', 'foo', 'bar','foo', 'bar', 'foo', 'foo']
data_dict=dict()
for d in data:
    if d in data_dict.keys():
        data_dict[d]+=1
    else:
        data_dict[d]=1
max(data_dict.values())
</pre>
              
[Python中的结构化数据分析利器-Pandas简介](http://cloga.info/python/%E6%95%B0%E6%8D%AE%E7%A7%91%E5%AD%A6/2013/09/17/pandas_intro/)<br >
[pandas入门](http://pda.readthedocs.io/en/latest/chp5.html)<br >
[《利用python进行数据分析》读书笔记--第五章 pandas入门](http://www.cnblogs.com/batteryhp/p/5006274.html)