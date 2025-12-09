# 包含文件

## 概述

包含文件是PHP中实现代码重用和模块化编程的重要机制。通过包含文件，我们可以将功能相关的代码组织到单独的文件中，然后在需要的时候将其引入到当前脚本中。PHP提供了四种主要的包含语句：

- `include` - 包含并运行指定文件
- `require` - 包含并运行指定文件（失败时产生致命错误）
- `include_once` - 包含并运行指定文件（只包含一次）
- `require_once` - 包含并运行指定文件（只包含一次，失败时产生致命错误）

## include 语句

### 基本语法

```php
include 'filename.php';
include $filename;
include ('filename.php');
```

### 语法说明

- **功能**：包含并运行指定文件
- **错误处理**：如果文件不存在或包含失败，会产生警告（Warning），但脚本会继续执行
- **返回值**：成功时返回1，失败时返回false
- **适用场景**：包含非关键文件，如模板、可选配置等

### 基础示例

```php
<?php
// 基础 include 示例
echo "=== 基础 include 示例 ===<br>";

// 创建配置文件内容（模拟）
$configContent = '<?php
$site_name = "我的网站";
$site_url = "https://example.com";
$admin_email = "admin@example.com";
echo "配置文件已加载<br>";
';

// 将配置内容写入临时文件
file_put_contents('config.php', $configContent);

// 包含配置文件
include 'config.php';

echo "网站名称: $site_name<br>";
echo "网站地址: $site_url<br>";
echo "管理员邮箱: $admin_email<br>";

// 包含不存在的文件
echo "<br>=== 包含不存在的文件 ===<br>";
@include 'nonexistent.php'; // 使用 @ 抑制警告
echo "脚本继续执行<br>";

// 使用变量包含文件
echo "<br>=== 使用变量包含文件 ===<br>";
$filename = 'config.php';
include $filename;
echo "通过变量包含成功，网站名称: $site_name<br>";

// 清理临时文件
unlink('config.php');
?>
```

## require 语句

### 基本语法

```php
require 'filename.php';
require $filename;
require ('filename.php');
```

### 语法说明

- **功能**：包含并运行指定文件
- **错误处理**：如果文件不存在或包含失败，会产生致命错误（Fatal Error），脚本立即停止执行
- **返回值**：成功时返回1，失败时产生致命错误
- **适用场景**：包含关键文件，如数据库连接、核心类库、重要配置等

### 基础示例

```php
<?php
// 基础 require 示例
echo "=== 基础 require 示例 ===<br>";

// 创建数据库配置文件
$dbConfigContent = '<?php
$database_config = [
    "host" => "localhost",
    "username" => "db_user",
    "password" => "db_password",
    "database" => "myapp",
    "charset" => "utf8mb4"
];

function connectDatabase() {
    global $database_config;
    echo "连接到数据库: {$database_config["host"]}<br>";
    // 实际的数据库连接代码
    return true;
}

echo "数据库配置已加载<br>";
';

file_put_contents('database.php', $dbConfigContent);

// 使用 require 包含关键配置文件
require 'database.php';

echo "数据库主机: {$database_config['host']}<br>";

// 连接数据库
if (connectDatabase()) {
    echo "数据库连接成功<br>";
}

// 清理临时文件
unlink('database.php');
?>
```

## include_once 和 require_once

### 基本语法

```php
include_once 'filename.php';
require_once 'filename.php';
```

### 语法说明

- **功能**：包含并运行指定文件，但确保文件只被包含一次
- **避免重复**：如果文件已经被包含过，不会再次包含
- **适用场景**：包含函数库、类定义、配置文件等，避免重复定义错误

### 基础示例

```php
<?php
// 基础 _once 示例
echo "=== include_once 和 require_once 示例 ===<br>";

// 创建工具函数文件
$utilsContent = '<?php
echo "工具函数文件被包含<br>";

function calculateDiscount($price, $percentage) {
    return $price * (1 - $percentage / 100);
}

function generateRandomString($length = 10) {
    $characters = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";
    $randomString = "";
    for ($i = 0; $i < $length; $i++) {
        $randomString .= $characters[rand(0, strlen($characters) - 1)];
    }
    return $randomString;
}
';

file_put_contents('utils.php', $utilsContent);

// 第一次包含
echo "第一次包含:<br>";
include_once 'utils.php';

// 使用函数
$discount = calculateDiscount(100, 20);
echo "折后价格: ¥$discount<br>";

$random = generateRandomString(8);
echo "随机字符串: $random<br>";

// 第二次尝试包含（不会再次执行）
echo "<br>第二次尝试包含:<br>";
include_once 'utils.php'; // 不会输出 "工具函数文件被包含"

echo "第二次包含结束<br>";

// require_once 示例
echo "<br>=== require_once 示例 ===<br>";

// 创建类定义文件
$classContent = '<?php
echo "用户类被包含<br>";

class User {
    private $id;
    private $name;
    private $email;

    public function __construct($id, $name, $email) {
        $this->id = $id;
        $this->name = $name;
        $this->email = $email;
        echo "用户对象创建: $name<br>";
    }

    public function getInfo() {
        return [
            "id" => $this->id,
            "name" => $this->name,
            "email" => $this->email
        ];
    }
}
';

file_put_contents('User.php', $classContent);

// 使用 require_once 包含类定义
require_once 'User.php';

// 创建用户对象
$user1 = new User(1, "张三", "zhangsan@example.com");
$user2 = new User(2, "李四", "lisi@example.com");

echo "用户1信息: " . json_encode($user1->getInfo()) . "<br>";

// 再次尝试包含（不会再次执行）
echo "<br>再次尝试包含 User.php:<br>";
require_once 'User.php'; // 不会输出 "用户类被包含"

// 创建另一个用户（类已经可用）
$user3 = new User(3, "王五", "wangwu@example.com");
echo "用户3信息: " . json_encode($user3->getInfo()) . "<br>";

// 清理临时文件
unlink('utils.php');
unlink('User.php');
?>
```

