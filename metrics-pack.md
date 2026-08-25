# Track1 Day 23 — Metrics Pack

- **Họ tên:** Nguyễn Minh Hoàng
- **Mã học viên:** 2A202601609
- **Dự án:** Nestly — hệ thống cho thuê nhà
- **Use case được phân tích:** Từ lúc người thuê tìm thấy một căn phù hợp đến khi đặt lịch xem, gửi hồ sơ và ký hợp đồng thuê thành công.
- **Metrics Pack trực quan:** [Mở bản trình bày HTML](./metrics-pack.html)
- **Metrics Pack chi tiết:** [Mở bản Markdown](./metrics-pack.md)
- **AI Support Log:** [Mở tệp AI Support Log](./ai-support-log.md)

## 00 — Phạm vi

| Mục | Một dòng trả lời |
|---|---|
| Dự án | **Nestly** — nền tảng kết nối người tìm thuê với chủ nhà, giúp tìm, xác minh và hoàn tất quy trình thuê nhà minh bạch. |
| Persona | **Người đi thuê nhà tại thành phố**, đang cần một căn phù hợp ngân sách, vị trí và thời gian chuyển vào. |
| Core job | “Khi cần chuyển đến một nơi ở mới, tôi muốn tìm được căn phù hợp và hoàn tất việc thuê một cách an toàn, để có chỗ ở đúng nhu cầu mà không mất thời gian hoặc gặp rủi ro.” |

### Use case chính

Từ khi người thuê chọn một căn nhà còn khả dụng đến khi hai bên xác nhận thuê, ký hợp đồng và lưu lại hồ sơ giao dịch.

### Trong phạm vi

- Tìm kiếm và lọc căn nhà còn khả dụng.
- Xem thông tin, hình ảnh và điều kiện thuê.
- Đặt lịch xem nhà.
- Gửi hồ sơ thuê và nhận phản hồi.
- Xác nhận căn, ký hợp đồng và lưu bằng chứng giao dịch.

### Ngoài phạm vi

- Quản lý sửa chữa sau khi đã thuê.
- Thu tiền điện, nước và các dịch vụ ngoài hợp đồng.
- Môi giới mua bán bất động sản.
- Chấm điểm tín dụng hoặc quyết định thay chủ nhà.

**Gate 0:** Đã xác định một dự án, một persona, một use case và ranh giới trong/ngoài phạm vi rõ ràng.

---

## 01 — Core Action

| Khái niệm | Nestly |
|---|---|
| Core job | Tìm và thuê được căn nhà phù hợp, an toàn, minh bạch. |
| Core action | **Hoàn tất việc thuê một căn nhà phù hợp với hồ sơ, điều kiện và thời gian của người thuê.** |
| Core value | Người thuê có chỗ ở phù hợp và giao dịch được xác nhận rõ ràng. |
| Core value event | `rental_completed` sau khi hợp đồng được hai bên ký/xác nhận và hồ sơ giao dịch được lưu. |

### Core Action Card

| Thành phần | Câu trả lời |
|---|---|
| Target user / actor | Người đi thuê đã đăng nhập và có nhu cầu thuê thực tế. |
| Core job | Thuê được căn nhà phù hợp mà không gặp thông tin sai lệch hoặc quy trình mập mờ. |
| Core action | **Hoàn tất việc thuê một căn nhà phù hợp với hồ sơ, điều kiện và thời gian của người thuê.** |
| Object | Một căn nhà còn khả dụng với giá, vị trí, tiện ích và điều kiện thuê cụ thể. |
| Preconditions | Listing còn trống, thông tin tối thiểu đã xác minh, người thuê có hồ sơ liên hệ và thời điểm nhận nhà. |
| Completion rule | Hai bên xác nhận căn nhà, các điều khoản chính được chấp thuận, hợp đồng được ký/xác nhận và biên nhận/hồ sơ được lưu thành công. |
| Core value | Người thuê có nơi ở phù hợp và bằng chứng giao dịch để giảm rủi ro tranh chấp. |
| Evidence of value | Hợp đồng điện tử, biên nhận đặt cọc hoặc trạng thái thuê được hai bên xác nhận. |
| Candidate event | `rental_completed`. |

