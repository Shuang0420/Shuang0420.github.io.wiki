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
              