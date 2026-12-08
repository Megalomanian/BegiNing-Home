# AGENTS.md — 欢迎宁来 · BegiNing-Home 开发与维护约定

> 本文件面向 AI Agent 与项目协作者，说明 **BegiNing-Home**（欢迎宁来产品导览与多端下载导航主页）的架构约束、视觉与矢量规范、跨域公告安全契约及本地校验流程。

---

## 1. 项目定位与多仓矩阵

`BegiNing-Home` 是 **欢迎宁来 · BegiNing**（面向宁夏大学教务系统 `https://jwgl.nxu.edu.cn` 的轻量级多端教务数据看板）的**官方产品展示主页与全平台下载导航站**，通过 GitHub Pages 静态托管于 `https://megalomanian.github.io/BegiNing-Home/`。

开源仓库矩阵与职责边界：

| 仓库 | 定位与职责 | 线上入口 |
|---|---|---|
| `Megalomanian/BegiNing-Home`（本仓库） | 零构建纯静态产品主页、多端实机画廊与下载分流导航 | `https://megalomanian.github.io/BegiNing-Home/` |
| `Megalomanian/BegiNing` | Go 1.26 单二进制教务网关、桌面/移动双端 Web、国内 APK 直链托管与跨域公告推送 | `https://course.20051004.xyz`（移动端 `/m`） |
| `Megalomanian/BegiNing-Android` | Flutter 原生 Android 客户端源码（`v1.0.0`）与 `tool/security_audit.dart` 安全审计工具 | `https://course.20051004.xyz/download/BegiNing-android.apk` |

---

## 2. 核心架构与视觉不变量（修改代码时务必遵守）

### 2.1 零构建单文件静态架构
- 全站仅由根目录单一 `index.html`（内联 CSS Design Tokens + 语义化 HTML5 + 原生 Vanilla JS IIFE）、静态图片目录 `assets/` 与 `.nojekyll` 组成。
- **严禁**引入 Node 打包工具、外部 CDN 字体/图标库或任何第三方统计追踪脚本，确保校园网与国内直连环境下零外部资源阻塞秒开。

### 2.2 纯内联矢量图形规范（零 Emoji / 零私有区字符红线）
- `index.html` 与 `README.md` **严禁**使用任何 Unicode Emoji 或 Apple 私有区字符（如 `U+F8FF`，在 Windows 与 Android 系统下会渲染为缺字方框 `□`）。
- 页面内所有平台图标、顶栏主题切换图标、星标徽章、核心能力图标与按钮箭头均须采用内联 `<svg>`：
  - **品牌图标**（Apple、新版 Android 机器人头部、GitHub）：须使用 Simple Icons 标准官方比例矢量路径，并在 `viewBox` 中预留抗锯齿安全边距（如 Apple 使用 `viewBox="-0.5 -0.5 25 25"`、Android 使用 `viewBox="0 1.2 24 19.6"`），防止曲线边缘被视口裁平变形。
  - **功能线框图标**：统一采用 `stroke="currentColor"`、`stroke-width="1.75"` ~ `"2.1"`、`stroke-linecap="round"`、`stroke-linejoin="round"`，确保浅色/深色主题自动无缝着色。

### 2.3 跨端统一暖色纸感设计令牌（Design Tokens）
- 色彩与排版令牌须与 `BegiNing` 双端 Web 及 `BegiNing-Android` 原生客户端保持 1:1 视觉对齐：
  - **暖色纸感浅色（`data-theme="light"`）**：画布 `--bg-canvas: #FAF9F5`、卡片 `--bg-surface: #FFFFFF`、主强调色陶土橙 `--accent: #D97757`、在线墨绿 `--ok: #2E6B4E`、桌面靛蓝 `--blue: #3D6B8E`。
  - **曜石深色（`data-theme="dark"`）**：画布 `--bg-canvas: #141413`、卡片 `--bg-surface: #1C1B19`、主强调色 `--accent: #E08567`、在线绿 `--ok: #5DAE86`、桌面蓝 `--blue: #6FA3C9`。
