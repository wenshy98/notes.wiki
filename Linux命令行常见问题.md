/bin/sh^M: bad interpreter

> 报错原因：脚本文件是从windows上传到服务器上的,需要转换文件格式

> 解决方法：
```bash
dos2unix <script_file>
ls ./* | xargs dos2unix # 多文件处理
```