### Tự kiểm 5 tiêu chí

| Tiêu chí | Đạt? | Lý do |
|---|---:|---|
| Gần core value | Đạt | Trực tiếp tạo ra kết quả thuê nhà, không chỉ là xem tin. |
| Có thể lặp lại | Đạt | Có thể xảy ra khi người dùng tìm nhà mới hoặc gia hạn/chuyển nhà. |
| Có thể quan sát | Đạt | Có trạng thái hợp đồng, listing, thời điểm xác nhận và hồ sơ lưu. |
| Có ý nghĩa | Đạt | Một giao dịch thuê thành công thể hiện giá trị thực của Nestly. |
| Có thể tác động | Đạt | Team có thể cải thiện chất lượng tin, matching, lịch xem và quy trình ký. |

**Gate 1:** Core action có actor, object, điều kiện trước và completion rule; đạt 5/5 tiêu chí.

---

## 02 — Nature & Cadence

### Action Nature Card

| Thành phần | Câu trả lời |
|---|---|
| Actor | Người thuê phối hợp với chủ nhà/người quản lý căn hộ. |
| Intent | Tìm nơi ở phù hợp và giảm rủi ro khi ra quyết định thuê. |
| Trigger | Nhu cầu chuyển nhà, hợp đồng sắp hết hạn hoặc thay đổi công việc/học tập. |
| Effort | Từ vài phút tìm kiếm đến vài ngày cho lịch xem, hồ sơ và thương lượng. |
| Value timing | Giá trị tích lũy qua việc so sánh/xác minh và đạt đỉnh khi hợp đồng được xác nhận. |
| State | Bộ lọc, listing đã lưu, lịch xem, hồ sơ, phản hồi, điều khoản và hợp đồng. |
| Dependency | Tính chính xác của listing, lịch của chủ nhà, giấy tờ, khả năng thanh toán và tình trạng căn. |
| Repeat condition | Có căn phù hợp mới, nhu cầu chuyển nhà hoặc bước tiếp theo trong cùng quy trình thuê. |

### Kết luận cadence

Core action của Nestly là **theo sự kiện và theo chu kỳ giao dịch thuê**, không phải hành vi daily/weekly bắt buộc. Nhu cầu thuê nhà xuất hiện không đều; người dùng quay lại khi có listing phù hợp, lịch xem, phản hồi hồ sơ hoặc cần hoàn tất bước tiếp theo. Vì vậy nên đo theo từng `rental-cycle`, đồng thời tổng hợp theo tháng để theo dõi nguồn cung và nhu cầu.

**Gate 2:** Cadence bám trigger, effort, dependency và repeat condition; không ép người dùng mở ứng dụng hàng ngày.

---

## 03 — Metric System

### Activation

- **Start event:** `listing_saved` hoặc `search_qualified` — người dùng đã lọc theo ngân sách/vị trí và lưu ít nhất một listing còn khả dụng.
- **Activation event:** `viewing_completed` — người dùng đã xem thực tế/qua video với listing phù hợp và ghi nhận kết quả xem.
- **Time window:** Từ lần tìm kiếm đủ điều kiện đến hết 14 ngày hoặc trước ngày dự kiến chuyển vào.

**Activation rate** = số người dùng có `viewing_completed` / số người dùng có `search_qualified` trong cùng rental-cycle.

### Engagement — hai góc đo

1. **Frequency:** tỷ lệ người dùng có ít nhất một tương tác chất lượng (lưu tin, đặt lịch hoặc gửi câu hỏi) trên số rental-cycle đang hoạt động.
2. **Depth:** tỷ lệ lịch xem có kết quả được ghi nhận và tiếp tục thành hồ sơ/đề nghị thuê, thay vì chỉ mở tin.

### North Star Metric

