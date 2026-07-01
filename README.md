# 智能对话助手

基于通义千问的智能对话Web应用，支持实时时间查询和多轮对话。

## 功能特性

- 🤖 基于通义千问大模型的智能对话
- ⏰ 全球各地区实时时间查询（北京、上海、东京、纽约、伦敦等12个城市）
- 💬 多轮对话，上下文保持
- 📝 Markdown格式回复支持
- 💾 对话历史本地存储
- 🎨 精美的渐变UI设计

## 技术栈

- 前端：HTML5 + CSS3 + JavaScript
- 后端：Node.js + Express
- AI服务：阿里云通义千问（DashScope API）
- Markdown渲染：marked.js

## 环境准备

1. **安装 Node.js**（版本 18+）
   - 下载地址：https://nodejs.org/

2. **获取阿里云 API Key**
   - 访问阿里云 DashScope 控制台：https://dashscope.console.aliyun.com/
   - 创建 API Key（需要实名认证）

## 配置步骤

1. 进入后端目录并安装依赖：

```bash
cd backend
npm install
```

2. 创建 `.env` 文件：

```bash
copy .env.example .env
```

3. 编辑 `.env` 文件，填入你的 API Key：

```env
DASHSCOPE_API_KEY=你的阿里云DashScope API Key
QIANWEN_MODEL=qwen-turbo
PORT=3000
```

## 启动方式

```bash
cd backend
npm start
```

启动成功后，访问：http://localhost:3000

## 项目结构

```
智能对话1-小程序/
├── index.html          # 前端页面
├── style.css           # 样式文件
├── app.js              # 前端逻辑
├── backend/            # 后端服务
│   ├── server.js       # Express 服务器
│   ├── qianwen.js      # 通义千问 API 调用
│   ├── package.json    # 后端依赖
│   └── .env.example    # 环境变量模板
└── README.md           # 项目说明
```

## API 接口

### 健康检查
```
GET /api/health
```

### 对话接口
```
POST /api/chat
Content-Type: application/json

{
    "message": "你的问题",
    "history": []
}
```

### 时间查询
```
POST /api/time
Content-Type: application/json

{
    "timezone": "Asia/Shanghai"
}
```

## 使用说明

1. 在输入框中输入你的问题，按 Enter 或点击发送按钮
2. 点击左侧时钟图标可以查看全球各地区实时时间
3. 点击右上角清除按钮可以清空对话历史

## 注意事项

- 确保已正确配置 `DASHSCOPE_API_KEY` 环境变量
- 阿里云 API 有免费额度，超出后会产生费用
- 对话历史存储在浏览器 localStorage 中，清除浏览器数据会丢失历史