- 标题统一采用衬线字体栈 `--font-serif`（`Noto Serif SC` / `Source Han Serif SC` / `Georgia`），正文采用系统无衬线栈 `--font-sans`。
- 主题偏好持久化于 `localStorage['begining_home_theme']`，未设置时自动跟随系统 `prefers-color-scheme: dark`。

### 2.4 DOM 安全的中英双语切换（i18n）
- 语言状态持久化于 `localStorage['begining_home_lang']`（`'zh'` 或 `'en'`），切换时同步更新 `<html lang="zh-CN|en">` 与动态公告文案。
- `applyState()` 通过遍历 `[data-zh][data-en]` 并直接赋值 `el.textContent` 完成翻译切换。
- **DOM 结构铁律**：`data-zh` 与 `data-en` 属性**只能挂载在纯文本叶子节点**（如独立 `<span>`、`<h1>`–`<h3>`、`<p>`、`.shot-cap`）上；**严禁**挂载在内部包含 `<svg>` 或其他子元素的 `<button>` / `<a>` 容器上，否则切换语言时 `textContent` 会直接销毁内联 SVG 图标。

### 2.5 四端入口与国内高速下载契约
`index.html` 与 `README.md` 中的四端导航须保持一致：
1. **桌面网页端**：`https://course.20051004.xyz/?view=desktop`（显式指定桌面视图）。
2. **移动网页端**：`https://course.20051004.xyz/m`（免安装移动 Web / PWA 入口）。
3. **Android 客户端（`featured` 主推卡片）**：主按钮固定指向 `BegiNing` 后端国内/校内免代理高速直链 `https://course.20051004.xyz/download/BegiNing-android.apk`（后端支持 `ETag` 与断点续传），次级链接指向源码仓 `https://github.com/Megalomanian/BegiNing-Android`。切勿将主下载按钮改回国内直连受阻的 GitHub Releases 地址。
4. **Apple / iOS 客户端（`coming-soon` 虚线卡片）**：原生客户端正式发布前保持 `敬请期待 / Coming Soon` 禁用态展示，次级链接引导 iPhone / iPad 用户前往 `https://course.20051004.xyz/m` 通过 Safari「分享 → 添加到主屏幕」体验全屏 PWA。

### 2.6 后端驱动的跨域公告弹窗（Promo Modal）与安全边界
- 页面加载后异步请求 `GET https://course.20051004.xyz/api/announcement`（`{ cache: 'no-store' }`；后端显式返回 `Access-Control-Allow-Origin: *`）。当网络不可达、接口报错或 `announcement` 未启用时必须静默降级（`.catch(() => {})`），绝不阻塞静态页面展示。
- 激活与已读逻辑：
  - 当 `ann.enabled === true` 且包含标题或正文时，顶栏展示 `#homePromoBtn` 常驻胶囊按钮（优先显示 `badge_zh`/`badge_en`，缺省为 `公告`/`Notice`），支持用户随时手动重开弹窗。
  - 当同时满足 `ann.show_on_login === true` 且未被标记已读（`ann.show_once !== false` 时检查 `localStorage['nxu_promo_seen_' + ann.id] === '1'`）时自动弹出 `#homePromoBackdrop`；点击右上角关闭、「我知道了」、CTA 按钮或遮罩空白处均写入 `nxu_promo_seen_<id> = '1'`。
