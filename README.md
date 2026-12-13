# 省心比价

一个面向猫粮、狗粮、猫砂等消耗品的**规格化比价记录工具**。记录每次购买的价格与净含量，自动折算为统一单价（元/kg、元/L、元/件），帮助判断这次购买是否“实惠”。

## 功能

- 商品管理：新增、改名、删除商品，上传/更换商品图片
- 购买记录：记录日期、总价、件数、每件净含量、平台/店铺、备注
- 多单位：`kg`、`斤`、`g`、`L`、`ml`、按件；1 斤自动按 500g 折算
- 规格化比价：不同包装规格统一折算为元/kg（液体为元/L）
- 比价结论：与历史加权均价比较，标记「超实惠 / 挺划算 / 正常价位 / 偏贵」
- 商品详情：历史最低、平均单价、单价折线图、累计节省估算
- 记录可修改、删除，修改后自动重算统计
- 本地数据存储，支持 JSON 导出/导入备份

## 技术栈

- 原生 Android WebView 壳（Java，minSdk 29 / Android 10，targetSdk 34）
- 单文件 Web 前端：原生 HTML + CSS + JavaScript，无第三方前端依赖
- `localStorage` 持久化数据，商品图片压缩后以 data URL 存储
- 原生桥接：导出备份写入系统「下载/省心比价」目录
- Gradle 8.10.2 + Android Gradle Plugin 8.7.3

## 目录结构

```text
.
├── app/
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── assets/index.html          # 完整页面源码（CSS/JS 均内联）
│       ├── java/com/shengxin/bijia/
│       │   └── MainActivity.java      # WebView、文件选择、导出备份桥接
│       └── res/
│           ├── mipmap-xxxhdpi/ic_launcher.png
│           └── values/strings.xml
├── gradle/wrapper/                    # Gradle Wrapper
├── build.gradle
├── settings.gradle
├── gradle.properties
├── gradlew
├── gradlew.bat
├── .gitignore
└── README.md
```

## 本地构建

### 环境要求

- JDK 17 或更高
- Android SDK Platform 34
- Android SDK Build-Tools 34.0.0
- 项目已包含 Gradle Wrapper，无需单独安装 Gradle

在 `local.properties` 中配置 SDK 路径（此文件已被 `.gitignore` 忽略）：

```properties
sdk.dir=/你的路径/Android/Sdk
```

### 构建 Debug APK

macOS / Linux：

```bash
./gradlew assembleDebug
```

Windows：

```powershell
.\gradlew.bat assembleDebug
```

产物路径：

```text
app/build/outputs/apk/debug/app-debug.apk
```

Debug APK 使用调试签名，可直接安装到手机，**不能用于应用商店上架**。正式发布前请在 `app/build.gradle` 配置 `signingConfigs`，改用正式签名，并生成 release 包。

## 页面与数据说明

- 页面源码只有一份：`app/src/main/assets/index.html`，修改后重新构建即可。
- 数据保存在 WebView 的 `localStorage` 中，**卸载 App 或清除应用数据会丢失**。
- 设置页支持导出 JSON 备份，APK 内导出位置为「下载/省心比价」。
- 商品图片会压缩到最长边 480px 并转为 JPEG 后保存；本地存储空间有限，建议图片不要过多。
- 单位类别不同的记录不会混在一起比价：kg/g/斤归为固体（元/kg），L/ml 归为液体（元/L），按件记录单独比较。

## 版本

- versionName：2.2
- versionCode：2
- applicationId：`com.shengxin.bijia`