## 实际应用示例

### 1. 模块化网站结构

```php
<?php
// 模块化网站结构示例
echo "=== 模块化网站结构 ===<br>";

// 创建配置文件
$configContent = '<?php
// 网站配置
define("SITE_NAME", "我的PHP网站");
define("SITE_URL", "https://example.com");
define("ADMIN_EMAIL", "admin@example.com");
define("DEBUG_MODE", true);

// 数据库配置
define("DB_HOST", "localhost");
define("DB_NAME", "myapp");
define("DB_USER", "root");
define("DB_PASS", "");

echo "配置文件加载完成<br>";
';

file_put_contents('config.php', $configContent);

// 创建头部文件
$headerContent = '<?php
echo "<!DOCTYPE html>
<html lang=\"zh-CN\">
<head>
    <meta charset=\"UTF-8\">
    <meta name=\"viewport\" content=\"width=device-width, initial-scale=1.0\">
    <title>{$page_title} - " . SITE_NAME . "</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 20px; }
        .header { background: #333; color: white; padding: 1rem; }
        .nav { background: #f4f4f4; padding: 0.5rem; }
        .nav a { margin-right: 1rem; text-decoration: none; }
        .content { margin: 2rem 0; }
        .footer { background: #333; color: white; padding: 1rem; text-align: center; }
    </style>
</head>
<body>
    <div class=\"header\">
        <h1>" . SITE_NAME . "</h1>
    </div>
    <div class=\"nav\">
        <a href=\"" . SITE_URL . "\">首页</a>
        <a href=\"" . SITE_URL . "/about\">关于我们</a>
        <a href=\"" . SITE_URL . "/contact\">联系我们</a>
    </div>
    <div class=\"content\">";
';

file_put_contents('header.php', $headerContent);

// 创建底部文件
$footerContent = '<?php
echo "    </div>
    <div class=\"footer\">
        <p>&copy; " . date("Y") . " " . SITE_NAME . ". 保留所有权利。</p>
        <p>联系我们: " . ADMIN_EMAIL . "</p>";
        if (DEBUG_MODE) {
            echo "<p>调试信息: 页面生成时间 " . date("Y-m-d H:i:s") . "</p>";
        }
        echo "    </div>
</body>
</html>";
';

file_put_contents('footer.php', $footerContent);

// 创建函数库文件
$functionsContent = '<?php
// 工具函数

function formatMoney($amount, $currency = "¥") {
    return $currency . number_format($amount, 2);
}

function formatDate($date, $format = "Y-m-d") {
    return date($format, strtotime($date));
}

function truncateText($text, $length = 100, $suffix = "...") {
    if (strlen($text) <= $length) {
        return $text;
    }
    return substr($text, 0, $length) . $suffix;
}

function isValidEmail($email) {
    return filter_var($email, FILTER_VALIDATE_EMAIL) !== false;
}

function generateSlug($text) {
    $text = strtolower($text);
    $text = preg_replace("/[^a-z0-9]/", "-", $text);
    $text = preg_replace("/-+/", "-", $text);
    return trim($text, "-");
}

echo "函数库加载完成<br>";
';

file_put_contents('functions.php', $functionsContent);

// 使用模块化结构构建页面
echo "构建页面:<br>";

// 包含必需文件
require_once 'config.php';
require_once 'functions.php';

// 设置页面变量
$page_title = "首页";

// 包含页面头部
include 'header.php';

// 页面主要内容
echo "<h2>欢迎访问" . SITE_NAME . "！</h2>";
echo "<p>这是一个使用模块化结构构建的PHP网站。</p>";

// 展示一些函数的使用
echo "<h3>功能演示:</h3>";
echo "<ul>";
echo "<li>格式化金额: " . formatMoney(1234.56) . "</li>";
echo "<li>格式化日期: " . formatDate(date("Y-m-d")) . "</li>";
echo "<li>文本截取: " . truncateText("这是一个很长的文本，需要被截取显示", 20) . "</li>";
echo "<li>邮箱验证: " . (isValidEmail("test@example.com") ? "有效" : "无效") . "</li>";
echo "<li>URL友好化: " . generateSlug("Hello World PHP Programming") . "</li>";
echo "</ul>";

// 包含页面底部
include 'footer.php';

echo "<br>=== 模块化优势 ===<br>";
echo "1. 代码重用：头部、底部和函数可以在多个页面中共享<br>";
echo "2. 维护简单：修改一处，所有页面都会更新<br>";
echo "3. 结构清晰：不同功能分离到不同文件中<br>";
echo "4. 团队协作：不同开发者可以负责不同模块<br>";

// 清理临时文件
unlink('config.php');
unlink('header.php');
unlink('footer.php');
unlink('functions.php');
?>
```

