## User Story 13: Restful API Request GET

## Mô tả  
Là một quản trị viên, tôi muốn có thể thêm sản phẩm hoa quả mới vào website bán hàng, bao gồm thông tin như tên, giá, mô tả, hình ảnh, loại hoa quả, nhà cung cấp, tình trạng hàng (mới / ngừng kinh doanh) để hiển thị lên trang người dùng.

## API Endpoint  
**POST /api/fruits**

---

## Request (API Request POST)

| Thành phần | Mô tả |
|-------------|-------|
| **Phương thức (Method)** | POST |
| **URL ví dụ** | `/api/fruits` |
| **Mục đích** | Gửi dữ liệu sản phẩm hoa quả mới lên server |
| **Body (payload)** | JSON hoặc FormData bao gồm:<br> - `fruit_name`: Tên hoa quả<br> - `standard_cost`: Giá nhập<br> - `list_price`: Giá bán<br> - `quantity_per_unit`: Số lượng / Đơn vị (VD: “1kg”, “500g”)<br> - `is_fresh`: Hoa quả tươi / cũ<br> - `is_featured`: Có nổi bật không<br> - `description`: Mô tả ngắn<br> - `image`: Ảnh hoa quả<br> - `category_id`: Danh mục hoa quả (VD: Cam, Táo, Nho)<br> - `supplier_id`: Nhà cung cấp |

---

## Controller (FruitController.php)

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Validator;
use App\Models\Fruit;

class FruitController extends Controller
{
    public function store(Request $request)
    {
        // 1. Kiểm tra dữ liệu đầu vào
        $validator = Validator::make($request->all(), [
            'fruit_name'        => 'required|min:3|max:100',
            'standard_cost'     => 'required|numeric|min:0',
            'list_price'        => 'required|numeric|min:0',
            'quantity_per_unit' => 'required|min:1|max:20',
            'is_fresh'          => 'required|boolean',
            'is_featured'       => 'required|boolean',
            'description'       => 'required|min:10|max:500',
            'image'             => 'required|image|mimes:jpg,jpeg,png,gif|max:2048',
            'category_id'       => 'required|exists:categories,id',
            'supplier_id'       => 'required|exists:suppliers,id',
        ], [
            'fruit_name.required' => 'Tên hoa quả là bắt buộc.',
            'fruit_name.min' => 'Tên hoa quả phải có ít nhất 3 ký tự.',
            'fruit_name.max' => 'Tên hoa quả không được vượt quá 100 ký tự.',
            'standard_cost.required' => 'Giá nhập là bắt buộc.',
            'list_price.required' => 'Giá bán là bắt buộc.',
            'quantity_per_unit.required' => 'Số lượng / đơn vị là bắt buộc.',
            'is_fresh.required' => 'Vui lòng chọn tình trạng tươi của hoa quả.',
            'image.required' => 'Ảnh hoa quả là bắt buộc.',
            'category_id.exists' => 'Danh mục không tồn tại.',
            'supplier_id.exists' => 'Nhà cung cấp không tồn tại.',
        ]);

        if ($validator->fails()) {
            return redirect()->back()->withErrors($validator)->withInput();
        }

        // 2. Tạo mới sản phẩm
        $fruit = new Fruit();
        $fruit->fruit_name = $request->fruit_name;
        $fruit->standard_cost = $request->standard_cost;
        $fruit->list_price = $request->list_price;
        $fruit->quantity_per_unit = $request->quantity_per_unit;
        $fruit->is_fresh = $request->is_fresh;
        $fruit->is_featured = $request->is_featured;
        $fruit->description = $request->description;
        $fruit->category_id = $request->category_id;
        $fruit->supplier_id = $request->supplier_id;

        // 3. Upload ảnh
        if ($request->hasFile('image')) {
            $file = $request->file('image');
            $newFileName = date('Ymd_His') . '_' . $file->getClientOriginalName();
            $file->storeAs('uploads/fruits', $newFileName, 'public');
            $fruit->image = $newFileName;
        }

        // 4. Lưu vào DB
        $fruit->save();

        toastify()->success('Thêm hoa quả mới thành công!');
        return redirect()->route('backend.Fruit.index');
    }
}

---

## Model (Fruit.php)

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Fruit extends Model
{
    use HasFactory;

    protected $fillable = [
        'fruit_name',
        'standard_cost',
        'list_price',
        'quantity_per_unit',
        'is_fresh',
        'is_featured',
        'description',
        'image',
        'category_id',
        'supplier_id',
    ];
}


## Route (routes/web.php)
use App\Http\Controllers\FruitController;

Route::prefix('backend')->group(function () {
    Route::get('/fruits', [FruitController::class, 'index'])->name('backend.Fruit.index');
    Route::post('/fruits', [FruitController::class, 'store'])->name('backend.Fruit.store');
});


## Ví dụ payload JSON
{
    "fruit_name": "Dưa hấu không hạt",
    "standard_cost": 15000,
    "list_price": 25000,
    "quantity_per_unit": "1kg",
    "is_fresh": true,
    "is_featured": true,
    "description": "Dưa hấu ngọt, mọng nước, trồng tại Đà Lạt",
    "category_id": 2,
    "supplier_id": 1
}

