## API GET trong Laravel (PHP)

**Phương thức GET** là phương thức HTTP được sử dụng để **lấy dữ liệu từ máy chủ (server)**.  
Nó không làm thay đổi hoặc ghi dữ liệu lên server, chỉ truy xuất và hiển thị thông tin.

---

### Đặc điểm của phương thức GET

- Dữ liệu được gửi qua **URL** dưới dạng **tham số truy vấn (query parameters)**.  
  Ví dụ:  
- Không thay đổi dữ liệu trên server.  
- Thường dùng để **xem**, **truy xuất**, hoặc **hiển thị thông tin**.  
- Dữ liệu phản hồi (response) thường ở dạng **JSON** hoặc **XML** để client dễ xử lý.  

---

### Cấu hình Route GET trong Laravel

Ví dụ: định nghĩa một route GET để xem danh sách sản phẩm:

```php
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\AdminController;

Route::get('view_product', [AdminController::class, 'view_product'])
  ->middleware(['auth', 'admin']);
