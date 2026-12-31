# Privacy Policy / 隐私政策 — StorySnap

**Last Updated / 更新日期：** 2026-12-30

## 中文说明

**StorySnap** 坚持 **100% 本地离线、零数据上传** 原则：

1. **零服务器与零追踪**：本扩展不包含任何后端服务器、第三方分析脚本、埋点统计、广告或远程代码。
2. **数据仅留在您的设备**：您从 ChatGPT、Claude、Gemini、DeepSeek、豆包、Kimi 等网页读取的对话文本、粘贴草稿、自定义角色名称与本地上传裁圆的头像/封面插图，仅在浏览器内存中处理或保存在本地 `chrome.storage.local`，您可随时删除或通过整库 `.json` 备份自行迁移。
3. **最小权限原则**：
   - `activeTab`：仅在您主动点击扩展图标时临时读取当前标签页的对话内容；
   - `scripting`：仅在点击瞬间按需注入本地离线抓取脚本 `extractor.js`，不申请 `<all_urls>` 全局持续访问权限；
   - `storage`：仅用于本地保存排版偏好（皮肤、字体、角色预设、过滤规则）与本地故事书架（最多 30 篇）。
4. **导出与复制全部本地完成**：所有小红书 3:4 PNG 切片 ZIP、长图 PNG、多页 PDF、EPUB 电子书、Markdown、TXT、JSON 备份及富文本剪贴板写入均由您的浏览器在本地直接完成，绝不向任何外部网络发送用户内容。

---

## English

**StorySnap** operates **100% locally and offline** with **zero data upload**:

1. **No servers, no telemetry**: StorySnap contains no backend services, analytics, tracking pixels, ads, or remote executable code.
2. **Everything stays on your device**: Conversation text extracted from ChatGPT, Claude, Gemini, DeepSeek, Doubao, Kimi, or pasted transcripts — along with custom character names, locally compressed avatars/cover images, and your Story Library — is processed strictly in memory or stored in `chrome.storage.local`. You can delete items or export/restore full `.json` backups locally at any time.
3. **Minimal permissions**:
   - `activeTab`: Reads the active tab strictly when you click the extension icon.
   - `scripting`: Injects the bundled offline `extractor.js` script only on demand. No `<all_urls>` host permission is requested.
   - `storage`: Persists local preferences (skins, fonts, OC presets, filter rules) and your on-device Story Library (up to 30 stories).
4. **Local export & clipboard**: All 3:4 PNG card ZIPs, long PNG images, multi-page PDFs, EPUB e-books, Markdown/TXT files, JSON backups, and rich-text clipboard writes are generated directly inside your browser with zero external network transmission.

If you have questions, please open an issue in the project repository.
