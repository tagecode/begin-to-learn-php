# Session会话

## 什么是Session？

Session（会话）是服务器端的状态管理机制，它允许我们在多个页面请求之间存储用户信息。与Cookie不同，Session数据存储在服务器上，客户端只保存一个会话标识符（Session ID），这使得Session更加安全和可靠。

## Session的工作原理

### Session的生命周期

```
用户首次访问 → 创建Session → 生成Session ID → 发送Cookie(包含Session ID) →
用户后续请求 → 携带Session ID → 服务器识别Session → 恢复用户状态
```

### Session的组成部分

1. **Session ID**：唯一的会话标识符
2. **Session数据**：存储在服务器上的用户信息
3. **Session Cookie**：存储在客户端的Session ID
4. **Session文件**：服务器上存储Session数据的文件

## Session的基本操作

### 1. 启动Session

使用`session_start()`函数启动Session：

```php
<?php
// 启动Session（必须在任何输出之前调用）
session_start();

// 启动Session后，可以使用$_SESSION超全局数组
echo "Session已启动！";

// 显示Session ID
echo "当前Session ID：" . session_id();

// 检查Session状态
if (session_status() === PHP_SESSION_ACTIVE) {
    echo "Session处于活动状态";
}
?>
```

### 2. 存储和读取Session数据

```php
<?php
// 启动Session
session_start();

// 存储简单数据
$_SESSION['username'] = "张三";
$_SESSION['user_id'] = 12345;
$_SESSION['is_logged_in'] = true;

// 存储复杂数据
$_SESSION['user_profile'] = [
    'name' => '张三',
    'email' => 'zhangsan@example.com',
    'age' => 25,
    'hobbies' => ['编程', '阅读', '旅行']
];

// 存储对象
class ShoppingCart {
    public $items = [];
    public $total = 0;

    public function addItem($item, $price) {
        $this->items[] = $item;
        $this->total += $price;
    }
}

$_SESSION['cart'] = new ShoppingCart();
$_SESSION['cart']->addItem('iPhone', 5999);

// 读取Session数据
echo "用户名：" . $_SESSION['username'] . "<br>";
echo "用户ID：" . $_SESSION['user_id'] . "<br>";
echo "登录状态：" . ($_SESSION['is_logged_in'] ? '已登录' : '未登录') . "<br>";

// 读取复杂数据
echo "用户邮箱：" . $_SESSION['user_profile']['email'] . "<br>";
echo "用户爱好：" . implode(', ', $_SESSION['user_profile']['hobbies']) . "<br>";

// 读取对象数据
echo "购物车商品数：" . count($_SESSION['cart']->items) . "<br>";
echo "购物车总价：" . $_SESSION['cart']->total . "<br>";
?>
```

### 3. 检查Session变量是否存在

```php
<?php
session_start();

// 检查单个Session变量
if (isset($_SESSION['username'])) {
    echo "欢迎回来，" . $_SESSION['username'] . "！";
} else {
    echo "请先登录！";
}

// 检查Session是否为空
if (empty($_SESSION['user_id'])) {
    echo "用户ID未设置";
}

// 使用null合并运算符提供默认值
$username = $_SESSION['username'] ?? '访客';
echo "你好，$username！";

// 检查多个Session变量
$required_session_vars = ['user_id', 'username', 'is_logged_in'];
$missing_vars = [];

foreach ($required_session_vars as $var) {
    if (!isset($_SESSION[$var])) {
        $missing_vars[] = $var;
    }
}

if (!empty($missing_vars)) {
    echo "缺少必要的Session变量：" . implode(', ', $missing_vars);
} else {
    echo "所有必要的Session变量都已设置";
}
?>
```

### 4. 删除Session数据

```php
<?php
session_start();

// 删除单个Session变量
unset($_SESSION['temporary_data']);
echo "临时数据已删除<br>";

// 删除多个Session变量
$vars_to_remove = ['temp_var1', 'temp_var2', 'old_cart'];
foreach ($vars_to_remove as $var) {
    if (isset($_SESSION[$var])) {
        unset($_SESSION[$var]);
        echo "$var 已删除<br>";
    }
}

// 清空所有Session数据（保留Session本身）
$_SESSION = [];
echo "所有Session数据已清空<br>";

// 完全销毁Session
session_destroy();
echo "Session已完全销毁<br>";
?>
```

### 5. 销毁Session

```php
<?php
// 完整的Session销毁过程
session_start();

// 1. 清空所有Session变量
$_SESSION = [];

// 2. 删除Session Cookie（如果存在）
if (ini_get("session.use_cookies")) {
    $params = session_get_cookie_params();
    setcookie(session_name(), '', time() - 42000,
        $params["path"], $params["domain"],
        $params["secure"], $params["httponly"]
    );
}

// 3. 销毁Session
session_destroy();

echo "用户已安全退出登录！";
?>
```

## Session配置

### 1. Session配置选项

