[English](./README.en.md)

# 3D GIS Mini MVP (2h)

一个 2 小时可交付的 3D GIS 最小可用原型：
- 3D 地球场景（Cesium）
- 上海区域点位（物流 / 能源）
- 图层显隐切换
- 自动巡检飞行
- 路径总里程估算

## 快速运行

### 方式 1：直接打开
双击 `index.html`（部分浏览器安全策略可能限制本地资源）。

### 方式 2：本地静态服务（推荐）
```bash
cd /root/.openclaw/workspace/dev/Projects/3d-gis-mini-mvp
python3 -m http.server 8080
```
然后访问：`http://localhost:8080`

## 说明
- 当前是 MVP，点位数据为内置样例。
- 如需接真实 GIS 数据，可替换成 GeoJSON API / PostGIS 服务。
- 如需更真实地形与 3D Tiles，可配置 Cesium Ion token。
