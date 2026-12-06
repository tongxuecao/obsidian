
# StarUML v7.x 最新版安装与破解全流程指南（含 Node.js 镜像源配置）

在旧版 StarUML 中，很多教程都推荐通过修改 `app-context.js` 或 `license-manager.js` 来完成破解。但在 **StarUML v6.x / v7.x** 等新版本中，官方进行了代码重构，原有的修改路径已失效。

本文记录了从环境准备（Node.js / 阿里云镜像）到破解最新的 StarUML（如 v7.1.0）的完整流程。

---

## 🛠️ 一、 环境准备

破解 Electron 渲染包（`.asar`）需要用到 Node.js 和包管理工具 `@electron/asar`。

### 1. 安装 Node.js
前往 [Node.js 官网](https://nodejs.org/) 下载并安装 LTS 版本。安装完成后打开终端检查：

```bash
npm -v
```

![image-20260803222852305](C:\Users\caolonghao\AppData\Roaming\Typora\typora-user-images\image-20260803222852305.png)

### 2. 配置阿里云镜像源（提高下载速度）

由于国内网络环境原因，建议将 npm 镜像源切换至阿里云：

```
npm config set registry [https://registry.npmmirror.com](https://registry.npmmirror.com)
```

**验证配置是否成功：**

```
npm config get registry
# 若输出 [https://registry.npmmirror.com/](https://registry.npmmirror.com/) 即为成功
```

### 3.下载starUML

在starUML官网[StarUML](https://staruml.io/download)下载安装包安装，双击安装到电脑上，默认路径`C:\Program Files\StarUML`



<img src="C:\Users\caolonghao\AppData\Roaming\Typora\typora-user-images\image-20260803222644461.png" alt="image-20260803222644461" style="zoom: 33%;" />

### 4. 全局安装 asar 解包工具

> ⚠️ **注意**：旧版包 `asar` 已被官方废弃，请统一安装官方推荐的新版包 `@electron/asar`。

```
npm install -g @electron/asar
```

**验证安装：**

```
asar --version
```

## 📂 二、 解包与破解步骤

### 1. 以管理员身份运行终端

由于 StarUML 安装在系统盘（如 `C:\Program Files`），直接修改会因权限不足报 `EPERM` 错误，因此**必须使用管理员权限**。

- 按下 `Win` 键，搜索 **PowerShell**。
- 鼠标右键点击并选择 **“以管理员身份运行”**。

### 2. 进入 StarUML 资源目录并解包

在管理员终端中切换到软件资源目录：

```powershell
cd "C:\Program Files\StarUML\resources"
```

执行解包命令：

```powershell
asar extract app.asar app
```

执行完毕后，当前目录下会生成一个名为 `app` 的文件夹。

## ✏️ 三、 修改破解核心代码

在新版 StarUML 中，授权校验逻辑位于 `license-store.js` 文件中。

1. 打开路径：`C:\Program Files\StarUML\resources\app\src\engine\license-store.js`（建议使用 VS Code、Notepad++ 或记事本打开）。
2. 在文件中搜索 `validate()` 函数和 `getLicenseStatus()` 函数。(ctrl+F快捷搜索键)
3. 将对应的代码逻辑修改为以下伪造成功的硬编码：

```JavaScript
  // 修改后的 validate 方法：强制返回校验成功
  async validate() {
    this.licenseStatus = 1; 
    return {
      licenseKey: "Registered User",
      licenseType: "PRO",
      quantity: 1,
      licensees: ["Registered User"]
    };
  }

  // 修改后的 getLicenseStatus 方法：始终返回激活状态 (1)
  getLicenseStatus() {
    return 1; 
  }
```

**保存**并关闭文件。

## 📦 四、 重新打包与测试

### 1. 关闭 StarUML 进程

为防止打包时文件被占用导致终端挂起/冻结，请先按 `Ctrl + Shift + Esc` 打开任务管理器，**彻底结束 StarUML 进程**。

### 2. 重新打包 .asar 文件

回到管理员终端，执行打包命令：

```
asar pack app app.asar
```

### 3. 清理解压的临时文件夹（必须）

为了确保 StarUML 优先读取打包后的 `app.asar`，需要把之前解压出来的 `app` 文件夹删掉：

```
Remove-Item -Recurse -Force app
```

## 🎉 五、 验证激活结果

打开 StarUML，点击顶部菜单 **Help -> About StarUML**：

- 未注册的 `UNREGISTERED` 或 `Evaluation Version` 标志消失。
- 软件右上角无任何未激活警告提示，可无限制导出和使用所有图表功能。

破解成功！