```php
<?php
// 在php.ini中配置Session
/*
session.save_handler = files          // Session存储方式
session.save_path = "/tmp"           // Session文件存储路径
session.name = PHPSESSID             // Session Cookie名称
session.auto_start = 0               // 是否自动启动Session
session.cookie_lifetime = 0           // Session Cookie生命周期（0表示浏览器关闭时失效）
session.cookie_path = /              // Session Cookie路径
session.cookie_domain =              // Session Cookie域名
session.cookie_secure =              // 是否只在HTTPS下传输Session Cookie
session.cookie_httponly =            // 是否设置HttpOnly标志
session.cookie_samesite =            // SameSite属性
session.use_strict_mode = 0          // 严格模式
session.use_cookies = 1              // 是否使用Cookie
session.use_only_cookies = 1         // 是否只使用Cookie
session.referer_check =              // 检查HTTP Referer
session.cache_limiter = nocache       // 缓存限制器
session.cache_expire = 180            // 缓存过期时间（分钟）
session.use_trans_sid = 0            // 是否在URL中传递Session ID
session.sid_length = 26              // Session ID长度
session.sid_bits_per_character = 5   // Session ID每位字符的位数
*/

// 在脚本中配置Session
ini_set('session.cookie_lifetime', 3600);        // 1小时
ini_set('session.cookie_httponly', 1);          // HttpOnly
ini_set('session.use_strict_mode', 1);          // 严格模式
ini_set('session.cookie_samesite', 'Strict');    // SameSite Strict

// 启动Session
session_start();

echo "Session配置已更新";
?>
```

### 2. 自定义Session存储

```php
<?php
// 自定义Session处理器类
class DatabaseSessionHandler implements SessionHandlerInterface {
    private $db;
    private $table;

    public function __construct($db, $table = 'sessions') {
        $this->db = $db;
        $this->table = $table;

        // 创建sessions表
        $this->createSessionTable();
    }

    // 创建Session数据表
    private function createSessionTable() {
        $sql = "CREATE TABLE IF NOT EXISTS {$this->table} (
            id VARCHAR(128) PRIMARY KEY,
            data TEXT NOT NULL,
            timestamp INT NOT NULL,
            ip_address VARCHAR(45),
            user_agent TEXT
        )";
        $this->db->exec($sql);
    }

    // 打开Session
    public function open($savePath, $sessionName) {
        return true;
    }

    // 关闭Session
    public function close() {
        return true;
    }

    // 读取Session数据
    public function read($sessionId) {
        $stmt = $this->db->prepare("SELECT data FROM {$this->table} WHERE id = :id");
        $stmt->execute([':id' => $sessionId]);
        $result = $stmt->fetch(PDO::FETCH_ASSOC);

        return $result ? $result['data'] : '';
    }

    // 写入Session数据
    public function write($sessionId, $data) {
        $timestamp = time();
        $ip_address = $_SERVER['REMOTE_ADDR'] ?? '';
        $user_agent = $_SERVER['HTTP_USER_AGENT'] ?? '';

        $stmt = $this->db->prepare(
            "INSERT INTO {$this->table} (id, data, timestamp, ip_address, user_agent)
             VALUES (:id, :data, :timestamp, :ip_address, :user_agent)
             ON DUPLICATE KEY UPDATE data = :data, timestamp = :timestamp"
        );

        return $stmt->execute([
            ':id' => $sessionId,
            ':data' => $data,
            ':timestamp' => $timestamp,
            ':ip_address' => $ip_address,
            ':user_agent' => $user_agent
        ]);
    }

    // 销毁Session
    public function destroy($sessionId) {
        $stmt = $this->db->prepare("DELETE FROM {$this->table} WHERE id = :id");
        return $stmt->execute([':id' => $sessionId]);
    }

    // 垃圾回收
    public function gc($maxLifetime) {
        $old = time() - $maxLifetime;
        $stmt = $this->db->prepare("DELETE FROM {$this->table} WHERE timestamp < :old");
        return $stmt->execute([':old' => $old]);
    }
}

// 使用自定义Session处理器
$pdo = new PDO('mysql:host=localhost;dbname=test', 'username', 'password');
$sessionHandler = new DatabaseSessionHandler($pdo);
session_set_save_handler($sessionHandler, true);
session_start();

// 现在Session数据将存储在数据库中
$_SESSION['user_id'] = 123;
$_SESSION['test'] = '数据库Session测试';
?>
```

## Session实际应用示例

### 示例1：用户登录认证系统

