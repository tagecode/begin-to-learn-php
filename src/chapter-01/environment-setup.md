# 环境搭建

要开始学习PHP编程，首先需要搭建一个合适的开发环境。本章将详细介绍如何在不同操作系统上安装和配置PHP开发环境。

## 开发环境概述

PHP开发环境通常包含以下几个组件：

### 1. PHP解释器
- 负责执行PHP代码
- 可以独立运行，也可以集成在Web服务器中

### 2. Web服务器
- 处理HTTP请求
- 将PHP代码的执行结果返回给浏览器
- 常用选择：Apache、Nginx

### 3. 数据库（可选）
- 存储和管理数据
- 常用选择：MySQL、MariaDB、SQLite

### 4. 开发工具
- 代码编辑器或IDE
- 调试工具
- 版本控制系统

## 安装方式选择

### 方式一：集成环境包（推荐初学者）

集成环境包将所有必需的组件打包在一起，一键安装，配置简单。

#### 1. XAMPP（跨平台）
- **适用系统**：Windows、macOS、Linux
- **包含组件**：Apache、MySQL、PHP、Perl
- **优点**：完全免费，功能完整，易于使用
- **下载地址**：https://www.apachefriends.org/zh_cn/download.html

#### 2. WampServer（仅Windows）
- **适用系统**：Windows
- **包含组件**：Apache、MySQL、PHP
- **优点**：中文界面，专为Windows优化
- **下载地址**：https://www.wampserver.com/

#### 3. MAMP（仅macOS）
- **适用系统**：macOS
- **包含组件**：Apache、MySQL、PHP
- **优点**：界面友好，适合Mac用户
- **下载地址**：https://www.mamp.info/

#### 4. LNMP/LAMP一键安装包（Linux）
- **适用系统**：Linux
- **优点**：自动化安装和配置
- **常用脚本**：宝塔面板、OneinStack

### 方式二：手动安装（推荐有一定基础的学习者）

手动安装可以更好地理解各个组件之间的关系，便于后续的定制和优化。

## 详细安装步骤

### Windows系统 - XAMPP安装

#### 步骤1：下载XAMPP
1. 访问XAMPP官网：https://www.apachefriends.org/zh_cn/download.html
2. 下载适合Windows的版本
3. 选择PHP 8.0或更高版本

#### 步骤2：安装XAMPP
```
1. 双击下载的安装包
2. 选择安装语言（建议选择中文）
3. 取消勾选不需要的组件（可保留Apache、MySQL、PHP）
4. 选择安装路径（建议使用默认路径 C:\xampp）
5. 等待安装完成
```

#### 步骤3：启动服务
1. 打开XAMPP控制面板
2. 点击Apache和MySQL的"Start"按钮
3. 确保两个服务的状态显示为绿色

#### 步骤4：测试安装
1. 打开浏览器
2. 访问 http://localhost
3. 如果看到XAMPP欢迎页面，说明安装成功

### macOS系统 - MAMP安装

#### 步骤1：下载MAMP
1. 访问MAMP官网：https://www.mamp.info/
2. 下载MAMP（免费版本即可）
3. 选择适合macOS的版本

#### 步骤2：安装MAMP
```
1. 双击下载的DMG文件
2. 将MAMP文件夹拖拽到Applications文件夹
3. 等待复制完成
```

#### 步骤3：配置MAMP
1. 打开MAMP应用程序
2. 点击"Preferences"
3. 在"Ports"标签页中设置：
   - Apache Port: 80
   - MySQL Port: 3306
4. 在"PHP"标签页中选择最新版本的PHP

#### 步骤4：启动服务
1. 点击"Start Servers"按钮
2. 等待服务启动完成
3. 浏览器会自动打开MAMP起始页

### Linux系统 - 手动安装

#### Ubuntu/Debian系统

```bash
# 更新包管理器
sudo apt update

# 安装Apache
sudo apt install apache2

# 安装PHP
sudo apt install php libapache2-mod-php

# 安装MySQL
sudo apt install mysql-server

# 安装常用的PHP扩展
sudo apt install php-mysql php-curl php-gd php-xml php-mbstring

# 重启Apache服务
sudo systemctl restart apache2
```

#### CentOS/RHEL系统

```bash
# 安装EPEL仓库
sudo yum install epel-release

# 安装Remi仓库
sudo yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm

# 启用PHP 8.0仓库
sudo yum-config-manager --enable remi-php80

# 安装Apache
sudo yum install httpd

# 安装PHP
sudo yum install php php-mysql php-gd php-xml php-mbstring

# 安装MySQL
sudo yum install mysql-server

# 启动服务
sudo systemctl start httpd
sudo systemctl start mysqld
sudo systemctl enable httpd
sudo systemctl enable mysqld
```

