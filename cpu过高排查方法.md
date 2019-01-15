1. top 查看cpu占用高的进程
2. top -Hp `<pid>`  查看线程cpu使用情况
3. jstack -l `<pid>` |grep -A 10 `<步骤2中获得线程pid的16进制id>`
 