```php
<?php
// 用户认证类
class UserAuth {
    private $db;
    private $session_timeout = 3600; // 1小时超时

    public function __construct($db) {
        $this->db = $db;
        // 配置Session安全选项
        ini_set('session.cookie_httponly', 1);
        ini_set('session.use_strict_mode', 1);
        ini_set('session.cookie_samesite', 'Strict');
    }

    // 用户登录
    public function login($username, $password, $remember = false) {
        session_start();

        // 验证用户凭据
        $user = $this->authenticateUser($username, $password);

        if ($user) {
            // 重新生成Session ID防止Session固定攻击
            session_regenerate_id(true);

            // 设置Session数据
            $_SESSION['user_id'] = $user['id'];
            $_SESSION['username'] = $user['username'];
            $_SESSION['email'] = $user['email'];
            $_SESSION['role'] = $user['role'];
            $_SESSION['login_time'] = time();
            $_SESSION['last_activity'] = time();
            $_SESSION['ip_address'] = $_SERVER['REMOTE_ADDR'];
            $_SESSION['user_agent'] = $_SERVER['HTTP_USER_AGENT'];

            // 设置记住我功能
            if ($remember) {
                $token = bin2hex(random_bytes(32));
                $this->setRememberToken($user['id'], $token);
                setcookie('remember_token', $token, time() + (86400 * 30), '/', '', false, true);
            }

            return true;
        }

        return false;
    }

    // 验证用户身份
    public function authenticateUser($username, $password) {
        $stmt = $this->db->prepare("SELECT * FROM users WHERE username = :username AND status = 'active'");
        $stmt->execute([':username' => $username]);
        $user = $stmt->fetch(PDO::FETCH_ASSOC);

        if ($user && password_verify($password, $user['password'])) {
            return $user;
        }

        return false;
    }

    // 检查用户是否已登录
    public function isLoggedIn() {
        if (session_status() !== PHP_SESSION_ACTIVE) {
            session_start();
        }

        // 检查Session是否存在
        if (!isset($_SESSION['user_id'])) {
            // 尝试使用记住我功能
            return $this->checkRememberToken();
        }

        // 检查Session是否超时
        if (time() - $_SESSION['last_activity'] > $this->session_timeout) {
            $this->logout();
            return false;
        }

        // 验证IP地址和User-Agent（可选的安全检查）
        if ($_SESSION['ip_address'] !== $_SERVER['REMOTE_ADDR'] ||
            $_SESSION['user_agent'] !== $_SERVER['HTTP_USER_AGENT']) {
            $this->logout();
            return false;
        }

        // 更新最后活动时间
        $_SESSION['last_activity'] = time();

        return true;
    }

    // 检查记住我令牌
    private function checkRememberToken() {
        if (isset($_COOKIE['remember_token'])) {
            $token = $_COOKIE['remember_token'];
            $stmt = $this->db->prepare("SELECT user_id FROM remember_tokens WHERE token = :token AND expires > :now");
            $stmt->execute([':token' => $token, ':now' => time()]);
            $result = $stmt->fetch(PDO::FETCH_ASSOC);

            if ($result) {
                session_start();
                session_regenerate_id(true);

                // 加载用户信息到Session
                $user = $this->getUserById($result['user_id']);
                if ($user) {
                    $_SESSION['user_id'] = $user['id'];
                    $_SESSION['username'] = $user['username'];
                    $_SESSION['email'] = $user['email'];
                    $_SESSION['role'] = $user['role'];
                    $_SESSION['login_time'] = time();
                    $_SESSION['last_activity'] = time();
                    $_SESSION['ip_address'] = $_SERVER['REMOTE_ADDR'];
                    $_SESSION['user_agent'] = $_SERVER['HTTP_USER_AGENT'];

                    return true;
                }
            }
        }

        return false;
    }

    // 根据ID获取用户信息
    private function getUserById($userId) {
        $stmt = $this->db->prepare("SELECT id, username, email, role FROM users WHERE id = :id AND status = 'active'");
        $stmt->execute([':id' => $userId]);
        return $stmt->fetch(PDO::FETCH_ASSOC);
    }

    // 设置记住我令牌
    private function setRememberToken($userId, $token) {
        $expires = time() + (86400 * 30); // 30天
        $stmt = $this->db->prepare("INSERT INTO remember_tokens (user_id, token, expires) VALUES (:user_id, :token, :expires)");
        return $stmt->execute([':user_id' => $userId, ':token' => $token, ':expires' => $expires]);
    }

    // 用户登出
    public function logout() {
        session_start();

        // 清除Session数据
        $_SESSION = [];

        // 删除Session Cookie
        if (ini_get("session.use_cookies")) {
            $params = session_get_cookie_params();
            setcookie(session_name(), '', time() - 42000,
                $params["path"], $params["domain"],
                $params["secure"], $params["httponly"]
            );
        }

        // 销毁Session
        session_destroy();

        // 删除记住我令牌
        if (isset($_COOKIE['remember_token'])) {
            $token = $_COOKIE['remember_token'];
            $stmt = $this->db->prepare("DELETE FROM remember_tokens WHERE token = :token");
            $stmt->execute([':token' => $token]);

            setcookie('remember_token', '', time() - 3600, '/');
        }
    }

    // 获取当前用户信息
    public function getCurrentUser() {
        if ($this->isLoggedIn()) {
            return [
                'id' => $_SESSION['user_id'],
                'username' => $_SESSION['username'],
                'email' => $_SESSION['email'],
                'role' => $_SESSION['role']
            ];
        }
        return null;
    }

    // 检查用户权限
    public function hasRole($requiredRole) {
        if (!$this->isLoggedIn()) {
            return false;
        }

        $userRole = $_SESSION['role'];

        // 简单的角色层次：admin > manager > user
        $roleHierarchy = [
            'admin' => 3,
            'manager' => 2,
            'user' => 1
        ];

        return ($roleHierarchy[$userRole] ?? 0) >= ($roleHierarchy[$requiredRole] ?? 0);
    }
}

// 使用示例
/*
// 数据库连接
$pdo = new PDO('mysql:host=localhost;dbname=myapp', 'username', 'password');
$auth = new UserAuth($pdo);

// 用户登录
if ($_POST['action'] === 'login') {
    $username = $_POST['username'];
    $password = $_POST['password'];
    $remember = isset($_POST['remember']);

    if ($auth->login($username, $password, $remember)) {
        echo "登录成功！";
    } else {
        echo "用户名或密码错误！";
    }
}

// 检查登录状态
if ($auth->isLoggedIn()) {
    $user = $auth->getCurrentUser();
    echo "欢迎，" . $user['username'] . "！";

    // 权限检查
    if ($auth->hasRole('admin')) {
        echo "您有管理员权限";
    }
} else {
    echo "请先登录！";
}

// 用户登出
if ($_GET['action'] === 'logout') {
    $auth->logout();
    echo "已安全退出登录";
}
*/
?>
```