### 2. 配置管理系统

```php
<?php
// 配置管理系统示例
echo "=== 配置管理系统 ===<br>";

// 创建主配置文件
$mainConfigContent = '<?php
return [
    "app" => [
        "name" => "配置管理系统",
        "version" => "2.0.0",
        "debug" => true,
        "timezone" => "Asia/Shanghai",
        "charset" => "UTF-8"
    ],
    "database" => [
        "host" => "localhost",
        "port" => 3306,
        "database" => "config_system",
        "username" => "app_user",
        "password" => "app_password",
        "charset" => "utf8mb4",
        "options" => [
            PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
            PDO::ATTR_EMULATE_PREPARES => false
        ]
    ],
    "cache" => [
        "driver" => "file",
        "path" => __DIR__ . "/cache",
        "prefix" => "app_",
        "ttl" => 3600
    ],
    "session" => [
        "lifetime" => 7200,
        "path" => "/",
        "domain" => "",
        "secure" => false,
        "httponly" => true
    ]
];
';

file_put_contents('config.php', $mainConfigContent);

// 创建环境配置文件
$envConfigContent = '<?php
return [
    "database" => [
        "password" => "production_password"
    ],
    "debug" => false,
    "log_level" => "error"
];
';

file_put_contents('config.env.php', $envConfigContent);

// 创建配置管理类
$configManagerContent = '<?php
class ConfigManager {
    private static $config = [];
    private static $loaded = false;

    public static function load($configFile) {
        if (!self::$loaded) {
            // 加载主配置
            if (file_exists($configFile)) {
                self::$config = include $configFile;
            } else {
                throw new Exception("配置文件不存在: $configFile");
            }

            // 加载环境特定配置
            $envFile = str_replace(".php", ".env.php", $configFile);
            if (file_exists($envFile)) {
                $envConfig = include $envFile;
                self::$config = array_merge_recursive(self::$config, $envConfig);
            }

            self::$loaded = true;
            echo "配置加载完成<br>";
        }
    }

    public static function get($key, $default = null) {
        $keys = explode(".", $key);
        $value = self::$config;

        foreach ($keys as $k) {
            if (!isset($value[$k])) {
                return $default;
            }
            $value = $value[$k];
        }

        return $value;
    }

    public static function set($key, $value) {
        $keys = explode(".", $key);
        $config = &self::$config;

        for ($i = 0; $i < count($keys) - 1; $i++) {
            if (!isset($config[$keys[$i]])) {
                $config[$keys[$i]] = [];
            }
            $config = &$config[$keys[$i]];
        }

        $config[$keys[count($keys) - 1]] = $value;
    }

    public static function all() {
        return self::$config;
    }
}

echo "配置管理器加载完成<br>";
';

file_put_contents('ConfigManager.php', $configManagerContent);

// 使用配置管理系统
require_once 'ConfigManager.php';

try {
    // 加载配置
    ConfigManager::load('config.php');

    echo "<br>=== 配置读取示例 ===<br>";
    echo "应用名称: " . ConfigManager::get("app.name") . "<br>";
    echo "应用版本: " . ConfigManager::get("app.version") . "<br>";
    echo "调试模式: " . (ConfigManager::get("app.debug") ? "开启" : "关闭") . "<br>";
    echo "数据库主机: " . ConfigManager::get("database.host") . "<br>";
    echo "数据库端口: " . ConfigManager::get("database.port") . "<br>";
    echo "缓存驱动: " . ConfigManager::get("cache.driver") . "<br>";

    echo "<br>=== 动态修改配置 ===<br>";
    ConfigManager::set("app.maintenance", false);
    ConfigManager::set("feature.new_feature", true);

    echo "维护模式: " . (ConfigManager::get("app.maintenance") ? "开启" : "关闭") . "<br>";
    echo "新功能: " . (ConfigManager::get("feature.new_feature") ? "启用" : "禁用") . "<br>";

    echo "<br>=== 默认值示例 ===<br>";
    echo "不存在的键: " . ConfigManager::get("nonexistent.key", "默认值") . "<br>";

    echo "<br>=== 配置数组访问 ===<br>";
    $dbOptions = ConfigManager::get("database.options");
    if ($dbOptions) {
        echo "数据库选项已设置<br>";
    }

} catch (Exception $e) {
    echo "配置加载错误: " . $e->getMessage() . "<br>";
}

// 清理临时文件
unlink('config.php');
unlink('config.env.php');
unlink('ConfigManager.php');
?>
```

