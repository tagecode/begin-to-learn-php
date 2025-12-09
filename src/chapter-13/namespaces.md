# 命名空间

## 什么是命名空间

命名空间（Namespace）是PHP 5.3.0引入的一个重要特性，它允许我们将相关的类、接口、函数和常量组织在一起，避免命名冲突，提高代码的可维护性和可重用性。

### 为什么需要命名空间

1. **避免命名冲突**：不同的库可能有同名的类
2. **组织代码结构**：逻辑上组织相关的代码
3. **提高可读性**：明确标识代码的来源和用途
4. **支持自动加载**：与现代框架的自动加载机制配合

### 命名空间的现实比喻

可以把命名空间比作文件系统的目录结构：

```
/（全局空间）
├── App/
│   ├── Controllers/
│   │   └── UserController.php
│   ├── Models/
│   │   └── User.php
│   └── Services/
│       └── UserService.php
└── Vendor/
    └── Framework/
        └── Database/
            └── Connection.php
```

## 基本语法

### 定义命名空间

```php
<?php
// 定义命名空间
namespace App\Controllers;

class UserController {
    public function index() {
        echo "用户列表页面";
    }
}

// 在同一文件中定义多个命名空间（不推荐）
namespace App\Models;
class User {
    public $name;
    public $email;
}

namespace App\Services;
class UserService {
    public function createUser($data) {
        echo "创建用户";
    }
}
?>
```

### 子命名空间

```php
<?php
// 多级命名空间
namespace App\Http\Controllers\Admin;

class AdminController {
    public function dashboard() {
        echo "管理员仪表板";
    }
}

namespace App\Http\Controllers\API;
class APIController {
    public function users() {
        echo "API用户接口";
    }
}
?>
```

## 使用命名空间

### 完全限定名称

```php
<?php
// 文件: src/Models/User.php
namespace App\Models;

class User {
    public function __construct() {
        echo "App\Models\User 被创建\n";
    }
}

// 文件: index.php
require_once 'src/Models/User.php';

// 使用完全限定名称（反斜杠开头）
$user = new \App\Models\User();
?>
```

### 限定名称

```php
<?php
namespace App\Controllers;

// 引入其他命名空间的类
use App\Models\User;

class UserController {
    public function show($id) {
        // 使用限定名称
        $user = new \App\Models\User();
        return $user;
    }
}
?>
```

### 非限定名称

```php
<?php
namespace App\Controllers;

use App\Models\User;

class UserController {
    public function create() {
        // 使用非限定名称（当前命名空间）
        $user = new User();  // 相当于 \App\Models\User
        return $user;
    }
}
?>
```

## use 关键字

### 导入单个类

```php
<?php
namespace App\Http\Controllers;

// 导入单个类
use App\Models\User;
use App\Services\UserService;

class UserController {
    private $userService;

    public function __construct() {
        $this->userService = new UserService();
    }

    public function index() {
        $users = User::all();
        return view('users.index', compact('users'));
    }
}
?>
```

### 别名（as）

```php
<?php
namespace App\Http\Controllers;

// 使用别名
use App\Models\User as UserModel;
use App\Services\UserService as UserMgr;

class UserController {
    public function store() {
        // 使用别名创建对象
        $user = new UserModel();
        $manager = new UserMgr();

        return $user;
    }
}
?>
```

### 导入函数和常量

```php
<?php
namespace MyProject;

// 导入函数
use function Vendor\Library\helper_function;
// 导入常量
use const Vendor\Library\CONSTANT_VALUE;

class MyClass {
    public function test() {
        // 使用导入的函数
        $result = helper_function();
        // 使用导入的常量
        echo CONSTANT_VALUE;
    }
}
?>
```

## 实际项目结构示例

### 目录结构

```
project/
├── app/
│   ├── Controllers/
│   │   ├── BaseController.php
│   │   └── UserController.php
│   ├── Models/
│   │   └── User.php
│   ├── Services/
│   │   └── UserService.php
│   └── Utils/
│       └── Helper.php
├── vendor/
│   └── framework/
│       └── Database/
│           ├── Connection.php
│           └── QueryBuilder.php
└── index.php
```

### 完整示例代码

