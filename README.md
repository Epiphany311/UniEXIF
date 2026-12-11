# UniEXIF

安卓本地元数据预设批量写入工具。导入一套参数预设，之后每次选照片 / 视频都按这套预设批量套用，默认覆盖原片；原图不可写时另存到相册。

- 包名：`com.uniexif.editor`
- 版本：1.1.0（versionCode 10100）
- minSdk 26 / targetSdk 34
- 技术栈：Java 11 + Android View 层 + XML，零第三方依赖；照片 EXIF 走框架 `android.media.ExifInterface`，视频按 ISO 14496 box 结构直接改写容器元数据；预设持久化用 SharedPreferences + org.json

## 功能

### 预设页（主页内）
- 新建 / 编辑 / 复制 / 删除预设
- 预设字段：名称、Make、Model、焦段 mm、光圈 f/、ISO、快门、镜头厂商、镜头型号、拍摄时间策略
- 时间策略：保留原时间 / 改为导出当前时间 / 固定时间（`yyyy:MM:dd HH:mm:ss`）
- 预设可导出为 JSON 文件备份；导入入口已改为直接打开相册选照片提取参数
- 从相册选一张照片，读取其机型/镜头/焦段/光圈/ISO/快门/拍摄时间，自动生成一条预设（时间策略置为固定时间）

### 套用页
- 选择当前生效预设（点击预设条切换）
- 系统 Photo Picker / 相册 / SAF 多选，照片支持 JPEG、PNG、WebP，视频支持 MP4、MOV、3GP；列表展示缩略图与现有元数据摘要，可单张移除
- 批量导出：照片按原格式写入 EXIF，视频改写容器元数据；优先回写覆盖原 URI；只读 / 不可写时回退另存——照片到 `Pictures/UniEXIF/`，视频到 `Movies/UniEXIF/`，写入后补齐时间 / 大小元数据、解除待处理标记并触发媒体扫描，确保进入相册
- 结果统计成功 / 失败张数

### 留言板
- 云端留言板：读写私有 Gitee 仓库 `hypersim-board/uniexif-board` 的 `data/board.json`；匿名发言、按时间倒序展示；网络失败回退本地兜底留言

### 推荐
- 内置开源项目卡片（UniEXIF / UniSIM / LSPosed），样式对齐 UniSIM 推荐列表

### 设置页（底部导航）
- 版本号、诊断日志导出、上传诊断日志到云端、清空全部预设
- 底栏为 UniSIM 同款悬浮胶囊样式：主页 / 留言板 / 推荐 / 设置四个槽位，选中项浅蓝衬底 + 强调蓝图标文字

## 云端后端（Gitee）

- 私有仓库 `hypersim-board/uniexif-board`，分支 `master`，由 `tools/gitee_cloud.py` 初始化骨架。
- `data/board.json` 留言板；`data/stats.json` 运行统计（匿名标识 / 版本 / 机型 / 当日活跃）；`data/logs.json` 诊断日志。
- 协议：Gitee Contents API v5，读 `GET` 取 `sha`，改完 `PUT` 回写；文件不存在时 `POST` 创建。
- 隐私：统计只记匿名 UUID + 版本 + 机型，不读通讯录/短信；日志只含崩溃栈与设备型号。
- 安全边界：私人令牌随客户端分发，反编译可提取；仓库保持私有，发现被刷可在 Gitee 吊销并重建令牌后重新出包。

## 写入的标准标签

### 照片（EXIF）
`Make`、`Model`、`LensMake`、`LensModel`、`FocalLength`、`FNumber`、`ISOSpeedRatings`、`ExposureTime`、`DateTimeOriginal`、`DateTime`。

- 留空的字段跳过不写。
- 数值自动转 EXIF 有理数（如 `1.8` → `180/100`）；快门写成 `1/230` 形式原样保留。
- 私有徕卡/小米厂商标签（MakerNote 内私有字段）不在标准写入范围，本版本不处理。

### 视频（MP4/MOV 容器）
- 机型：ilst `©mod`（品牌并入机型字符串）；日期：ilst `©day`；创建时间：`mvhd` creation time。
- 仅改容器层元数据，样本表（stbl）与轨道信息原样保留；光圈、快门、ISO、焦段不在视频写入范围。
- 编码 H.264 / HEVC 走同一容器路径；MKV / 3G2 等其他容器另案评估。

## 诊断

- 预设页底部「诊断日志」可导出本地产出的崩溃栈（filesDir/crash.log）。
- 编辑页 onCreate 包裹了异常捕获，启动出错会弹窗直接展示堆栈，不再静默退出。

## 边界与限制

- 照片选取支持 JPEG、PNG、WebP（HEIC/HEIF 框架只读不写，不在可写范围）；PNG/WebP 的 EXIF 写入受格式本身限制，框架不支持的字段会跳过并计入失败张数。
- 视频支持 MP4、MOV、3GP；部分下载视频容器结构非标时可能写入失败并计入失败张数。
- 输出走 MediaStore 公共目录，不在应用私有目录留存成品。
- 不申请相册全量读取权限；媒体通过系统文件选择器授权读取。

## 编译链

`sh build.sh`：aapt2 compile → aapt2 link（生成 R.java）→ ECJ 11 → d8(min-api 26) → zipalign → apksigner（debug.keystore）。

工具链复用 `../port_work/sdk/`：android-stub.jar（由 API34 android.jar 裁剪掉重复 java/javax 包）、ecj.jar、d8、aapt2、zipalign、apksigner。

## 界面取向

- 配色与 UniSIM 一致：画布 `#EEF1F7`、表面 `#FFFFFF`、墨色 `#16202E`、次要 `#5A6675`、强调蓝 `#2B57C9`、浅蓝衬底 `#DFE8FA`、线 `#DCE2EC`。
- 编辑页界面在 Java 代码里直接构建，不走 XML inflation。
- 启动图标为蓝底橙日白山插画（自适应前景引用 drawable 位图 + 各密度 PNG，避免 mipmap 自引用循环）。
- 底栏复刻 UniSIM 悬浮胶囊：62dp 高、31dp 圆角、半透明表面；52dp 选中指示块随槽位 240ms 滑动；页面切换带淡入 + 上移平移动画。
