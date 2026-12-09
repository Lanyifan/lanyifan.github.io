# 常用命令速查

一套**纯静态、离线可用**的命令手册合集。每门命令一个独立 HTML 文件，打开即查、即搜、即复制，不需要网络、不需要构建、不需要安装任何依赖。

```
index.html  ──▶  git/index.html
            ├─▶  linux/index.html
            ├─▶  docker/index.html
            ├─▶  k8s/index.html
            └─▶  mlx-lm/index.html
```

## 特性

| 能力 | 说明 |
|---|---|
| 单文件交付 | 每页 HTML 内嵌 CSS + JS + 数据，双击即可打开，可直接发给同事 |
| 即时搜索 | 顶部搜索框按命令名、中文说明、参数、正文全量匹配；`/` 快速聚焦，`ESC` 清空 |
| 分类筛选 | 顶部 chip 一键切换分类，并实时显示每类条数 |
| 详情面板 | 点击任意行展开完整手册 / 参数说明 / 示例 / 风险提示 |
| 一键复制 | 示例代码块右上角可复制，减少手敲出错 |
| 深浅色自适应 | 跟随系统 `prefers-color-scheme`，无需手动切换 |
| 零外部依赖 | 不引用 CDN、字体、图片，断网 / 内网环境同样可用 |

## 收录内容

| 页面 | 主题 | 条目数 | 数据来源 |
|---|---|---:|---|
| [git/index.html](./git/index.html) | Git | 203 | Git 2.54.0 手册原文 + 中文说明 |
| [linux/index.html](./linux/index.html) | Linux | 624 | 开源项目 `linux-command` |
| [docker/index.html](./docker/index.html) | Docker / Compose | 60 | Docker 29.10.1、Compose v5.8.1 `--help` |
| [k8s/index.html](./k8s/index.html) | Kubernetes | 109 | kubectl 1.36.1 帮助原文 |
| [mlx-lm/index.html](./mlx-lm/index.html) | MLX LM | 21 | mlx-lm 0.29.1 帮助与 API 签名 |

## 使用

```bash
git clone <REPO_URL>
cd 常用命令
open index.html          # macOS
# xdg-open index.html    # Linux
# start index.html       # Windows
```

也可以只拷贝 `index.html` 与需要的 `*-commands.html` 两个文件使用。

---

## 新增一门速查

> 设计目标：**新增只需"复制一段、改两处"**，不写新样式、不写新逻辑。

### 1. 复制页面

选一个结构最接近的现有页面复制为新文件，例如：

```bash
cp k8s-commands.html sql-commands.html
```

然后在该文件里只改这 4 处：

| 位置 | 改什么 |
|---|---|
| `<title>` | 页面标题，如 `SQL 命令速查` |
| `<h1>` 与副标题 `<p>` | 展示标题与一句话说明（含条数、版本） |
| `placeholder` / `aria-label` | 搜索框提示词，换成该领域的示例关键词 |
| `window.__K8S_CMD_DATA__` | 数据变量名与内容，如改成 `window.__SQL_CMD_DATA__`，并同步脚本里的 `var DATA = window.__SQL_CMD_DATA__;` |

### 2. 数据格式

页面下方 `window.__XXX_CMD_DATA__` 是一个纯 JSON 对象，**只需追加 `items` 数组元素即可新增一条命令**：

```js
window.__SQL_CMD_DATA__ = {
  "cats": ["基础查询", "索引", "事务"],   // 分类顺序即 chip 顺序
  "items": [
    {
      "n": "SELECT",                       // 命令名（表格首列）
      "d": "从表中检索数据",                 // 一句话说明
      "s": "SELECT column FROM table;",    // 用法签名
      "c": "基础查询",                      // 分类，必须出现在 cats 中
      "h": "<p>正文 HTML：支持 <code>行内代码</code>、段落、列表</p>" +
           "<div class=\"md-code\"><pre><code class=\"lang-sql\">SELECT 1;</code></pre></div>"
    }
  ]
};
```

新增一条命令的最小改动就是往 `items` 里贴一个对象：

```js
{ "n": "EXPLAIN", "d": "查看查询执行计划", "s": "EXPLAIN SELECT ...", "c": "基础查询", "h": "<p>说明正文</p>" }
```

### 3. 在首页登记

打开 `index.html`，复制任意一个 `<a class="item">` 整段，改 `href` 与两行文字即可：

```html
<a class="item" href="./sql-commands.html">
  <span class="name">SQL 命令速查<small>120 条 · mysql 8.0</small></span>
  <span class="arrow" aria-hidden="true">→</span>
</a>
```

### 4. 手写型数据页（可选）

若条目不多、希望每条都带"参数表 + 示例 + 风险提示"，可参考 `docker-commands.html` 的 `COMMANDS` 数组，字段更细：

| 字段 | 含义 |
|---|---|
| `n` / `c` / `d` | 命令名 / 分类 / 一句话说明 |
| `u` | usage 签名 |
| `p` | 参数数组 `[[flag, 说明], ...]`，自动渲染为两列表格 |
| `e` | 示例字符串数组，自动带复制按钮 |
| `w` | 提示条 `{ type: "danger" \| "warn" \| "tip", text }` |
| `risk` | `true` 时表格中显示高风险角标 |

```js
{
  n: "docker run", c: "容器", risk: true,
  u: "docker run [OPTIONS] IMAGE [COMMAND]",
  d: "从镜像创建并启动一个新容器。",
  p: [["-d, --detach", "后台运行"], ["-p <list>", "端口映射"]],
  e: ["docker run -d --name web -p 127.0.0.1:8080:80 nginx:1.27"],
  w: { type: "danger", text: "端口默认绑定 0.0.0.0，对外暴露请显式写 127.0.0.1。" }
}
```

---

## 目录结构

```
常见命令/
├── index.html            # 入口导航页（新增页面后在此登记一行）
├── git/index.html     # 以下每页均为独立的单文件应用
├── linux/index.html
├── docker/index.html
├── k8s/index.html
├── mlx-lm/index.html
└── README.md
```

## 维护约定

- **不引入外部资源**：不使用 CDN 脚本、远程字体、外链图片，保证离线可用与可审计。
- **不写入真实敏感信息**：路径、主机名、账号、令牌一律用占位符，否则替换为示例值。
- **命令示例优先可复制**：示例要完整、可直接执行，避免 `<...>` 之外的主观省略。
- **风险提示前置**：涉及删除、批量写、权限提升的命令，在 `w` 字段标注 `danger` 并说明后果。
- **新增页面后同步两处**：`index.html` 的导航条目 + 本 README「收录内容」表格。
