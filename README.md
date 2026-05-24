# 油价显示 (oil-price-display)

这是一个用于展示中国各省/城市油价的简单 Node.js 网站服务。

主要功能：
- 从多个第三方 API 聚合当日油价数据
- 按省份/城市返回油价列表
- 保存/读取用户偏好（最多 4 个城市）到本地数据文件
- 提供年度油价趋势模拟接口

## 目录结构

```
.
├─ package.json          # 项目依赖与启动脚本
├─ server.js             # 服务器主程序（Express）
├─ start.bat             # Windows 下的启动脚本（可选）
├─ README.md             # 本文件
├─ public/               # 静态前端页面
│  └─ index.html
└─ data/
   └─ userPreferences.json  # 用户偏好（会在首次运行时自动生成）
```

## 先决条件

- Node.js 14+（建议使用较新的 LTS 版本）
- Windows: PowerShell 或 CMD（下面提供 PowerShell 示例）

## 安装

在项目根目录（包含 `package.json`）运行：

```powershell
npm install
```

## 运行

在开发或本地测试环境，可以直接运行：

```powershell
npm start
# 等价于: node server.js
```

也可以使用 `start.bat`（如果存在），或手动使用 `node server.js`。

要在指定端口运行（例如 4000），在 PowerShell 中：

```powershell
$env:PORT = 4000; npm start
```

运行后，默认监听 http://localhost:3000 （或由 `PORT` 环境变量指定的端口）。

## 已知依赖

- express
- axios
- cheerio

这些依赖在 `package.json` 中已列出，会由 `npm install` 自动安装。

## 可用 API

所有接口均位于同一主机下（例如 http://localhost:3000）：

- GET /api/provinces
  - 返回所有省份及其城市列表

- GET /api/oil-price
  - 聚合并返回当日油价数据（source、updateTime、data）

- GET /api/user-preferences
  - 读取本地保存的用户偏好（selectedCities、lastUpdated）

- POST /api/user-preferences
  - 保存用户偏好
  - 请求体示例 (JSON): { "selectedCities": ["北京","上海"] }
  - 返回错误情况示例：城市数量不能超过 4 个或包含无效城市

- GET /api/yearly-preferences
  - 获取年度偏好（yearlyCity、yearlyFuelType）

- POST /api/yearly-preferences
  - 保存年度偏好，示例请求体: { "city": "北京", "fuelType": "92" }

- GET /api/oil-price-yearly?city=城市名
  - 返回模拟的年度每日油价数据（用于趋势图）

示例：获取当日油价（PowerShell）：

```powershell
Invoke-RestMethod -Uri http://localhost:3000/api/oil-price
```

示例：保存用户偏好（PowerShell）：

```powershell
$body = @{ selectedCities = @('北京','上海','广州','深圳') } | ConvertTo-Json
#$body | Invoke-RestMethod -Uri http://localhost:3000/api/user-preferences -Method Post -ContentType 'application/json'

$json = ConvertTo-Json @{ selectedCities = @('北京','上海') }
Invoke-RestMethod -Uri http://localhost:3000/api/user-preferences -Method Post -Body $json -ContentType 'application/json'
```

也可使用 `curl`：

```powershell
curl -X POST http://localhost:3000/api/user-preferences -H "Content-Type: application/json" -d '{"selectedCities":["北京","上海"]}'
```

## 数据存储

用户偏好保存在 `data/userPreferences.json`。首次运行时若不存在，会自动创建并写入默认偏好：

```json
{
  "selectedCities": ["北京", "上海", "广州", "深圳"],
  "lastUpdated": "2024-05-..."
}
```

请确保运行账号对 `data/` 目录具有读写权限。

## 调试与故障排查

- 如果页面无法访问：检查服务是否启动，或端口是否被占用。
- 若外部 API 请求失败：服务器会尝试多个数据源；日志中会输出尝试的 API 名称与错误信息。
- 日志会打印在终端（启动时及请求过程中会有控制台输出）。

示例：在 PowerShell 中设置 `PORT` 并后台运行（简易示例）：

```powershell
start-job -ScriptBlock { $env:PORT=3000; node server.js }
```

（注意：更完善的生产环境应使用 pm2 或其它进程守护工具。）

## 本地开发建议

- 在修改 `public/index.html` 或前端资源后，刷新浏览器查看更改。
- 若需调试 API，可使用 Postman、Insomnia 或 PowerShell 的 Invoke-RestMethod。

## 贡献

欢迎提交 issue 或 pull request。请在 PR 中包含可复现步骤和相关截图/日志。

## 许可证

本仓库默认未指定严格许可证；示例项目可按需添加 MIT 或其它开源许可证。

---

如果你希望我把 README 翻译成英文、添加徽章、或者补充更多使用示例（例如 Dockerfile、pm2 配置），告诉我下一步需求即可。