### 3. 类自动加载系统

```php
<?php
// 类自动加载系统示例
echo "=== 类自动加载系统 ===<br>";

// 创建示例类目录结构
if (!is_dir('classes')) {
    mkdir('classes', 0755, true);
}
if (!is_dir('classes/Models')) {
    mkdir('classes/Models', 0755, true);
}
if (!is_dir('classes/Controllers')) {
    mkdir('classes/Controllers', 0755, true);
}

// 创建基础模型类
$baseModelContent = '<?php
namespace Models;

abstract class BaseModel {
    protected $data = [];

    public function __construct($data = []) {
        $this->data = $data;
    }

    public function __get($key) {
        return $this->data[$key] ?? null;
    }

    public function __set($key, $value) {
        $this->data[$key] = $value;
    }

    public function toArray() {
        return $this->data;
    }

    abstract public function save();
    abstract public function delete();
}
';

file_put_contents('classes/Models/BaseModel.php', $baseModelContent);

// 创建用户模型类
$userModelContent = '<?php
namespace Models;

class User extends BaseModel {
    private $table = "users";

    public function save() {
        echo "保存用户数据到 {$this->table} 表<br>";
        // 实际的保存逻辑
        return true;
    }

    public function delete() {
        echo "从 {$this->table} 表删除用户数据<br>";
        // 实际的删除逻辑
        return true;
    }

    public function getFullName() {
        return ($this->first_name ?? "") . " " . ($this->last_name ?? "");
    }

    public function isActive() {
        return ($this->status ?? "") === "active";
    }
}
';

file_put_contents('classes/Models/User.php', $userModelContent);

// 创建基础控制器类
$baseControllerContent = '<?php
namespace Controllers;

abstract class BaseController {
    protected $data = [];

    public function __construct() {
        $this->data["page_title"] = "默认标题";
        $this->data["current_time"] = date("Y-m-d H:i:s");
    }

    protected function render($template, $data = []) {
        $viewData = array_merge($this->data, $data);
        echo "渲染模板: $template<br>";
        echo "数据: " . json_encode($viewData) . "<br>";
    }

    protected function json($data, $status = 200) {
        header("Content-Type: application/json");
        echo json_encode([
            "status" => $status,
            "data" => $data
        ]);
    }

    abstract public function index();
}
';

file_put_contents('classes/Controllers/BaseController.php', $baseControllerContent);

// 创建用户控制器类
$userControllerContent = '<?php
namespace Controllers;

use Models\\User;

class UserController extends BaseController {
    private $userModel;

    public function __construct() {
        parent::__construct();
        $this->data["page_title"] = "用户管理";
        $this->userModel = new User();
    }

    public function index() {
        $users = [
            ["id" => 1, "first_name" => "张", "last_name" => "三", "email" => "zhangsan@example.com"],
            ["id" => 2, "first_name" => "李", "last_name" => "四", "email" => "lisi@example.com"],
            ["id" => 3, "first_name" => "王", "last_name" => "五", "email" => "wangwu@example.com"]
        ];

        $this->render("user_list", ["users" => $users]);
    }

    public function create($userData) {
        $user = new User($userData);
        if ($user->save()) {
            $this->json(["message" => "用户创建成功", "user" => $userData]);
        } else {
            $this->json(["message" => "用户创建失败"], 500);
        }
    }

    public function update($id, $userData) {
        $userData["id"] = $id;
        $user = new User($userData);
        if ($user->save()) {
            $this->json(["message" => "用户更新成功"]);
        } else {
            $this->json(["message" => "用户更新失败"], 500);
        }
    }

    public function delete($id) {
        $user = new User(["id" => $id]);
        if ($user->delete()) {
            $this->json(["message" => "用户删除成功"]);
        } else {
            $this->json(["message" => "用户删除失败"], 500);
        }
    }
}
';

file_put_contents('classes/Controllers/UserController.php', $userControllerContent);

// 创建自动加载器类
$autoloaderContent = '<?php
class AutoLoader {
    private static $namespaces = [];

    public static function register() {
        spl_autoload_register([self::class, "load"]);
    }

    public static function addNamespace($namespace, $path) {
        self::$namespaces[$namespace] = $path;
    }

    public static function load($className) {
        $className = ltrim($className, "\\");

        if (($lastNsPos = strrpos($className, "\\")) !== false) {
            $namespace = substr($className, 0, $lastNsPos);
            $className = substr($className, $lastNsPos + 1);
        } else {
            $namespace = "";
        }

        foreach (self::$namespaces as $ns => $path) {
            if ($namespace === $ns || strpos($namespace, $ns) === 0) {
                $relativePath = "";
                if ($namespace !== $ns) {
                    $relativePath = str_replace("\\", "/", substr($namespace, strlen($ns))) . "/";
                }

                $relativePath .= str_replace("\\", "/", $className) . ".php";
                $fullPath = $path . "/" . $relativePath;

                if (file_exists($fullPath)) {
                    require_once $fullPath;
                    return true;
                }
            }
        }

        return false;
    }
}

echo "自动加载器加载完成<br>";
';

file_put_contents('AutoLoader.php', $autoloaderContent);

// 使用自动加载系统
require_once 'AutoLoader.php';

// 注册自动加载器
AutoLoader::register();

// 添加命名空间映射
AutoLoader::addNamespace("Models", __DIR__ . "/classes/Models");
AutoLoader::addNamespace("Controllers", __DIR__ . "/classes/Controllers");

echo "自动加载器已注册<br>";

// 现在可以直接使用类，无需手动包含
echo "<br>=== 测试自动加载 ===<br>";

use Models\User;
use Controllers\UserController;

// 创建用户对象
$user = new User([
    "first_name" => "赵",
    "last_name" => "六",
    "email" => "zhaoliu@example.com",
    "status" => "active"
]);

echo "用户全名: " . $user->getFullName() . "<br>";
echo "用户状态: " . ($user->isActive() ? "活跃" : "非活跃") . "<br>";

// 保存用户
$user->save();

// 使用控制器
$controller = new UserController();
echo "<br>控制器测试:<br>";
$controller->index();

// 创建新用户
$controller->create([
    "first_name" => "孙",
    "last_name" => "七",
    "email" => "sunqi@example.com"
]);

echo "<br>=== 自动加载的优势 ===<br>";
echo "1. 无需手动包含类文件<br>";
echo "2. 按需加载，提高性能<br>";
echo "3. 支持命名空间<br>";
echo "4. 符合 PSR-4 标准<br>";
echo "5. 减少代码重复<br>";

// 清理临时文件
unlink('classes/Models/BaseModel.php');
unlink('classes/Models/User.php');
unlink('classes/Controllers/BaseController.php');
unlink('classes/Controllers/UserController.php');
unlink('AutoLoader.php');
rmdir('classes/Models');
rmdir('classes/Controllers');
rmdir('classes');
?>
```

