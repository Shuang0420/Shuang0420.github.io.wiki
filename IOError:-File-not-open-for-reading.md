### 错误代码
<pre>
# get input file, text format
inp = sys.argv[1]
input = open(inp, 'r')
output = open('output.seq', 'w')

# read file and separate words
for line in input.readlines():
    line=line.strip('\n')
    seg_list = jieba.cut(line)
    output.write(' '.join(seg_list) + '\n')

# initialize the model
model = Word2Vec(LineSentence(output), size=100, window=3, min_count=5,workers=multiprocessing.cpu_count())</pre>

### 错误
<pre>IOError: File not open for reading</pre>
![](http://7xu83c.com1.z0.glb.clouddn.com/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202016-05-29%20%E4%B8%8B%E5%8D%889.16.16.png)

### 原因
打开模式仍然为写，没法读

### 正确姿势
<pre>
# before initializing the model
output.close()
output= open('output.seq', 'r')</pre>