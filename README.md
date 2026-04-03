# 宝马4S店销售顾问AI分析系统

## 🚀 快速开始

### 第一步：申请百度AI API密钥（免费）

1. 访问 [百度智能云](https://cloud.baidu.com)
2. 注册/登录百度账号
3. 完成实名认证
4. 进入「产品」→「人工智能」→「语音技术」
5. 点击「创建应用」，获取：
   - App ID
   - API Key
   - Secret Key
6. 领取免费额度（50,000次/月）

### 第二步：启动本地服务

```bash
# 进入服务目录
cd server

# 安装依赖（首次使用）
npm install

# 启动服务
npm start
```

服务将在 http://localhost:3001 启动

### 第三步：配置API密钥

1. 打开网页：https://cx3f6txhmgweq.ok.kimi.link
2. 点击右上角「配置API」按钮
3. 输入百度AI的 App ID、API Key、Secret Key
4. 点击「保存并测试」

### 第四步：开始分析

1. 上传音频或视频文件
2. 等待AI分析完成
3. 查看详细的分析报告

---

## 📁 文件说明

```
├── app/          # 前端应用
│   ├── dist/     # 构建输出
│   └── src/      # 源代码
├── server/       # 本地服务
│   ├── server.js # 服务主文件
│   └── package.json
└── README.md     # 本文件
```

---

## 🔧 技术栈

- **前端**：React + TypeScript + Tailwind CSS
- **后端**：Node.js + Express
- **AI服务**：百度智能云（语音识别 + NLP）

---

## 💰 费用说明

| 服务 | 免费额度 | 超出费用 |
|-----|---------|---------|
| 语音识别 | 50,000次/月 | ¥1.5/千次 |
| NLP分析 | 50,000次/月 | ¥2/千次 |

**一般4S店每月使用量 < 1000次，完全免费！**

---

## ❓ 常见问题

### Q: 提示"无法连接到本地服务"
A: 请确保已启动服务：`cd server && npm start`

### Q: 语音识别不准确
A: 请确保音频清晰，建议使用16kHz采样率的WAV格式

### Q: API密钥错误
A: 请检查App ID、API Key、Secret Key是否正确，不要有空格

---

## 📞 技术支持

如有问题，请联系开发团队。
