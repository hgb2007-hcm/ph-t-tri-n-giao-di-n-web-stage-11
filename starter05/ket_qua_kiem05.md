# Phiếu kết quả kiểm

Họ tên: ...
Lớp: ...
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chrome/Electron 150.0.7871.250

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Không kiểm được: dịch vụ W3C HTML Validator đang offline do sự cố bảo mật công bố ngày 22/12/2026 |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Không kiểm được: dịch vụ W3C CSS Validator đang offline do sự cố bảo mật công bố ngày 22/12/2026 |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ mỗi dòng (8 dòng); 2 cột chân trang mỗi dòng (2 dòng); không cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159 px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Trắng (#ffffff); `.footer-col h2` có 1 lớp (`.footer-col`) + 1 thẻ (`h2`) = (0,1,1), cao hơn `h1, h2, h3` có 1 thẻ = (0,0,1), nên độ ưu tiên cao hơn dù đứng trước |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Xanh mưa (#1f5f8b); cả `h2` và `h1, h2, h3` đều có 1 thẻ = (0,0,1), nên quy tắc ở cuối tệp `h1, h2, h3` thắng vì xuất hiện sau |
