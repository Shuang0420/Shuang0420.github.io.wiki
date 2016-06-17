错误代码
<pre>
if [ x$1 != x] && [ x$2 != x]
then
    input=$1
    output=$2
else
    echo "please run the following command ./segClass.sh input output"
    exit 12
fi
</pre>



错误
<pre>
-bash-4.1$ ./segClass.sh valid6.16.txt toJL.txt
./segClass.sh: line 4: [: missing `]'
please run the following command ./segClass.sh input output
</pre>

解决
[ ]两边都要空格！！！！！！
<pre>
if [ x$1 != x ] && [ x$2 != x ]
then
    input=$1
    output=$2
else
    echo "please run the following command ./segClass.sh input output"
    exit 12
fi
</pre>