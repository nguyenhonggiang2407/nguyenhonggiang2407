# Kế hoạch phát triển portfolio — 03/12/2026

Ưu tiên YangHomestay, sau đó RunwayStudio và YangSlots, phục vụ thực tập Java
Backend / Full-stack. Mỗi giai đoạn có tiêu chí nghiệm thu; mục đề xuất chưa phải
chức năng đã hoàn thành. Không tự merge main hoặc dùng database production để test.

| Dự án | Bằng chứng mới | Giai đoạn tiếp theo | Tiêu chí nghiệm thu |
|---|---|---|---|
| **YangHomestay** | Giao diện 2.0 đã lên HelioHost; Android Java có APK thử, 22 test và guest catalog/detail được chạy trên Android 15 emulator. Java migration và Android vẫn đang review. | Hoàn thiện quản lý đơn trên Android: chi tiết, trạng thái, hủy khi đủ điều kiện. | Quyền sở hữu do server kiểm tra; chỉ hủy trạng thái cho phép; không gửi lặp; lỗi mạng phải đối chiếu trạng thái; E2E trên backend thử và emulator. |
| **RunwayStudio** | Nhánh phân trang đang review nối Outfit Studio/admin vào API hiện có; giữ bộ phối khi đổi trang/tìm kiếm. | Quy trình trả hàng sau giao với trạng thái hoàn tiền thủ công. | Chốt chính sách trả; owner guard; admin duyệt/nhận; hoàn tồn đúng một lần; history; test MySQL cho concurrency và rollback. |
| **YangSlots** | Có hold năm phút, version và kiểm tra sức chứa trong transaction; hiện API xác nhận/hủy. | Đổi lịch một reservation đã xác nhận trong cùng transaction. | Loại khoảng giờ cũ khỏi phép tính; thiếu sức chứa giữ nguyên lịch cũ; version cũ báo xung đột; hai request không vượt capacity; ICS giữ UID. |

Sau ba giai đoạn này mới mở rộng:

- **YangHomestay:** thông báo trạng thái và offline cho thông tin công khai sau khi
  luồng đăng nhập/đặt/hủy đã được nghiệm thu trên thiết bị. Không cache dữ liệu đơn
  hoặc phiên đăng nhập theo cách làm lộ tài khoản.
- **RunwayStudio:** phân trang Scene editor, batch detail queries và baseline
  hiệu năng; nâng Spring Boot major trong PR riêng. Payment sandbox chỉ triển khai
  khi có provider và test callback/idempotency.
- **YangSlots:** lịch lặp theo tuần hữu hạn, preview xung đột, tạo toàn bộ hoặc
  rollback toàn bộ; hủy một occurrence hoặc phần còn lại. Không cần scheduler
  cho việc tạo trước một tập ngày hữu hạn.

Nguồn để review: [YangHomestay Android PR #8](https://github.com/nguyenhonggiang2407/YangHomestay/pull/8),
[RunwayStudio roadmap](https://github.com/nguyenhonggiang2407/RunwayStudio/blob/feat/studio-admin-pagination-20261203/docs/DEVELOPMENT_NEXT.md),
[YangSlots contract hiện có](https://github.com/nguyenhonggiang2407/YangSlots/blob/main/README.md).
Các đề xuất cần đối chiếu implementation và quy tắc nghiệp vụ trước khi triển khai;
README mô tả chức năng không thay thế kiểm thử mã nguồn.
