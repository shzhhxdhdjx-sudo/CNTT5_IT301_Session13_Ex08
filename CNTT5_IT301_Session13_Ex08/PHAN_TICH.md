# Phân tích lỗi: bộ nhớ đệm báo giá

## 1. Chạy tay kịch bản (mã hiện tại)

| Lần hỏi | Khóa | Gọi dịch vụ? | `_cache` sau lần hỏi |
| --- | --- | --- | --- |
| `quote(5.2, "Bike")` | `5` | Có (`calls = 1`) | `{5: 35400}` |
| `quote(5.2, "Car")` | `5` | Không (`calls = 1`) | `{5: 35400}` |
| `quote(5.8, "Bike")` | `5` | Không (`calls = 1`) | `{5: 35400}` |
| `quote(5.24, "Bike")` | `5` | Không (`calls = 1`) | `{5: 35400}` |

## 2. Khóa thiếu loại xe; vì sao không dùng list

- **Vì sao `Car 5.2 km` trả giá của `Bike`?** Khóa cũ chỉ lấy `int(distance_km)` nên `quote(5.2, "Bike")` và `quote(5.2, "Car")` cùng tạo khóa `5`. Khi hỏi `Car` sau `Bike`, khóa `5` đã tồn tại nên cache trả luôn giá của `Bike` (`35400`).
- **Khóa thiếu thông tin gì?** Thiếu **loại xe (`vehicle`)** và **phần thập phân quãng đường làm tròn tới 0,1 km** (ngoài ra `reset()` hỏng cũng làm cache không được làm mới khi đổi hệ số `surge`).
- **Vì sao không dùng `list` `[quãng đường, loại xe]` làm khóa?** Vì `list` là kiểu mutable (có thể thay đổi nội dung) nên **không hashable**. Đưa `list` làm khóa `dict` sẽ gây lỗi `TypeError: unhashable type: 'list'`. Phải dùng `tuple` `(round(distance_km, 1), vehicle)` vì `tuple` immutable và hashable.

## 3. int hay round

| `distance_km` | `int(distance_km)` | `round(distance_km, 1)` |
| --- | --- | --- |
| `5.2` | `5` | `5.2` |
| `5.24` | `5` | `5.2` |
| `5.8` | `5` | `5.8` |
| `5.25` | `5` | `5.2` |

- **Khóa trùng nhau với `int`:** Cả 4 quãng đường (`5.2`, `5.24`, `5.8`, `5.25`) đều trùng về khóa `5`.
- **Khóa trùng nhau với `round(..., 1)`:** `5.2`, `5.24`, `5.25` trùng về khóa `5.2`; riêng `5.8` là khóa khác (`5.8`). *(Trong Python, `round(5.25, 1)` ra `5.2` do quy tắc làm tròn số chẵn gần nhất của float IEEE-754.)*

## 4. Gọi dịch vụ với quãng đường nào

- Theo đặc tả, dịch vụ phải được gọi với **quãng đường đã làm tròn (`round(distance_km, 1)`)**.
- Nếu gọi với `distance_km` gốc, giá lưu trong cache sẽ phụ thuộc vào **thứ tự yêu cầu đầu tiên** bị miss cache.
- **Ví dụ hai thứ tự cho ra giá khác nhau cho cùng khóa `(5.2, "Bike")`:**
  - *Thứ tự 1:* Hỏi `5.2` trước → gọi `price(5.2, "Bike")`, lưu giá của `5.2` cho khóa `(5.2, "Bike")`. Lần sau hỏi `5.24` sẽ nhận giá của `5.2`.
  - *Thứ tự 2:* Hỏi `5.24` trước → gọi `price(5.24, "Bike")`, lưu giá của `5.24` cho khóa `(5.2, "Bike")`. Lần sau hỏi `5.2` sẽ nhận giá của `5.24`.

## 5. clear và clear()

- `self._cache.clear` chỉ là **biểu thức tham chiếu tới tên phương thức** (bound method object) chứ **không gọi thực thi**, nên Python coi là câu lệnh hợp lệ, không báo lỗi và cũng không xóa phần tử nào trong `self._cache`.
- **Cách sửa:** Thêm dấu ngoặc tròn để gọi phương thức: `self._cache.clear()`.

## 6. Số lần gọi dịch vụ, thời gian tiết kiệm

- **Sau khi sửa:**
  - Phần trước `reset()` (4 lần hỏi đầu + 1.000 lần lặp `Car 5.2 km`): gọi dịch vụ **3 lần**.
  - Thêm 1 lần sau `reset()` ở giờ cao điểm: tổng cộng **4 lần**.
- **Nếu không có bộ nhớ đệm:** Gọi dịch vụ `4 + 1.000 + 1 = 1.005` lần.
- **Số lần tiết kiệm:** `1.005 - 4 = 1.001` lần.
- **Thời gian tiết kiệm (300 ms/lần):** `1.001 × 300 ms = 300.300 ms = 300,3 giây` (khoảng **5 phút**).

## 7. Kích thước bộ nhớ đệm

- Bộ nhớ đệm có lớn mãi không? Không nếu tập `(quãng đường làm tròn, loại xe)` hữu hạn, nhưng vì không có giới hạn dung lượng hay cơ chế xóa cũ (LRU/TTL), bộ nhớ vẫn có thể tăng cao nếu quãng đường đầu vào quá lớn hoặc nhiễu.
- **Ước lượng số khóa tối đa** (quãng đường từ `0,1` đến `50,0 km`, bước `0,1 km`, `2` loại xe): `500 × 2 = 1.000` khóa.
- **Khi nào bộ nhớ đệm không đáng dùng?** Khi các yêu cầu ít lặp lại (tỷ lệ cache hit thấp), hoặc khi hệ số giờ cao điểm (`surge`) thay đổi liên tục làm cache bị xóa (`reset()`) thường xuyên, hoặc khi yêu cầu dữ liệu giá luôn tươi mới tức thì.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| --- | --- | --- |
| Cùng quãng đường, 2 loại xe: `quote(5.2, "Bike")`, `quote(5.2, "Car")` | `Bike = 35400`, `Car = 90700` (2 khóa khác nhau) | Đúng: `35400` và `90700` |
| 2 quãng đường làm tròn về cùng `0,1 km`: `quote(5.2, "Bike")`, `quote(5.24, "Bike")` | Cùng trả `35400`, lần 2 không gọi dịch vụ (`calls` giữ nguyên) | Đúng: cùng `35400`, cache hit |
| Hỏi lại sau `reset()`: `service.surge = 1.5`, `cache.reset()`, `quote(5.2, "Car")` | `size()` về `0` sau reset; hỏi lại gọi dịch vụ và trả `136100` | Đúng: `136100`, `size = 1` |
| Đổi `surge` nhưng không `reset()`: `service.surge = 1.5`, không gọi `reset()`, `quote(5.2, "Car")` | Trả giá cũ `90700` trong cache (sai nghiệp vụ nếu quên reset) | Đúng: trả `90700` (minh họa cần gọi `reset()`) |
| 1.000 lần hỏi cùng khóa: lặp `quote(5.2, "Car")` 1.000 lần | `calls` chỉ tăng `1` ở lần đầu, 999 lần sau hit cache | Đúng: không gọi thêm dịch vụ |