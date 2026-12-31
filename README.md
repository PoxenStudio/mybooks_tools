# MyBooks Tools

MyBooks Toolbox 工具列表及其下载文件。图标和工具包与 `fulllist.json` 一起由
`dist/` 同步更新；下表中的大小为对应下载包的文件大小。

## 手动安装方法

1. 下载工具的压缩包到本地。
2. 在MyBooks的系统设置-系统与性能-更新与工具箱-启用工具箱开发模式
3. 进入MyBooks的工具箱页面，点击“上传工具包安装”，选择下载的压缩包。

## 工具列表

| 名称 | 图标 | 介绍 | 大小 |
| --- | --- | --- | ---: |
| Z-Library 入库 | <img src="logos/zlibrary.png" alt="Z-Library 入库" width="48"> | 从 zlib.ch 入口搜索 Z-Library 并下载入库，支持号池轮换与书库选书上传（自用） | 96.0 KiB |
| 查重合并 | <img src="logos/book_dedup.png" alt="查重合并" width="48"> | 按 ISBN/标题/作者找出重复书籍并逐组对照；可勾选合并格式、删除重复记录或忽略误报，不跨实体书与电子书判断 | 78.0 KiB |
| EPUB 翻译 | <img src="logos/epub_translator.png" alt="EPUB 翻译" width="48"> | 使用 LLM 翻译 EPUB 电子书，支持书库选书或本地上传，输出下载或生成新书 | 31.9 KiB |
| Markdown转EPUB | <img src="logos/md_to_epub.png" alt="Markdown转EPUB" width="48"> | 将 Markdown（支持同目录图片、目录或 zip 上传）转换为 EPUB3 电子书 | 105.3 KiB |
| 质量体检 | <img src="logos/quality_check.png" alt="质量体检" width="48"> | 书库与 EPUB/PDF/AZW3/TXT 质量体检：结构、元数据、封面、排版共 91 项检查，一次跑完出一份报告，只读不改书 | 138.4 KiB |
| 生词注释生成器 | <img src="logos/wordwise.png" alt="生词注释生成器" width="48"> | 为英文 EPUB/AZW3 生成 Kindle Word Wise 生词注释，并为 EPUB 生成注音脚注版 | 1.82 MiB |
| 2026年度小结 | <img src="logos/annual_summary_2026.png" alt="2026年度小结" width="48"> | 回顾2026年你的书库有哪些变化 | 326.0 KiB |
| 有声书字幕 | <img src="logos/audiobook_srt.png" alt="有声书字幕" width="48"> | 用 faster-whisper 给书库里的有声书批量生成 SRT 字幕，支持按书选择、缺字幕补齐、逐文件进度、取消和断点续跑；字幕与音频同目录，依赖和模型不进入工具包 | 61.2 KiB |
| 书籍在线导入 | <img src="logos/book_online_import.png" alt="书籍在线导入" width="48"> | 兼容阅读APP(legado)书源，在线搜索书籍、比对多站点章节、下载并导出 TXT/EPUB（含封面），并可一键存入书库 | 34.8 KiB |
| EPUB 编辑器 | <img src="logos/epub_editor.png" alt="EPUB 编辑器" width="48"> | 在浏览器里编辑 EPUB：修改元数据、封面、章节和正文，插入图片、增删章节、查找替换，并导出 EPUB/TXT 或覆盖回书库 | 104.8 KiB |
| EPUB文件精简 | <img src="logos/epub_minify.png" alt="EPUB文件精简" width="48"> | 调用 ebook-polish 清理未使用 CSS、压缩图片并升级 EPUB 内部结构；仅在体积变小时才下载或替换原文件 | 29.2 KiB |
| 书库画像 | <img src="logos/library_profile.png" alt="书库画像" width="48"> | 书库统计画像：画像速读、规模、评分分布、质量分层、标签与作者排行、入库趋势 | 14.7 KiB |
| 从藏书看MBTI | <img src="logos/mbti_tester.png" alt="从藏书看MBTI" width="48"> | 统计书库中的分类与标签，趣味推测你的 MBTI 类型 | 28.8 KiB |
| PDF瘦身(PRO) | <img src="logos/minify_pdf_pro.png" alt="PDF瘦身(PRO)" width="48"> | 从书库选书或上传 PDF，逐页预览处理效果，支持灰度/黑白、缩放、模糊、加粗、无损编码等参数；可将更小的结果直接写回书库 | 64.5 KiB |
| 小说下载入库 | <img src="logos/novel_dl.png" alt="小说下载入库" width="48"> | 多源小说搜索下载并导出 EPUB/TXT 入库（go-novel-dl 引擎，默认从国内 GitHub 镜像按需下载） | 47.5 KiB |
| 小说排版整理 | <img src="logos/novel_format.png" alt="小说排版整理" width="48"> | 批量把 TXT 小说按段落/章节重新排版并覆盖回书库，可选追加「精校」标签 | 70.8 KiB |
| 标签清理 | <img src="logos/tags_cleaner.png" alt="标签清理" width="48"> | 使用基础规则清理书库中无效的标签，包括广告名称、工具名称、网址等标签 | 31.9 KiB |
