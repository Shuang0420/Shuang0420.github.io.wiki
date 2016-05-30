### 错误代码
<pre>
# row[6]中有'正确''错误''推荐'三种属性
def insertIntoLingyun(row_list):
    for row in row_list:
        if ('错误' or '推荐' in row[6]):
            row[3] = row[8]
        try:
            cur.execute("INSERT IGNORE INTO `Lingyun` VALUES ('" + row[1] + "','"+ row[3] + "','"+ row[4] + "','"+ row[6] + "','" + row[8] + "')")
        except:
           # Rollback in case there is any error
           conn.rollback()
    conn.commit()
</pre>

### 错误
如图，看到'正确'一行本该有的标准答案不见了
![](http://7xu83c.com1.z0.glb.clouddn.com/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202016-05-30%20%E4%B8%8B%E5%8D%884.38.41.png)

### 原因
待补充

### 解决
<pre>
def insertIntoLingyun(row_list):
    for row in row_list:
        if ('错误' in row[6] or '推荐' in row[6]):
            row[3] = row[8]
        try:
            cur.execute("INSERT IGNORE INTO `Lingyun` VALUES ('" + row[1] + "','"+ row[3] + "','"+ row[4] + "','"+ row[6] + "','" + row[8] + "')")
        except:
           # Rollback in case there is any error
           conn.rollback()
    conn.commit()
</pre>

### 正确结果
![](http://7xu83c.com1.z0.glb.clouddn.com/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202016-05-30%20%E4%B8%8B%E5%8D%884.44.36.png)