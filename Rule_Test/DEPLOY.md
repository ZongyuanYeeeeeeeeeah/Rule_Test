# GitHub 部署指南

## 📦 准备工作

### 1. 整理文件结构

确保你的项目包含以下文件：

```
RoboMaster-Question-Bank/
├── 综合题库搜索系统.html     ⭐ 主要文件
├── 山东理工题库搜索.html      
├── README.md                 ⭐ 项目说明
├── LICENSE                   ⭐ 开源许可
├── .gitignore               ⭐ Git忽略文件
└── resources/               ⭐ 数据文件夹
    ├── 山东理工题库.json
    ├── 规则测评题库.json
    ├── 山东理工题库_整理版.xlsx
    └── 山东理工题库_整理版.md
```

## 🚀 上传到 GitHub

### 方法一：使用 Git 命令行

1. **初始化 Git 仓库**
```bash
cd C:\Users\Anony\OneDrive\Desktop\Rule_Test
git init
git add .
git commit -m "Initial commit: RoboMaster 题库搜索系统"
```

2. **在 GitHub 创建新仓库**
   - 访问 https://github.com/new
   - 仓库名称：`robomaster-question-bank` 或 `rm-question-search`
   - 描述：`RoboMaster 比赛题库在线搜索系统`
   - 选择 Public（公开）
   - **不要**勾选"Add a README file"（我们已经有了）

3. **连接远程仓库并推送**
```bash
git remote add origin https://github.com/你的用户名/robomaster-question-bank.git
git branch -M main
git push -u origin main
```

### 方法二：使用 GitHub Desktop（更简单）

1. 下载并安装 [GitHub Desktop](https://desktop.github.com/)
2. 打开 GitHub Desktop，登录你的 GitHub 账号
3. 点击 `File` → `Add Local Repository`
4. 选择项目文件夹：`C:\Users\Anony\OneDrive\Desktop\Rule_Test`
5. 点击 `Publish repository`
6. 填写仓库信息并发布

## 🌐 启用 GitHub Pages

让其他人可以直接在线访问：

1. 进入你的 GitHub 仓库页面
2. 点击 `Settings`（设置）
3. 在左侧菜单找到 `Pages`
4. 在 `Source` 下拉菜单选择 `main` 分支
5. 点击 `Save`
6. 等待几分钟，页面会显示访问链接：
   ```
   https://你的用户名.github.io/robomaster-question-bank/综合题库搜索系统.html
   ```

## 📝 更新 README 中的链接

1. 复制 GitHub Pages 的链接
2. 编辑 `README.md`
3. 将 `[在线题库搜索系统](#)` 改为实际链接：
```markdown
[在线题库搜索系统](https://你的用户名.github.io/robomaster-question-bank/综合题库搜索系统.html)
```

## 📢 分享给他人

### 下载使用（推荐）
发送以下链接让他人下载 HTML 文件：
```
https://github.com/你的用户名/robomaster-question-bank/raw/main/综合题库搜索系统.html
```

### 在线访问
发送 GitHub Pages 链接：
```
https://你的用户名.github.io/robomaster-question-bank/综合题库搜索系统.html
```

### 克隆仓库
```bash
git clone https://github.com/你的用户名/robomaster-question-bank.git
```

## 🔧 常见问题

### Q: 中文文件名在 GitHub Pages 上无法访问？
**A:** 将 `综合题库搜索系统.html` 重命名为 `index.html`，这样访问会更方便：
```
https://你的用户名.github.io/robomaster-question-bank/
```

### Q: 如何更新题库？
**A:** 
1. 修改 JSON 文件或重新生成 HTML
2. 提交更改：
```bash
git add .
git commit -m "Update: 新增题目"
git push
```

### Q: 如何让更多人知道这个项目？
**A:**
- 在 README 添加话题标签（Topics）：`robomaster`, `question-bank`, `搜索系统`
- 分享到 RoboMaster 相关的 QQ 群、微信群
- 在论坛或社区发帖介绍

## 📊 建议的仓库设置

### Topics（话题标签）
添加以下标签让项目更容易被发现：
- `robomaster`
- `question-bank`
- `study-tool`
- `html`
- `javascript`
- `search-engine`

### Description（描述）
```
🤖 RoboMaster 比赛题库在线搜索系统 | 307道题目 | 支持关键字搜索、题库筛选 | 纯前端实现
```

## ✅ 检查清单

上传前确认：
- [ ] README.md 已完善
- [ ] LICENSE 文件存在
- [ ] .gitignore 已配置
- [ ] 不包含敏感信息
- [ ] HTML 文件可以正常打开
- [ ] 数据文件在 resources 文件夹中
- [ ] 删除了临时文件和开发脚本

## 🎉 完成！

上传完成后，你可以：
1. 添加仓库描述和标签
2. 创建 Release 版本
3. 邀请其他人贡献题目
4. 收集反馈和建议

---

**需要帮助？** 查看 [GitHub 官方文档](https://docs.github.com/)
