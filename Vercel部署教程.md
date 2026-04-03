# Vercel 部署教程 - 汽车销售顾问AI分析系统

## 📋 准备工作

### 1. 注册百度智能云账号（获取API密钥）

**访问：** https://cloud.baidu.com

**步骤：**
1. 点击右上角「注册」
2. 用手机号注册百度账号
3. 完成实名认证（需要身份证）
4. 进入控制台

---

### 2. 创建百度AI应用

**步骤：**

1. 登录后点击顶部菜单 **「产品」**
   
2. 选择 **「人工智能」** → **「语音技术」**
   
3. 点击 **「创建应用」**
   
4. 填写应用信息：
   - 应用名称：`汽车销售分析`
   - 应用描述：`销售顾问语音分析`
   - 其他保持默认

5. 点击 **「立即创建」**

6. 记录以下信息（**非常重要！**）：
   - **AppID**
   - **API Key**
   - **Secret Key**

7. 点击左侧 **「免费额度」**，领取语音识别和NLP的免费额度

---

### 3. 注册Vercel账号

**访问：** https://vercel.com

**步骤：**

1. 点击右上角 **「Sign Up」**
   
2. 选择 **「Continue with GitHub」**（推荐）
   - 如果没有GitHub账号，先注册一个：https://github.com
   
3. 授权Vercel访问你的GitHub

---

## 🚀 部署步骤

### 第一步：下载部署文件

下载这个文件并解压：

<KIMI_REF type="file" path="sandbox:///mnt/okcomputer/output/vercel-deploy.zip" />

解压后你会看到：
```
vercel-deploy/
├── api/
│   └── analyze.js      ← API主程序
├── package.json        ← 依赖配置
├── vercel.json         ← Vercel配置
└── README.md           ← 说明文件
```

---

### 第二步：上传到GitHub

1. 访问 https://github.com
2. 点击右上角 **「+」** → **「New repository」**
   
3. 填写仓库信息：
   - Repository name: `bmw-ai-analysis-api`
   - Description: `汽车销售顾问AI分析API`
   - 选择 **Public**（公开）
   - 勾选 **Add a README file**
   
4. 点击 **「Create repository」**

5. 上传文件：
   - 点击 **「uploading an existing file」**
   - 拖拽或选择刚才解压的所有文件
   - 点击 **「Commit changes」**

---

### 第三步：在Vercel部署

1. 访问 https://vercel.com/dashboard

2. 点击 **「Add New...」** → **「Project」**
   
3. 在 **Import Git Repository** 下找到你的 `bmw-ai-analysis-api` 仓库
   
4. 点击 **「Import」**
   
5. 配置项目：
   - Project Name: `bmw-ai-analysis-api`（可以改）
   - Framework Preset: **Other**
   - Root Directory: `./`
   
6. 点击 **「Environment Variables」** 展开
   
7. 添加3个环境变量：

   | Key | Value |
   |-----|-------|
   | `BAIDU_APP_ID` | 你的百度AppID |
   | `BAIDU_API_KEY` | 你的百度API Key |
   | `BAIDU_SECRET_KEY` | 你的百度Secret Key |

8. 点击 **「Deploy」**

9. 等待部署完成（约1-2分钟）

---

### 第四步：获取API地址

部署成功后，你会看到：

```
🎉 Congratulations! Your project is live.
```

你的API地址是：
```
https://你的项目名.vercel.app/api/analyze
```

例如：
```
https://bmw-ai-analysis-api.vercel.app/api/analyze
```

**复制这个地址，等下要用！**

---

## 🔧 前端配置

### 第一步：打开网页
访问：https://cx3f6txhmgweq.ok.kimi.link

### 第二步：配置云端API

1. 点击右上角 **「配置API」** 按钮

2. 在弹出的对话框中输入：
   - **云端API地址**：刚才复制的Vercel地址
     ```
     https://你的项目名.vercel.app/api/analyze
     ```
   - **App ID**：百度AI的AppID
   - **API Key**：百度AI的API Key
   - **Secret Key**：百度AI的Secret Key

3. 点击 **「保存并测试」**

4. 如果显示 **「API连接成功」**，就可以使用了！

---

## ✅ 开始使用

1. 点击 **「启用真实分析」** 按钮
2. 上传音频或视频文件
3. 等待AI分析完成
4. 查看真实分析结果！

---

## 💰 费用说明

| 服务 | 免费额度 | 超出费用 |
|-----|---------|---------|
| 语音识别 | 50,000次/月 | ¥1.5/千次 |
| NLP情感分析 | 50,000次/月 | ¥2/千次 |

**一般4S店每月 < 1000次，完全免费！**

---

## ❓ 常见问题

### Q1: 部署失败怎么办？
**A:** 检查环境变量是否正确填写，不要有多余空格

### Q2: API连接测试失败？
**A:** 
1. 检查Vercel地址是否正确
2. 检查百度AI密钥是否正确
3. 检查百度AI免费额度是否已领取

### Q3: 如何更新API？
**A:** 修改GitHub上的代码，Vercel会自动重新部署

### Q4: 如何查看使用量？
**A:** 登录百度智能云控制台查看

---

## 📞 需要帮助？

如果遇到问题，请告诉我：
1. 部署到哪一步出错了？
2. 显示什么错误信息？