### 示例2：购物车Session管理

```php
<?php
// 购物车Session管理类
class SessionCart {
    private $cartKey = 'shopping_cart';

    public function __construct() {
        if (session_status() !== PHP_SESSION_ACTIVE) {
            session_start();
        }

        // 初始化购物车
        if (!isset($_SESSION[$this->cartKey])) {
            $_SESSION[$this->cartKey] = [
                'items' => [],
                'total_price' => 0,
                'total_quantity' => 0,
                'currency' => 'CNY',
                'created_at' => time(),
                'updated_at' => time()
            ];
        }
    }

    // 添加商品到购物车
    public function addItem($productId, $productName, $price, $quantity = 1, $options = []) {
        $cart = &$_SESSION[$this->cartKey];

        // 生成商品唯一键
        $itemKey = $productId . '_' . md5(serialize($options));

        if (isset($cart['items'][$itemKey])) {
            // 商品已存在，增加数量
            $cart['items'][$itemKey]['quantity'] += $quantity;
        } else {
            // 新商品
            $cart['items'][$itemKey] = [
                'product_id' => $productId,
                'name' => $productName,
                'price' => $price,
                'quantity' => $quantity,
                'options' => $options,
                'added_at' => time()
            ];
        }

        $this->updateCartTotals();
        return true;
    }

    // 更新商品数量
    public function updateQuantity($itemKey, $quantity) {
        $cart = &$_SESSION[$this->cartKey];

        if (isset($cart['items'][$itemKey])) {
            if ($quantity <= 0) {
                unset($cart['items'][$itemKey]);
            } else {
                $cart['items'][$itemKey]['quantity'] = $quantity;
            }

            $this->updateCartTotals();
            return true;
        }

        return false;
    }

    // 移除商品
    public function removeItem($itemKey) {
        $cart = &$_SESSION[$this->cartKey];

        if (isset($cart['items'][$itemKey])) {
            unset($cart['items'][$itemKey]);
            $this->updateCartTotals();
            return true;
        }

        return false;
    }

    // 获取购物车数据
    public function getCart() {
        return $_SESSION[$this->cartKey];
    }

    // 获取购物车商品
    public function getItems() {
        return $_SESSION[$this->cartKey]['items'];
    }

    // 获取商品总数
    public function getTotalQuantity() {
        return $_SESSION[$this->cartKey]['total_quantity'];
    }

    // 获取总价
    public function getTotalPrice() {
        return $_SESSION[$this->cartKey]['total_price'];
    }

    // 获取商品数量
    public function getItemCount() {
        return count($_SESSION[$this->cartKey]['items']);
    }

    // 清空购物车
    public function clear() {
        $_SESSION[$this->cartKey] = [
            'items' => [],
            'total_price' => 0,
            'total_quantity' => 0,
            'currency' => 'CNY',
            'created_at' => time(),
            'updated_at' => time()
        ];
    }

    // 检查购物车是否为空
    public function isEmpty() {
        return empty($_SESSION[$this->cartKey]['items']);
    }

    // 保存购物车到用户账户（用户登录后）
    public function saveToDatabase($userId, $db) {
        if ($this->isEmpty()) {
            return false;
        }

        $cartData = json_encode($_SESSION[$this->cartKey]);

        $stmt = $db->prepare("
            INSERT INTO user_carts (user_id, cart_data, updated_at)
            VALUES (:user_id, :cart_data, :updated_at)
            ON DUPLICATE KEY UPDATE cart_data = :cart_data, updated_at = :updated_at
        ");

        return $stmt->execute([
            ':user_id' => $userId,
            ':cart_data' => $cartData,
            ':updated_at' => date('Y-m-d H:i:s')
        ]);
    }

    // 从数据库加载购物车（用户登录后）
    public function loadFromDatabase($userId, $db) {
        $stmt = $db->prepare("SELECT cart_data FROM user_carts WHERE user_id = :user_id");
        $stmt->execute([':user_id' => $userId]);
        $result = $stmt->fetch(PDO::FETCH_ASSOC);

        if ($result) {
            $cartData = json_decode($result['cart_data'], true);
            if ($cartData) {
                $_SESSION[$this->cartKey] = $cartData;
                return true;
            }
        }

        return false;
    }

    // 更新购物车统计信息
    private function updateCartTotals() {
        $cart = &$_SESSION[$this->cartKey];
        $totalPrice = 0;
        $totalQuantity = 0;

        foreach ($cart['items'] as $item) {
            $totalPrice += $item['price'] * $item['quantity'];
            $totalQuantity += $item['quantity'];
        }

        $cart['total_price'] = $totalPrice;
        $cart['total_quantity'] = $totalQuantity;
        $cart['updated_at'] = time();
    }

    // 应用折扣码
    public function applyDiscountCode($code, $db) {
        $stmt = $db->prepare("SELECT * FROM discount_codes WHERE code = :code AND expires_at > :now AND used = 0");
        $stmt->execute([':code' => $code, ':now' => date('Y-m-d H:i:s')]);
        $discount = $stmt->fetch(PDO::FETCH_ASSOC);

        if ($discount) {
            $cart = &$_SESSION[$this->cartKey];
            $discountAmount = 0;

            if ($discount['type'] === 'percentage') {
                $discountAmount = $cart['total_price'] * ($discount['value'] / 100);
            } elseif ($discount['type'] === 'fixed') {
                $discountAmount = min($discount['value'], $cart['total_price']);
            }

            $cart['discount'] = [
                'code' => $code,
                'amount' => $discountAmount,
                'type' => $discount['type'],
                'value' => $discount['value']
            ];

            $this->updateCartTotals();
            return $discountAmount;
        }

        return false;
    }

    // 获取最终价格（含折扣）
    public function getFinalPrice() {
        $cart = $_SESSION[$this->cartKey];
        $finalPrice = $cart['total_price'];

        if (isset($cart['discount'])) {
            $finalPrice -= $cart['discount']['amount'];
        }

        return max(0, $finalPrice);
    }

    // 显示购物车
    public function displayCart() {
        $cart = $this->getCart();

        if ($this->isEmpty()) {
            echo "<div class='cart-empty'>购物车是空的</div>";
            return;
        }

        echo "<div class='shopping-cart'>";
        echo "<h2>购物车 (" . $this->getItemCount() . "件商品)</h2>";

        echo "<table class='cart-table'>";
        echo "<thead>";
        echo "<tr>";
        echo "<th>商品</th>";
        echo "<th>单价</th>";
        echo "<th>数量</th>";
        echo "<th>小计</th>";
        echo "<th>操作</th>";
        echo "</tr>";
        echo "</thead>";

        echo "<tbody>";
        foreach ($cart['items'] as $itemKey => $item) {
            $subtotal = $item['price'] * $item['quantity'];
            echo "<tr>";
            echo "<td>" . htmlspecialchars($item['name']) . "</td>";
            echo "<td>￥" . number_format($item['price'], 2) . "</td>";
            echo "<td>";
            echo "<input type='number' value='{$item['quantity']}' min='1' class='quantity-input' data-item-key='$itemKey'>";
            echo "</td>";
            echo "<td>￥" . number_format($subtotal, 2) . "</td>";
            echo "<td><button class='remove-item' data-item-key='$itemKey'>删除</button></td>";
            echo "</tr>";
        }
        echo "</tbody>";

        echo "<tfoot>";
        echo "<tr>";
        echo "<td colspan='3'>商品总价：</td>";
        echo "<td>￥" . number_format($cart['total_price'], 2) . "</td>";
        echo "<td></td>";
        echo "</tr>";

        if (isset($cart['discount'])) {
            echo "<tr>";
            echo "<td colspan='3'>优惠折扣：</td>";
            echo "<td>-￥" . number_format($cart['discount']['amount'], 2) . "</td>";
            echo "<td></td>";
            echo "</tr>";
        }

        echo "<tr class='total-row'>";
        echo "<td colspan='3'>总计：</td>";
        echo "<td>￥" . number_format($this->getFinalPrice(), 2) . "</td>";
        echo "<td></td>";
        echo "</tr>";
        echo "</tfoot>";

        echo "</table>";
        echo "</div>";
    }
}

// 使用示例
$cart = new SessionCart();

// 添加商品
$cart->addItem(1, "iPhone 14", 5999.00, 1);
$cart->addItem(2, "MacBook Pro", 12999.00, 1, ['color' => '银色', 'storage' => '512GB']);
$cart->addItem(3, "AirPods", 1299.00, 2);

// 显示购物车信息
echo "<div class='cart-summary'>";
echo "<p>商品种类：" . $cart->getItemCount() . " 种</p>";
echo "<p>商品总数：" . $cart->getTotalQuantity() . " 件</p>";
echo "<p>总价：￥" . number_format($cart->getTotalPrice(), 2) . "</p>";
echo "</div>";

// 显示详细购物车
$cart->displayCart();
?>
```

