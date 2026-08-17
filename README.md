# Streamlit 外壳 App

一个极简的 Android WebView 外壳，用于在手机上全屏浏览电脑端运行的 Streamlit 应用。

## 功能

- 内置 WebView 全屏加载 Streamlit 页面
- 设置页填写 Streamlit 服务地址（局域网 / 内网穿透公网地址）
- SharedPreferences 持久化保存配置
- 返回键支持网页回退

## 技术栈

- Kotlin + Jetpack (AppCompat)
- Android WebView
- SharedPreferences
- Gradle 8.7 + AGP 8.5.2

## 项目结构

```
├── .github/workflows/build.yml    # GitHub Actions 自动构建 APK
├── app/src/main/
│   ├── AndroidManifest.xml
│   ├── java/com/streamlitwrapper/
│   │   ├── Constants.kt
│   │   ├── MainActivity.kt
│   │   └── SettingsActivity.kt
│   └── res/
│       ├── layout/
│       │   ├── activity_main.xml
│       │   └── activity_settings.xml
│       └── values/strings.xml
├── build.gradle
├── app/build.gradle
└── settings.gradle
```

## 使用方法

1. 电脑端启动 Streamlit：`streamlit run your_app.py --server.address 0.0.0.0`
2. 手机与电脑在同一局域网，打开 App
3. 点击右下角设置按钮，填写地址，例如 `http://192.168.1.100:8501`
4. 保存后自动加载页面

## 构建

### 本地构建

```bash
./gradlew assembleDebug
# APK 输出：app/build/outputs/apk/debug/app-debug.apk
```

### GitHub Actions 自动构建

推送到 GitHub 后，Actions 会自动构建 debug APK，可在 Actions 页面的 Artifacts 中下载。
