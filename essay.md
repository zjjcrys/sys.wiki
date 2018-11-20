cpu和内存是两个很重要的方面

内存的相关命令，有助于我们了解当前的机器内存使用情况
### df and du
df -h:查看文件系统占用磁盘的情况
du -h:查看目录占用磁盘情况

链接：http://blog.nsfocus.net/linux-df-du/

### 故障分析
在php业务运行中，出现cpu idle 突然掉底
1.查看qps情况，大部分情况是qps增大，处理不过来
2.查看活跃进程数，活跃进程数多意味着进程调用多，因此会产生大量的上下文切换
3.利用压测等工具进行场景复现，理论+实践最有说服力。此时会出现一个问题：为什么上线之前不进行充分的压测，
4.查看业务代码的逻辑以及源码的调用情况，探究是哪句代码直接影响了服务的可靠性，是否有优化的空间
5.思考总结，从业务逻辑，框架使用，代码抒写等方面尽可能全面的思考所涉及到方面的设计合理性。

strace -e access -Tttv -p $(pidof -s php-fpm) &>access.log
这个命令帮助我们拿到php-fpm进程在strace期间所有通过access系统调用访问的文件了

先贴一下故障查找中需要使用到的命令
1.https://www.cnblogs.com/syyong/p/6226270.html 在php中使用strace、gdb、tcpdump调试工具
2.https://xnow.me/ops/php-debug.html 利用strace做故障排查