### 示例3：Session Flash消息系统

```php
<?php
// Flash消息系统 - 用于在请求之间传递临时消息
class FlashMessage {
    private $flashKey = 'flash_messages';

    public function __construct() {
        if (session_status() !== PHP_SESSION_ACTIVE) {
            session_start();
        }

        // 初始化Flash消息数组
        if (!isset($_SESSION[$this->flashKey])) {
            $_SESSION[$this->flashKey] = [];
        }
    }

    // 添加Flash消息
    public function add($message, $type = 'info', $title = '') {
        $_SESSION[$this->flashKey][] = [
            'message' => $message,
            'type' => $type,
            'title' => $title,
            'timestamp' => time()
        ];
    }

    // 添加成功消息
    public function success($message, $title = '成功') {
        $this->add($message, 'success', $title);
    }

    // 添加错误消息
    public function error($message, $title = '错误') {
        $this->add($message, 'error', $title);
    }

    // 添加警告消息
    public function warning($message, $title = '警告') {
        $this->add($message, 'warning', $title);
    }

    // 添加信息消息
    public function info($message, $title = '信息') {
        $this->add($message, 'info', $title);
    }

    // 获取所有Flash消息
    public function getAll() {
        $messages = $_SESSION[$this->flashKey] ?? [];
        // 清空Flash消息（一次性显示）
        $_SESSION[$this->flashKey] = [];
        return $messages;
    }

    // 检查是否有Flash消息
    public function hasMessages() {
        return !empty($_SESSION[$this->flashKey]);
    }

    // 获取特定类型的Flash消息
    public function getByType($type) {
        $messages = [];
        $remaining = [];

        foreach ($_SESSION[$this->flashKey] as $message) {
            if ($message['type'] === $type) {
                $messages[] = $message;
            } else {
                $remaining[] = $message;
            }
        }

        $_SESSION[$this->flashKey] = $remaining;
        return $messages;
    }

    // 显示Flash消息
    public function display() {
        $messages = $this->getAll();

        if (empty($messages)) {
            return;
        }

        echo "<div class='flash-messages'>";

        foreach ($messages as $msg) {
            $cssClass = "flash-{$msg['type']}";
            $title = $msg['title'] ? "<strong>{$msg['title']}: </strong>" : '';

            echo "<div class='$cssClass'>";
            echo "$title" . htmlspecialchars($msg['message']);
            echo "</div>";
        }

        echo "</div>";
    }

    // 显示为HTML和JavaScript
    public function displayWithJS() {
        $messages = $this->getAll();

        if (empty($messages)) {
            return;
        }

        echo "<script>";
        echo "document.addEventListener('DOMContentLoaded', function() {";

        foreach ($messages as $msg) {
            $safeMessage = addslashes(htmlspecialchars($msg['message']));
            $safeTitle = addslashes(htmlspecialchars($msg['title']));
            $jsType = $this->getJSType($msg['type']);

            echo "showFlashMessage('$safeMessage', '$jsType', '$safeTitle');";
        }

        echo "});";
        echo "</script>";

        // 输出必要的CSS和JavaScript
        $this->outputAssets();
    }

    // 获取JavaScript类型映射
    private function getJSType($type) {
        $mapping = [
            'success' => 'success',
            'error' => 'error',
            'warning' => 'warning',
            'info' => 'info'
        ];

        return $mapping[$type] ?? 'info';
    }

    // 输出CSS和JavaScript资源
    private function outputAssets() {
        static $assetsOutputted = false;

        if ($assetsOutputted) {
            return;
        }

        echo "<style>";
        echo ".flash-messages { margin: 20px 0; }";
        echo ".flash-success { background-color: #d4edda; color: #155724; padding: 15px; border: 1px solid #c3e6cb; border-radius: 4px; margin-bottom: 10px; }";
        echo ".flash-error { background-color: #f8d7da; color: #721c24; padding: 15px; border: 1px solid #f5c6cb; border-radius: 4px; margin-bottom: 10px; }";
        echo ".flash-warning { background-color: #fff3cd; color: #856404; padding: 15px; border: 1px solid #ffeaa7; border-radius: 4px; margin-bottom: 10px; }";
        echo ".flash-info { background-color: #d1ecf1; color: #0c5460; padding: 15px; border: 1px solid #bee5eb; border-radius: 4px; margin-bottom: 10px; }";
        echo "</style>";

        echo "<script>";
        echo "function showFlashMessage(message, type, title) {";
        echo "    // 创建消息元素";
        echo "    const div = document.createElement('div');";
        echo "    div.className = 'flash-' + type;";
        echo "    div.innerHTML = (title ? '<strong>' + title + ': </strong>' : '') + message;";
        echo "    ";
        echo "    // 添加到页面顶部";
        echo "    const container = document.querySelector('.flash-messages') || document.body;";
        echo "    container.insertBefore(div, container.firstChild);";
        echo "    ";
        echo "    // 5秒后自动消失";
        echo "    setTimeout(function() {";
        echo "        if (div.parentNode) {";
        echo "            div.parentNode.removeChild(div);";
        echo "        }";
        echo "    }, 5000);";
        echo "}";
        echo "</script>";

        $assetsOutputted = true;
    }
}

// 使用示例
$flash = new FlashMessage();

// 在处理表单后添加消息
if ($_POST['action'] === 'register') {
    if ($registrationSuccess) {
        $flash->success('用户注册成功！请查收邮件激活账户。', '注册成功');
    } else {
        $flash->error('注册失败，请检查输入信息。', '注册失败');
    }
}

// 在其他操作中添加消息
if ($fileUploaded) {
    $flash->success('文件上传成功！', '上传完成');
} elseif ($uploadError) {
    $flash->warning('文件上传失败，请检查文件大小和格式。', '上传警告');
}

// 在页面中显示消息
$flash->displayWithJS();

// 或者在模板中使用
/*
<html>
<head>
    <?php $flash->outputAssets(); ?>
</head>
<body>
    <?php $flash->display(); ?>
    <!-- 页面内容 -->
</body>
</html>
*/
?>
```

