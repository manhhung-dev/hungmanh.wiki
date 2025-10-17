# Sprint Meeting 1:
* Review user stories of Sprint on 22 August 2025
* OK
# Sprint Meeting 2:
## User Story 1: PHP Syntax
As a beginner PHP learner I want to know that a PHP script always starts with So that I can write valid PHP code that runs correctly.

Acceptance Criteria:

PHP code must begin with <?php tag.

PHP code must end with ?> tag (nếu cần, với file PHP thuần có thể bỏ ?>).

Code runs without syntax error in PHP interpreter.

 $duong = "Duong";
        echo $duong . "<br>";

        $age = 19;
        if ($age > 18) {    
            echo "Du tuoi bau cu<br>";
        } else {
            echo "Khong du tuoi<br>";
        }

        $a = 5;
        $b = 10;
        $sum = $a + $b;
        echo "sum = $sum<br>";

<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/b4e48611-c0a1-4370-9602-29ddc145ebac" />
## User Story 2: PHP Programming Control
As a PHP programmer I want to use programming control structures like if, else, switch, for, while, and foreach So that I can control the flow of my application based on conditions and loops.

Acceptance Criteria:

Developer can implement conditional branching using if/else/switch.

Developer can iterate through collections with for, while, foreach.

Control structures execute correctly and produce expected output.
class Test extends Controller
{
    public function index()
    {
        $age = 20;
        $output = '';

        // If - else
        if ($age >= 18) {
            $output .= "Bạn đã đủ tuổi trưởng thành.";
        } else {
            $output .= "Bạn chưa đủ tuổi.";
        }

        $output .= "<br>Số từ 1 đến 5: ";
        for ($i = 1; $i <= 5; $i++) {
            $output .= $i . " ";
        }

        $colors = ["Đỏ", "Xanh", "Vàng"];
        $output .= "<br>Màu sắc: ";
        foreach ($colors as $color) {
            $output .= $color . " ";
        }

        return $output;
    }
}
<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/1edce87f-5995-47cb-bb38-59715439c031" />
## User Story 3: Methods in PHP
As a PHP developer I want to define and use functions/methods in my code So that I can reuse logic, keep my code modular, and improve maintainability.

Acceptance Criteria:

Functions can be defined using function keyword.

Functions accept parameters and return values correctly.

Functions can be reused multiple times within the program.

class Test extends Controller
{
    public function index()
    {
        $age = 20;
        $output = '';

        // If - else
        if ($age >= 18) {
            $output .= "Bạn đã đủ tuổi trưởng thành.<br>";
        } else {
            $output .= "Bạn chưa đủ tuổi.<br>";
        }

        // Vòng lặp for
        $output .= "Số từ 1 đến 5: ";
        for ($i = 1; $i <= 5; $i++) {
            $output .= $i . " ";
        }
        $output .= "<br>";

        // Foreach
        $colors = ["Đỏ", "Xanh", "Vàng"];
        $output .= "Màu sắc: ";
        foreach ($colors as $color) {
            $output .= $color . " ";
        }
        $output .= "<br>";

        // Dùng Calculator
        $calc = new Calculator();
        $output .= "5 + 3 = " . $calc->add(5, 3) . "<br>";
        $output .= "5 - 3 = " . $calc->subtract(5, 3);

        return $output;
    }
}

class Calculator {
    public function add($a, $b) {
        return $a + $b;
    }

    public function subtract($a, $b) {
        return $a - $b;
    }
}
<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/55aaf3f8-712d-4bd9-aa8c-50563b9dc155" />
##  User Story 4: PHP in Web Application Development
As a web developer I want to integrate PHP with HTML, CSS, and databases So that I can build dynamic and interactive web applications that respond to user input.

Acceptance Criteria:

PHP can be embedded inside HTML and executed on the server.

PHP can connect to a database (e.g., MySQL) and retrieve/store data.

The web app displays dynamic content based on user input.

Output is rendered correctly in the browser.
# Sprint Meeting 3: <Module & Review>
## User Strong 5: Route
### Nội dung:
Route (định tuyến): là cách ánh xạ (mapping) một URL tới một hàm xử lý (controller/action) trong ứng dụng web.

Trong PHP thuần: bạn có thể kiểm tra $_SERVER['REQUEST_URI'] và xử lý theo URL.

Trong Laravel (PHP framework): có sẵn hệ thống định tuyến mạnh mẽ để map URL → Controller/Closure.
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/0c75b9e8-8494-423b-8b00-8c9f0b45d558" />
### code:

route/wep.php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\HomeController;
use App\Http\Controllers\ProductController;
use App\Http\Controllers\AuthController;
use App\Http\Controllers\AdminController;
use App\Http\Controllers\CartController;
use App\Http\Controllers\SearchController;

Route::get('/', [HomeController::class, 'index'])->name('home');

// Đăng nhập / đăng ký
Route::get('/login', [AuthController::class, 'showLogin'])->name('login');
Route::post('/login', [AuthController::class, 'login']);
Route::get('/register', [AuthController::class, 'showRegister'])->name('register');
Route::post('/register', [AuthController::class, 'register']);
Route::get('/logout', [AuthController::class, 'logout'])->name('logout');

// Quản lý sản phẩm
Route::get('/products', [ProductController::class, 'index'])->name('products.index');
Route::get('/products/{id}', [ProductController::class, 'detail'])->name('products.detail');
Route::get('/products/{id}/edit', [ProductController::class, 'edit'])->name('products.edit');
Route::post('/products/{id}', [ProductController::class, 'update'])->name('products.update');

// Giỏ hàng
Route::get('/cart', [CartController::class, 'index'])->name('cart');
Route::post('/cart/add/{id}', [CartController::class, 'add'])->name('cart.add');

// Trang admin
Route::middleware(['auth', 'userAccess:admin'])->group(function () {
    Route::get('/admin', [AdminController::class, 'index'])->name('admin.dashboard');
    Route::get('/admin/products', [AdminController::class, 'manageProducts'])->name('admin.products');
});

// Tìm kiếm
Route::get('/search', [SearchController::class, 'search'])->name('search');
## User Strong 6: Controllers
### Nội dung
-Controller là lớp (class) dùng để xử lý yêu cầu (request) từ người dùng.

-Trong Laravel: Controller thường đặt trong thư mục app/Http/Controllers
### code

Http/Controllers/HomeController.php>

<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Product; // Import model Product


class HomeController extends Controller
{

    public function __construct(){
        $this->middleware('auth');
    }
    public function index(){
        // return view('home');

         // Lấy tất cả sản phẩm từ database, sắp xếp theo ngày tạo mới nhất
         $products = Product::orderBy('created_at', 'DESC')->get();

         // Trả về view 'home' với danh sách sản phẩm
         return view('home', compact('products'));
    }

    public function adminHome(){
        return view('dashboard');
    }
}

## User Strong 7: View

*View là phần giao diện hiển thị cho người dùng.
*Trong Laravel, Views thường nằm trong thư mục resources/views.