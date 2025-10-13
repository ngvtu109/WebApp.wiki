<html>
<body>
<!--StartFragment--><p>Tôi đã nhận yêu cầu của bạn. Đây là toàn bộ nội dung bạn gửi, được định dạng lại dưới dạng Markdown mà không có bất kỳ biểu tượng (icon) nào.</p><p></p><h1>User Story 7: Database</h1><p></p><p></p><h2>I. Miêu tả</h2><p></p><p></p><h3>A. Khái niệm Cơ sở dữ liệu trong thiết kế web</h3><p></p><p>Cơ sở dữ liệu (Database) là <b>hệ thống lưu trữ có tổ chức</b> các dữ liệu mà website sử dụng.</p><p>Trong web động, mọi thông tin như người dùng, sản phẩm, bài viết… đều được lưu trong database để có thể cập nhật và truy xuất linh hoạt.</p><p></p><h3>B. Các loại Hệ quản trị Cơ sở dữ liệu (DBMS)</h3><p></p><div class="horizontal-scroll-wrapper"><div class="table-block-component"><response-element class="" ng-version="0.0.0-PLACEHOLDER"><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!---->
Loại DBMS | Đặc điểm | Ứng dụng phổ biến
-- | -- | --
MySQL/MariaDB | Dữ liệu dạng quan hệ, dùng SQL | WordPress, Laravel, Joomla
PostgreSQL | Mạnh, mở rộng tốt | Django, hệ thống lớn
SQLite | Nhẹ, lưu file .db | Mobile apps, demo
MongoDB | Dữ liệu dạng NoSQL (JSON-like) | Node.js, real-time apps