## Session安全性

### 1. Session安全最佳实践

```php
<?php
// Session安全配置类
class SecureSession {
    public function __construct() {
        // 配置安全的Session选项
        $this->configureSecureSession();
    }

    private function configureSecureSession() {
        // 只使用Cookie传递Session ID
        ini_set('session.use_only_cookies', 1);

        // 启用严格模式
        ini_set('session.use_strict_mode', 1);

        // 设置HttpOnly标志
        ini_set('session.cookie_httponly', 1);

        // 如果使用HTTPS，启用Secure标志
        if (isset($_SERVER['HTTPS']) && $_SERVER['HTTPS'] === 'on') {
            ini_set('session.cookie_secure', 1);
        }

        // 设置SameSite属性
        ini_set('session.cookie_samesite', 'Strict');

        // 重新生成Session ID
        if (session_status() !== PHP_SESSION_ACTIVE) {
            session_start();
            session_regenerate_id(true);
        }

        // 设置Session过期时间
        ini_set('session.cookie_lifetime', 3600); // 1小时
        ini_set('session.gc_maxlifetime', 3600);  // 1小时

        // 禁用URL传递Session ID
        ini_set('session.use_trans_sid', 0);
    }

    // 验证Session完整性
    public function validateSession() {
        if (session_status() !== PHP_SESSION_ACTIVE) {
            session_start();
        }

        // 检查必要的Session变量
        if (!isset($_SESSION['session_fingerprint'])) {
            $this->createSessionFingerprint();
            return true;
        }

        // 验证Session指纹
        return $this->verifySessionFingerprint();
    }

    // 创建Session指纹
    private function createSessionFingerprint() {
        $fingerprint = [
            'ip_address' => $_SERVER['REMOTE_ADDR'] ?? '',
            'user_agent' => $_SERVER['HTTP_USER_AGENT'] ?? '',
            'created_at' => time()
        ];

        $_SESSION['session_fingerprint'] = $fingerprint;
    }

    // 验证Session指纹
    private function verifySessionFingerprint() {
        $fingerprint = $_SESSION['session_fingerprint'];

        // 检查IP地址（可选，可能会影响移动用户）
        if ($fingerprint['ip_address'] !== ($_SERVER['REMOTE_ADDR'] ?? '')) {
            return false;
        }

        // 检查User-Agent
        if ($fingerprint['user_agent'] !== ($_SERVER['HTTP_USER_AGENT'] ?? '')) {
            return false;
        }

        return true;
    }

    // 定期重新生成Session ID
    public function rotateSessionId() {
        if (session_status() !== PHP_SESSION_ACTIVE) {
            session_start();
        }

        // 每30分钟重新生成一次
        if (!isset($_SESSION['last_rotation'])) {
            $_SESSION['last_rotation'] = time();
        } elseif (time() - $_SESSION['last_rotation'] > 1800) {
            session_regenerate_id(true);
            $_SESSION['last_rotation'] = time();
        }
    }

    // 清理过期的Session
    public function cleanupExpiredSessions() {
        // 这通常在服务器层面配置
        // session.gc_probability = 1
        // session.gc_divisor = 100
        // session.gc_maxlifetime = 3600
    }

    // 设置Session命名空间
    public function setNamespace($namespace) {
        if (session_status() !== PHP_SESSION_ACTIVE) {
            session_start();
        }

        $_SESSION[$namespace] = $_SESSION[$namespace] ?? [];
    }

    // 获取Session命名空间数据
    public function getNamespace($namespace) {
        if (session_status() !== PHP_SESSION_ACTIVE) {
            session_start();
        }

        return $_SESSION[$namespace] ?? [];
    }
}

// 使用安全Session
$secureSession = new SecureSession();

// 验证Session
if (!$secureSession->validateSession()) {
    // Session可能被劫持，强制用户重新登录
    session_destroy();
    header('Location: /login?error=session_invalid');
    exit;
}

// 定期轮换Session ID
$secureSession->rotateSessionId();
?>
```

