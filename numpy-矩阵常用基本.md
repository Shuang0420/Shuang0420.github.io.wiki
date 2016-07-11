[矩阵常用](http://www.cnblogs.com/smallpi/p/4550361.html)

## numpy.float64 转换 python float
<pre>
import numpy as np
# examples using a.item()
type(np.float32(0).item()) # <type 'float'>
type(np.float64(0).item()) # <type 'float'>
type(np.uint32(0).item())  # <type 'long'></pre>

## numpy.ndarray 转换 python list
<pre>x.tolist()</pre>