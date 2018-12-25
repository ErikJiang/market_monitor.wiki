## 如何做到服务平滑重启

* [realize](https://github.com/oxequa/realize) 

* [endless](https://github.com/fvbock/endless)

* [gin](https://github.com/codegangsta/gin)

* [fresh](https://github.com/gravityblast/fresh)

以上的很久没人维护了，realize 情况看起来要好些，呃，但是其使用说明及配置难懂让人诟病 ...

[Gracefully Restarting a Go Program Without Downtime](https://gravitational.com/blog/golang-ssh-bastion-graceful-restarts/)
这篇介绍了使用 unix 信号及`server.shutdown`, go 源码实现无停机重启功能，可以看看；

facebook 的方案也可以尝试：[grace](https://github.com/facebookgo/grace)