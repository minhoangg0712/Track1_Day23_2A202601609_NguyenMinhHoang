# Track1 Day23 — Metrics Pack

## Thông tin học viên

- **Họ và tên:** Nguyễn Minh Hoàng
- **Mã học viên (MHV):** `2A202601609`

## Dự án chọn làm

**Nestly — Hệ thống cho thuê nhà**

Nestly là nền tảng kết nối người tìm thuê với chủ nhà, hỗ trợ người thuê tìm căn phù hợp, đặt lịch xem, gửi hồ sơ và hoàn tất hợp đồng thuê minh bạch, an toàn.

### Vấn đề phân tích

Bài tập tập trung vào một use case: từ lúc người thuê tìm thấy một căn nhà phù hợp đến khi đặt lịch xem, gửi hồ sơ và ký/xác nhận hợp đồng thuê thành công. Giá trị cốt lõi không phải là số lượt xem tin, mà là một giao dịch thuê hợp lệ được hai bên xác nhận và có hồ sơ lưu trữ.

## Metrics Pack

- **[Mở tệp Metrics Pack chi tiết](./metrics-pack.md)

Metrics Pack gồm các phần:

1. **00 — Dự án, persona, core job**
2. **01 — Core Action Card** và kết quả tự kiểm 5 tiêu chí
3. **02 — Action Nature Card** và kết luận cadence
4. **03 — Metric System:** activation, engagement, North Star Metric, leading metrics và counter-metrics
5. **04 — Retention Definition** gồm 6 thành phần
6. **05 — Product Loop** gồm 2 chu kỳ và metric hypothesis
7. **06 — Tracking nhanh** gồm các event và acceptance criteria
8. **07 — Revision** và phần tự soi lỗi

## Điều tôi mang về áp dụng cho dự án thật

1. **Đo giá trị cuối cùng thay vì chỉ đo lượt xem:** Với Nestly, lượt xem listing hay số lần tìm kiếm chỉ là tín hiệu dẫn đường. Chỉ số quan trọng hơn là giao dịch thuê được xác nhận, có hợp đồng và hồ sơ đầy đủ.

2. **Chọn cadence theo hành vi tự nhiên:** Nhu cầu thuê nhà không diễn ra hàng ngày hoặc hàng tuần. Vì vậy, tôi sẽ theo dõi theo từng `rental-cycle` và chỉ đánh giá retention khi người dùng thực sự có nhu cầu tìm nhà, gia hạn hoặc chuyển nhà.

3. **Theo dõi chất lượng hai phía của marketplace:** Không chỉ đo người thuê hoàn tất hồ sơ, mà còn phải theo dõi tốc độ phản hồi của chủ nhà, tỷ lệ tham dự lịch xem, tỷ lệ tin sai và tỷ lệ hủy sớm.

4. **Thiết kế event gắn với trạng thái thật:** Các event như `viewing_completed`, `application_submitted` và `rental_completed` chỉ được ghi sau khi backend xác nhận giao dịch, tránh ghi nhận ảo do reload, retry hoặc thao tác chưa hoàn tất.

5. **Dùng counter-metrics để bảo vệ trải nghiệm:** Tỷ lệ hủy trong 7 ngày, khiếu nại listing, tin trùng và tranh chấp tiền cọc giúp phát hiện trường hợp chỉ số tăng nhưng chất lượng sản phẩm giảm.

## AI Support Log

Phạm vi AI hỗ trợ và các quyết định của người nộp được ghi tại [ai-support-log.md](./ai-support-log.md).