</div><div _ngcontent-ng-c2116588436="" hide-from-message-actions="" class="table-footer hide-from-message-actions ng-star-inserted"><button _ngcontent-ng-c2116588436="" mat-button="" class="mdc-button mat-mdc-button-base export-sheets-button-container mat-mdc-button mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" jslog="184701;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_876fab1b116be3cd&quot;,&quot;c_1e85fa9e2fd7f9da&quot;,null,null,null,null,null,null,1,null,null,null,0]]"><span class="mat-mdc-button-persistent-ripple mdc-button__ripple"></span><span class="mdc-button__label"><span _ngcontent-ng-c2116588436="" class="export-sheets-button"><span _ngcontent-ng-c2116588436="" class="export-sheets-icon"><mat-icon _ngcontent-ng-c2116588436="" role="img" fonticon="drive_spreadsheet" class="mat-icon notranslate google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="drive_spreadsheet"></mat-icon></span><span _ngcontent-ng-c2116588436="">Xuất sang Trang tính</span></span></span><span class="mat-focus-indicator"></span><span class="mat-mdc-button-touch-target"></span></button><!----><!----></div><!----></div><!----></table-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element></div></div><p></p><h3>C. Khóa chính và Khóa ngoại</h3><p></p><ul><li><p><b>Khóa chính (Primary key):</b> Duy nhất cho mỗi dòng (ví dụ: <code>id</code>)</p></li><li><p><b>Khóa ngoại (Foreign key):</b> Liên kết với bảng khác (ví dụ: <code>user_id</code> trong <code>orders</code>)</p></li></ul><p></p><h2>II. Kỹ thuật Nâng cao (E)</h2><p></p><p></p><h3>1. ORM (Object Relational Mapping)</h3><p></p><p>Cho phép thao tác với DB bằng đối tượng thay vì viết SQL thủ công.</p><ul><li><p><b>Ví dụ:</b></p><ul><li><p>Laravel → Eloquent</p></li><li><p>Node.js → Sequelize, Prisma</p></li><li><p>Django → Django ORM</p></li></ul></li></ul><response-element class="" ng-version="0.0.0-PLACEHOLDER"><!----><!----><!----><!----><code-block _nghost-ng-c587068631="" class="ng-tns-c587068631-117 ng-star-inserted" style=""><!----><!----><div _ngcontent-ng-c587068631="" class="code-block ng-tns-c587068631-117 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_876fab1b116be3cd&quot;,&quot;c_1e85fa9e2fd7f9da&quot;,null,&quot;rc_300dded259772450&quot;,null,null,&quot;vi&quot;,null,1,null,null,1,0]]" style="display: block;" data-hveid="0" decode-data-ved="1" data-ved="0CAAQhtANahgKEwiuvJrevZ6QAxUAAAAAHQAAAAAQ7wE"><div _ngcontent-ng-c587068631="" class="code-block-decoration header-formatted gds-title-s ng-tns-c587068631-117 ng-star-inserted" style=""><span _ngcontent-ng-c587068631="" class="ng-tns-c587068631-117">PHP</span><div _ngcontent-ng-c587068631="" class="buttons ng-tns-c587068631-117 ng-star-inserted"><button _ngcontent-ng-c587068631="" aria-label="Sao chép mã" mat-icon-button="" mattooltip="Sao chép mã" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c587068631-117 mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_876fab1b116be3cd&quot;,&quot;c_1e85fa9e2fd7f9da&quot;,null,&quot;rc_300dded259772450&quot;,null,null,&quot;vi&quot;,null,1,null,null,1,0]];mutable:true"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple"></span><mat-icon _ngcontent-ng-c587068631="" role="img" fonticon="content_copy" class="mat-icon notranslate google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="content_copy"></mat-icon><span class="mat-focus-indicator"></span><span class="mat-mdc-button-touch-target"></span></button><!----><!----></div><!----></div><!----><div _ngcontent-ng-c587068631="" class="formatted-code-block-internal-container ng-tns-c587068631-117"><div _ngcontent-ng-c587068631="" class="animated-opacity ng-tns-c587068631-117"><pre _ngcontent-ng-c587068631="" class="ng-tns-c587068631-117"><code _ngcontent-ng-c587068631="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c587068631-117"><span class="hljs-comment">// Laravel - Eloquent</span>
<span class="hljs-variable">$user</span> = User::where(<span class="hljs-string">'email'</span>, <span class="hljs-string">'example@gmail.com'</span>)-&gt;first();
</code></pre><!----></div></div></div><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><p></p><h3>2. Prepared Statements</h3><p></p><p>Tránh lỗi bảo mật như <b>SQL Injection</b>.</p><response-element class="" ng-version="0.0.0-PLACEHOLDER"><!----><!----><!----><!----><code-block _nghost-ng-c587068631="" class="ng-tns-c587068631-118 ng-star-inserted" style=""><!----><!----><div _ngcontent-ng-c587068631="" class="code-block ng-tns-c587068631-118 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_876fab1b116be3cd&quot;,&quot;c_1e85fa9e2fd7f9da&quot;,null,&quot;rc_300dded259772450&quot;,null,null,&quot;vi&quot;,null,1,null,null,1,0]]" style="display: block;" data-hveid="0" decode-data-ved="1" data-ved="0CAAQhtANahgKEwiuvJrevZ6QAxUAAAAAHQAAAAAQ8AE"><div _ngcontent-ng-c587068631="" class="code-block-decoration header-formatted gds-title-s ng-tns-c587068631-118 ng-star-inserted" style=""><span _ngcontent-ng-c587068631="" class="ng-tns-c587068631-118">PHP</span><div _ngcontent-ng-c587068631="" class="buttons ng-tns-c587068631-118 ng-star-inserted"><button _ngcontent-ng-c587068631="" aria-label="Sao chép mã" mat-icon-button="" mattooltip="Sao chép mã" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c587068631-118 mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_876fab1b116be3cd&quot;,&quot;c_1e85fa9e2fd7f9da&quot;,null,&quot;rc_300dded259772450&quot;,null,null,&quot;vi&quot;,null,1,null,null,1,0]];mutable:true"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple"></span><mat-icon _ngcontent-ng-c587068631="" role="img" fonticon="content_copy" class="mat-icon notranslate google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="content_copy"></mat-icon><span class="mat-focus-indicator"></span><span class="mat-mdc-button-touch-target"></span></button><!----><!----></div><!----></div><!----><div _ngcontent-ng-c587068631="" class="formatted-code-block-internal-container ng-tns-c587068631-118"><div _ngcontent-ng-c587068631="" class="animated-opacity ng-tns-c587068631-118"><pre _ngcontent-ng-c587068631="" class="ng-tns-c587068631-118"><code _ngcontent-ng-c587068631="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c587068631-118"><span class="hljs-comment">// Ví dụ (PHP – MySQLi):</span>
<span class="hljs-variable">$stmt</span> = <span class="hljs-variable">$conn</span>-&gt;prepare(<span class="hljs-string">"SELECT * FROM users WHERE email = ?"</span>);
<span class="hljs-variable">$stmt</span>-&gt;bind_param(<span class="hljs-string">"s"</span>, <span class="hljs-variable">$email</span>);
<span class="hljs-variable">$stmt</span>-&gt;execute();
</code></pre><!----></div></div></div><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><p></p><h3>3. Migration và Seeder</h3><p></p><ul><li><p><b>Migration:</b> Tạo bảng, cập nhật cấu trúc bảng bằng code.</p></li><li><p><b>Seeder:</b> Tạo dữ liệu mẫu nhanh chóng.</p></li></ul><response-element class="" ng-version="0.0.0-PLACEHOLDER"><!----><!----><!----><!----><code-block _nghost-ng-c587068631="" class="ng-tns-c587068631-119 ng-star-inserted" style=""><!----><!----><div _ngcontent-ng-c587068631="" class="code-block ng-tns-c587068631-119 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_876fab1b116be3cd&quot;,&quot;c_1e85fa9e2fd7f9da&quot;,null,&quot;rc_300dded259772450&quot;,null,null,&quot;vi&quot;,null,1,null,null,1,0]]" style="display: block;" data-hveid="0" decode-data-ved="1" data-ved="0CAAQhtANahgKEwiuvJrevZ6QAxUAAAAAHQAAAAAQ8QE"><div _ngcontent-ng-c587068631="" class="code-block-decoration header-formatted gds-title-s ng-tns-c587068631-119 ng-star-inserted" style=""><span _ngcontent-ng-c587068631="" class="ng-tns-c587068631-119">Bash</span><div _ngcontent-ng-c587068631="" class="buttons ng-tns-c587068631-119 ng-star-inserted"><button _ngcontent-ng-c587068631="" aria-label="Sao chép mã" mat-icon-button="" mattooltip="Sao chép mã" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c587068631-119 mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_876fab1b116be3cd&quot;,&quot;c_1e85fa9e2fd7f9da&quot;,null,&quot;rc_300dded259772450&quot;,null,null,&quot;vi&quot;,null,1,null,null,1,0]];mutable:true"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple"></span><mat-icon _ngcontent-ng-c587068631="" role="img" fonticon="content_copy" class="mat-icon notranslate google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="content_copy"></mat-icon><span class="mat-focus-indicator"></span><span class="mat-mdc-button-touch-target"></span></button><!----><!----></div><!----></div><!----><div _ngcontent-ng-c587068631="" class="formatted-code-block-internal-container ng-tns-c587068631-119"><div _ngcontent-ng-c587068631="" class="animated-opacity ng-tns-c587068631-119"><pre _ngcontent-ng-c587068631="" class="ng-tns-c587068631-119"><code _ngcontent-ng-c587068631="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c587068631-119">php artisan make:migration create_products_table
php artisan db:seed
</code></pre><!----></div></div></div><!----><!----></code-block><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></response-element><p></p><h3>4. Caching dữ liệu</h3><p></p><p>Dùng <b>Redis/Memcached</b> để cache kết quả truy vấn, giảm tải DB và tăng hiệu suất website (ví dụ: trang sản phẩm hot truy cập nhiều).</p><p></p><h2>III. Bảo mật Cơ sở dữ liệu (F)</h2><p></p><ul><li><p><b>Không để lộ thông tin kết nối DB</b> (host, user, password). Dùng file <b><code>.env</code></b> để lưu cấu hình môi trường.</p></li><li><p>Sử dụng chuẩn mã hóa mật khẩu (Ví dụ: <b><code>bcrypt</code></b> hoặc <b><code>argon2</code></b> thay vì lưu mật khẩu gốc).</p></li><li><p><b>Giới hạn quyền truy cập:</b> Người dùng database chỉ nên có quyền tối thiểu cần thiết.</p></li><li><p>Backup dữ liệu định kỳ.</p></li></ul><p></p><h2>IV. Ví dụ thực tế (Web bán hàng - Laravel + MySQL) (G)</h2><p></p><p>Cấu trúc bảng:</p><response-element class="" ng-version="0.0.0-PLACEHOLDER"><!----><!----><!----><!----><code-block _nghost-ng-c587068631="" class="ng-tns-c587068631-120 ng-star-inserted" style=""><!----><!----><div _ngcontent-ng-c587068631="" class="code-block ng-tns-c587068631-120 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" jslog="223238;track:impression,attention;BardVeMetadataKey:[[&quot;r_876fab1b116be3cd&quot;,&quot;c_1e85fa9e2fd7f9da&quot;,null,&quot;rc_300dded259772450&quot;,null,null,&quot;vi&quot;,null,1,null,null,1,0]]" style="display: block;" data-hveid="0" decode-data-ved="1" data-ved="0CAAQhtANahgKEwiuvJrevZ6QAxUAAAAAHQAAAAAQ8gE"><div _ngcontent-ng-c587068631="" class="code-block-decoration header-formatted gds-title-s ng-tns-c587068631-120 ng-star-inserted" style=""><span _ngcontent-ng-c587068631="" class="ng-tns-c587068631-120">SQL</span><div _ngcontent-ng-c587068631="" class="buttons ng-tns-c587068631-120 ng-star-inserted"><button _ngcontent-ng-c587068631="" aria-label="Sao chép mã" mat-icon-button="" mattooltip="Sao chép mã" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c587068631-120 mat-unthemed ng-star-inserted" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" mat-ripple-loader-centered="" jslog="179062;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_876fab1b116be3cd&quot;,&quot;c_1e85fa9e2fd7f9da&quot;,null,&quot;rc_300dded259772450&quot;,null,null,&quot;vi&quot;,null,1,null,null,1,0]];mutable:true"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple"></span><mat-icon _ngcontent-ng-c587068631="" role="img" fonticon="content_copy" class="mat-icon notranslate google-symbols mat-ligature-font mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" data-mat-icon-name="content_copy"></mat-icon><span class="mat-focus-indicator"></span><span class="mat-mdc-button-touch-target"></span></button><!----><!----></div><!----></div><!----><div _ngcontent-ng-c587068631="" class="formatted-code-block-internal-container ng-tns-c587068631-120"><div _ngcontent-ng-c587068631="" class="animated-opacity ng-tns-c587068631-120"><pre _ngcontent-ng-c587068631="" class="ng-tns-c587068631-120"><code _ngcontent-ng-c587068631="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c587068631-120"><span class="hljs-keyword">CREATE</span> <span class="hljs-keyword">TABLE</span> users (
  id <span class="hljs-type">INT</span> AUTO_INCREMENT <span class="hljs-keyword">PRIMARY</span> KEY,
  name <span class="hljs-type">VARCHAR</span>(<span class="hljs-number">255</span>),
  email <span class="hljs-type">VARCHAR</span>(<span class="hljs-number">255</span>),
  password <span class="hljs-type">VARCHAR</span>(<span class="hljs-number">255</span>)
);


