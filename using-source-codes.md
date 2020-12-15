Assuming the source package was downloaded in `C:\path\to\source\code` and the `code` folder has the following files:

>   假设源码被下载到`C:\path\to\source\code`文件夹内，并且文件夹内的结构为：

```
C:\path\to\source\code
├─easyidp
├─easyric
├─example
readme.md
requirements.txt
```

Where need to use the package (remember to activate package environment, [[environment setup]]):

>   那么在python导入包的部分（记得激活相应的虚拟环境[[environment setup]]）:

```python
import sys
sys.path.insert(0, f'C:/path/to/source/code')

from easyric.objects import Pix4D
from easyric.io import shp, geotiff, plot
from easyric.calculate import geo2raw, geo2tiff
```

