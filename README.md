# bai-tap-8

## Vạn Binh Khí Lục

Trang tra cứu skin vũ khí và công cụ trong resource pack **Vạn Binh Chủng**: tìm theo tên (có dấu hoặc không dấu), lọc theo bộ skin và loại món, copy tên đổi ở đe, xem chi tiết từng skin và xoay model 3D ngay trên trang.

- 154 skin, 162 tên đổi ở đe, 1.933 case đổi tên từ 47 file định nghĩa món.
- `index.html` cùng các file `data-*.js` là bản tự chứa: dữ liệu skin, model compact, texture và thumbnail đều nhúng dạng text/data URI trong các file này, mở tĩnh trên GitHub Pages/Vercel hoặc trực tiếp từ máy (giữ các file cùng thư mục) đều chạy, không cần thư mục asset ngoài. Dữ liệu được chia thành nhiều file JS vì giới hạn kích thước khi đẩy lên GitHub.
- Cách dùng: ở đe, đổi tên vũ khí/công cụ thành tên liệt kê trên trang để áp skin; mỗi skin chỉ áp dụng cho một số loại món nhất định, bấm vào skin để xem chi tiết.

Dữ liệu trích xuất từ resource pack Vạn Binh Chủng (`VanBinhChung.zip`). Model và texture thuộc về tác giả pack gốc (nongko, EliteCreatures…); bản này được đăng với xác nhận của người dùng rằng đã có phép dùng asset.
