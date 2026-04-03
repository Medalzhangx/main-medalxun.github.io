# 留影机 PWA · 部署说明

## 文件结构
```
留影机PWA/
├── index.html     ← 主应用（包含所有 CSS + JS）
├── manifest.json  ← PWA 配置清单
├── sw.js          ← Service Worker（离线缓存）
├── icon.svg       ← 应用图标
└── README.md      ← 本文件
```

## 部署方式

### 方式一：GitHub Pages（免费，推荐）
1. 注册 GitHub 账号，新建一个仓库（public）
2. 将以上 4 个文件上传到仓库
3. 进入 Settings → Pages → Source 选择 main 分支
4. 访问 `https://你的用户名.github.io/仓库名` 即可使用
5. 手机浏览器打开 → 点击添加到主屏幕 → 完成安装

### 方式二：Vercel（免费，自动 HTTPS）
1. 注册 vercel.com 账号
2. 将文件夹拖拽到 Vercel 控制台
3. 几秒后获得 HTTPS 访问地址
4. 手机访问并安装

### 方式三：本地开发预览
```bash
# 需要 Python 3
cd 留影机PWA
python3 -m http.server 8080
# 访问 http://localhost:8080
```

> ⚠️ PWA 功能（Service Worker、安装提示）需要 **HTTPS** 或 localhost 才能生效

## PWA 功能

| 功能 | 状态 |
|------|------|
| 离线可用 | ✅ Service Worker 缓存 |
| 添加到主屏幕 | ✅ manifest.json |
| 全屏沉浸模式 | ✅ display: standalone |
| iOS 安全区域适配 | ✅ env(safe-area-inset-*) |
| 本地数据存储 | ✅ IndexedDB |
| 触控手势 | ✅ 上下滑切帧 / 左右切时间线 |

## 使用说明

- **放映页**：上下滑动切换记忆帧，左右滑动（顶部区域）切换时间单位（年/月/日）
- **添加记忆**：点击底部 `+` 号，选择照片或拍摄，填写注释后保存
- **设置**：调整背景主题（自适应/纯黑/纯白/自定义RGB）
- **搜索**：点击右上角 🔍 搜索注释内容、情绪或相簿

## 技术栈

- 纯 Vanilla JS（无框架依赖）
- IndexedDB（本地数据持久化）
- Service Worker（PWA 离线支持）
- Web App Manifest
- Google Fonts（Noto Serif SC + Caveat）
- CSS backdrop-filter（液态玻璃效果）
- Touch Events API（手势识别）
