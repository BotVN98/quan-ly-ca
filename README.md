Fresh QLTP — PWA dùng chung cho iOS & Android
App quản lý Fresh: giá vốn, doanh thu, checklist quầy thịt cá, báo cáo ảnh, phân kệ & trao sao.
Dùng chung 1 link cho cả tập thể, dữ liệu lưu 15 ngày rồi tự động xóa.

Cách up lên GitHub (2 phút)
Tạo repo mới trên GitHub, ví dụ fresh-qltp
Upload toàn bộ file trong thư mục này lên repo (kéo thả): index.html, manifest.json, sw.js, icons/, .nojekyll
Vào repo > Settings > Pages > Branch: main / Folder: / (root) > Save
Mở link: https://<ten-github-cua-ban>.github.io/fresh-qltp/
Cài app
iPhone (iOS): Mở link bằng Safari > nút Chia sẻ > Thêm vào Màn hình chính > Thêm. Icon hiện đại sẽ hiện ngoài màn hình, mở như app thật, không còn thanh Safari.
Android: Mở link bằng Chrome > menu ⋮ > Thêm vào Màn hình chính / Cài đặt ứng dụng. Hoặc bấm banner “Cài đặt app” trong app.

Dùng chung tập thể
Mở link > Chọn vai trò: Nhân viên / Admin
Nhân viên Fresh: chọn tên, chọn Ca + Khu vực rồi làm checklist:
Bọc kín tất cả khay thịt cá có thể chảy nước
Vệ sinh, lau khô quầy cá trước khi lên hàng mới
Refill đầy đủ, đúng giá, đúng vị trí kệ
Chụp ảnh báo cáo sau khi xong
Admin: vào tab Admin để xem giá vốn, doanh thu, ai xong / chưa xong, lọc theo ngày / tên / ca / khu vực, xem tổng kết 15 ngày
Dữ liệu tự động chỉ giữ 15 ngày. Bản ghi quá 15 ngày tự xóa khi mở app. Ví dụ ghi ngày 28/11 sẽ tự xóa ngày 13/12.
Tính năng chính của Fresh
Theo dõi giá vốn Fresh và doanh thu theo ngày / tuần
Checklist quầy thịt, quầy cá, quầy rau củ
Báo cáo ảnh: chụp ảnh quầy sau khi vệ sinh, sau khi refill
Phân kệ & trao sao: 1 sao sạch gọn, 2 sao đầy đủ đúng giá, tổng 3 sao / ca
Nhắc hết hạn, nhắc đổi giá, nhắc refill hàng bán chạy
Lưu ý quan trọng về “dùng chung” trên GitHub Pages
GitHub Pages là hosting tĩnh, nên bản này lưu dữ liệu trên từng máy (localStorage) + đồng bộ qua nút Xuất / Nhập dữ liệu trong tab Admin để admin gom dữ liệu của mọi người.
Nếu muốn đồng bộ realtime 100% (máy A tick, máy B thấy ngay) thì cần thêm Firebase/Supabase — đã chừa sẵn file firebase-config.js mẫu, chỉ cần dán config là chạy.

File
index.html — toàn bộ app Fresh (1 file, chạy offline)
manifest.json — khai báo PWA cho Android + iOS
sw.js — chạy offline, load nhanh
icons/ — icon 180/192/512/1024 + maskable cho Android + Apple Touch Icon cho iOS
.nojekyll — bắt buộc để GitHub Pages phục vụ đúng file
Tương thích
iOS 15+ / Safari: Add to Home Screen, standalone, safe-area, icon 180
Android 8+ / Chrome: Install PWA, maskable icon, theme color
Màn hình: iPhone SE -> Pro Max, Android nhỏ -> tablet, tự co giãn
