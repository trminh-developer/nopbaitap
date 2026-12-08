# Nộp Bài Tập Trực Tuyến

## Tính năng chính

- **Thông tin người nộp**: Nhập **Họ và tên** (bắt buộc), **Pháp danh** (không bắt buộc), chọn **Bậc**, và chọn **Ngày nộp** (chỉ mở khóa sau khi đã chọn Bậc).
- **Phân loại tự động trên Drive**: File được lưu vào thư mục `<Bậc>/<DD>/<MM>/<YYYY>` với tên `<Pháp danh>_<Họ tên>_<Tên file>` (hoặc `<Họ tên>_<Tên file>` nếu không nhập Pháp danh).
- **Tải lên file dung lượng lớn**: Hỗ trợ kéo-thả hoặc chọn tối đa **10 file** cùng lúc (tối đa **1 GB / file**), chia nhỏ từng chunk 8 MB theo giao thức [resumable upload của Google Drive](https://developers.google.com/workspace/drive/api/guides/manage-uploads#resumable) để phù hợp giới hạn Google Apps Script.
- **Thông báo kết quả**: Hiển thị tiến trình tải lên theo thời gian thực; khi hoàn tất sẽ hiện thông báo giữa màn hình kèm liên kết mở file trên Drive (tự động đóng sau 10 giây khi nộp thành công).

## Chạy demo cục bộ

```sh
npx serve . -l 5173
```

Sau đó mở trình duyệt tại <http://127.0.0.1:5173>.

## Cấu hình & Triển khai

1. Mở [GoogleAppsScript.gs](GoogleAppsScript.gs), cập nhật `UPLOAD_FOLDER_ID` thành ID thư mục Google Drive đích.
2. Triển khai dự án Apps Script dưới dạng **Web app** (**Execute as: Me**, **Who has access: Anyone**).
3. Sao chép URL `/exec` và cập nhật hằng số `API_URL` trong [app.js](app.js).
4. **GitHub Pages**: Workflow `.github/workflows/deploy.yml` tự động xuất bản từ thư mục gốc khi push lên nhánh `main` (chọn **Source: GitHub Actions** tại **Settings → Pages**).

## Test

Chạy bộ test mô phỏng:

```sh
node --test tests/upload.test.cjs
```

Kiểm tra kết nối và phiên bản API Apps Script đang cấu hình bằng request thực:

```sh
node scripts/check-api.cjs
```
