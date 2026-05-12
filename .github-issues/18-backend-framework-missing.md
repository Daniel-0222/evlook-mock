### 描述

缺少后端应用框架和路由配置。项目目录中虽有 site_sim 文件夹结构（templates、static/css、static/js、static/images、data），但没有任何服务端代码文件（如 app.py 或类似入口文件），无法启动应用。

### 复现步骤

1. 进入项目目录 /site_sim
2. 尝试启动应用（如运行 python app.py 或 flask run）

### 期望行为

- 项目应有一个可运行的后端入口文件（如基于 Flask/FastAPI 的 app.py）
- 应配置好所有页面的路由，至少包括：
  - `/` - 首页
  - `/news` - 资讯
  - `/reviews` - 评测
  - `/news-auto` - 新车
  - `/news-daogou` - 导购
  - `/news-keji` - 技术
  - `/video` - 视频
  - `/tushuo` - 图说
  - `/live` - 直播
  - `/car` - 车型库
  - `/car/<model>` - 车型详情
  - `/policy` - 政策
  - `/dealer` - 经销商
  - `/activity` - 活动
  - `/news-<id>.html` - 文章详情
- 运行后应能在浏览器中正常访问

### 实际行为

没有任何后端代码文件，应用无法启动。
