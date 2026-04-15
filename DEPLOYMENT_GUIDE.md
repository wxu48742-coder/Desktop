# GitHub Pages 部署指南

您的 U-Tea Lab 项目已准备好通过 GitHub Pages 部署为公开网站。

## 当前项目状态

- ✅ 主文件：`index.html` (品牌故事网站)
- ✅ 测试文件：`story_responsive_test.html` (响应式设计测试页面)
- ✅ 图片资源：U-Tea-Lab产品图*.png/jpg
- ✅ 代码已提交到 Git 仓库
- ✅ 已连接到 GitHub 远程仓库：`https://github.com/wxu48742-coder/Desktop.git`

## 部署步骤

### 步骤1：等待代码推送完成
当前正在将代码推送到 GitHub，请等待推送完成。

### 步骤2：访问 GitHub 仓库
1. 打开浏览器访问：`https://github.com/wxu48742-coder/Desktop`
2. 确保可以看到所有项目文件

### 步骤3：启用 GitHub Pages
1. 在 GitHub 仓库页面，点击 **Settings** (设置)
2. 在左侧菜单中找到 **Pages** (页面)
3. 在 **Source** (源) 部分，选择：
   - **Branch**: `main` (主分支)
   - **Folder**: `/` (根目录)
4. 点击 **Save** (保存)

### 步骤4：等待构建完成
GitHub Pages 需要几分钟时间构建和发布您的网站。构建完成后，您会看到：
- 一个绿色的成功提示
- 您的网站 URL：`https://wxu48742-coder.github.io/Desktop/`

### 步骤5：访问您的网站
1. 打开浏览器访问：`https://wxu48742-coder.github.io/Desktop/`
2. 测试网站功能：
   - 主页导航
   - 品牌故事页面
   - 响应式设计

## 网站结构

```
https://wxu48742-coder.github.io/Desktop/
├── index.html                # 主网站
├── story_responsive_test.html # 响应式测试页面
└── U-Tea-Lab产品图*.png/jpg  # 产品图片
```

## 注意事项

1. **自定义域名** (可选)：
   - 可以在 GitHub Pages 设置中添加自定义域名
   - 需要配置 DNS 记录

2. **更新网站**：
   - 每次 `git push origin main` 后，网站会自动更新
   - 更新可能需要 1-2 分钟生效

3. **网站性能**：
   - GitHub Pages 提供免费的 CDN 加速
   - 全球用户均可快速访问

## 故障排除

如果网站无法访问：

1. **检查构建状态**：
   - 在仓库的 **Actions** 标签页查看构建日志
   - 确保没有构建错误

2. **检查文件路径**：
   - 确保 `index.html` 在仓库根目录
   - 图片路径是否正确

3. **清除缓存**：
   - 浏览器缓存可能导致旧版本显示
   - 使用 Ctrl+F5 强制刷新

## 联系方式

如有问题，请参考 GitHub Pages 官方文档：
- https://docs.github.com/zh/pages