> Số **giao dịch thuê đủ điều kiện** được xác nhận trong mỗi tháng: listing đúng trạng thái, hai bên chấp thuận điều khoản, hợp đồng được ký/xác nhận và bằng chứng giao dịch được lưu.

- Unit of value: một rental được xác nhận.
- Quality threshold: listing hợp lệ, không bị hủy do thông tin sai trong 7 ngày đầu, hồ sơ và hợp đồng đầy đủ.
- Frequency: theo tháng; phân tích thêm theo khu vực và loại nhà.

### Leading indicators

| Indicator | Vì sao dự báo core action? |
|---|---|
| Qualified listing-to-viewing rate | Listing phù hợp và thông tin rõ giúp người thuê tiến tới xem nhà. |
| Viewing attendance rate | Người dùng thực sự tham dự lịch xem có xác suất gửi hồ sơ cao hơn. |
| Application completion rate | Hồ sơ hoàn chỉnh làm giảm thời gian xử lý và chờ phản hồi. |
| Landlord response time | Phản hồi nhanh giúp giảm việc người thuê rời bỏ giao dịch. |

### Counter-metrics

| Metric | Phát hiện |
|---|---|
| 7-day rental cancellation rate | Giao dịch tăng nhưng chất lượng listing hoặc kỳ vọng không đúng. |
| Listing complaint rate | Tin sai, ảnh cũ, phí ẩn hoặc chủ nhà không phản hồi. |
| Duplicate/ineligible listing rate | Cung ảo làm phồng số lượt xem và tỷ lệ chuyển đổi. |
| Deposit dispute rate | Quy trình đặt cọc/hợp đồng chưa đủ minh bạch và an toàn. |

---

## 04 — Retention Definition

| Thành phần | Định nghĩa |
|---|---|
| Unit | Một `user_id` là người thuê thuộc persona. |
| Cohort entry | `rental_completed` lần đầu. |
| Return event | Có một `rental_cycle_started` mới và phát sinh ít nhất một tương tác chất lượng: lưu listing phù hợp, đặt lịch hoặc gửi hồ sơ. |
| Window | Chu kỳ thuê tiếp theo hoặc trong 12 tháng sau ngày hoàn tất; chỉ tính khi người dùng phát sinh nhu cầu thuê/gia hạn. |
| Threshold | Có return event đủ điều kiện trong cửa sổ có nhu cầu thực tế. |
| Segment | Theo thành phố, ngân sách, loại nhà, thuê mới hay gia hạn và chất lượng giao dịch trước. |

**Retention N** = số người thuê đã hoàn tất giao dịch và quay lại có tương tác chất lượng trong chu kỳ N / số người thuê có nhu cầu thuê mới trong chu kỳ N.

Không dùng D7 như retention bắt buộc vì thuê nhà là quyết định có chu kỳ dài và không phát sinh hàng tuần.

**Gate 3:** Activation, Engagement, NSM, leading/counter metrics và retention đều có định nghĩa, window và event tương ứng.

---

## 05 — Product Loop

**Logic chính:** matching và tiến độ giao dịch.

### Chu kỳ 1

Nhu cầu thuê → `search_qualified` → `listing_saved` → `viewing_booked` → `viewing_completed` → người dùng có thông tin thực tế và listing phù hợp hơn.

### Chu kỳ 2

Nhu cầu tiếp theo/gia hạn → lịch sử sở thích và giao dịch trước → gợi ý listing tốt hơn → `application_submitted` → `rental_completed` → hồ sơ, điều khoản và mức độ phù hợp được lưu lại.

**Reason to return:** Nestly lưu lại bộ lọc, listing đã xem, lịch sử phản hồi, hồ sơ và điều khoản từng giao dịch. Dữ liệu này giúp lần tìm nhà sau nhanh và chính xác hơn, không chỉ dựa vào thông báo.

### Metric hypothesis

> Nếu Nestly cải thiện chất lượng matching và rút ngắn thời gian từ xem nhà đến phản hồi hồ sơ, **qualified rental completion rate sẽ tăng trong 3 tháng**, vì người thuê nhận được listing phù hợp hơn và chủ nhà xử lý hồ sơ nhanh hơn.

