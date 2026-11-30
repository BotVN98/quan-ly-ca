# Quản lý công việc

Ứng dụng web cài được lên điện thoại (PWA) để theo dõi **đơn online**, **giá vốn / doanh thu** và **tình hình Tươi sống** từ các file Excel báo cáo. Chạy hoàn toàn trên trình duyệt, không cần máy chủ, không cần tài khoản.

## Tính năng

| Tab | Dùng để |
|---|---|
| **Trang chủ** | Trung tâm dữ liệu: mở nhanh các báo cáo nguồn, xem đã nạp bao nhiêu file |
| **Tổng quan** | Chỉ số chính của đơn online, biểu đồ theo trạng thái, siêu thị, ngày, đúng hạn / trễ hạn |
| **Đơn hàng** | Tìm theo mã đơn, khách, địa chỉ. Lọc nhiều điều kiện, chia sẻ danh sách dưới dạng ảnh |
| **Báo cáo** | Chia theo Siêu thị, Hình thức, QLTP và Ngày |
| **Fresh QLTP** | Doanh thu so với mục tiêu theo ngày và theo tháng: Tổng quan, Siêu thị, Ngành hàng, Tháng. Xuất ảnh để gửi nhóm |

Mức đánh giá ở Fresh QLTP (doanh thu so với mục tiêu):

- 🔴 **Cần bán gấp**: dưới 90%
- 🟡 **Chú ý**: 90% đến 95%
- 🟢 **Duy trì**: trên 95%

Ngoài ra:

- Giao diện sáng / tối, dùng tốt trên màn hình hẹp.
- Nhắc cập nhật đơn định kỳ (bật trong menu **Tiện ích**). Không báo trong khung 17h–18h.
- Mở được khi mất mạng sau lần tải đầu tiên.

## Cách dùng

1. Mở báo cáo nguồn từ tab **Trang chủ**.
2. Tải file Excel (`.xlsx`, `.xls` hoặc `.csv`) rồi bấm nút **⬆** trên đầu app để nạp.
3. Chuyển giữa các tab để xem số liệu. Dùng **Chia sẻ ảnh** để gửi kết quả.

Dữ liệu được lưu **trên chính máy bạn** (localStorage), không gửi đi đâu. Vì vậy:

- Mỗi máy có dữ liệu riêng, không tự đồng bộ giữa các máy.
- Bộ nhớ trình duyệt có giới hạn (khoảng 5 MB). Khi đầy, app sẽ báo "Bộ nhớ máy đầy"; lúc đó hãy nạp lại file nhỏ hơn hoặc xóa dữ liệu cũ.

## Cài lên điện thoại

- **iPhone (Safari):** mở link, bấm **Chia sẻ**, chọn **Thêm vào Màn hình chính**, rồi **Thêm**.
- **Android (Chrome):** mở link, bấm menu **⋮**, chọn **Thêm vào Màn hình chính** hoặc **Cài đặt ứng dụng**.

Mở app **một lần khi có mạng** để nó lưu sẵn thư viện và font, sau đó mới dùng được khi mất mạng.

## Đưa lên GitHub Pages

1. Tải các file sau lên nhánh `main`, đặt ở thư mục gốc:
   - `index.html`
   - `sw.js`
   - `manifest.json`
   - `.nojekyll`
   - `icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`
   - `splash.png` (tùy chọn: ảnh màn hình chào, thiếu thì app tự bỏ qua)
2. Vào **Settings, Pages**, chọn **Branch: main**, **Folder: / (root)**, bấm **Save**.
3. Link của app có dạng `https://<tên-tài-khoản>.github.io/quan-ly-ca/`.

> Repo đang để **Public**: bất kỳ ai có link đều xem được mã nguồn. Đừng đưa dữ liệu thật hay khóa bí mật vào repo.

## Cập nhật phiên bản

Sau khi sửa `index.html`, hãy đổi số phiên bản ở dòng đầu của `sw.js` (ví dụ `VER='v2'` thành `VER='v3'`). Máy đã cài sẽ xóa bộ nhớ đệm cũ và tải bản mới. Nếu không đổi, một số máy có thể còn hiện bản cũ.

## Cấu trúc

```
index.html      Toàn bộ giao diện và xử lý (một file duy nhất)
sw.js           Bộ nhớ đệm để chạy offline và thông báo
manifest.json   Tên, màu và icon khi cài app
icon*.png       Icon ứng dụng
```

## Công nghệ

HTML, CSS và JavaScript thuần, không cần bước build. Thư viện nạp từ CDN và được lưu lại để dùng offline:

- [SheetJS](https://sheetjs.com/) 0.18.5: đọc file Excel
- [Chart.js](https://www.chartjs.org/) 4.4.1: biểu đồ
- [html2canvas](https://html2canvas.hertzen.com/) 1.4.1: xuất ảnh
- Font Be Vietnam Pro (Google Fonts)

