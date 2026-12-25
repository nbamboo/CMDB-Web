# AGENTS.md

面向在本工程里工作的 agent（harness 或其他编码助手）的约定。

## 截图 / 视觉验证：不要改 HOME

在这台 macOS 上用 Chrome 给页面截图时，**不要**用 `HOME=...` 覆盖用户主目录。

原因：Chrome 启动时会把 `Chrome Safe Storage` 写进登录钥匙串，路径来自
`$HOME/Library/Keychains/login.keychain-db`。HOME 一旦指向临时目录，系统就找不到
钥匙串，于是连续弹出「找不到用于储存“Chrome”的钥匙串」，按钮是「取消 / 还原为默认」。
误点「还原为默认」会新建或替换默认钥匙串，可能让用户真实钥匙串里的密码、证书
“看起来丢失”，恢复很麻烦。

正确做法——保留真实 HOME，只隔离浏览器 profile：

```bash
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
PROFILE="$(mktemp -d /tmp/chrome-shot.XXXXXX)"
"$CHROME" --headless=new --user-data-dir="$PROFILE" \
  --no-first-run --no-default-browser-check --disable-gpu \
  --hide-scrollbars --virtual-time-budget=3000 \
  --window-size=1440,1100 \
  --screenshot=/tmp/shot.png "file:///绝对路径/index.html"
rm -rf "$PROFILE"
```

- 需要更干净的环境时加 `--use-mock-keychain`（跳过钥匙串读写），仍然不要改 HOME。
- 临时 profile 用完即删，不要堆在 `/tmp`。
- 如果已经弹出窗口：全部点「取消」，**不要**点「还原为默认」；再
  `pkill -f "chrome-shot"` 结束残留实例。

## 工程约定

- `index.html` 是单文件交付物：样式、脚本、Mock 数据全部内联，可直接交给第三方；
  `README.txt` 是维护说明，不对外提供。
- 页面纯静态：不引入外部依赖、不发 HTTP 请求、不把登录信息写进 localStorage。
- 改完 `index.html` 至少自检一次：把内联 `<script>` 抽出来用 `node --check` 验语法，
  再用上面的无头 Chrome 方式打开，确认控制台无报错。
