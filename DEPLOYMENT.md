# Vercel 部署指南

## 项目概述
这是一个基于React的问卷系统前端项目，需要与部署在 `https://questionnaire-mock-main.vercel.app/` 的后端服务进行通信。

## 部署步骤

### 1. 准备工作
- 确保项目已推送到GitHub仓库
- 在Vercel官网注册并登录账户

### 2. 部署到Vercel
1. 访问 [Vercel Dashboard](https://vercel.com/dashboard)
2. 点击 "New Project"
3. 选择你的GitHub仓库
4. 点击 "Import"

### 3. 配置设置
Vercel会自动检测到这是一个React项目，使用以下配置：
- **Framework Preset**: Create React App
- **Build Command**: `npm run build`
- **Output Directory**: `build`
- **Install Command**: `npm install`

### 4. 环境变量配置
在Vercel项目设置中添加以下环境变量：
```
REACT_APP_API_BASE_URL=https://questionnaire-mock-main.vercel.app
```

### 5. 部署
点击 "Deploy" 开始部署过程。

## 配置说明

### API配置
项目已配置为使用环境变量 `REACT_APP_API_BASE_URL` 作为API基础URL。如果未设置环境变量，将默认使用 `https://questionnaire-mock-main.vercel.app`。

### CORS配置
vercel.json 文件中已配置CORS头部，允许跨域请求。

### 路由配置
所有路由都会重定向到 index.html，支持React Router的客户端路由。

## 验证部署
部署完成后，访问你的Vercel域名，测试以下功能：
1. 用户注册/登录
2. 创建问卷
3. 编辑问卷
4. 查看统计信息

## 故障排除

### 常见问题
1. **API请求失败**: 检查环境变量是否正确设置
2. **CORS错误**: 确保后端服务允许来自你域名的请求
3. **路由问题**: 确保所有路由都正确重定向到index.html

### 调试步骤
1. 检查浏览器开发者工具的网络面板
2. 查看Vercel部署日志
3. 验证环境变量设置

## 技术栈
- React 18
- TypeScript
- Ant Design
- Redux Toolkit
- React Router
- Axios
