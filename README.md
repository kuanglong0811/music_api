# 音乐 API · DsPlayer 插件源码

基于 Node.js 的音乐 API 服务，为 DsPlayer「音乐」插件提供后端能力：六大音源
（酷我 `kw`、酷狗 `kg`、QQ `tx`、网易 `wy`、咪咕 `mg`、汽水 `qs`）的搜索、榜单、
歌单、歌词、评论、歌手信息与播放地址解析，并支持导入 LX Music 自定义源脚本。

## 运行

```bash
npm install
npm start          # 等价于 node index.js
```

默认监听 `http://0.0.0.0:5566`（见 `config.js`，也可用 `PORT` / `HOST` 环境变量覆盖）。

| 地址 | 用途 |
| --- | --- |
| `http://127.0.0.1:5566/` | 音乐 Web 页面（默认首页） |
| `http://127.0.0.1:5566/api` | 全部接口清单（JSON） |
| `http://127.0.0.1:5566/Script.html` | 自定义源脚本管理 |
| `http://127.0.0.1:5566/api-debug.html` | 接口调试页 |
| `GET /api/logs` | SSE 实时日志 |

接口大致分三组：`/api/music/*`（搜索、榜单、歌单、歌词、评论、歌手、`music-url`、
`audio-proxy` 等）、`/api/source/*`（自定义源脚本增删改查与重载）、`/api/config`。
完整列表以 `GET /api` 的返回为准。

## 目录结构

```
index.js                 启动入口（HTTP 服务、信号处理、优雅退出）
config.js                端口 / 监听地址 / 代理配置
src/app.js               Express 应用、静态资源、SSE 日志、/api 清单
src/routes/music.js      音乐接口路由
src/routes/source.js     自定义源脚本管理接口
src/routes/config.js     配置接口
src/modules/musicSdk/    各音源实现（kw/kg/tx/wy/mg/qs）
src/modules/userApi.cjs  自定义源脚本加载（vm2 沙箱）
public/music/            音乐 Web 页面
public/Script.html       脚本管理页
public/api-debug.html    调试页
```

## 关于插件包

DsPlayer 插件市场中的 `music_api-main.zip` 即由本仓库源码加一份 `server.json`
打包而成；本仓库只放源码，`node_modules/`、运行期生成的 `Script/` 不入库。

## 许可

Apache-2.0。项目源自 LX Music API（`lx-music-api-node`）生态的 Node 实现。
