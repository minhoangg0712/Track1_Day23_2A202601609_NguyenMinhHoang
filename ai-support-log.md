# AI Support Log

> Tệp này ghi nhận phạm vi AI đã hỗ trợ cho bài Nestly.

## AI được dùng để

- Brainstorm ứng viên core action và câu hỏi phản biện.
- Gợi ý tên event dạng `object_action` và acceptance criteria mẫu.
- Đóng vai khách hàng khó tính để kiểm tra core job, cadence và rủi ro giao dịch.
- Hỗ trợ tổ chức cấu trúc Metrics Pack và kiểm tra tính nhất quán cho chủ đề Nestly.

## AI không được dùng để

- Quyết định thay người nộp core action, cadence hoặc metric hypothesis.
- Bịa benchmark hay số liệu retention không có nguồn.
- Thay thế việc xác nhận tính phù hợp của các chỉ số với sản phẩm.

## Quyết định của người nộp

**Nguyễn Minh Hoàng** chọn dự án Nestly — hệ thống cho thuê nhà. Core action được chốt là “hoàn tất việc thuê một căn nhà phù hợp với hồ sơ, điều kiện và thời gian của người thuê”. Cadence được xác định theo rental-cycle vì nhu cầu thuê nhà không diễn ra hàng ngày. North Star Metric là số giao dịch thuê đủ điều kiện được xác nhận mỗi tháng.

Người nộp tự lựa chọn các ngưỡng chất lượng, retention window, metric hypothesis, rationale và reflection. AI chỉ hỗ trợ cấu trúc hóa, phản biện và chuẩn hóa tên event.

## Các rủi ro AI có thể tạo ra

AI có thể ưu tiên chỉ số dễ đếm như lượt xem listing hoặc số lần tìm kiếm. Các chỉ số này chỉ là leading indicators, không phải giá trị cuối cùng. AI cũng có thể ép dùng D7/weekly retention dù chu kỳ thuê dài; vì vậy bài dùng rental-cycle và chỉ tính retention khi có nhu cầu thuê thực tế. Các ngưỡng hủy 7 ngày và phân khúc đề xuất là giả thuyết cần kiểm chứng bằng dữ liệu thật.

## Tình trạng hiện tại

Bộ tệp đã được cập nhật cho Nestly, mã học viên `2A202601609`, tên **Nguyễn Minh Hoàng**. Core action, cadence, metric system, retention, product loop, tracking và phần tự soi lỗi được trình bày nhất quán trong Metrics Pack.

