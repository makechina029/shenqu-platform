# 声曲平台 (Shenqu Platform)

一个原创音乐分享和播放平台，让音乐创作者和音乐爱好者连接在一起。

## 🎵 项目特性

- 🎤 原创音乐上传和发布
- 🎧 在线音乐播放器
- 👥 用户认证和个人中心
- ⭐ 歌曲评分和评论
- 🎨 现代化的用户界面
- 🔍 歌曲搜索功能
- 📊 用户创作统计

## 🛠️ 技术栈

### 前端
- **React 18** - UI 框架
- **React Router** - 页面路由
- **Axios** - HTTP 请求
- **Ant Design** - UI 组件库
- **TailwindCSS** - 样式框架

### 后端
- **Node.js** - JavaScript 运行环境
- **Express.js** - Web 框架
- **MySQL** - 关系型数据库
- **JWT** - 用户认证
- **Multer** - 文件上传处理

### 开发工具
- **npm** - 包管理器
- **Git** - 版本控制
- **VSCode** - 代码编辑器

## 📁 项目结构

```
shenqu-platform/
├── client/                 # React 前端项目
│   ├── public/
│   ├── src/
│   │   ├── components/     # React 组件
│   │   ├── pages/          # 页面
│   │   ├── services/       # API 服务
│   │   ├── styles/         # 样式文件
│   │   ├── App.js
│   │   └── index.js
│   ├── package.json
│   └── README.md
├── server/                 # Node.js 后端项目
│   ├── routes/             # API 路由
│   ├── controllers/        # 业务逻辑
│   ├── models/             # 数据模型
│   ├── middleware/         # 中间件
│   ├── config/             # 配置文件
│   ├── uploads/            # 文件上传目录
│   ├── app.js
│   ├── server.js
│   ├── package.json
│   └── README.md
├── database/               # 数据库相关
│   ├── init.sql            # 数据库初始化脚本
│   └── schema.sql          # 表结构定义
├── .gitignore
├── .env.example
└── README.md

```

## 🚀 快速开始

### 前置要求
- Node.js >= 14.0
- npm >= 6.0
- MySQL >= 5.7

### 安装步骤

#### 1. 克隆项目
```bash
git clone https://github.com/makechina029/shenqu-platform.git
cd shenqu-platform
```

#### 2. 配置数据库
```bash
# 创建数据库
mysql -u root -p < database/init.sql
```

#### 3. 启动后端服务
```bash
cd server
npm install
npm start
```
后端服务运行在 `http://localhost:5000`

#### 4. 启动前端应用
```bash
cd client
npm install
npm start
```
前端应用运行在 `http://localhost:3000`

## 📖 API 文档

### 用户相关
- `POST /api/auth/register` - 用户注册
- `POST /api/auth/login` - 用户登录
- `GET /api/users/:id` - 获取用户信息

### 歌曲相关
- `GET /api/songs` - 获取歌曲列表
- `GET /api/songs/:id` - 获取歌曲详情
- `POST /api/songs` - 上传新歌曲
- `PUT /api/songs/:id` - 编辑歌曲信息
- `DELETE /api/songs/:id` - 删除歌曲

### 评论相关
- `GET /api/comments/:songId` - 获取歌曲评论
- `POST /api/comments` - 发表评论

## 🔐 环境变量

在项目根目录创建 `.env` 文件：

```
# 后端配置
PORT=5000
NODE_ENV=development

# 数据库配置
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=shenqu_platform
DB_PORT=3306

# JWT 配置
JWT_SECRET=your_secret_key
JWT_EXPIRE=7d

# 文件上传配置
MAX_FILE_SIZE=50mb
UPLOAD_DIR=./uploads
```

## 📝 开发指南

### 创建新的 API 端点

1. 在 `server/routes/` 中创建路由文件
2. 在 `server/controllers/` 中实现业务逻辑
3. 在 `server/models/` 中定义数据模型

### 创建新的 React 组件

1. 在 `client/src/components/` 中创建组件文件
2. 在需要的页面中导入和使用
3. 使用 `client/src/services/` 中的 API 服务进行数据请求

## 🤝 贡献

欢迎提交 Pull Request 或报告 Issue！

## 📄 许可证

MIT License

## 📧 联系方式

如有问题，请联系项目维护者。

---

**最后更新**: 2026-05-05
