<img align="right" width="26%" src="assets/nap.svg" alt="趴在老电脑上打盹的橘猫">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/terminal-dark.svg">
  <img src="assets/terminal-light.svg" width="29%" alt="OVWS">
</picture>

### 文山木公　/　Qi Wensong

以前做 Linux 运维，日常和 Docker、Kubernetes 打交道。转行后还在管服务器，只不过现在提工单和接工单的是同一个人。

我给自己做过好几版首页。在[个人主页](https://github.com/ovws/homepage)里，我放了个能敲 `whoami` 的终端，还藏了个贪吃蛇小游戏。到了 [DropPage](https://github.com/ovws/DropPage)，我又把常用链接铺成八块磁贴，往下滚，它们就收拢到名字旁边。

### 仓库手记

**[统计最近更新的仓库，得先排除自己](https://github.com/ovws/ovws/blob/master/scripts/update_dashboard.py#L53-L86)**

这个仓库有个定时任务，会把最近更新的项目画成一张图，再把图提交回来。问题是，提交这张图本身就算一次更新。我在脚本里排除了 `ovws/ovws`，顺手给这个例外补了个[单元测试](https://github.com/ovws/ovws/blob/master/tests/test_update_dashboard.py)。

**[换条线路，不用改规则](https://github.com/ovws/Proxy/tree/64150f8e1f08cfb6c222affdb71b1c8ab639e6f1/Rule/Egern/Custom)**

我用 Egern 做分流。公开的 YAML 只管匹配域名和 IP，走哪条线路在本地选。比如 `gemini.google.com` 也属于 `google.com`，所以我把 AI 规则放在 Google 通用规则前面。这样就能单独给 Gemini 换线路。

### 运维随笔 · 第四个 Pod

`kubectl get pods` 的输出里，`STATUS` 是 `Running`，`READY` 却是 `0/1`。这两列并不矛盾。

比如滚动更新一个有 3 个副本的 Deployment，允许临时多起 1 个，但始终要有 3 个可用。第四个 Pod 启动后一直没通过就绪探针，旧的 3 个 Pod 就都留了下来。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pods-dark.svg">
  <img width="100%" src="assets/pods-light.svg" alt="从左到右：三个旧副本；新增一个未就绪副本；新副本可用；缩掉一个旧副本。">
</picture>

<details>
<summary>为什么更新会停在图里的第二步？</summary>

对应的滚动更新配置是 `maxSurge: 1` 和 `maxUnavailable: 0`。

新 Pod 已经占了那个额外名额，能接流量的却还是原来的 3 个。再起一个会超出上限，撤掉一个旧副本又会低于下限。

[Deployment 控制器](https://github.com/ovws/kubernetes/blob/3a669995c07068a126c7e024367528c27747d875/pkg/controller/deployment/rolling.go#L127-L129)用下面这行代码计算旧副本最多能减少几个。

```go
maxScaledDown := allPodsCount - minAvailable - newRSUnavailablePodCount
//               4            - 3            - 1 = 0
```

等新副本可用，最后一项就从 1 变成了 0。此时可以撤掉一个旧副本，腾出位置继续发布。

</details>

---

*無法改變現狀，那就享受當下。*

[鏡花水月](https://blog.loser.dev/)　·　[Telegram](https://t.me/woccn)　·　[X](https://twitter.com/wensqi)　·　[Email](mailto:work@qiwensong.com)
