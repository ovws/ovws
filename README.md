<img align="right" width="26%" src="assets/nap.svg" alt="趴在老电脑上打盹的橘猫">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/terminal-dark.svg">
  <img src="assets/terminal-light.svg" width="29%" alt="OVWS">
</picture>

### 你好，我是文山木公。

以前做系统运维，日常跟 Linux、Docker 和 Kubernetes 打交道。转行以后，还是喜欢自己搭服务，偶尔也给自己写点工具。

最近想把整理图片这件事交给脚本。第一道题就挺有意思：`16` 和 `16款` 得分到两个目录。分完还得逐个核对 SHA-256，确认文件完好，原图留在原处。

### 我的技术书签

- **Kubernetes**　一次滚动更新，新旧副本怎么交替？我把入口留在 [Deployment 控制器](https://github.com/ovws/kubernetes/blob/main/pkg/controller/deployment/rolling.go)。至于 Pod 落在哪台机器上，接着看[调度器](https://github.com/ovws/kubernetes/blob/main/pkg/scheduler/scheduler.go)。
- **Docker**　两份很短的 Compose 示例，分别看 [Nginx 怎么挂载配置和证书](https://github.com/ovws/dockerfiles/blob/master/nginx/docker-compose.yml)，以及 [Redis 怎么设置快照](https://github.com/ovws/dockerfiles/blob/master/redis/docker-compose.yml)。
- **网络**　我平时用的分流规则、DNS 配置和图标，都收在 [Proxy](https://github.com/ovws/Proxy) 里。

### 我给自己做过几个首页

有一版很简单，打开浏览器就能找到[常用链接](https://github.com/ovws/index)。[另一版](https://github.com/ovws/homepage)里藏了个能敲 `whoami` 的终端，还有个贪吃蛇小游戏。[DropPage](https://github.com/ovws/DropPage) 则把入口做成八块磁贴，往下滚，它们就收拢到名字周围。

现在连 GitHub 这页也改了好几遍。

---

*無法改變現狀，那就享受當下。*

[鏡花水月](https://blog.loser.dev/)　·　[Telegram](https://t.me/woccn)　·　[X](https://twitter.com/wensqi)　·　[Email](mailto:work@qiwensong.com)