```php
<?php
// 文件: app/Models/User.php
namespace App\Models;

class User {
    private $id;
    private $name;
    private $email;

    public function __construct($name, $email) {
        $this->name = $name;
        $this->email = $email;
        echo "创建用户: {$name}\n";
    }

    public function getName() {
        return $this->name;
    }

    public function getEmail() {
        return $this->email;
    }

    public function toArray() {
        return [
            'name' => $this->name,
            'email' => $this->email
        ];
    }
}
?>

<?php
// 文件: app/Services/UserService.php
namespace App\Services;

use App\Models\User;

class UserService {
    private $users = [];

    public function createUser($name, $email) {
        $user = new User($name, $email);
        $this->users[] = $user;
        return $user;
    }

    public function findUserByEmail($email) {
        foreach ($this->users as $user) {
            if ($user->getEmail() === $email) {
                return $user;
            }
        }
        return null;
    }

    public function getAllUsers() {
        return $this->users;
    }

    public function getUserCount() {
        return count($this->users);
    }
}
?>

<?php
// 文件: app/Controllers/BaseController.php
namespace App\Controllers;

abstract class BaseController {
    protected function view($template, $data = []) {
        echo "渲染视图: {$template}\n";
        if (!empty($data)) {
            echo "数据: " . json_encode($data) . "\n";
        }
    }

    protected function json($data, $status = 200) {
        echo "JSON响应: " . json_encode($data) . "\n";
    }

    protected function redirect($url) {
        echo "重定向到: {$url}\n";
    }
}
?>

<?php
// 文件: app/Controllers/UserController.php
namespace App\Controllers;

use App\Services\UserService;

class UserController extends BaseController {
    private $userService;

    public function __construct() {
        $this->userService = new UserService();
    }

    public function index() {
        $users = $this->userService->getAllUsers();
        $this->view('users.index', ['users' => $users]);
    }

    public function create() {
        $this->view('users.create');
    }

    public function store($name, $email) {
        $user = $this->userService->createUser($name, $email);
        $this->json(['message' => '用户创建成功', 'user' => $user->toArray()]);
    }

    public function show($email) {
        $user = $this->userService->findUserByEmail($email);
        if ($user) {
            $this->view('users.show', ['user' => $user->toArray()]);
        } else {
            $this->json(['error' => '用户未找到'], 404);
        }
    }

    public function stats() {
        $count = $this->userService->getUserCount();
        $this->json(['total_users' => $count]);
    }
}
?>

<?php
// 文件: vendor/framework/Database/Connection.php
namespace Framework\Database;

class Connection {
    private $host;
    private $database;
    private $connection;

    public function __construct($host, $database) {
        $this->host = $host;
        $this->database = $database;
        echo "数据库连接: {$host}/{$database}\n";
    }

    public function query($sql) {
        echo "执行SQL: {$sql}\n";
        return ['result' => 'success'];
    }

    public function close() {
        echo "关闭数据库连接\n";
    }
}
?>

<?php
// 文件: app/Utils/Helper.php
namespace App\Utils;

class Helper {
    public static function formatName($name) {
        return ucwords(strtolower($name));
    }

    public static function validateEmail($email) {
        return filter_var($email, FILTER_VALIDATE_EMAIL) !== false;
    }

    public static function generateToken() {
        return bin2hex(random_bytes(16));
    }

    public static function sanitize($input) {
        return htmlspecialchars(trim($input), ENT_QUOTES, 'UTF-8');
    }
}
?>

<?php
// 文件: index.php
require_once 'app/Models/User.php';
require_once 'app/Services/UserService.php';
require_once 'app/Controllers/BaseController.php';
require_once 'app/Controllers/UserController.php';
require_once 'vendor/framework/Database/Connection.php';
require_once 'app/Utils/Helper.php';

// 使用导入
use App\Controllers\UserController;
use Framework\Database\Connection;
use App\Utils\Helper;

echo "=== 应用程序演示 ===\n\n";

// 初始化数据库连接
$db = new Connection('localhost', 'myapp');

// 创建控制器
$controller = new UserController();

// 创建用户
echo "--- 创建用户 ---\n";
$controller->store('张三', 'zhangsan@example.com');
$controller->store('李四', 'lisi@example.com');
$controller->store('王五', 'wangwu@example.com');

echo "\n--- 用户列表 ---\n";
$controller->index();

echo "\n--- 查看用户 ---\n";
$controller->show('lisi@example.com');

echo "\n--- 用户统计 ---\n";
$controller->stats();

echo "\n--- 工具函数演示 ---\n";
echo "格式化姓名: " . Helper::formatName('john doe') . "\n";
echo "邮箱验证: " . (Helper::validateEmail('test@example.com') ? '有效' : '无效') . "\n";
echo "生成Token: " . Helper::generateToken() . "\n";
echo "清理数据: " . Helper::sanitize("  <script>alert('xss')</script>  ") . "\n";

$db->close();
?>
```

## 全局命名空间

### 访问全局类和函数

```php
<?php
namespace App\Controllers;

class TestController {
    public function testGlobalClasses() {
        // 访问全局类需要加反斜杠
        $datetime = new \DateTime();
        $exception = new \Exception('测试异常');

        // 访问全局函数
        $result = \strlen('hello world');

        // 访问全局常量
        echo PHP_VERSION;
    }
}
?>
```

### 在全局命名空间中定义元素

```php
<?php
// 在全局命名空间中定义
class GlobalClass {
    public function sayHello() {
        echo "Hello from global class!\n";
    }
}

function globalFunction() {
    echo "Hello from global function!\n";
}

const GLOBAL_CONSTANT = 'Global value';

// 在其他命名空间中使用
namespace App\Something;

class Test {
    public function useGlobal() {
        // 访问全局命名空间的元素
        $obj = new \GlobalClass();
        \globalFunction();
        echo \GLOBAL_CONSTANT;
    }
}
?>
```