<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        // Bảng users
        Schema::create('users', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('email')->unique();
            $table->timestamp('email_verified_at')->nullable();
            $table->string('password');
            $table->rememberToken();
            $table->timestamps();
        });

        // Bảng fruits - thông tin các loại trái cây
        Schema::create('fruits', function (Blueprint $table) {
            $table->id();
            $table->string('name');              // Tên trái cây
            $table->string('category');          // Loại: nhiệt đới, ôn đới, hàn đới
            $table->decimal('price', 10, 2);     // Giá tiền
            $table->string('origin')->nullable();// Xuất xứ
            $table->integer('stock')->default(0);// Số lượng tồn kho
            $table->timestamps();
        });

        // Bảng orders - đơn hàng
        Schema::create('orders', function (Blueprint $table) {
            $table->id();
            $table->foreignId('user_id')
                ->constrained()
                ->onDelete('cascade');           // Người mua
            $table->decimal('total_price', 12, 2); // Tổng tiền đơn
            $table->string('status')->default('pending'); // Trạng thái: pending, completed, cancelled
            $table->timestamps();
        });

        // Bảng order_items - chi tiết từng loại trái cây trong đơn hàng
        Schema::create('order_items', function (Blueprint $table) {
            $table->id();
            $table->foreignId('order_id')
                ->constrained()
                ->onDelete('cascade');           // Liên kết đến đơn hàng
            $table->foreignId('fruit_id')
                ->constrained('fruits')
                ->onDelete('cascade');           // Liên kết đến trái cây
            $table->integer('quantity');         // Số lượng mua
            $table->decimal('price', 10, 2);     // Giá tại thời điểm mua
            $table->timestamps();
        });

        // Bảng password_reset_tokens
        Schema::create('password_reset_tokens', function (Blueprint $table) {
            $table->string('email')->primary();
            $table->string('token');
            $table->timestamp('created_at')->nullable();
        });

        // Bảng sessions
        Schema::create('sessions', function (Blueprint $table) {
            $table->string('id')->primary();
            $table->foreignId('user_id')->nullable()->index();
            $table->string('ip_address', 45)->nullable();
            $table->text('user_agent')->nullable();
            $table->longText('payload');
            $table->integer('last_activity')->index();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('sessions');
        Schema::dropIfExists('password_reset_tokens');
        Schema::dropIfExists('order_items');
        Schema::dropIfExists('orders');
        Schema::dropIfExists('fruits');
        Schema::dropIfExists('users');
    }
};
