---
title: 鸿蒙系统Qt应用开发
date: 2026-12-21T08:47:07+08:00
lastmod: 2026-12-24T08:43:20+08:00
draft: false
description: Qt 接入鸿蒙系统完整记录
tags: ["Qt", "鸿蒙"]
keywords: ["Qt", "鸿蒙"]
categories: ["Qt"]
---

## 前言

本文记录在 **Windows 开发主机** 上搭建 Qt for HarmonyOS 开发环境，并将 Qt 5.15.16 应用部署到 HarmonyOS 模拟器的完整过程。

主要内容包括：

- Qt 5.15.16 HarmonyOS 快照源码下载
- Windows 下配置 Qt Creator、Clang、Make 工具和 SDK
- 交叉编译 Qt 库
- 配置 Qt Creator
- 创建 HarmonyOS 工程

最终在 x86_64 HarmonyOS 模拟器上运行成功，自定义 Qt 应用。

---

## 1. Qt版本与开发环境

使用的 Qt 快照地址：`https://download.qt.io/snapshots/qt/qt-for-harmonyos/5.15.16/`

下载的源码包：**qt-harmonyos-src-5.15.16-20260930.zip**

开发环境为：

- Qt Creator；
- DevEco Studio；
- HarmonyOS SDK 与 Native 工具链；
- x86_64 HarmonyOS 模拟器；

Qt Wiki 发布页标注该版本面向 HarmonyOS API 20+，但具体兼容性仍应以实际 SDK、系统镜像和设备为准。

## 2. Windows 下的交叉编译准备

### 2.1 安装基础工具

提前安装好以下工具：