## 安全性考虑

### 1. 文件包含安全

```php
<?php
// 文件包含安全示例
echo "=== 文件包含安全 ===<br>";

// 1. 基本安全措施
echo "1. 基本安全措施:<br>";

function secureInclude($filename) {
    // 检查文件名是否为空
    if (empty($filename)) {
        echo "错误: 文件名为空<br>";
        return false;
    }

    // 清理文件名，防止路径遍历
    $filename = str_replace(["../", "..\\"], "", $filename);
    $filename = preg_replace("/^\\//", "", $filename);

    // 验证文件扩展名
    $allowedExtensions = ["php", "html", "htm"];
    $extension = strtolower(pathinfo($filename, PATHINFO_EXTENSION));

    if (!in_array($extension, $allowedExtensions)) {
        echo "错误: 不允许的文件类型<br>";
        return false;
    }

    // 构建完整路径
    $fullPath = __DIR__ . "/includes/" . $filename;

    // 检查文件是否存在
    if (!file_exists($fullPath)) {
        echo "错误: 文件不存在<br>";
        return false;
    }

    // 验证文件路径是否在允许的目录内
    $realPath = realpath($fullPath);
    $allowedPath = realpath(__DIR__ . "/includes");

    if ($realPath === false || strpos($realPath, $allowedPath) !== 0) {
        echo "错误: 文件路径不合法<br>";
        return false;
    }

    // 安全包含
    include $fullPath;
    return true;
}

// 创建安全的包含目录
if (!is_dir('includes')) {
    mkdir('includes', 0755, true);
}

// 创建安全的测试文件
$safeFileContent = '<?php
echo "这是一个安全的包含文件<br>";
$message = "来自安全文件的消息<br>";
echo $message;
';

file_put_contents('includes/safe_file.php', $safeFileContent);

// 测试安全包含
echo "<br>测试安全包含:<br>";
secureInclude('safe_file.php');

// 测试恶意路径
echo "<br>测试恶意路径:<br>";
secureInclude('../../../etc/passwd');
secureInclude('malicious.exe');
secureInclude('/etc/passwd');

// 2. 白名单机制
echo "<br><br>2. 白名单机制:<br>";

$allowedFiles = [
    "header.php",
    "footer.php",
    "sidebar.php",
    "config.php"
];

function whitelistInclude($filename, $allowedFiles) {
    if (!in_array($filename, $allowedFiles)) {
        echo "错误: 文件不在白名单中<br>";
        return false;
    }

    $fullPath = __DIR__ . "/includes/" . $filename;
    if (file_exists($fullPath)) {
        include $fullPath;
        return true;
    }

    echo "错误: 文件不存在<br>";
    return false;
}

// 创建更多测试文件
$headerContent = '<?php echo "<header>网站头部</header><br>"; ?>';
$footerContent = '<?php echo "<footer>网站底部</footer><br>"; ?>';

file_put_contents('includes/header.php', $headerContent);
file_put_contents('includes/footer.php', $footerContent);

// 测试白名单包含
echo "<br>测试白名单包含:<br>";
whitelistInclude('header.php', $allowedFiles);
whitelistInclude('footer.php', $allowedFiles);
whitelistInclude('malicious.php', $allowedFiles);

// 3. 输入验证和过滤
echo "<br><br>3. 输入验证和过滤:<br>";

function validatePageInput($input) {
    // 移除所有非字母数字、斜杠和点的字符
    $clean = preg_replace("/[^a-zA-Z0-9\\/\\.]/", "", $input);

    // 防止多级目录
    $clean = preg_replace("/\\.\\./", "", $clean);

    // 确保不以斜杠开头（防止绝对路径）
    $clean = ltrim($clean, "/");

    return $clean;
}

// 测试输入过滤
$testInputs = [
    "home",
    "about",
    "../admin",
    "/etc/passwd",
    "script.php?malicious=code",
    "valid-page"
];

echo "输入过滤测试:<br>";
foreach ($testInputs as $input) {
    $clean = validatePageInput($input);
    echo "原始: $input -> 清理后: $clean<br>";
}

// 清理临时文件
unlink('includes/safe_file.php');
unlink('includes/header.php');
unlink('includes/footer.php');
rmdir('includes');
?>
```

