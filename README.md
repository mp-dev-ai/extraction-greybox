# 搜打撤灰盒地图

Three.js 单文件客户端 + Node/ws 联机服务端的「搜索-打击-撤离」灰盒原型。

- 客户端：`index.html`（模型与贴图已内嵌/本地引用，无需构建）
- 服务端：`server.js`（静态文件服务 + WebSocket 权威逻辑，单房间最多 10 人）
- 地图：`map.obj` / `map.mtl`
- 静态资源：`assets/`（贴图、模型、HDR 天空）、`vendor/`（three.js 与 Loader）

## 本地运行

```bash
npm install
node server.js
```

打开 http://localhost:8080 ，多开几个窗口即可联机。

## 部署

仓库根目录的 `render.yaml` 描述了一个 Render 免费 Web Service（Docker、新加坡节点）。
用 Render 的 Blueprint 流程导入本仓库即可自动创建服务。