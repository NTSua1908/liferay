Liferay CE - Docker:

- Docker image tích hợp sẵn với Tomcat
- Sử dụng BladeCLI để tạo project Liferay để phát triển tính năng mới
- Triển khai môi trường dev: build các modules mới thành file jar và copy vào vào container Liferay, Liferay có chế phát hiện modules mới và tự deploy module đó (hot reload)
- Triển khai production: tạo file dockerfile, trong đó pull image Liferay về và copy các file jar của các modules đã phát triển vào container
- Sử dụng PostgreSQL

liferay.workspace.deploy.dir=build/docker/deploy
Lệnh build:

- ./gradlew watch -t
- ./gradlew :modules:hello-world-portlet:deploy -t

http://127.0.0.1:8080/c/portal/login

Thêm một module:

```powershell
blade create -t mvc-portlet -p com.example.mymodule -c MyPortlet my-module-portlet
```

**`blade create`** - Lệnh tạo project/module mới

**`-t mvc-portlet`** - **Template** (loại module)

- `mvc-portlet` - Portlet MVC cơ bản
- `service-builder` - Service với database
- `rest` - REST API
- `api` - Module API thuần
- `panel-app` - Admin panel app
- `theme` - Theme

**`-p com.example.mymodule`** - **Package** name

- Đường dẫn Java package: `com.example.mymodule`
- Tạo cấu trúc: `src/main/java/com/example/mymodule/`

**`-c MyPortlet`** - **Class** name chính

- Tên class Java: `MyPortlet.java`
- Sẽ tạo file: `MyPortlet.java` trong package trên
- Đối với mvc-portlet, class này extends `MVCPortlet`

**`my-module-portlet`** - **Tên thư mục** module

- Tạo folder: `modules/my-module-portlet/`
- Cũng là tên project trong Gradle
- Thường đặt theo dạng `tên-mô-tả-loại`

**Kết quả tạo ra:**

```
modules/my-module-portlet/
  ├── bnd.bnd
  ├── build.gradle
  └── src/main/java/com/example/mymodule/
      └── MyPortlet.java

```

---

Để giải quyết triệt để và đúng nghiệp vụ "Biên tập viên chỉ được viết bài", cách tốt nhất là **Tự tạo một Role mới**. Việc này rất dễ và giúp bạn kiểm soát chính xác họ làm được gì.

Hãy làm theo 3 bước sau (bằng tài khoản Admin `test@liferay.com`):

### Bước 1: Tạo Role "Biên tập viên"

1. Vào **Control Panel** > **Users** > **Roles**.
2. Chọn tab **Site Roles** (Quan trọng: Phải chọn tab này để Role chỉ có tác dụng trong 1 site).
3. Bấm dấu **(+)** để thêm mới.
4. Đặt tên (Title): **Biên tập viên PC07**.
5. Bấm **Save**.

### Bước 2: Cấp quyền cho Role này (Define Permissions)

Sau khi Save, bạn làm tiếp:

1. Bấm vào dấu **3 chấm** bên cạnh role "Biên tập viên PC07" vừa tạo -> Chọn **Define Permissions**.
2. Một màn hình rất nhiều quyền hiện ra. Bạn dùng ô tìm kiếm hoặc menu bên trái để tìm:

- Đi đến: **Site Administration** > **Content & Data** > **Web Content**.

3. Tại đây, bạn tích chọn các quyền sau để họ làm việc thoải mái:

- Mục **General Permissions**: Tích **Access in Site Administration** (Để họ nhìn thấy menu quản trị).
- Mục **Resource Permissions** > **Web Content**: Tích hết (Add Folder, Add Web Content...).
- Mục **Resource Permissions** > **Web Content Article**: Tích **View, Update, Delete, Permissions**.

4. Bấm **Save**.

_(Lúc này bạn đã có một cái "mũ" chức danh có đầy đủ quyền viết bài, nhưng chưa đội lên đầu ai cả)._

### Bước 3: Gán Role

Quay lại chỗ bạn đang vướng lúc nãy:

1. Vào **Site PC07** > **Memberships**.
2. Bấm 3 chấm chỗ user `bientapvien` -> **Assign Site Roles**.
3. Lúc này trong danh sách chắc chắn sẽ xuất hiện role **"Biên tập viên PC07"**.
4. Chọn nó và bấm **Done**.

---

### Kiểm tra lại

Bây giờ bạn login bằng user `bientapvien`.

1. Vào Site PC07.
2. Mở Menu bên trái.
3. Bạn sẽ thấy mục **Content & Data** xuất hiện sáng lên.
4. Nhưng các mục như _Site Builder (tạo trang)_ hay _Users (quản lý người dùng)_ sẽ không thấy. -> **Đúng yêu cầu.**

# setting trang mặc định

Đặt PC07 làm trang chủ mặc định của hệ thống

Làm bằng tài khoản Admin (`test@liferay.com`):

#### Bước 1: Lấy đường dẫn chuẩn của Site PC07

1. Vào Site PC07.
2. Vào **Site Configuration** (hoặc Configuration) > **Site Settings**.
3. Vào mục **Site Configuration** > **Site URL**.
4. Xem phần **Friendly URL**. Ví dụ nó là `/pccc`.
   => Vậy đường dẫn đầy đủ là `/web/pccc`. (Nhớ lấy cái này).

#### Bước 2: Cấu hình Instance Settings

1. Vào **Control Panel** > **Instance Settings**.
2. Vào mục **Platform** > **Instance Configuration**.
3. Trong phần **General**, bạn tìm dòng **Home URL**.
4. Mặc định nó là `/web/guest/home`.
5. Sửa thành: `/web/pc07` (hoặc `/web/pc07/trang-chu` nếu bạn muốn vào thẳng trang con cụ thể).
6. Bấm **Save**.

**Kết quả:** Bây giờ bạn logout ra, login lại bằng `bientapvien`, nó sẽ tự động đưa thẳng vào Site PC07.