### 2. 性能优化

```php
<?php
// 包含文件性能优化示例
echo "=== 包含文件性能优化 ===<br>";

// 1. 使用 _once 避免重复包含
echo "1. 使用 _once 优化:<br>";

// 不好的做法
function badInclude($file) {
    if (!defined("LOADED_" . strtoupper($file))) {
        include $file;
        define("LOADED_" . strtoupper($file), true);
    }
}

// 好的做法
function goodInclude($file) {
    include_once $file;
}

// 2. 条件包含
echo "<br>2. 条件包含:<br>";

function conditionalInclude($condition, $file) {
    if ($condition) {
        require_once $file;
        echo "条件满足，已包含: $file<br>";
        return true;
    } else {
        echo "条件不满足，跳过包含: $file<br>";
        return false;
    }
}

// 3. 批量包含管理
echo "<br>3. 批量包含管理:<br>";

class IncludeManager {
    private static $included = [];
    private static $basePath;

    public static function setBasePath($path) {
        self::$basePath = rtrim($path, "/") . "/";
    }

    public static function load($files) {
        if (!is_array($files)) {
            $files = [$files];
        }

        foreach ($files as $file) {
            $fullPath = self::$basePath . $file;
            $key = md5($fullPath);

            if (!isset(self::$included[$key])) {
                if (file_exists($fullPath)) {
                    require_once $fullPath;
                    self::$included[$key] = true;
                    echo "加载: $file<br>";
                } else {
                    echo "文件不存在: $file<br>";
                }
            } else {
                echo "已加载: $file<br>";
            }
        }
    }

    public static function getLoadedFiles() {
        return array_keys(self::$included);
    }
}

// 设置基础路径
IncludeManager::setBasePath(__DIR__ . "/opt");

// 创建优化测试目录和文件
if (!is_dir('opt')) {
    mkdir('opt', 0755, true);
}

$configContent = '<?php echo "配置文件加载<br>"; ?>';
$functionsContent = '<?php echo "函数库加载<br>"; ?>';
$classContent = '<?php echo "类库加载<br>"; ?>';

file_put_contents('opt/config.php', $configContent);
file_put_contents('opt/functions.php', $functionsContent);
file_put_contents('opt/classes.php', $classContent);

// 测试批量加载
echo "第一次加载:<br>";
IncludeManager::load(['config.php', 'functions.php', 'classes.php']);

echo "<br>第二次加载:<br>";
IncludeManager::load(['config.php', 'functions.php', 'classes.php']);

// 4. 缓存机制
echo "<br><br>4. 缓存机制:<br>";

class CachedInclude {
    private static $cache = [];
    private static $cacheDir;

    public static function init($cacheDir = "include_cache") {
        self::$cacheDir = $cacheDir;
        if (!is_dir($cacheDir)) {
            mkdir($cacheDir, 0755, true);
        }
    }

    public static function load($filename) {
        $cacheKey = md5($filename);
        $cacheFile = self::$cacheDir . "/" . $cacheKey . ".php";

        // 检查内存缓存
        if (isset(self::$cache[$cacheKey])) {
            echo "从内存缓存加载: $filename<br>";
            return self::$cache[$cacheKey];
        }

        // 检查文件缓存
        if (file_exists($cacheFile) && filemtime($cacheFile) > filemtime($filename)) {
            echo "从文件缓存加载: $filename<br>";
            self::$cache[$cacheKey] = include $cacheFile;
            return self::$cache[$cacheKey];
        }

        // 从原文件加载
        if (file_exists($filename)) {
            echo "从原文件加载: $filename<br>";
            $content = include $filename;

            // 保存到缓存
            self::$cache[$cacheKey] = $content;
            file_put_contents($cacheFile, "<?php return " . var_export($content, true) . ";");

            return $content;
        }

        echo "文件不存在: $filename<br>";
        return null;
    }
}

// 初始化缓存
CachedInclude::init();

// 创建测试文件
$testContent = '<?php
return [
    "app_name" => "缓存测试应用",
    "version" => "1.0.0",
    "config" => [
        "debug" => true,
        "cache_enabled" => true
    ]
];
';

file_put_contents('test_config.php', $testContent);

// 测试缓存加载
CachedInclude::load('test_config.php');
CachedInclude::load('test_config.php'); // 第二次从缓存加载

// 5. 性能监控
echo "<br><br>5. 性能监控:<br>";

class IncludeProfiler {
    private static $includes = [];

    public static function profile($filename, $callback) {
        $start = microtime(true);
        $startMemory = memory_get_usage();

        $result = $callback($filename);

        $end = microtime(true);
        $endMemory = memory_get_usage();

        self::$includes[] = [
            "file" => $filename,
            "time" => $end - $start,
            "memory" => $endMemory - $startMemory
        ];

        return $result;
    }

    public static function getReport() {
        $totalTime = 0;
        $totalMemory = 0;

        echo "=== 包含性能报告 ===<br>";
        foreach (self::$includes as $include) {
            $time = round($include["time"] * 1000, 2);
            $memory = round($include["memory"] / 1024, 2);

            echo "文件: " . basename($include["file"]) . "<br>";
            echo "  时间: {$time}ms<br>";
            echo "  内存: {$memory}KB<br>";

            $totalTime += $include["time"];
            $totalMemory += $include["memory"];
        }

        echo "<br>总计:<br>";
        echo "  总时间: " . round($totalTime * 1000, 2) . "ms<br>";
        echo "  总内存: " . round($totalMemory / 1024, 2) . "KB<br>";
    }
}

// 性能测试
IncludeProfiler::profile('test_config.php', function($file) {
    return include $file;
});

IncludeProfiler::profile('test_config.php', function($file) {
    return include $file;
});

IncludeProfiler::getReport();

// 清理临时文件
unlink('test_config.php');
unlink('opt/config.php');
unlink('opt/functions.php');
unlink('opt/classes.php');
rmdir('opt');

// 清理缓存文件
$cacheFiles = glob('include_cache/*.php');
foreach ($cacheFiles as $file) {
    unlink($file);
}
rmdir('include_cache');
?>
```

