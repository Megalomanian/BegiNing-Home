<div align="center">
  <img src="assets/icon-192.png" width="92" height="92" alt="欢迎宁来 BegiNing" style="border-radius: 22px;" />
  <h1>欢迎宁来 · BegiNing</h1>
  <p>面向宁夏大学（<code>jwgl.nxu.edu.cn</code>）的清爽多端教务数据看板 · 课表 · 考场 · 成绩与隐私排名助手</p>
  <p>
    <a href="https://course.20051004.xyz/?view=desktop">
      <img src="https://img.shields.io/badge/桌面网页端-立即访问-3D6B8E?style=for-the-badge&logo=googlechrome&logoColor=white" alt="桌面网页端" />
    </a>
    <a href="https://course.20051004.xyz/m">
      <img src="https://img.shields.io/badge/移动网页端-即开即用-2E6B4E?style=for-the-badge&logo=safari&logoColor=white" alt="移动网页端" />
    </a>
    <a href="https://github.com/Megalomanian/BegiNing-Android/releases/latest/download/BegiNing-v1.0.0-android.apk">
      <img src="https://img.shields.io/badge/Android_APK-v1.0.0_下载-D97757?style=for-the-badge&logo=android&logoColor=white" alt="下载 Android APK" />
    </a>
    <img src="https://img.shields.io/badge/Apple_iOS-敬请期待-8A867C?style=for-the-badge&logo=apple&logoColor=white" alt="Apple iOS 敬请期待" />
  </p>
  <p>
    🌐 <strong>在线产品主页（GitHub Pages）</strong>：<a href="https://megalomanian.github.io/BegiNing-Home/">https://megalomanian.github.io/BegiNing-Home/</a>
  </p>
</div>

---

## 🚀 全平台入口与下载导航

