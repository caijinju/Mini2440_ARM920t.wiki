# 报错且无法生成目标文件
* 报错内容：make: Interrupt/Exception caught (code = 0xc00000fd, addr = 0x425073)
* 报错原因：windows环境变量PATH值太长，且含有'('或者')'
* 解决办法：删除无用的PATH值和含有括号的PATH值