## 最佳实践

### 1. 项目结构组织

```php
<?php
// 项目结构最佳实践
echo "=== 项目结构最佳实践 ===<br>";

/*
推荐的项目结构:

project/
├── config/                    # 配置文件
│   ├── app.php               # 应用配置
│   ├── database.php          # 数据库配置
│   └── env.php               # 环境配置
├── src/                       # 源代码
│   ├── Controllers/          # 控制器
│   ├── Models/              # 模型
│   ├── Services/            # 服务类
│   ├── Utils/               # 工具类
│   └── Autoloader.php       # 自动加载器
├── public/                    # 公共文件
│   ├── index.php            # 入口文件
│   ├── css/                 # 样式文件
│   ├── js/                  # JavaScript文件
│   └── images/              # 图片
├── templates/                 # 模板文件
│   ├── header.php
│   ├── footer.php
│   └── layouts/
├── storage/                   # 存储目录
│   ├── logs/                # 日志文件
│   ├── cache/               # 缓存文件
│   └── uploads/             # 上传文件
├── vendor/                    # 第三方库
├── composer.json              # Composer配置
└── README.md                  # 项目说明
*/

echo "推荐的项目结构特点:<br>";
echo "1. 按功能模块组织目录<br>";
echo "2. 配置文件统一管理<br>";
echo "3. 源代码与公共文件分离<br>";
echo "4. 使用命名空间和自动加载<br>";
echo "5. 遵循PSR标准<br>";
echo "6. 版本控制友好的结构<br>";

// 2. 文件命名规范
echo "<br><br>=== 文件命名规范 ===<br>";

echo "1. 类文件: User.php (大驼峰命名)<br>";
echo "2. 配置文件: database.php (小写下划线)<br>";
echo "3. 函数库: functions.php (小写下划线)<br>";
echo "4. 模板文件: user_list.php (小写下划线)<br>";
echo "5. 常量文件: constants.php (小写下划线)<br>";

// 3. 包含策略
echo "<br><br>=== 推荐的包含策略 ===<br>";

echo "1. 入口文件包含: require_once<br>";
echo "2. 配置文件: require_once<br>";
echo "3. 核心类库: require_once<br>";
echo "4. 工具函数: include_once<br>";
echo "5. 模板文件: include<br>";
echo "6. 可选模块: include<br>";

// 4. 错误处理
echo "<br><br>=== 错误处理策略 ===<br>";

function safeLoadConfig($file) {
    try {
        if (!file_exists($file)) {
            throw new Exception("配置文件不存在: $file");
        }

        $config = include $file;
        if (!is_array($config)) {
            throw new Exception("配置文件格式错误: $file");
        }

        return $config;
    } catch (Exception $e) {
        error_log("配置加载错误: " . $e->getMessage());
        // 返回默认配置
        return [
            "debug" => false,
            "error_handler" => "default"
        ];
    }
}

// 5. 调试和日志
echo "<br><br>=== 调试和日志记录 ===<br>";

function debugInclude($file) {
    $startTime = microtime(true);

    if (file_exists($file)) {
        include $file;
        $endTime = microtime(true);
        $loadTime = round(($endTime - $startTime) * 1000, 2);
        error_log("包含文件: $file (耗时: {$loadTime}ms)");
    } else {
        error_log("包含文件失败: $file");
    }
}

echo "调试功能:<br>";
echo "- 记录包含操作日志<br>";
echo "- 监控包含性能<br>";
echo "- 错误报告和追踪<br>";
echo "- 开发环境详细信息<br>";
?>
```

