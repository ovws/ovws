<img align="right" width="26%" src="assets/nap.svg" alt="趴在老电脑上打盹的橘猫">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/terminal-dark.svg">
  <img src="assets/terminal-light.svg" width="29%" alt="OVWS">
</picture>

### 文山木公　/　Qi Wensong

以前做 Linux 运维，管过 Docker 容器和 Kubernetes 集群。现在转行了，自己的服务还在跑，平时写点自动化脚本，也维护一套自用的网络规则。

个人主页倒是写了好几版。[一个](https://github.com/ovws/homepage)能敲 `whoami`，还藏了个贪吃蛇。[另一个](https://github.com/ovws/DropPage)把常用链接做成了八块会动的磁贴。

### 仓库手记

**[ovws](https://github.com/ovws/ovws/blob/master/scripts/update_dashboard.py#L53-L86)**　统计最近更新的仓库时，得先把这个仓库排除掉。否则每次定时任务提交统计图，下一次统计就会把它自己算进去。这条过滤规则有个[单元测试](https://github.com/ovws/ovws/blob/master/tests/test_update_dashboard.py)。

**[Proxy](https://github.com/ovws/Proxy/tree/64150f8e1f08cfb6c222affdb71b1c8ab639e6f1/Rule/Egern/Custom)**　Egern 规则里只写匹配条件，具体线路留在本地选。有个顺序容易写反：Gemini 的域名要先匹配 AI 规则，放在 Google 通用规则之后就晚了。

### 明明只要 3 个副本，为什么卡在了 4 个？

假设一个 Deployment 的 3 个副本都可用。现在换镜像，`maxSurge: 1`，`maxUnavailable: 0`。新 Pod 已经是 `Running`，但一直没通过就绪探针。这轮更新会停在图里的哪一步？

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pods-dark.svg">
  <img width="100%" src="assets/pods-light.svg" alt="从左到右：三个旧副本；新增一个未就绪副本；新副本可用；缩掉一个旧副本。">
</picture>

<details>
<summary>展开看 Deployment 控制器怎么算</summary>

停在第二步。新 Pod 占了唯一的扩容名额，却还不能算作可用副本。此时删掉任何一个旧副本，可用数都会跌到 2。

[rolling.go](https://github.com/ovws/kubernetes/blob/3a669995c07068a126c7e024367528c27747d875/pkg/controller/deployment/rolling.go#L127-L129) 里算的是旧 ReplicaSet 最多能缩掉多少个副本。把上面的数代进去：

```go
maxScaledDown := allPodsCount - minAvailable - newRSUnavailablePodCount
//               4            - 3            - 1 = 0
```

等新副本可用，最后一项从 1 变成 0，控制器就可以缩掉一个旧副本了。

</details>

---

*無法改變現狀，那就享受當下。*

[鏡花水月](https://blog.loser.dev/)　·　[Telegram](https://t.me/woccn)　·　[X](https://twitter.com/wensqi)　·　[Email](mailto:work@qiwensong.com)