- **XSS 与开放重定向防护红线**：
  - 公告徽章、标题、按钮文案与多行正文（按 `\r?\n` 拆分为 `<p>` 节点）**必须全部使用 `textContent` 渲染，严禁使用 `innerHTML`**。
  - `image_url` 与 `cta_url` 必须经过 `resolveSafeUrl()` 严格白名单校验：仅放行单斜杠开头的后端相对路径（`s.startsWith('/') && !s.startsWith('//')`，自动拼接 `BACKEND_ORIGIN`）或 `^https://` 绝对安全链接，一律拦截 `//`、`http://`、`javascript:`、`data:` 等危险协议。
  - 渲染 `#homePromoCtaText` 时须通过 `.replace(/\s*[→↗]+$/, '')` 剥离后端文案末尾可能附带的字符箭头，避免与按钮右侧内联箭头 `<svg>` 重复。

### 2.7 截图脱敏与隐私红线
- `assets/shots/` 目录与文档内展示的所有界面截图均须使用合成演示账号与虚构课表/成绩渲染，**严禁**提交任何包含真实师生姓名、学号、考场座位、会话凭据或真实排名数据的图片。

---

## 3. 目录与静态资源速查

| 路径 | 说明 |
|---|---|
| `.nojekyll` | 禁用 GitHub Pages 默认 Jekyll 构建，原样托管静态资源 |
| `index.html` | 单文件产品导览主页（含主题令牌、四端卡片、三端切换画廊、核心能力矩阵、开源仓库条带与跨域公告弹窗） |
| `README.md` | GitHub 仓库首页说明（与 `index.html` 保持链接、口径及零 Emoji 规范同步） |
| `LICENSE` | MIT 开源协议 |
| `assets/icon-192.png` / `assets/icon-512.png` | 品牌圆角图标（分别用于顶栏/Favicon 与 Hero 主视觉） |
| `assets/shots/android-*.png` | Android 原生端实机截图（画廊挂载：`overview-light`、`overview-dark`、`baoyan`、`electives`；同目录保留 `abroad`、`timetable-light` 备用） |
| `assets/shots/m-*.png` | 移动网页端 `/m` 截图（画廊挂载：`overview-synced`、`timetable-w14`、`grades-top`） |
| `assets/shots/desktop-*.png` | 桌面网页端截图（画廊挂载：`overview-synced`、`timetable-light`、`baoyan`、`abroad-default`；保留 `electives-stem` 备用） |

---

## 4. 本地预览与提交前质量审计

```powershell
# 1. 启动本地静态预览服务（访问 http://127.0.0.1:18600）
python -m http.server 18600

# 2. 提交前一键审计：零 Emoji / 零私有区字符 + i18n 叶子节点 SVG 安全 + 本地图片引用完整性
python -c "
import pathlib, re, unicodedata
from html.parser import HTMLParser

root = pathlib.Path('.')
for name in ('index.html', 'README.md'):
    txt = (root / name).read_text(encoding='utf-8')
    bad = [
        (i + 1, ch, f'U+{ord(ch):04X}')
        for i, line in enumerate(txt.splitlines())
        for ch in line
        if unicodedata.category(ch) in ('So', 'Co') and ord(ch) > 0x2600
        or 0x1F000 <= ord(ch) <= 0x1FAFF
        or 0xE000 <= ord(ch) <= 0xF8FF
    ]
    assert not bad, f'{name} contains forbidden emoji/PUA chars: {bad[:5]}'
    for rel in re.findall(r'assets/[A-Za-z0-9_./-]+', txt):
        assert (root / rel).is_file(), f'{name} references missing asset: {rel}'

html = (root / 'index.html').read_text(encoding='utf-8')
nested = re.findall(r'<([a-z0-9]+)\b[^>]*\bdata-zh=[^>]*>(?:(?!</\1>).)*<svg\b', html, re.I | re.S)
assert not nested, f'data-zh/data-en must not wrap <svg>: {nested}'
print('Audit passed: 0 emoji/PUA, all assets exist, i18n nodes SVG-safe.')
"
```

> **本地发布与运维补充**：若工作区根目录存在 `AGENTS.local.md`（已被 `.gitignore` 与 `.git/info/exclude` 双重忽略），执行 GitHub 推送、GitHub Pages 构建验收或跨仓联动发版前应同时阅读该文件。