## 练习题

### 基础练习

1. **基本包含操作**
   ```php
   <?php
   // 练习：创建和使用配置文件
   // 1. 创建 config.php 包含网站配置
   // 2. 创建 functions.php 包含常用函数
   // 3. 创建主页面使用 include 和 require
   // 4. 测试 include_once 和 require_once 的区别

   // 请完成代码...
   ?>
   ```

2. **模块化页面**
   ```php
   <?php
   // 练习：创建模块化网页
   // 1. 创建 header.php 页面头部
   // 2. 创建 sidebar.php 侧边栏
   // 3. 创建 footer.php 页面底部
   // 4. 创建主页 index.php 包含所有模块
   // 5. 确保样式和布局正确

   // 请完成代码...
   ?>
   ```

3. **配置管理**
   ```php
   <?php
   // 练习：实现简单的配置管理
   // 1. 创建主配置文件返回数组
   // 2. 创建环境配置覆盖特定设置
   // 3. 实现配置读取函数
   // 4. 支持嵌套配置访问
   // 5. 提供默认值支持

   // 请完成代码...
   ?>
   ```

### 进阶练习

4. **自动加载器**
   ```php
   <?php
   // 练习：实现类自动加载器
   // 1. 支持命名空间到目录映射
   2. 实现PSR-4兼容的加载逻辑
   3. 支持多个注册路径
   4. 提供加载错误处理
   // 5. 优化加载性能

   // 请完成代码...
   ?>
   ```

5. **模板系统**
   ```php
   <?php
   // 练习：实现简单模板系统
   // 1. 支持变量替换 {{variable}}
   // 2. 支持简单条件判断
   // 3. 支持模板继承
   // 4. 实现模板缓存
   // 5. 提供安全转义

   // 请完成代码...
   ?>
   ```

### 实战练习

6. **小型框架**
   ```php
   <?php
   // 练习：创建小型MVC框架
   // 1. 实现路由系统
   // 2. 实现控制器加载
   // 3. 实现模型基类
   // 4. 实现视图渲染
   // 5. 支持配置管理

   // 请完成代码...
   ?>
   ```

7. **插件系统**
   ```php
   <?php
   // 练习：实现插件系统
   // 1. 插件注册和加载
   // 2. 钩子（Hook）机制
   // 3. 插件配置管理
   // 4. 插件依赖检查
   // 5. 插件生命周期管理

   // 请完成代码...
   ?>
   ```

## 总结

包含文件是PHP中实现代码重用和模块化编程的核心机制。掌握好文件包含对于开发大型、可维护的PHP应用至关重要。以下是关键要点：

### 核心概念
1. **include**：包含文件，失败时产生警告
2. **require**：包含文件，失败时产生致命错误
3. **include_once**：只包含一次，失败时产生警告
4. **require_once**：只包含一次，失败时产生致命错误

### 选择建议
- **关键文件**：使用 `require` 或 `require_once`
- **可选文件**：使用 `include` 或 `include_once`
- **避免重复**：使用 `_once` 变体
- **配置文件**：使用 `require_once`

### 安全考虑
1. 验证文件路径，防止目录遍历攻击
2. 使用白名单机制控制可包含的文件
3. 验证文件内容和扩展名
4. 使用绝对路径避免相对路径问题
5. 考虑使用自动加载替代手动包含

### 性能优化
1. 合理使用 `_once` 避免重复包含
2. 实现延迟加载减少启动时间
3. 使用缓存机制提高包含效率
4. 预加载关键文件
5. 监控包含性能

### 最佳实践
1. 统一的包含管理策略
2. 清晰的目录结构和命名规范
3. 模块化设计，职责分离
4. 错误处理和日志记录
5. 版本控制和依赖管理

通过大量的练习和实际应用，您将能够熟练运用文件包含机制来构建模块化、可维护的PHP应用程序。文件包含是PHP开发中的基础技能，掌握好它将大大提高您的开发效率和代码质量。