用法示例：
<pre>
parser = argparse.ArgumentParser()

parser.add_argument('-input', action='store', dest='inp', default='',
                        help='original input file name')
parser.add_argument('-output', action='store', dest='output', default='',
                        help='output model name')

args = parser.parse_args()

inp = args.inp
output = args.output
</pre>

[官方文档](http://python.usyiyi.cn/python_278/library/argparse.html)
[其它链接](http://www.2cto.com/kf/201208/149418.html)