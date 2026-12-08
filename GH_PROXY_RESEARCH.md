# Cloudflare GitHub 代理：开源社区实现调研

> 调研日期：2026-12-08。用户环境：wrangler 4.167.0，账号 Xieyucheng@outlook.com (47ce…be67d4) 已登录。

## 1. 典型实现架构

所有方案都是同一个模式：**边缘 Worker 作反向代理 + 路径拼接 + 重定向重写 + CORS**。

```
client ──► gh.example.com/<github-url>
          │ Worker 剥前缀 → 还原目标 URL → fetch
          │ 302 Location 重写回代理域
          │ HTML 链接批量重写（主站浏览版）
          ▼
       github.com / raw.githubusercontent.com / objects… / api…
```

## 2. 关键实现点（摘自 hunshcn / zFlqwovo / miaouai）

### 2.1 路径还原
```js
const path = url.href.slice(url.origin.length + PREFIX.length)
               .replace(/^https?:\/+/, 'https://')
```
支持 `gh.example.com/github.com/u/r/...` 和 `gh.example.com/https://github.com/...` 两种写法。

### 2.2 请求转发
```js
const res = await fetch(targetUrl, {
  method, headers, body,
  redirect: 'manual',   // 关键：自己处理 302
})
```
release 附件会 302 到 `objects.githubusercontent.com`，必须手动跟随并重写 Location，否则客户端直连 GitHub 失败。

### 2.3 重定向重写
```js
if (loc && ALL_EXPS.some(re => re.test(loc))) {
  resHdrNew.set('location', PREFIX + loc)   // 仍在代理域内
} else if (!body) {
  reqInit.redirect = 'follow'
  return proxy(new URL(loc, base), reqInit, depth+1)  // 跟随外部重定向
}
```

### 2.4 安全头处理
- 加 `access-control-allow-origin: *`、`access-control-expose-headers: *`
- 删 `content-security-policy` / `content-security-policy-report-only` / `clear-site-data`（否则浏览器拦截内联脚本/样式）
- 限流：miaouai 版随机 UA/Referer + 403 限流友好页

### 2.5 主站浏览（miaouai v2.x）
- 路由 `/gh` 前缀，根路径只放展示页 → 避免 CF 钓鱼警告
- HTML 重写：完整 URL、相对路径 `/user/repo`、style url()、@import、script 内 JSON 全部重写为代理域
- `GITHUB_HOSTS` 列表：github.com / raw / objects / gist / avatars / api / codeload / clone
- 直接 Host 匹配：若请求 Host 本身就是 GitHub 域名，直接代理（不重写）

### 2.6 jsDelivr 可选加速
blob/raw 可 302 到 `cdn.jsdelivr.net/gh`，省 Worker 配额与 CPU。

## 3. 主流方案对比

| 项目 | 形态 | 能力 | 推荐场景 |
|---|---|---|---|
| zFlqwovo/gh-proxy | 单文件 ES module | release/archive/raw/gist/api/tags + CORS | **首选**：零依赖，Worker/Snippets 通用 |
| hunshcn/gh-proxy | 单文件（旧 API） | 同上 | 经典，但 API 旧 |
| miaouai/github-proxy | 完整 wrangler 项目 | 主站浏览 + 重写 + 限流友好 | 想在浏览器逛 GitHub |
| neyuki778/gh-proxy | Worker | 仅 Git Smart HTTP | 纯 clone/pull/push，防滥用 |
| Cnily03/cf-worker-mirrors | wrangler 项目 | GitHub+Docker+PyPI+NPM | 多生态镜像站 |

## 4. Cloudflare 免费套餐可行性

- **Workers 免费**：100k 请求/天，10ms CPU/请求，128MB 内存，单请求体无显式上限但 CPU 计时仅算处理（I/O 等待不计），流式转发大文件 OK。
- **Snippets**：挂在 CF 托管域名下，免费规则数有限；域名不在 CF 时用 Worker。
- **带宽**：Workers 无额外出口计费（按请求计），但大流量可能触发 Fair Use；个人下载加速足够。
- **风险**：代理 GitHub 可能被 CF 安全系统标记；用 `/gh` 前缀 + 展示页可规避（miaouai 方案）。自用建议绑定自定义域名而非 workers.dev（workers.dev 在部分地区可达性差）。

## 5. 部署最小步骤（zFlqwovo 版，需时执行）

```bash
# 1. 取代码
curl -O https://raw.githubusercontent.com/zFlqwovo/gh-proxy/main/snippets.js
# 2. 改 ASSET_URL / PREFIX / Config
# 3. 部署
wrangler deploy   # Module 格式 Worker
# 或控制台粘贴 snippets.js → Snippets 规则匹配 http.host
```

## 6. 参考文件

- `refs/gh-proxy-snippets.js` — zFlqwovo 单文件实现（已保存）
- `refs/github-proxy-worker.js` — miaouai 主站浏览版（已保存）

---
*调研完成，暂不部署。需要时按 §5 执行。*
