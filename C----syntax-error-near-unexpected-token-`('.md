### 问题
<pre>
$ sudo gcc -I/usr/local/lib/python2.7.11 -o inferDocVec inferDocVec.c -lpython2.7
$ ./inferDocVec.c
./inferDocVec.c: line 5: syntax error near unexpected token `('
./inferDocVec.c: line 5: `void test1(){'
</pre>

### 原因
这不是编译问题，而是shell的错误，因为系统把这个文件当作了shell文件来运行

### 解决
<pre>$ ./inferDocVec</pre>