Chưa đặt mục tiêu phần trăm khi chưa có baseline thực tế.

---

## 06 — Tracking nhanh

| Event | Ý nghĩa | Thời điểm ghi nhận | Metric |
|---|---|---|---|
| `search_qualified` | Tìm kiếm có bộ lọc nhu cầu rõ ràng | Sau khi lưu truy vấn có khu vực, ngân sách và thời điểm chuyển vào | Activation denominator; matching |
| `listing_saved` | Lưu listing còn khả dụng | Sau backend commit | Engagement; recommendation |
| `viewing_booked` | Đặt lịch xem hợp lệ | Sau khi chủ nhà xác nhận khung giờ | Viewing conversion |
| `viewing_completed` | Lịch xem đã diễn ra và có kết quả | Sau check-in/xác nhận video | Activation; attendance |
| `application_submitted` | Hồ sơ thuê đủ trường bắt buộc | Sau backend validation và commit | Application completion |
| `rental_completed` | Hợp đồng/biên nhận được hai bên xác nhận | Sau khi lưu đủ hồ sơ giao dịch | NSM; retention |
| `rental_cancelled` | Giao dịch bị hủy sau xác nhận | Sau khi trạng thái chuyển cancelled và có lý do | Cancellation counter |

### Acceptance criteria

1. Chỉ ghi `rental_completed` sau khi backend xác nhận đủ hai bên, điều khoản và bằng chứng.
2. Reload/retry không tạo bản ghi trùng cùng `user_id + listing_id + rental_cycle + transition`.
3. `viewing_completed` phải liên kết với lịch đã đặt và thời gian diễn ra.
4. Chỉ tính listing còn khả dụng tại thời điểm đặt lịch; eligibility được version hóa.
5. Timestamp lưu UTC và hiển thị theo timezone của người dùng; dữ liệu nhạy cảm được phân quyền.

**Gate 4:** Loop có hai chu kỳ, reason to return dựa trên saved state, 7 event tracking và acceptance criteria.

---

## 07 — Revision và tự soi lỗi

| Câu tự soi | Kết quả | Bằng chứng / xử lý |
|---|---:|---|
| Core action không phải UI/output? | Đạt | Đó là giao dịch thuê được xác nhận, không phải mở ứng dụng hay xem tin. |
| Activation chạm first value? | Đạt | Lịch xem hoàn tất cho thấy người dùng đã kiểm chứng căn. |
| Frequency khớp nhu cầu thật? | Đạt | Đo theo rental-cycle, không ép daily/weekly. |
| Loop có reason to return ngoài notification? | Đạt | Bộ lọc, lịch sử xem và hồ sơ giúp lần tìm sau hiệu quả hơn. |
| Retention window khớp cadence? | Đạt | Theo chu kỳ thuê/gia hạn và nhu cầu thực tế. |
| Mọi event map một metric? | Đạt | Bảng tracking đã gắn metric cho 7 event. |
| Counter-metrics chống gaming? | Đạt | Hủy sớm, khiếu nại, tin trùng và tranh chấp tiền cọc được theo dõi. |

### Revision rationale

Tôi chọn Nestly vì muốn phân tích một sản phẩm giải quyết nhu cầu thuê nhà thực tế. Tôi chọn “hoàn tất giao dịch thuê được xác nhận” thay vì “xem listing” vì đây mới là kết quả tạo giá trị cho cả người thuê và chủ nhà.

### Reflection

Qua bài này, tôi nhận ra chỉ số lượt xem tin hoặc số lần tìm kiếm chưa thể hiện sản phẩm có thành công hay không. Metrics cần nối từ hành động thực tế, chất lượng listing, tốc độ phản hồi đến hợp đồng được xác nhận; đồng thời phải có counter-metrics để phát hiện giao dịch ảo, hủy sớm và tranh chấp.

**Gate 5:** Chuỗi core action → cadence → metric → retention → loop → tracking nhất quán; checklist đạt 7/7.