## 自动加载与命名空间

### PSR-4 自动加载标准

```php
<?php
// 文件: autoload.php
spl_autoload_register(function ($className) {
    // 将命名空间转换为文件路径
    // App\Controllers\UserController => src/Controllers/UserController.php

    $className = ltrim($className, '\\');
    $fileName = '';
    $namespace = '';

    if ($lastNsPos = strrpos($className, '\\')) {
        $namespace = substr($className, 0, $lastNsPos);
        $className = substr($className, $lastNsPos + 1);
        $fileName = str_replace('\\', DIRECTORY_SEPARATOR, $namespace) . DIRECTORY_SEPARATOR;
    }

    $fileName .= str_replace('_', DIRECTORY_SEPARATOR, $className) . '.php';

    $filePath = __DIR__ . '/src/' . $fileName;

    if (file_exists($filePath)) {
        require $filePath;
    }
});

// 使用自动加载
spl_autoload_register(function ($class) {
    $prefix = 'App\\';
    $base_dir = __DIR__ . '/src/';

    $len = strlen($prefix);
    if (strncmp($prefix, $class, $len) !== 0) {
        return;
    }

    $relative_class = substr($class, $len);
    $file = $base_dir . str_replace('\\', '/', $relative_class) . '.php';

    if (file_exists($file)) {
        require $file;
    }
});
?>
```

### Composer 自动加载

```json
// composer.json
{
    "autoload": {
        "psr-4": {
            "App\\": "src/",
            "Framework\\": "vendor/framework/src/"
        }
    },
    "autoload-dev": {
        "psr-4": {
            "Tests\\": "tests/"
        }
    }
}
```

## 最佳实践

### 1. 命名空间命名规范

```php
<?php
// 好的命名空间命名
namespace MyApp\Controllers\Admin;
namespace Vendor\Library\Database;
namespace Acme\Services\Payment;

// 避免的命名
namespace stuff;           // 太短，不够描述性
namespace very_long_namespace_name_that_is_hard_to_type;  // 太长
?>
```

### 2. 文件组织结构

```
src/
├── Acme/
│   ├── Blog/
│   │   ├── Controllers/
│   │   │   ├── PostController.php
│   │   │   └── CommentController.php
│   │   ├── Models/
│   │   │   ├── Post.php
│   │   │   └── Comment.php
│   │   └── Services/
│   │       └── BlogService.php
│   └── User/
│       ├── Models/
│       │   └── User.php
│       └── Services/
│           └── UserService.php
```

### 3. 导入最佳实践

```php
<?php
namespace Acme\Blog\Controllers;

// 1. 在文件顶部导入所有需要的类
use Acme\Blog\Models\Post;
use Acme\Blog\Models\Comment;
use Acme\Blog\Services\BlogService;
use Acme\User\Services\AuthService;
use Acme\Framework\Http\Request;
use Acme\Framework\Http\Response;

// 2. 使用有意义的别名避免冲突
use Acme\Blog\Models\Post as BlogPost;
use Acme\Forum\Models\Post as ForumPost;

// 3. 按类型分组导入
// Framework classes
use Acme\Framework\Http\Request;
use Acme\Framework\Http\Response;
use Acme\Framework\View\View;

// Application models
use Acme\Blog\Models\Post;
use Acme\Blog\Models\Comment;
use Acme\User\Models\User;

// Application services
use Acme\Blog\Services\BlogService;
use Acme\User\Services\AuthService;

class PostController {
    // 实现...
}
?>
```

### 4. 避免过度嵌套

```php
<?php
// 过度嵌套（不推荐）
namespace Company\Project\Module\Submodule\Feature\Type;

// 合理的嵌套（推荐）
namespace Company\Project\Module;
?>
```

## 常见问题与解决方案

### 1. 类未找到错误

```php
<?php
// 错误：Class 'App\Models\User' not found
// 解决：检查命名空间和文件路径是否匹配

// 确保文件在正确的路径
// src/Models/User.php

// 确保命名空间声明正确
namespace App\Models;

class User {
    // ...
}
?>
```

### 2. 命名冲突解决

```php
<?php
use App\Models\User as AppUser;
use Vendor\Library\User as VendorUser;

class UserController {
    public function compareUsers() {
        $appUser = new AppUser();
        $vendorUser = new VendorUser();

        return $appUser;
    }
}
?>
```

### 3. 全局函数访问

```php
<?php
namespace App\Utils;

class StringHelper {
    public function truncate($string, $length) {
        // 明确使用全局函数
        return substr($string, 0, $length);
    }

    public function jsonEncode($data) {
        // 使用全局函数
        return \json_encode($data, JSON_UNESCAPED_UNICODE);
    }
}
?>
```

通过本节的学习，你应该掌握了PHP命名空间的概念、语法和最佳实践。命名空间是现代PHP开发的重要特性，它帮助你组织代码、避免命名冲突，并支持自动加载机制。在实际项目中，合理使用命名空间可以让代码更加清晰、可维护和可扩展。