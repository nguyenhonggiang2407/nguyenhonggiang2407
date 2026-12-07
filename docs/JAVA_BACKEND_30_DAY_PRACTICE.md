# 30-day Java Backend practice plan

For Nguyễn Hồng Giang · 30–45 minutes/day · Vietnamese explanations

Mục tiêu: tự đọc, giải thích, sửa và kiểm thử mã nguồn hiện có. Mỗi bài thực hiện trên nhánh riêng, không dùng dữ liệu production. Không có lời giải hoàn chỉnh trong tài liệu này.

## Cách học mỗi ngày

- 5 phút: đọc yêu cầu và dự đoán hành vi.
- 10 phút: lần theo source, ghi tên file/class/method thật.
- 15–20 phút: tự làm hoặc viết test; chỉ tìm gợi ý khi mắc kẹt.
- 5–10 phút: chạy kiểm tra, ghi kết quả, commit nhỏ nếu phù hợp.
- Nếu không hoàn thành, đánh dấu blocked và ghi nguyên nhân; không ghi pass khi chưa chạy.

## Lịch học

| Ngày | Repo / chủ đề | Bài tập tự thực hiện | Tiêu chí tự kiểm |
|---|---|---|---|
| 1 | RunwayStudio / Git | Clone, tạo nhánh learning/day-01, tìm entry point và chạy ứng dụng local | Ghi lệnh, JDK, kết quả khởi động hoặc lỗi thật |
| 2 | RunwayStudio / Java | Tìm entity sản phẩm; giải thích field, constructor, encapsulation | Tự vẽ quan hệ object |
| 3 | RunwayStudio / OOP | Viết lớp tính tổng giá bằng BigDecimal trong module luyện tập | Test 0, số lẻ, nhiều dòng |
| 4 | RunwayStudio / Spring | Lần theo một request từ controller tới repository | Vẽ sơ đồ và ghi tên method |
| 5 | RunwayStudio / REST | Tự thêm API đọc sản phẩm trong môi trường local | 200 cho ID hợp lệ; 404 cho ID không có |
| 6 | RunwayStudio / Validation | Bổ sung validation cho input thử nghiệm | Input sai trả 4xx, không ghi dữ liệu |
| 7 | RunwayStudio / Unit test | Viết ba test tính giá/validation | Có cả trường hợp lỗi, chạy test thực |
| 8 | RunwayStudio / SQL | Đọc schema và viết JOIN đơn hàng với dòng hàng trên database thử | Không lộ dữ liệu ngoài phạm vi |
| 9 | RunwayStudio / Pagination | Thực hành phân trang và sắp xếp sản phẩm | Không trùng bản ghi giữa hai trang ổn định |
| 10 | RunwayStudio / Transactions | Lần theo checkout; mô tả điều gì xảy ra khi một bước thất bại | Vẽ transaction boundary, chưa sửa luồng thật |
| 11 | RunwayStudio / MySQL | Chạy acceptance test với database thử riêng nếu có | Ghi chính xác pass/fail/blocked; không dùng DB public |
| 12 | YangSlots / Time | Đọc BookingService; tự tạo bảng ví dụ hai khoảng liền kề và chồng nhau | Phân biệt start inclusive/end exclusive |
| 13 | YangSlots / Concurrency | Viết test cho hai yêu cầu cạnh tranh tài nguyên sức chứa 1 | Không tạo hai reservation thành công |
| 14 | YangSlots / Idempotency | Viết test retry cùng request key và thay payload | Không tạo duplicate; kiểm tra 409 khi xung đột |
| 15 | YangSlots / Debugging | Đặt breakpoint hoặc log local để lần theo hold hết hạn | Giải thích clock và trạng thái |
| 16 | YangSlots / Security | Tìm guard session, CSRF, Origin | Ghi hai kiểm thử request hợp lệ và trái phép |
| 17 | YangSlots / Docker | Đọc Dockerfile/compose và chạy local nếu có Docker | Ghi port, volume, user, kết quả thật |
| 18 | CourtMate / Android | Mở source Java, tìm Activity, Repository, DatabaseHelper | Vẽ luồng UI đến SQLite |
| 19 | CourtMate / SQLite | Tìm schema đặt sân và hóa đơn; viết truy vấn read-only trên DB mẫu | Giải thích khóa và quan hệ |
| 20 | CourtMate / Payment | Đọc PR #6 và tự giải thích giới hạn body/HMAC | Nêu tác dụng và giới hạn của test |
| 21 | CourtMate / Testing | Chạy Android unit tests hoặc backend tests trong môi trường local | Ghi lệnh, kết quả và phạm vi |
| 22 | YangHomestay / PostgreSQL | Đọc BookingService và RPC 006; vẽ luồng tính giá | Chỉ rõ server là nguồn giá |
| 23 | YangHomestay / Access | Đọc migration 009 và guard nội bộ | Phân biệt authentication, authorization, RLS |
| 24 | YangRent / API | Tìm dependency kiểm tra role và owner | Giải thích IDOR bằng ví dụ dữ liệu hư cấu |
| 25 | DeskCraft / TypeScript | Đọc kiểu dữ liệu object; thêm bài kiểm thử geometry nhỏ | Test biên và không phá undo |
| 26 | DeskCraft / Frontend | Thêm một kiểm tra keyboard hoặc input validation local | Kiểm thử thao tác bàn phím |
| 27 | GitHub / CI | Đọc workflow RunwayStudio, chỉ ra build/test và trigger | Nêu điều gì CI không chứng minh |
| 28 | RunwayStudio / PR | Chọn một lỗi nhỏ đã tái lập; sửa trên nhánh riêng | Test đỏ trước, xanh sau nếu khả thi; mô tả PR |
| 29 | Interview | Tự trình bày RunwayStudio, YangSlots, CourtMate trong 2 phút mỗi repo | Không đọc thuộc; chỉ nhận phần thực sự hiểu |
| 30 | Review | Chọn một bài làm chưa đạt, tự sửa; tổng hợp bằng chứng 30 ngày | Liệt kê file, test, commit và kiến thức cần học tiếp |

## Nhật ký tự đánh giá

Mỗi ngày ghi: repo, commit nền, file đã đọc, câu hỏi, cách tiếp cận, lệnh chạy, kết quả thật, giới hạn và một điều học được. Không commit mật khẩu, token, file .env hoặc dữ liệu cá nhân.

## Thuật ngữ cần tự giải thích

Transaction — giao dịch; rollback — hoàn tác; concurrency — đồng thời; idempotency — lặp yêu cầu không tạo thêm hiệu ứng; validation — kiểm tra đầu vào; authorization — kiểm tra quyền; regression — lỗi hồi quy; ownership — quyền đối với bản ghi; dependency — phụ thuộc; deployment — triển khai.

Không nộp code AI sinh mà chưa hiểu; phân biệt mã kế thừa, phần tự làm và phần được hỗ trợ.