## 开发工具安装

### 代码编辑器

#### 1. Visual Studio Code（推荐）
- **特点**：免费、功能强大、插件丰富
- **安装步骤**：
  1. 访问 https://code.visualstudio.com/
  2. 下载适合你系统的版本
  3. 安装并启动
  4. 安装PHP相关插件：
     - PHP Intelephense
     - PHP Debug
     - PHP DocBlocker

#### 2. Sublime Text
- **特点**：轻量快速、界面简洁
- **安装插件**：
  - Package Control
  - SublimeLinter
  - SublimeLinter-php

#### 3. PhpStorm（专业IDE）
- **特点**：功能最全面、专为PHP开发设计
- **费用**：收费（学生可申请免费授权）
- **官网**：https://www.jetbrains.com/phpstorm/

### 浏览器开发工具

所有现代浏览器都内置了开发者工具：

- **Chrome/Edge**：按F12或右键选择"检查"
- **Firefox**：按F12或右键选择"检查元素"
- **Safari**：开发菜单 > 显示网页检查器

## 配置验证

### 1. 创建测试文件

在网站根目录创建一个PHP文件：

**Windows (XAMPP):** `C:\xampp\htdocs\test.php`
**macOS (MAMP):** `/Applications/MAMP/htdocs/test.php`
**Linux:** `/var/www/html/test.php`

```php
<?php
phpinfo();
?>
```

### 2. 访问测试文件

在浏览器中访问：
- http://localhost/test.php

如果看到PHP信息页面，说明环境配置成功！

### 3. 检查PHP版本

创建版本检查文件 `version.php`：

```php
<?php
echo "PHP版本: " . phpversion();
echo "<br>";
echo "PHP安装路径: " . dirname(__FILE__);
?>
```

## 常见问题解决

### 1. Apache启动失败

**问题**：点击Start按钮后，Apache服务无法启动。

**解决方案**：
1. 检查端口80是否被占用
   ```bash
   # Windows
   netstat -ano | findstr :80

   # macOS/Linux
   sudo lsof -i :80
   ```
2. 修改Apache端口：
   - 打开XAMPP控制面板
   - 点击Apache旁边的"Config"
   - 选择"httpd.conf"
   - 找到"Listen 80"，改为其他端口如"Listen 8080"

### 2. PHP代码不执行，直接显示源码

**可能原因**：
- Apache没有正确加载PHP模块
- PHP文件没有使用.php扩展名
- Apache配置问题

**解决方案**：
1. 检查Apache配置文件中是否有PHP模块配置
2. 确保文件扩展名是.php
3. 重启Apache服务

### 3. 数据库连接问题

**问题**：无法连接到MySQL数据库。

**解决方案**：
1. 检查MySQL服务是否启动
2. 验证用户名和密码是否正确
3. 检查数据库是否存在
4. 确认PHP的MySQL扩展是否安装

### 4. 权限问题（Linux/macOS）

**问题**：无法写入文件或创建目录。

**解决方案**：
```bash
# 修改网站目录权限
sudo chown -R $USER:$USER /var/www/html
sudo chmod -R 755 /var/www/html
```

## 开发环境最佳实践

### 1. 项目组织
```
htdocs/
├── project1/
├── project2/
├── common/
└── sandbox/          # 测试目录
```

### 2. 虚拟主机配置
为不同项目配置不同的域名，便于管理。

### 3. 错误显示设置
在开发环境中启用所有错误显示：

```php
<?php
ini_set('display_errors', 1);
ini_set('display_startup_errors', 1);
error_reporting(E_ALL);
?>
```

### 4. 版本控制
使用Git管理代码版本：

```bash
# 初始化Git仓库
git init

# 创建.gitignore文件
echo "vendor/
node_modules/
*.log
.DS_Store" > .gitignore
```

## 下一步

环境搭建完成后，你已经准备好开始学习PHP编程了！下一章我们将编写第一个PHP程序，学习PHP的基本语法。

记住：
- 遇到问题不要气馁，这是学习过程中的正常现象
- 充分利用搜索引擎和开发者社区
- 多练习，多动手，熟能生巧

---

## 小结

本章我们学习了：
- PHP开发环境的组成
- 不同平台的安装方法
- 开发工具的选择和配置
- 常见问题的解决方案
- 开发环境的最佳实践

现在你的PHP开发环境已经准备就绪，让我们开始编写代码吧！
