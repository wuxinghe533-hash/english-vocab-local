# 英语单词背诵

一个单文件、零依赖、离线可用的英语单词背诵工具。打开 `index.html` 就能用，不用安装、不用注册、不用联网，数据只存在你自己浏览器的 `localStorage` 里。

## 功能清单

共五件事：

| 功能 | 说明 |
| --- | --- |
| 录入单词 | 单个添加（英文 + 中文手动填写）；批量导入，一行一个，逗号 / 空格 / Tab 分隔，重复自动跳过；可搜索、修改、删除 |
| 打乱拼写 | 看中文，把打乱的字母按顺序点成正确拼写，支持短语分组、退格、清空重来 |
| 默写 | 看中文输入英文判题；可看首字母提示或看答案（用了提示按答错计） |
| 选择题 | 看英文选中文，四选一，干扰项来自词库中的其他词 |
| 错题本 | 答错自动收录并记录错误次数；可只用错题专项练习；连续答对 3 次自动移出，也可手动移除、整本清空、一键复制列表 |

另外附带：

- 预置 12 个示例词，删掉即可，删光后不会再自动出现；
- 数据导出 / 导入（JSON 备份文件），换设备时迁移词库；
- 内置教程页（底部「教程」），以及可选的自有服务器对接接口（见下文，默认关闭）；
- 浅色 / 深色自动跟随系统，手机、平板、电脑自适应。

## 快速开始

任选一种方式：

1. **本地打开**：下载本仓库的 `index.html`，用任意现代浏览器打开即可；
2. **静态托管**：把 `index.html` 部署到 GitHub Pages 或任何静态托管服务，用链接打开；
3. **添加到主屏幕**：在手机 / 平板浏览器里把页面添加到主屏幕，打开就像一个 App。

无需构建、无需依赖、无需后端。整个应用就是一个 HTML 文件。

## 教程

详细教程见 [TUTORIAL.md](./TUTORIAL.md)，内容包括：怎么打开使用、怎么录入（单个与批量格式）、三种练习的玩法、错题本规则、数据存放在哪及注意事项。应用内底部「教程」页也有同一份说明。

## 数据存储

- 存储位置：浏览器 `localStorage`，键名 `vocab_local_v1`；
- 存储内容：单词（英文、中文、答对次数、错误次数、是否在错题本）、服务器对接设置；
- 不上传任何服务器（开启自有服务器对接后除外，且只连你填的地址）；
- 清理浏览器缓存 / 网站数据可能删掉词库，重要词库请在「设置」里定期导出备份。

## 对接自己的服务器（可选接口）

本应用预留了清晰的接口，方便你对接自己的服务器做查词、翻译或多设备同步。**默认关闭、纯本地运行，不发任何网络请求**；只有你主动填写地址并开启开关后才会调用。

### 配置方式

两种方式任选：

1. **页面设置**：打开应用「设置」页，填写服务器地址（`apiBaseUrl`）和可选访问令牌（`apiKey`），打开「启用服务器对接」开关；
2. **改代码默认值**：编辑 `index.html` 顶部脚本中的 `CONFIG` 对象：

```js
const CONFIG = {
  apiBaseUrl: "",   // 例如 "https://your-server.example.com"，留空 = 纯本地
  apiKey: "",       // 可选访问令牌，留空则不发送
  useServer: false, // 默认关闭；true 时才调用接口
  storageKey: "vocab_local_v1"
};
```

页面设置里填的内容优先于 `CONFIG` 默认值。

### 接口约定

所有请求 / 返回均为 JSON。若配置了 `apiKey`，请求头带 `Authorization: Bearer <apiKey>`。服务器需要允许跨域（CORS，例如返回 `Access-Control-Allow-Origin: *` 并处理 `OPTIONS` 预检），否则浏览器会拦截请求。请求超时为 8 秒。

#### 健康检查

```http
GET {apiBaseUrl}/health
```

```json
{ "ok": true }
```

设置页「测试连接」按钮调用此接口。

#### 查词 lookupWord

添加单词时若中文留空且已开启对接，页面会调用查词补全释义。

```http
GET {apiBaseUrl}/api/lookup?word=apple
```

```json
{
  "word": "apple",
  "translation": "苹果",
  "phonetic": "/ˈæp.əl/",
  "partOfSpeech": "n.",
  "example": "I eat an apple."
}
```

`translation` 也可命名为 `zh`；`phonetic`、`partOfSpeech`、`example` 为可选字段（当前界面只使用释义，保留字段方便你扩展）。

#### 翻译 translateText

```http
POST {apiBaseUrl}/api/translate
Content-Type: application/json

{ "text": "hello", "from": "en", "to": "zh" }
```

```json
{ "translation": "你好" }
```

当前界面未直接使用翻译接口，函数已预留，方便二次开发。

#### 同步词库 syncWords

设置页「同步词库到服务器」按钮调用此接口。

```http
POST {apiBaseUrl}/api/sync
Content-Type: application/json

{
  "words": [
    { "en": "apple", "zh": "苹果", "wrongTotal": 1, "correct": 5, "inWrong": false }
  ]
}
```

```json
{ "ok": true }
```

也可以返回合并后的词库，页面会用它覆盖本地：

```json
{ "ok": true, "words": [ { "en": "apple", "zh": "苹果" } ] }
```

### 代码位置

接口占位函数都在 `index.html` 脚本的「服务器接口」一节：

- `apiFetch(path, options)`：通用请求封装，未启用时直接返回 `null` 走本地；
- `lookupWord(en)` / `translateText(text, from, to)` / `syncWords()` / `pingServer()`：四个接口函数。

想改路径或字段名，改这几个函数即可，其余逻辑不用动。

## 文件结构

```text
.
├── index.html    # 整个应用（界面 + 逻辑 + 接口占位，单文件）
├── README.md     # 本文件：介绍、功能清单、接口对接说明
└── TUTORIAL.md   # 使用教程
```

## 常见问题

**换了手机，词库没了？**
数据只存在原设备的浏览器里。旧设备上在「设置」导出备份 JSON，新设备导入即可。

**清理缓存后词库消失？**
`localStorage` 属于网站数据，清缓存时勾选了清除网站数据就会删掉。养成导出备份的习惯。

**选择题为什么只有两个选项？**
干扰项来自词库里的其他中文释义，词库里带中文的词太少时选项就少。录入 4 个以上带中文的词即可四选一。

**测试连接失败？**
确认地址带 `https://`（或本地调试的 `http://`）、服务器在线、`/health` 返回 `{"ok":true}`，且服务器开启了 CORS。

## 许可证

见仓库根目录的 LICENSE 文件（如未附带，以仓库作者声明为准）。
