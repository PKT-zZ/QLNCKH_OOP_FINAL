# Chạy ứng dụng Quản lý nghiên cứu khoa học

Bản phát hành Windows x64, cấu hình Release, từ commit `3c335d92243a93c0676a919231a79f7c7abb1c86`.

## Mở ứng dụng

1. Dùng Windows x64 có **.NET 8 Runtime x64**. Có thể xác nhận bằng `dotnet --list-runtimes`, tìm dòng `Microsoft.NETCore.App 8.0.x` của bản x64.
2. Mở thư mục `release/win-x64` trong repo đã clone. Giữ `config/appsettings.json` và `Data/seed.json` ở các thư mục con cạnh `QLNCKH_OOP_FINAL.exe`.
3. Mở EXE từ PowerShell hoặc chạy trực tiếp. Lần đầu chương trình sao chép dữ liệu mẫu thành `data/nckh.json` cạnh EXE.

EXE đã gộp các thành phần của ứng dụng theo chế độ single-file, framework-dependent. Cấu hình và dữ liệu mẫu là hai tệp riêng. Xem [hướng dẫn đóng gói của Microsoft](https://learn.microsoft.com/en-us/dotnet/core/deploying/single-file/overview).

## Kiểm thử nhanh trên Windows

Để thử lại từ dữ liệu mẫu, tạo một thư mục có quyền ghi rồi sao chép EXE, thư mục `config` và tệp `Data/seed.json` vào đúng vị trí tương đối.

1. Mở PowerShell trong thư mục chứa EXE và khởi động ứng dụng.

   ```powershell
   .\QLNCKH_OOP_FINAL.exe
   ```

2. Dùng vai trò **Chuyên viên** mặc định hoặc chọn **2 → 1** để chuyển vai. Chọn **21**, nhập `P002` rồi nhấn Enter ở ô trạng thái. Kỳ vọng đề tài `Active`, kinh phí **120.000.000 đồng**.
3. Chọn **9**, lần lượt nhập `A004`, `P002`, `F01`, `1000000` và `2026-11-28`. Mã `A004` chưa có trong dữ liệu mẫu. Tổng kinh phí mới phải là **121.000.000 đồng**. Chọn **0** để thoát.
4. Mở lại cùng EXE. Dùng **21** tra lại `P002`, kiểm tra vẫn là **121.000.000 đồng**. Xác nhận `data/nckh.json` nằm cạnh EXE.

Nhóm đã mở EXE và tra cứu P002 thành công trên cả hai máy chạy Windows 11 x64. Kịch bản tích hợp 39 lượt đã khớp dự kiến trên máy đóng gói.