### 2. 防范Session攻击

```php
<?php
// Session安全防护类
class SessionSecurity {
    private $maxLoginAttempts = 5;
    private $lockoutDuration = 900; // 15分钟

    public function __construct() {
        if (session_status() !== PHP_SESSION_ACTIVE) {
            session_start();
        }
    }

    // 防止Session固定攻击
    public function preventSessionFixation() {
        // 在用户认证后重新生成Session ID
        if (isset($_SESSION['authenticated']) && !isset($_SESSION['id_rotated'])) {
            session_regenerate_id(true);
            $_SESSION['id_rotated'] = true;
        }
    }

    // 防止Session劫持
    public function preventSessionHijacking() {
        // 检查IP地址变化
        if (isset($_SESSION['user_ip'])) {
            $currentIp = $_SERVER['REMOTE_ADDR'];

            // 如果IP地址发生变化，可能存在劫持
            if ($_SESSION['user_ip'] !== $currentIp) {
                // 记录安全事件
                $this->logSecurityEvent('IP地址变化', [
                    'original_ip' => $_SESSION['user_ip'],
                    'current_ip' => $currentIp,
                    'session_id' => session_id()
                ]);

                // 强制用户重新登录
                $this->forceLogout('安全检测：IP地址发生变化');
            }
        } else {
            // 记录初始IP地址
            $_SESSION['user_ip'] = $_SERVER['REMOTE_ADDR'];
        }

        // 检查User-Agent
        if (isset($_SESSION['user_agent'])) {
            $currentAgent = $_SERVER['HTTP_USER_AGENT'];

            if ($_SESSION['user_agent'] !== $currentAgent) {
                $this->forceLogout('安全检测：浏览器信息发生变化');
            }
        } else {
            $_SESSION['user_agent'] = $_SERVER['HTTP_USER_AGENT'];
        }
    }

    // 防止暴力破解
    public function preventBruteForce() {
        $ip = $_SERVER['REMOTE_ADDR'];
        $key = "login_attempts_$ip";

        // 检查是否被锁定
        if (isset($_SESSION[$key . '_locked']) &&
            $_SESSION[$key . '_locked'] > time()) {

            $remainingTime = $_SESSION[$key . '_locked'] - time();
            throw new Exception("账户已被锁定，请 {$remainingTime} 秒后重试");
        }

        // 重置尝试次数（如果时间已过）
        if (isset($_SESSION[$key]) &&
            isset($_SESSION[$key . '_time']) &&
            (time() - $_SESSION[$key . '_time']) > $this->lockoutDuration) {
            unset($_SESSION[$key]);
            unset($_SESSION[$key . '_time']);
        }

        // 记录失败尝试
        if (isset($_SESSION[$key])) {
            $_SESSION[$key]++;
        } else {
            $_SESSION[$key] = 1;
            $_SESSION[$key . '_time'] = time();
        }

        // 检查是否超过最大尝试次数
        if ($_SESSION[$key] >= $this->maxLoginAttempts) {
            $_SESSION[$key . '_locked'] = time() + $this->lockoutDuration;

            $this->logSecurityEvent('暴力破解检测', [
                'ip' => $ip,
                'attempts' => $_SESSION[$key],
                'locked_until' => date('Y-m-d H:i:s', $_SESSION[$key . '_locked'])
            ]);

            throw new Exception("登录失败次数过多，账户已被锁定 {$this->lockoutDuration} 秒");
        }
    }

    // 记录登录成功
    public function recordLoginSuccess($userId) {
        $ip = $_SERVER['REMOTE_ADDR'];
        $key = "login_attempts_$ip";

        // 清除失败记录
        unset($_SESSION[$key]);
        unset($_SESSION[$key . '_time']);
        unset($_SESSION[$key . '_locked']);

        // 记录成功登录
        $_SESSION['login_success'] = [
            'user_id' => $userId,
            'login_time' => time(),
            'ip' => $ip
        ];

        $this->logSecurityEvent('登录成功', [
            'user_id' => $userId,
            'ip' => $ip
        ]);
    }

    // 强制登出
    private function forceLogout($reason) {
        $this->logSecurityEvent('强制登出', [
            'reason' => $reason,
            'session_id' => session_id(),
            'user_data' => $_SESSION
        ]);

        // 清除Session数据
        $_SESSION = [];

        // 删除Session Cookie
        if (ini_get("session.use_cookies")) {
            $params = session_get_cookie_params();
            setcookie(session_name(), '', time() - 42000,
                $params["path"], $params["domain"],
                $params["secure"], $params["httponly"]
            );
        }

        // 销毁Session
        session_destroy();

        // 重定向到登录页面
        header('Location: /login?error=' . urlencode($reason));
        exit;
    }

    // 记录安全事件
    private function logSecurityEvent($event, $data = []) {
        $logEntry = [
            'timestamp' => date('Y-m-d H:i:s'),
            'event' => $event,
            'data' => $data,
            'session_id' => session_id(),
            'ip' => $_SERVER['REMOTE_ADDR'] ?? 'unknown',
            'user_agent' => $_SERVER['HTTP_USER_AGENT'] ?? 'unknown'
        ];

        // 这里可以将日志写入文件或数据库
        error_log(json_encode($logEntry));
    }

    // 获取Session统计信息
    public function getSessionStats() {
        return [
            'session_id' => session_id(),
            'created_at' => date('Y-m-d H:i:s', $_SESSION['login_success']['login_time'] ?? time()),
            'ip_address' => $_SESSION['user_ip'] ?? 'unknown',
            'user_agent' => $_SESSION['user_agent'] ?? 'unknown',
            'is_authenticated' => isset($_SESSION['authenticated']),
            'last_activity' => date('Y-m-d H:i:s', $_SESSION['last_activity'] ?? time())
        ];
    }
}

// 使用安全防护
$sessionSecurity = new SessionSecurity();

// 在每个页面请求中检查
$sessionSecurity->preventSessionHijacking();
$sessionSecurity->preventSessionFixation();

// 在登录尝试中
if ($_POST['action'] === 'login') {
    try {
        $sessionSecurity->preventBruteForce();

        // 验证用户凭据
        if ($loginSuccess) {
            $sessionSecurity->recordLoginSuccess($userId);
            // 设置认证状态
            $_SESSION['authenticated'] = true;
            $_SESSION['user_id'] = $userId;
            echo "登录成功！";
        } else {
            echo "用户名或密码错误！";
        }
    } catch (Exception $e) {
        echo $e->getMessage();
    }
}
?>
```

## 总结

Session是PHP中实现用户状态管理的核心机制，它提供了安全、可靠的方式来在多个页面请求之间存储用户信息。

### 关键要点：

1. **Session存储在服务器端**，比Cookie更安全
2. **必须在任何输出之前调用**`session_start()`
3. **Session ID通过Cookie传递**，也可通过URL传递（不推荐）
4. **定期重新生成Session ID**防止固定攻击
5. **合理设置过期时间**平衡安全性和用户体验

### 最佳实践：

- 使用HTTPS保护Session Cookie
- 设置HttpOnly和Secure标志
- 实现Session超时和清理机制
- 验证Session完整性防止劫持
- 在敏感操作后重新生成Session ID

通过正确使用Session，你可以创建安全、用户友好的Web应用程序。Cookie和Session的结合使用为现代Web应用提供了完整的状态管理解决方案。