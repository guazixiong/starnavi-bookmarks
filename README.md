# 星航海 · 翻页书书签导航

> 零依赖、纯静态、双击即用的书签导航——做成了一本打开就能模糊检索、会 3D 翻页的杂志，还住着一只透明动画驱动、会漫游会聊天、能被你拎起来甩出去的鲸鱼娘桌宠。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Dependencies](https://img.shields.io/badge/dependencies-none-green)
![Static](https://img.shields.io/badge/pure%20static-HTML%2FCSS%2FJS-orange)

## 效果预览

> 下面每张图都由仓库自带的演示 `config.js`（GitHub / MDN / 知乎 / Bilibili 等公开站点）渲染，**不含任何真实书签数据**。

![首屏：书本形态的检索封面（输入关键词回车，翻页定位到命中条目）](assets/screenshots/01-cover.png)

| 卷首目录跨页（左页目录 + 右页条目） | 条目页（每页 4 条，图标 / 描述 / 访问热度） |
|---|---|
| ![内页](assets/screenshots/02-contents.png) | ![条目](assets/screenshots/03-entries.png) |

桌宠（效果移植自 [dsh-pet](https://github.com/PC2005-cloud/dsh-pet)）：透明 webm 动画链驱动，会自己漫游，也会说话——

| 碎碎念：每隔几分钟自己冒一句并自动配图 | 对话：右键「💬 对话」输入，按文本重合度选表情包 |
|---|---|
| ![碎碎念配图](assets/screenshots/04-pet-whisper.png) | ![对话配表情包](assets/screenshots/05-pet-chat.png) |

物理手感（重力 / 反弹 / 摩擦 / 总力度 / 互撞 / 气泡字号 / 多开）全在屏幕正中的 ⚙ 设置弹窗里按模块分区，改完即时生效：

![设置弹窗：桌宠手感分区](assets/screenshots/06-pet-settings.png)

> 截图里看不到的是动态部分：拖拽弹簧跟手、甩出去沿抛物线飞行、撞边反弹、落地 Q 弹压扁、双击弹弓、空中点击爆粒子加分——
> 这些只能双击 `book.html` 亲自试（见下方快速开始），静态图表达不了。

## 特性

- **零依赖纯静态**：单个 HTML + 一份 `config.js` + 桌宠素材文件夹，无框架、无构建、无外部库、无 CDN、无后端
- **3D 翻书**：黑色星空 + 纸张翻转动画（书脊阴影、手持弧光），按键/点击书页半区逐页翻阅；首屏封面本身是检索面
- **拖拽跟随翻页**：按住书页拖动，纸页实时跟手；拖过半程或快速甩动即翻页，幅度不够则弹回
- **翻页音效**：WebAudio 现场合成纸张声，不加载任何音频文件；🔊 一键开关（记忆偏好）
- **首屏书本检索**：进站即是一本书形态的检索框（封面主视觉），输入书名 / 标签 / 分组 / 域名 / 描述的任意片段——支持跳字与拼写容错（如 `githb` → GitHub）——回车触发书页翻动，落定后红色高亮命中条目，顶部结果条可逐条跳页
- **卷首目录**：翻开第一页即见分组目录（条目数 + 起始页码），点击直接翻到该组首页，落点条目闪红高亮
- **鲸鱼娘桌宠（效果移植自 [dsh-pet](https://github.com/PC2005-cloud/dsh-pet)）**：106 段透明 webm 动画按权重无限续播（待机 / 转向 / 漫游 / 小动作 / 玩耍 / 吃什么 / 时节 / 文字），会自己走动、翻面、发呆
- **真实手感物理**：拖拽为过阻尼弹簧跟手；松手按最后轨迹估速——用力甩出即沿抛物线飞行，撞屏幕边缘反弹、落地摩擦减速，每次落地按冲击速度「Q 弹」压扁回弹；双击再往外拖 = 弹弓，按拉距（与手速无关）把你弹飞
- **空中点击积分**：她在飞行中（速度 ≥400px/s）被你点到 → 粒子爆发 + 积分卡片，速度越快 / 体型越小分越高
- **多开与互撞**：⚙ 设置弹窗的「桌宠多开」区能加同伴，飞行中撞到其它宠物按动量守恒弹开（质量 ∝ 体型²）
- **可调物理参数**：重力 / 恢复系数 / 地面摩擦 / 总力度 / 顶部反弹 / 宠物互撞 / 气泡字号，按模块分区改动即时生效，「导出 config.js」永久固化
- **会说话**：右键级联菜单点动画、点「对话」跟她聊天（规则引擎应答 + 按文本自动配表情包），说「我叫××」她会记住；每隔几分钟自己冒一句碎碎念并配图
- **拖拽排序 + 访问统计**：顺序与点击热度存本机 localStorage，封底显示总访问量与 Top3
- **⚙ 设置弹窗**：屏幕正中打开，左侧按「自定义书签 / 源条目 / 桌宠手感 / 桌宠外观 / 桌宠多开 / 数据与导出」分区，互不混排；自定义书签为分栏表单 + 带标签的条目列表（编辑 / 删除），书页上以烫金侧条和「自定义」徽标与源条目区分；一键导出完整 `config.js` 到剪贴板永久固化
- **无障碍**：跟随 `prefers-reduced-motion`，动效自动降级

## 快速开始

```
starnavi-bookmarks/
├── book.html   # ★ 打开这个（双击即可）
├── config.js   # ★ 唯一需要改的文件：所有书签配置（桌宠可选加 pet 段覆盖默认）
├── assets/
│   ├── pet/    # 桌宠素材（约 58MB，禁止商用，见下文版权）
│   │   ├── webm/   # 106 段 640×360 透明动画（文件名 = 动画名 = 配置里的池子项）
│   │   ├── memes/  # 27 张表情包 PNG（对话 / 碎碎念配图）
│   │   └── pic/    # 拖拽光标 + 通知图标
│   ├── screenshots/  # 本文档的预览图（页面不引用，删掉不影响运行）
│   └── whale-girl.png  # 旧版静态立绘，页面已不再使用，仅留档
├── LICENSE
└── README.md
```

双击 `book.html` 即可（`file://`）：素材全走相对路径，桌宠动画在 `file://` 下由 `<video>` 直接加载
（同一份代码按协议分流——http(s) 下走 `fetch → blob`，绕开流式加载偶发 stall）。

部署到 GitHub Pages：仓库 Settings → Pages → 选 `main` 分支根目录即可；Vercel / 任意静态托管 / Nginx 同理。
> 素材约 58MB，GitHub Pages 单仓上限 1GB、单文件上限 100MB，够用；但 Pages 首次部署会慢一些。

## 配置书签

每个书签一行，字段含义见 `config.js` 顶部注释：

```js
{ name: "GitHub", url: "https://github.com", desc: "代码托管", group: "dev", icon: "", tags: ["开源"] },
```

- `icon` 留空会自动抓取网站 favicon，无需手动准备图标
- 分组在 `categories` 里自由增删，书签的 `group` 对应分组 `id`
- `theme.mode` 改默认明/暗，`accent` / `accent2` 改全站主色

## 桌宠配置（可选）

桌宠默认开箱即用，什么都不用改。想在 `config.js` 里固化偏好，加一个 `pet` 段即可（与内置默认逐层合并：
`内置默认` ← `config.js 的 pet` ← `本机 localStorage`）：

```js
window.NAV_CONFIG = {
  // ……links / categories / theme ……
  pet: {
    physics: { gravity: 1400, restitution: .78, groundFriction: 2.5, ceilingBounce: true, throwPower: 1, petCollision: true },
    animationWeights: { idle: 10, turn: 5, move: 5 },   // 剩余概率归入随机动作分类
    fixedEnabled: false,                                // true = 锁定原地，不再转向 / 漫游
    font: { size: 21, followPet: true },                // 气泡字号（基准 = 462px 宽的宠物）
    pets: [{ id: "main", name: "鲸鱼娘", size: 320, whisperEnabled: true, display: true,
             position: { corner: "bottom-right", marginX: 26, marginY: 84 } }],
    animations: { idle: ["待机呼吸休闲"], clicks: ["点击回应-开心跃动"], categories: [ /* …权重池… */ ] },
    memes: { "Ciallo": "比耶眨眼卖萌问候，适合打招呼" },
  },
};
```

- `animations` / `memes` 里写了但 `assets/pet/` 下没有对应文件的条目会**自动失效**（删素材不必同步改配置）
- 池子里的名字 = `assets/pet/webm/<名字>.webm` 的文件名，右键菜单「点播」栏会按当前配置实时列出
- 数组与标量整段替换、对象递归合并——与 dsh-pet 的配置口径一致
- 页内改（⚙ 设置 →「桌宠手感 / 外观 / 多开」）只存本机；点数据分区的「📋 导出 config.js」才会把 `pet` 段一起写进导出结果

## 数据存储

⚙ 设置弹窗里的书签增删改、隐藏、排序、点击统计、音效开关、桌宠设置与昵称全部存于**本机浏览器** localStorage
（键：`nav.extra` / `nav.hidden` / `nav.order` / `nav.stats` / `nav.sound` / `nav.pet` / `nav.petname`），**不上传任何数据**。

- 本机改动（自定义 / 隐藏）点「数据与导出」里的「↻ 应用并刷新书页」生效；想永久固化用「📋 导出 config.js」把合并后的配置（含 `pet` 段）粘贴回 `config.js`
- 清空统计：控制台执行 `localStorage.removeItem('nav.stats')` 后刷新
- 恢复默认顺序：`localStorage.removeItem('nav.order')`
- 桌宠设置回到默认：`localStorage.removeItem('nav.pet')`；隐藏她：右键菜单「🙈 隐藏桌宠」，右下角 🐋 徽章可召唤回来

## 致谢与素材版权

- 桌宠的全部效果（动画链、弹簧拖拽、甩抛反弹、Q 弹、弹弓、空中积分、多宠物碰撞、碎碎念 / 对话配图、配置分层）
  移植自开源项目 **[dsh-pet](https://github.com/PC2005-cloud/dsh-pet)**——代码 MIT；**动画 webm、表情包等素材允许开源使用、禁止商用**
- 本站无 LLM，碎碎念与对话改为本地规则引擎 + 按文本重合度选表情包，语义对齐 dsh-pet 的「够贴切才配图」
- 鲸鱼娘形象灵感来自 DeepSeek 的拟人二创文化
- ⚠️ `assets/whale-girl.png` 为早期版本的静态立绘（网络流传同人图抠图），页面已不再引用，仅留档；**非本项目原创，不包含在 MIT 许可内**，请勿商用
- 除上述素材外，全部代码（HTML / CSS / JS / 配置）以 MIT 许可开源

## License

[MIT](LICENSE) © 2026 guazixiong
