# net-env-selfcheck · 网络环境自检工具

一个纯前端的网络隐私自检页面：打开就能测你当前这条连接的出口干不干净，不用安装、不用注册、不上传任何数据。

**[English](#english)**

## 它测什么

| 检测项 | 测什么 | 为什么重要 |
|---|---|---|
| 出口 IP 与地理 | 多家回显服务交叉核对你的公网 IP、国家/城市、运营商，并识别是否为机房 IP | 确认流量确实从你预期的出口出去 |
| IPv6 泄漏 | 检测是否存在 IPv6 出口 | 很多代理只接管 IPv4，IPv6 会绕过代理直连 |
| DNS 解析器泄漏 | 通过 EDNS 查询看你的 DNS 解析器在哪个国家/运营商 | DNS 解析到本地运营商 = 流量在国外、解析在国内，强异常信号 |
| WebRTC 泄漏 | 收集 WebRTC ICE 候选，检查是否暴露真实/本地 IP | WebRTC 可绕过代理直接回传真实 IP |
| 时区/语言一致性 | 对比浏览器时区、语言与出口 IP 地理位置 | 时区语言与出口地矛盾是最常见的环境不一致信号 |
| 掉线演练 | 先测基线，手动断开节点后复测 | 验证节点掉线时是真断网，还是偷偷直连泄漏 |

每项给出 **通过 / 注意 / 泄漏 / 未测得** 四级判定和处理办法，测完可复制或下载 Markdown 验收报告。

## 怎么用

1. 打开页面（本地双击 `index.html`，或部署到任意静态托管）。
2. 选择你的**预期出口地区**（比如节点在日本就选日本）。
3. 点「开始一键自检」，等五项测完看判定。
4. （可选）做掉线演练：基线测完后手动断开节点，点复测；重连后再确认恢复。

## 检测原理与局限（重要）

- 本工具测的是**打开本页这条流量的出口**。如果你用的是分流（规则）模式，页面流量走默认出口，指定域名走其他出口的结果不在本页测量范围内。
- 检测在浏览器内完成，调用的都是公开回显接口（ipify、ipwho.is、ipleak.net、Cloudflare trace、ip-api EDNS），页面本身不收集、不上传你的任何信息。
- 「未测得」表示该项在当前网络下没拿到数据（比如接口被拦），不等于通过。
- WebRTC 检测依赖浏览器策略：部分浏览器已默认隐藏本地 IP（mDNS 混淆），此时显示无候选属正常。
- 本工具是**自检**工具：它告诉你自己的网络有没有泄漏，不修改你的任何网络设置。

## 部署

单文件零依赖。把 `index.html` 放到 GitHub Pages、Cloudflare Pages、Vercel 或任何静态托管即可；也可以本地直接打开。

## 许可证

MIT，见 [LICENSE](LICENSE)。

---

## English

A pure front-end network privacy self-check page. Open it and see whether your current connection leaks — no install, no signup, nothing uploaded.

### What it checks

| Check | What it does | Why it matters |
|---|---|---|
| Exit IP & geolocation | Cross-checks your public IP, country/city and ISP across several echo services; flags datacenter IPs | Confirms traffic really leaves via the exit you expect |
| IPv6 leak | Detects whether an IPv6 exit exists | Many proxies only handle IPv4; IPv6 can bypass them |
| DNS resolver leak | Uses an EDNS query to see which country/ISP your DNS resolver is in | Foreign traffic with domestic DNS resolution is a strong anomaly signal |
| WebRTC leak | Collects WebRTC ICE candidates and checks for real/local IP exposure | WebRTC can bypass proxies and reveal your real IP |
| Timezone/language consistency | Compares browser timezone and language against exit-IP geolocation | Mismatched timezone/language vs. exit location is the most common environment inconsistency |
| Drop drill | Baseline test, then re-test after you manually disconnect your node | Verifies whether a node drop means a real disconnect or a silent direct-connection leak |

Each check returns **Pass / Caution / Leak / Not measured** with remediation advice. Results can be copied or downloaded as a Markdown report.

### Usage

1. Open the page (double-click `index.html`, or host it anywhere static).
2. Select your **expected exit region**.
3. Click "Start self-check" and read the verdicts.
4. (Optional) Run the drop drill: disconnect your node manually and re-test, then reconnect and confirm recovery.

### How it works & limitations

- The tool measures the exit of **the traffic that loads this page**. Under split-routing (rule-based) setups, page traffic follows the default exit; per-domain exits are out of scope.
- All checks run in your browser against public echo endpoints (ipify, ipwho.is, ipleak.net, Cloudflare trace, ip-api EDNS). The page collects and uploads nothing.
- "Not measured" means no data was obtained (e.g. an endpoint was blocked) — it is not a pass.
- WebRTC results depend on browser policy; browsers that hide local IPs behind mDNS will show no candidates, which is normal.
- This is a **self-check** tool: it reports whether your own network leaks. It changes no network settings.

### Deploy

Single file, zero dependencies. Drop `index.html` on GitHub Pages, Cloudflare Pages, Vercel, or any static host — or just open it locally.

### License

MIT — see [LICENSE](LICENSE).
