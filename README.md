# GarWeb

**GarWeb** là một trình duyệt web gọn nhẹ, tối giản xây dựng bằng **C# (.NET WinForms)** và nhân **Microsoft Edge WebView2 (Chromium)**, đi kèm script PowerShell tự động khởi tạo và biên dịch ra ứng dụng desktop (`GarWeb.exe`).

---

## Tính năng chính

* **Đa tab độc lập:** Mở tab mới (`+` hoặc `Ctrl + T`), chuyển tab mượt mà, đóng tab (`x` hoặc `Ctrl + W`), tự cập nhật tiêu đề tab theo trang web.
* **Tìm kiếm & điều hướng nhanh:** Nhập từ khóa để tìm kiếm trực tiếp bằng **Google** (`google.com/search?q=`), nhập địa chỉ web hoặc dùng các nút `<-`, `->`, `R` (tải lại), `H` (trang chủ), `Google` (tài khoản Google) và phím tắt `Ctrl + L`, `F5`.
* **Lưu dấu trang (Bookmarks):** Lưu trang nhanh bằng nút `*` và truy cập lại ngay trên thanh dấu trang (`GarWeb_Bookmarks.txt`).
* **Chặn quảng cáo & theo dõi (`Ads: Bat / Tat`):** Chặn các tên miền quảng cáo và theo dõi phổ biến ở tầng tài nguyên (`WebResourceRequested`).
* **Chế độ Tor (`Tor: Bat / Tat`):** Cấu hình proxy `socks5://127.0.0.1:9050` cho môi trường WebView2.
* **Quản lý dữ liệu phiên (`Xoa dau vet`):** Xóa cookie, bộ nhớ đệm và lịch sử duyệt web chỉ với một thao tác; lưu dữ liệu cục bộ tại thư mục `GarWeb_Data`.

---

## Yêu cầu chuẩn bị

1. **Để tự build bằng script PowerShell:**
   * Hệ điều hành **Windows**.
   * Đã cài **.NET SDK** (khuyên dùng **.NET 8.0 SDK**).
   * Có kết nối internet để tải gói `Microsoft.Web.WebView2` từ NuGet.
2. **Để chạy file `GarWeb.exe` đã build sẵn:**
   * Hệ điều hành **Windows**.
   * Đã cài **Microsoft Edge WebView2 Runtime** (thường đã có sẵn trên Windows 10/11 cập nhật).

---

## Hướng dẫn cài đặt và build nhanh qua PowerShell (`irm | iex`)

Mở **PowerShell** trên Windows và chạy lệnh sau:

```powershell
irm "[https://raw.githubusercontent.com/anhduytan2000-netizen/garweb/main/code](https://raw.githubusercontent.com/anhduytan2000-netizen/garweb/main/code)" | iex
