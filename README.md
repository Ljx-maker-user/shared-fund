# 🏦 共同小金库

> 和重要的人，一起攒钱、一起花钱。

一个现代化的多人共享资金池 Web 应用。朋友、情侣、室友、旅行伙伴共同往金库里充钱，共同支出从金库扣款——真正的"我们的钱放一起"。

![License](https://img.shields.io/badge/license-MIT-blue)
![Firebase](https://img.shields.io/badge/backend-Firebase-orange)
![Deploy](https://img.shields.io/badge/deploy-Cloudflare%20Pages-F38020?logo=cloudflare)

## ✨ 核心功能

### 🏦 共同资金池
- 创建或加入共享金库
- 多人共同管理一个资金池
- 通过 6 位邀请码邀请成员
- 实时同步所有交易数据

### 💵 充入 / 🛒 支出 / 💸 提取
- **充入**：谁往金库放了多少钱
- **支出**：从金库花钱（记录用途、分类）
- **提取**：从金库取回个人资金
- 余额不足时自动提醒

### 📊 贡献统计
- 实时金库余额显示
- 每人充入金额与占比
- 每人净贡献（充入 - 花费 - 提取）
- 可视化进度条对比
- 可选存钱目标与进度追踪

### 🎨 精美界面
- 暖色调渐变设计
- 响应式布局，手机/桌面适配
- 流畅的动画和交互

### 🔐 安全认证
- Firebase Authentication 邮箱/密码登录
- 每个金库独立成员管理

## 🚀 快速开始

### 1. 创建 Firebase 项目

1. 访问 [Firebase Console](https://console.firebase.google.com/)
2. 点击 **"添加项目"**
3. 输入项目名称（如：共同小金库）
4. 完成项目创建

### 2. 配置 Firestore 数据库

1. 左侧菜单 → **Firestore Database** → **创建数据库**
2. 选择 **测试模式**（后续可调整安全规则）
3. 选择离你最近的数据库位置

### 3. 启用身份验证

1. 左侧菜单 → **Authentication** → **开始**
2. **Sign-in method** → 启用 **邮箱/密码** 登录

### 4. 获取 Firebase 配置

1. ⚙️ **项目设置** → 添加 Web 应用 `</>`
2. 注册应用后复制 Firebase 配置对象

### 5. 配置应用

打开 `index.html`，找到 Firebase 配置区域，替换为你的配置：

```javascript
const firebaseConfig = {
  apiKey: "你的-API-密钥",
  authDomain: "你的项目.firebaseapp.com",
  projectId: "你的项目ID",
  storageBucket: "你的项目.appspot.com",
  messagingSenderId: "你的发送者ID",
  appId: "你的应用ID"
};
```

### 6. 运行

```bash
# 本地服务器（推荐）
npx serve .
# 或
python3 -m http.server 8080
```

然后访问 `http://localhost:8080`

## ☁️ 部署到 Cloudflare Pages

### 方式一：通过 GitHub 集成（推荐）

1. 将代码推送到 GitHub 仓库
2. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)
3. **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
4. 选择你的 GitHub 仓库
5. 构建设置：
   - Framework preset: `None`
   - Build command: 留空
   - Build output directory: `/`（根目录）
   - Root directory: `/`（根目录）
6. 点击 **Deploy**

### 方式二：直接上传

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. **Workers & Pages** → **Create** → **Pages** → **Upload assets**
3. 上传 `index.html` 文件
4. 命名项目并部署

## 📖 使用指南

### 注册与登录
1. 打开应用 → **立即注册** → 输入昵称、邮箱、密码
2. 之后用邮箱和密码登录

### 创建金库
1. 点击 **+ 新建** → 输入名称、存钱目标（可选）、货币、用途说明
2. 系统生成 6 位邀请码

### 邀请成员
1. 进入金库 → **成员** 标签 → 复制邀请码分享
2. 对方登录后点击 **🔗 加入**，输入邀请码

### 充入资金
1. 点击 **💵 充入** → 输入金额、选择谁充的、备注
2. 金库余额实时更新

### 金库支出
1. 点击 **🛒 支出** → 输入金额、描述、谁花的、分类
2. 余额不足时会弹出提醒

### 提取资金
1. 点击 **💸 提取** → 输入金额、提取给谁、原因
2. 不能超过金库余额

### 查看贡献
1. **📊 贡献** 标签 → 查看每人充入占比和净贡献

## 🔒 Firestore 安全规则

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }

    match /funds/{fundId} {
      allow read, write: if request.auth != null &&
        request.auth.uid in resource.data.memberIds;

      match /transactions/{txId} {
        allow read, write: if request.auth != null &&
          request.auth.uid in get(/databases/$(database)/documents/funds/$(fundId)).data.memberIds;
      }
    }
  }
}
```

## 🛠️ 技术栈

- **前端**：原生 HTML5 + CSS3 + JavaScript (ES6+)
- **数据库**：Firebase Firestore
- **认证**：Firebase Authentication
- **部署**：Cloudflare Pages
- **字体**：Google Fonts (Inter)

## 📝 数据结构

### users 集合
```javascript
{
  uid: "用户ID",
  name: "昵称",
  email: "邮箱",
  createdAt: Timestamp
}
```

### funds 集合
```javascript
{
  name: "金库名称",
  currency: "货币符号",
  goal: 10000,                    // 存钱目标（可选）
  description: "用途说明",
  inviteCode: "6位邀请码",
  createdBy: "创建者UID",
  memberIds: ["成员UID数组"],
  totalDeposited: 5000,           // 累计充入
  totalSpent: 2000,               // 累计支出
  totalWithdrawn: 500,            // 累计提取
  balance: 2500,                  // 当前余额
  createdAt: Timestamp
}
```

### transactions 子集合
```javascript
{
  type: "deposit" | "expense" | "withdraw",
  amount: 100.50,
  userId: "操作人UID",
  description: "描述（支出时）",
  category: "food",              // 分类（支出时）
  note: "备注（充入/提取时）",
  createdBy: "创建者UID",
  createdAt: Timestamp
}
```

## 📄 许可证

MIT License
