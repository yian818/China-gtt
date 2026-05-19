# GitHub Pages 部署指南

## 🚀 快速部署步骤

### 第一步：准备文件

1. 确保您有以下文件：
   ```
   your-ppt-folder/
   ├── index.html              (必须！)
   ├── README.md               (可选)
   ├── 演讲稿.md               (可选)
   └── assets/
       └── *.mp4               (视频文件)
   ```

2. **重要**：确保 `index.html` 在根目录，不在子文件夹中！

---

### 第二步：创建GitHub仓库

1. **登录GitHub**
   - 访问 https://github.com
   - 注册/登录您的账号

2. **创建新仓库**
   - 点击右上角的 "+" 号
   - 选择 "New repository"
   - 仓库名称：`zhonghua-minzu`（或其他您喜欢的名字）
   - 设置为 **Public**（公开）
   - ✅ 勾选 "Add a README file"（可选）
   - 点击 "Create repository"

---

### 第三步：上传文件

#### 方法A：直接上传（最简单，适合新手）

1. 在新创建的仓库页面，点击 "uploading an existing file"

2. **拖拽文件**
   - 直接把您的 `index.html` 拖拽到上传区域
   - 把 `assets` 文件夹也拖进去（包含视频文件）
   - 可以同时拖拽多个文件和文件夹

3. **提交更改**
   - 在底部填写提交信息："Initial commit"
   - 点击 "Commit changes"

#### 方法B：使用Git命令（适合有Git基础）

```bash
# 1. 初始化Git仓库
cd /path/to/your-ppt-folder
git init

# 2. 添加文件
git add .

# 3. 提交
git commit -m "Initial commit"

# 4. 关联GitHub仓库
git remote add origin https://github.com/你的用户名/zhonghua-minzu.git

# 5. 推送到GitHub
git branch -M main
git push -u origin main
```

---

### 第四步：开启GitHub Pages

1. **进入仓库设置**
   - 在您的仓库页面，点击顶部的 "Settings"（设置）
   - 在左侧菜单中找到 "Pages"（页面）

2. **配置Pages**
   - 在 "Build and deployment" 部分
   - Source（源）选择：`Deploy from a branch`
   - Branch（分支）选择：`main` 或 `master`
   - 文件夹选择：`/ (root)`（根目录）
   - 点击 "Save"（保存）

3. **等待部署**
   - 稍等1-2分钟
   - 刷新页面，您会看到：
     ```
     Your site is live at https://你的用户名.github.io/zhonghua-minzu/
     ```

---

### 第五步：访问您的网站！

🎉 恭喜！您的PPT已经上线了！

**网址格式**：
```
https://你的GitHub用户名.github.io/仓库名称/
```

**示例**：
- 如果您的用户名是 `zhangsan`
- 仓库名是 `zhonghua-minzu`
- 网址就是：`https://zhangsan.github.io/zhonghua-minzu/`

---

## 📝 常见问题

### Q1: 网站显示404怎么办？

**A**: 
1. 等待3-5分钟，首次部署需要时间
2. 检查 `index.html` 是否在根目录
3. 确认分支选择正确（main/master）
4. 检查网址是否正确（区分大小写）

### Q2: 视频无法播放？

**A**: 
1. 确保 `assets` 文件夹也上传了
2. 视频文件路径正确
3. 视频文件大小不要太大（GitHub有100MB限制）

### Q3: 可以修改仓库名吗？

**A**: 可以！
1. Settings → General → Repository name
2. 修改后，GitHub Pages网址也会自动更新
3. 重新部署一次即可

### Q4: 可以用自定义域名吗？

**A**: 可以！
1. 在Pages设置中找到 "Custom domain"
2. 输入您的域名
3. 在域名DNS设置中添加CNAME记录

---

## 🔄 更新PPT内容

如果以后需要修改PPT：

1. **修改本地文件**
   - 编辑 `index.html` 或其他文件

2. **重新上传到GitHub**
   - 方法A：在仓库页面点击 "Add file" → "Upload files"
   - 方法B：使用Git命令：
     ```bash
     git add .
     git commit -m "Update PPT"
     git push
     ```

3. **自动更新**
   - GitHub Pages会自动重新部署
   - 等待1-2分钟即可看到更新

---

## 💡 小技巧

### 1. 仓库命名建议
- 用英文：`zhonghua-minzu-gongtongti`
- 或者拼音：`minzu-tuanjie`
- 简洁好记即可

### 2. 文件结构最佳实践
```
repository/
├── index.html          ← 必须在根目录！
├── README.md           ← 说明文档
├── 演讲稿.md
└── assets/
    ├── video.mp4
    └── images/
```

### 3. 测试本地预览
上传前先在本地测试：
- 双击 `index.html` 在浏览器打开
- 确认所有功能正常
- 再上传到GitHub

---

## 🎯 完整示例

假设：
- GitHub用户名：`student2026`
- 仓库名：`minzu-ppt`

**最终网址**：
```
https://student2026.github.io/minzu-ppt/
```

**分享给同学**：
直接把这个网址发到班级群即可！

---

## 📚 更多资源

- GitHub Pages官方文档：https://pages.github.com
- Git入门教程：https://git-scm.com/doc
- GitHub学习路径：https://skills.github.com

---

**祝您部署成功！** 🎉

如有问题，欢迎随时询问！