- DevEco Studio
- [Strawberry Perl for Windows](https://strawberryperl.com)
- [MingW 工具链](https://github.com/mstorsjo/llvm-mingw/releases)
- Python

其中 DevEco Studio 包含了HarmonyOS SDK，如果没有，请通过SDK管理器下载。

### 2.2 解压源码

将下载的Qt源码解压到较短、无中文、无空格的路径，例如：`D:\harmonyos\qt-harmonyos-src-5.15.16`

注意：MingW 工具链和 HarmonyOS SDK 路径也不要有中文或空格，例如：`D:\harmonyos\mingw64`

### 2.3 配置编译环境

``` cmd
:: 设置Qt版本
SET QT_VERSION=5.15.16

SET OHOS_ARCH=x86_64
:: SET OHOS_ARCH=arm64-v8a
```

本次使用的是 `x86_64` 模拟器，因此目标 ABI 为：`x86_64`

如果部署到 ARM 真机，需要单独再构建：`arm64-v8a`

配置 OHOS-SDK

``` cmd
:: set NATIVE_OHOS_SDK
SET NATIVE_OHOS_SDK=D:/openharmony/native

:: set OHOS_SDK_SYSROOT
SET OHOS_SDK_SYSROOT=%NATIVE_OHOS_SDK%/sysroot

:: set LLVM_INSTALL_DIR
SET LLVM_INSTALL_DIR=%NATIVE_OHOS_SDK%/llvm
```

设置Qt路径

``` cmd
:: 设置Qt文件夹路径
SET QT_PATH=D:/harmonyos
:: 设置Qt源代码目录
SET SRC_QT=%QT_PATH%/qt-harmonyos-src-%QT_VERSION%
:: 设置安装文件夹目录
SET INSTALL_DIR=%QT_PATH%/%QT_VERSION%-%OHOS_ARCH%
:: 设置build文件夹目录
SET BUILD_DIR=%QT_PATH%/%QT_VERSION%/build-%OHOS_ARCH%
```

设置PATH环境变量

``` cmd
:: 把Perl和MingW工具链的路径添加到PATH
SET PATH=D:/Strawberry/perl/bin;%QT_PATH%/mingw64/bin;%QT_PATH%/mingw64/libexec/gcc/x86_64-w64-mingw32/13.2.0;C:/Program Files/Python314;%PATH%
:: 补充设置qtbase\bin和gnuwin32\bin
SET PATH=%SRC_QT%\qtbase\bin;%SRC_QT%\gnuwin32\bin;%PATH%
```

编译前配置

``` cmd
:: set QT_SKIPS
SET QT_SKIPS=-skip doc -skip qtactiveqt -skip qtandroidextras -skip qtcanvas3d
-skip qtdoc -skip qtfeedback -skip qtgamepad -skip qtlocation -skip qtmacextras
-skip qtnetworkauth -skip qtpim -skip qtpurchasing -skip qtqa -skip qtremoteobjects
-skip qtrepotools -skip qtscript -skip qtsystems -skip qttools -skip qtwayland
-skip qtwebchannel -skip qtwebengine -skip qtwebglplugin -skip qtwinextras
-skip qtx11extras -skip qtopcua -skip qtknx -skip qtconnectivity -skip coap
```

``` cmd
:: 根据需要进行全新构建（删除旧的build文件夹目录）
rmdir /s /q "%BUILD_DIR%"
:: 创建并进入构建目录：
mkdir "%BUILD_DIR%" && cd /d "%BUILD_DIR%"
```

``` cmd
:: configure
call %SRC_QT%\configure.bat
-v -xplatform ohos-clang
-device-option CROSS_COMPILE=%LLVM_INSTALL_DIR%\bin
-prefix /data/storage/el1/bundle/libs/x86_64
-extprefix %INSTALL_DIR%
-opensource -confirm-license -release
-no-use-gold-linker -no-gcc-sysroot
 %QT_SKIPS% -no-dbus -nomake tests -nomake examples
 -c++std c++14
 -ohos-arch %OHOS_ARCH%
 QMAKE_CXXFLAGS+=-Wno-error
 QMAKE_CFLAGS+=-Wno-error
```

其中`-prefix`为`/data/storage/el1/bundle/libs/x86_64`，如果需要为arm64架构编译，就修改为`/data/storage/el1/bundle/libs/arm64`。

## 3 编译安装

``` cmd
mingw32-make -j8
mingw32-make install
```

编译完成后，应该可以在`INSTALL_DIR`（例如：D:/harmonyos/5.15.16-x86_64）看到如下文件目录：

``` {title="INSTALL_DIR"}
5.15.16-x86_64/
├── bin/
├── doc/
├── include/
├── lib/
├── mkspecs/
├── plugins/
└── qml
```

Qt 编译完成后，至少确认以下产物存在：

```
lib/libQt5Core.so
lib/libQt5Gui.so
lib/libQt5Widgets.so
```
以及 HarmonyOS 平台插件：`plugins/platforms/libqohos.so`

使用 SDK 自带的 `llvm-readelf` 检查架构：

``` shell
llvm-readelf -h libqohos.so
```

x86_64 应显示：

**Machine: Advanced Micro Devices X86-64**

ARM64 应显示：

**Machine: AArch64**

## 4. 配置 Qt Creator

在 Qt Creator 中添加构建套件Kit：

1. 编译器 → 添加 → Custom
   - 名称：*OHOS-Clang*（示例）
   - **C compiler path**：`%{NATIVE_OHOS_SDK}\llvm\bin\clang.exe`
   - **C++ compiler path**：`%{NATIVE_OHOS_SDK}\llvm\bin\clang++.exe`
   - **Make path**：`D:\Strawberry\c\bin\mingw32-make.exe`
   - **ABI**：`x86-linux-generic-elf-64bit`/`arm-linux-generic-elf-64bit`
   - **Error parser**：`Clang`

2. 调试器 → 添加
   - **名称**：*OHOS LLDB*
   - **路径**：`%{NATIVE_OHOS_SDK}\llvm\bin\lldb.exe`

3. Qt 版本 → 添加
   - **名称**：*Qt %{Qt:Version} (OHOS x86_64)*
   - **qmake path**: `%{INSTALL_DIR}/bin/qmake.exe`

4. 构建套件(Kit) → 添加
   - **名称**：*OHOS Qt %{Qt:Version} x86_64*
   - **编译器**：*OHOS-Clang*
   - **调试器**：*OHOS LLDB*
   - **Qt 版本**：*Qt %{Qt:Version} (OHOS x86_64)*
   - **Sysroot**：`%{NATIVE_OHOS_SDK}\sysroot`
   - **Mkspec**：*ohos-clang*
   - **CMake Tool**：*System CMake*
   - **Edit Build Environment**：`NATIVE_OHOS_SDK=%{NATIVE_OHOS_SDK}`

- `qmake` 指向 HarmonyOS 交叉编译版本；
- `Clang` 指向 SDK 中的交叉编译器；
- `sysroot` 指向对应目标 ABI 的 SDK 环境；

## 5. 编译 Qt 应用库

鸿蒙 Qt 应用工程生成的是共享库`.so`，而不是 Windows 下的 `.exe`。

使用 Qt Creator 创建 Qt Widgets Application，选择构建套件 *OHOS Qt 5.15.16 x86_64*，构建。

查看构建目录，应该生成有`libyour_app.so`。

### 使用 HarmonyOS 控件样式

> [!NOTE] HarmonyOS 控件样式
> 此步骤不是必需的，如果想要Qt控件样式和原生鸿蒙控件样式类似，可以这样做。

在`QApplication`之前设置环境变量`QT_STYLE_OVERRIDE=qohosstyle`，在后续步骤将`plugins/styles/libqohosstyle.so`复制到 HarmonyOS 工程的相应目录。

``` cpp {title="main.cpp", hl_lines=3}
int main(int argc, char *argv[])
{
    qputenv("QT_STYLE_OVERRIDE", "qohosstyle");

    QApplication a(argc, argv);
    MainWindow w;
    w.show();
    return QApplication::exec();
}
```

## 6. 创建 HarmonyOS 工程

使用Qt源码自带的模板工程，创建HarmonyOS工程：

``` cmd
openharmonydeployqt.exe
--template-dir %SRC_QT%\qtbase\src\harmonyos\templates
--sdk-dir %NATIVE_OHOS_SDK%
--output-dir C:\Users\user\DevEcoStudioProjects\QtApp1
--library D:\your_app\build\OHOS_Qt_5_15_16_x86_64_Release\libyour_app.so
```

- `--template-dir`: 模板工程路径
- `--sdk-dir`: SDK路径
- `--output-dir`: 输出工程路径
- `--library`: 编译生成的so路径

打开生成的工程目录，将编译生成的动态库和依赖库复制到`entry/libs/<ohos-arch>`目录，例如：

```
entry/libs/x86_64/
├── libyour_app.so
├── libGLv4.so
├── libQt5Core.so
├── libQt5Gui.so
├── libQt5Widgets.so
├── libqohos.so
├── libc++_shared.so
└── styles/
    └── libqohosstyle.so
```

不能把 `arm64-v8a` 库放进 `x86_64` 目录，也不能混用 32 位和 64 位产物。

可以使用 `llvm-readelf` 检查应用库的动态依赖：

``` shell
llvm-readelf -d libyour_app.so
```

重点查看**NEEDED**：

确认 Qt、C++ 运行时和其他第三方依赖是否都复制到`entry/libs/<ohos-arch>`。

使用DevEco Studio打开工程目录：

修改`entry/src/main/ets/common/QtAppConstants.ets`，将`APP_LIBRARY_NAME = libwidgettest.so`，修改为应用的动态库名字，例如：

``` ts {title="QtAppConstants.ets", hl_lines=[1]}
export const APP_LIBRARY_NAME = 'libyour_app.so';
export const LOG_DOMAIN = 0x0000;
export const LOG_TAG = 'ohosQtTemplate';
```

修改`build-profile.json5`，修改SdkVersion，例如：

``` json {title="build-profile.json5", hl_lines=["8-9"]}
{
  "app": {
    "signingConfigs": [],
    "products": [
      {
        "name": "default",
        "signingConfig": "default",
        "compatibleSdkVersion": "6.0.0(20)",
        "targetSdkVersion": "26.0.1",
        "runtimeOS": "HarmonyOS",
      }
    ],
    // ...
  }
}
```

## 7. 构建并运行应用程序

在 DevEco Studio 中启动 x86_64 HarmonyOS 模拟器。使用 DevEco Studio 中构建 HAP(s)，并在选择模拟器中运行。

此时，应该可以在模拟器中看到Qt应用窗口。


## 8. 开发环境中的实用命令

使用 `%NATIVE_OHOS_SDK%/toolchains`中的`hdc`可访问模拟器终端。

检查设备连接：

``` shell
hdc list targets
```

进入设备终端：

``` shell
hdc shell
```

复制文件到设备：

``` shell
hdc file send xxx /data/local/tmp/
hdc file recv /data/local/tmp/xxx ./
```

查看 API 版本：

``` shell
hdc shell param get const.ohos.apiversion
```

实时查看日志：

``` shell
hilog -D <domain> -T <tag>
```

## 参考链接

- [Qt for OpenHarmony/zh - Qt Wiki](https://wiki.qt.io/Qt_for_OpenHarmony/zh)
- [HarmonyOS 鸿蒙PC端 Qt 应用开发：第三方 Qt 开源软件移植指南_harmonyos_特立独行的猫a-Harmony PC 开发者社区](https://harmonypc.csdn.net/69d8fdb654b52172bc6892a9.html)
