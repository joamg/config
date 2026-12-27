# Surge 配置（由 Loon 转换）

`loon2surge.conf` 是从本机 Loon 配置转换得到的 Surge Mac 配置。公开文件只包含占位符，不包含订阅 token、节点凭据或 Tailscale 登录密钥。

## 使用

1. 将 `loon2surge.conf` 导入 Surge（Mac 可直接放入 `~/Library/Application Support/Surge/Profiles/`）。
2. 在 `[Proxy]` 段落中，把下面这行占位符

   ```ini
   ##!include https://example.com/YOUR_LIANG_SUBSCRIPTION_URL
   ```

   的订阅地址换成你自己的 Surge 订阅链接，并去掉行首一个 `#`：

   ```ini
   #!include https://你的订阅链接
   ```

3. 在 Surge 中选择该配置为当前配置并启用。
4. `TailScale` 策略使用交互式登录（`interactive-login = true`）。首次使用时，在 Surge 的策略/节点编辑器中打开 `TailScale` 策略，完成 Tailscale 授权登录。Loon 的 Tailscale 身份不能直接复制到 Surge。

## 与 Loon 的差异

- 转换时 Surge 版本为 **Mac 6.11.0**。该版本不支持 VLESS，因此 Loon 中只有 `liang` 订阅返回的 13 个 Hysteria2 节点可用；`kitty` 订阅返回的节点全部为 VLESS，无法使用，未迁移；`mojie` 在 Loon 中未启用，未迁移。
- 由于没有可用的节点，Loon 中的 `香港`、`台湾`、`韩国` 策略组未创建；引用它们的策略组只保留可用成员。
- `国际代理` 的默认选项从 Loon 的 `TailScale` 改为 `liang`，避免 Tailscale 尚未登录时默认出站不可用。可在 Surge 策略界面中自行切换。
- Loon 的插件、MITM、复写和脚本未迁移：Loon 插件与 Surge 不兼容，且 Loon 的 MITM CA 私钥属于敏感信息，不应上传到公开仓库。因此依赖插件的去广告/MITM 行为不会与 Loon 完全一致。
- `[Rule]` 中本地规则与远程规则的顺序与 Loon 保持一致。`WeChat.conf`、`FilterExtend.loon.list`、`AppleAccount`、`AI` 和 CN `GEOIP` 规则已转换为 Surge 语法并内联为生成时的快照；其中前两个来自本仓库的 Loon 文件。其余可用的 dler-io/blackmatrix7/Semporia 远程规则仍以 `RULE-SET` 引用，会随上游更新。kelee 原始地址被 Cloudflare 拦截，因此其规则在生成时已内联。
- `[General]` 的 DNS、`skip-proxy`、`always-real-ip`、测试地址等按 Loon 配置映射；Loon 的 `include-tun` 映射为 `tun-included-routes`，`bypass-tun` 去掉 `100.64.0.0/10` 后映射为 `tun-excluded-routes`；Loon 的 UDP fallback 映射为 `udp-policy-not-supported-behaviour = DIRECT`。Loon 的 `allow-wifi-access` 端口配置映射为 Surge 的 `http-listen = 0.0.0.0:7222` 和 `socks5-listen = 0.0.0.0:7221`。

## 公开仓库安全提示

本地实际使用的 Surge 配置包含真实订阅链接，只保存在本机 `~/Library/Application Support/Surge/Profiles/loon2surge.conf`。公开仓库中的 `loon2surge.conf` 是脱敏模板，请勿把你填入真实链接后的配置文件提交到公开仓库。