| 平台终端 | 状态 | 访问 / 下载链接 | 适用说明 |
|---|---|---|---|
| 🖥️ **桌面网页端** | ✅ 已上线 | **[点击进入桌面网页端](https://course.20051004.xyz/?view=desktop)**<br>（自适应入口：<https://course.20051004.xyz>） | 适合电脑大屏浏览全景周课表、对比多口径申研 GPA、导出 UTF-8 BOM CSV 成绩单与检索选课目录 |
| 📱 **移动网页端** | ✅ 已上线 | **[点击进入移动网页端](https://course.20051004.xyz/m)** | 手机浏览器免安装即开即用，完整适配单手触控、浅色/深色主题与 PWA 主屏快捷方式 |
| 🤖 **Android 客户端** | ✅ `v1.0.0` 正式版 | **[直接下载 Android APK (v1.0.0)](https://github.com/Megalomanian/BegiNing-Android/releases/latest/download/BegiNing-v1.0.0-android.apk)**<br>（[Release 版本页](https://github.com/Megalomanian/BegiNing-Android/releases/latest) · [开源代码](https://github.com/Megalomanian/BegiNing-Android)） | 支持 Android 8.0+；Flutter 原生构建，1:1 复刻纸感视觉，离线课表/成绩快照秒开，令牌硬件级加密存储 |
| 🍎 **Apple / iOS 客户端** | ⏳ **敬请期待** | *原生 iOS / iPadOS 版本筹备中（Coming Soon）* | 现阶段推荐 iPhone / iPad 用户使用 **Safari** 打开 [移动网页端](https://course.20051004.xyz/m)，点击底部 **「分享 → 添加到主屏幕」** 即可获得无地址栏的全屏原生级体验 |

---

## ✨ 为什么使用「欢迎宁来 · BegiNing」？

告别传统教务系统繁琐的多层嵌套 iframe、移动端无法缩放阅读、重修与通识选修手算容易出错的痛点：

1. **免验证码多端共享会话 + SSE 实时流式同步**
   - 首次登录人工输入一次教务图形验证码后，服务端以高强度加密维护上游保活会话；你在电脑、手机网页与 Android 客户端登录同一学号时，可**免验证码一键共享挂载**，单端退出不影响其他设备。
   - 同步过程通过 `SSE (Server-Sent Events)` 实时推送抓取阶段与百分比进度。
2. **智能校历课程表**
   - 自动识别当前教学周，支持学期切换、`周课表` 7 列矩阵与 `按日看` 清单双视图、实验课排课解析，Android 客户端支持离线无网秒开看教室与节次。
3. **期末考场与四六级一站汇总**
   - 自动聚合期末 / 补缓考考场、座位号与剩余天数倒计时徽章，同时展示大学英语四六级历史最高成绩与校外考试报名状态。
4. **四合一「成绩与排名」学术工作台**
   - **官方绩点**：展示加权绩点、加权均分、算术均分与双曲线学期走势图，点击任意课程可查看**平时 / 实验 / 期末**分项成绩明细。
   - **同专业保研隐私排名**：严格按 `年级 + 专业 + 方向` 隔离竞争池，自动剔除通识公选课并按重修最高分去重，计算核心课程加权均分与 `×92%` 折算学业分，同时严格保护隐私（仅返回本人名次与同池统计，绝不暴露他人信息）。
   - **海外申研（留学）多口径模拟**：内置 **WES、改进 4.0、北大 4.0、标准 4.0、原校绩点** 实时转换取高引擎，提供 `重修取高 / 去通识选修 / 去体军思政 / 后两年` 4 项模拟开关，支持一键导出 UTF-8 BOM CSV。
   - **宁大通识选修自动核对**：严格依据《宁夏大学本科生通识教育选修课管理办法》，按课程代码**第 3 位**（`1` 自然科学 / `2` 人文社科 / `3` 艺术鉴赏）自动校验理工农与人文艺术跨模块学分缺口，并内嵌 **2025–2026 学年 104 门通识选修课目录**供按缺口检索。

---

## 🖼️ 多端实机界面预览

### 1. 桌面网页端（Desktop Web）

| 数据看板与实时同步 | 校历周课表 |
|---|---|
| <img src="assets/shots/desktop-overview-synced.png" width="440" /> | <img src="assets/shots/desktop-timetable-light.png" width="440" /> |

| 同专业保研排名与资格核对 | 海外申研多口径 GPA 转换 |
|---|---|
| <img src="assets/shots/desktop-baoyan.png" width="440" /> | <img src="assets/shots/desktop-abroad-default.png" width="440" /> |

### 2. 移动网页端（Mobile Web `/m`）

| 移动端数据看板 | 移动端周课表 | 移动端四合一成绩面板 |
|---|---|---|
| <img src="assets/shots/m-overview-synced.png" width="260" /> | <img src="assets/shots/m-timetable-w14.png" width="260" /> | <img src="assets/shots/m-grades-top.png" width="260" /> |

### 3. Android 原生客户端（Flutter APK `v1.0.0`）

| 看板（暖色纸感浅色） | 看板（曜石深色） | 保研排名刻度面板 | 通识选修第 3 位高亮核对 |
|---|---|---|---|
| <img src="assets/shots/android-overview-light.png" width="200" /> | <img src="assets/shots/android-overview-dark.png" width="200" /> | <img src="assets/shots/android-baoyan.png" width="200" /> | <img src="assets/shots/android-electives.png" width="200" /> |

> 注：所有展示截图均采用合成演示账号与虚构成绩渲染，不包含任何真实师生个人信息。

---

## 🔒 安全、合规与隐私承诺

- **零自动打码 / 零绕过**：首次建立或重连教务源站会话均须人工输入图形验证码，不包含任何 OCR 或自动识别逻辑。
- **零明文密码存储**：服务端仅使用 `Fernet` 加密会话 Cookie、加盐 `scrypt` 校验共享接入摘要、`SHA-256` 存储设备令牌哈希；Android 客户端通过系统级 **Android Keystore (`EncryptedSharedPreferences`)** 加密保存令牌，绝不落盘明文密码。
- **最小权限与强制 HTTPS**：Android APK 仅申请 `INTERNET` 单一权限，禁用系统云备份与外部明文 HTTP 流量。
- **严格排名隐私边界**：非管理员接口仅返回本人名次整数与同池总人数统计，杜绝任何跨账号信息读取。

---

## 🧩 开源仓库矩阵

- 🏠 **产品介绍与下载导航主页（本仓库）**：[Megalomanian/BegiNing-Home](https://github.com/Megalomanian/BegiNing-Home)
- 🤖 **Android 原生客户端开源仓库（Flutter）**：[Megalomanian/BegiNing-Android](https://github.com/Megalomanian/BegiNing-Android)
- ⚙️ **Go 单二进制服务端与双端 Web 开源仓库**：[Megalomanian/BegiNing](https://github.com/Megalomanian/BegiNing)

---

## 👤 作者与开源协议

- **作者**：[VioLina](https://github.com/Megalomanian)
- **开源协议**：[MIT License](LICENSE)
