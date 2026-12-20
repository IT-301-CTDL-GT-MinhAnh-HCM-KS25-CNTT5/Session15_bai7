# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

`dict.fromkeys(districts, [])` tạo ba khóa cùng tham chiếu đến một list. Mỗi chuyến thuộc một quận đang theo dõi được append vào chính list chung đó. Chuyến ngoài danh sách lại gán list mới cho khóa `Khác`, nên chuyến ngoài trước đó bị ghi đè.

| Chuyến | `groups` sau chuyến (mô tả list dùng chung) |
|---|---|
| Ban đầu | Ba Đình, Cầu Giấy, Hai Bà Trưng đều trỏ tới `[]` |
| CX101 - Ba Đình | Cả ba quận trỏ tới `[CX101]` |
| CX102 - Cầu Giấy | Cả ba quận trỏ tới `[CX101, CX102]` |
| CX103 - Ba Đình | Cả ba quận trỏ tới `[CX101, CX102, CX103]` |
| CX104 - Long Biên | Ba quận vẫn trỏ list trên; `Khác` trỏ `[CX104]` |
| CX105 - Cầu Giấy | Cả ba quận trỏ tới `[CX101, CX102, CX103, CX105]`; `Khác` vẫn `[CX104]` |
| CX106 - Ba Đình | Cả ba quận trỏ tới `[CX101, CX102, CX103, CX105, CX106]`; `Khác` vẫn `[CX104]` |
| CX107 - Gia Lâm | Ba quận giữ list trên; `Khác` bị gán thành `[CX107]` |

Có **2 đối tượng list khác nhau** trong dict cuối: một list chung của ba quận và một list của `Khác`. Có thể kiểm chứng bằng `len({id(value) for value in groups.values()})`, kết quả là `2`.

## 2. Vì sao các quận dùng chung list

`dict.fromkeys(districts, [])` chỉ tạo một list rỗng rồi gán cùng tham chiếu list đó cho mọi khóa. Sửa bằng comprehension: `groups = {district: [] for district in districts}`. Mỗi lần đánh giá `[]` tạo một list mới, nên mỗi quận độc lập.

## 3. Lỗi của khóa "Khác"

Dòng `groups["Khác"] = [code]` tạo list mới và ghi đè list cũ mỗi lần gặp quận ngoài danh sách. Sửa thành `groups.setdefault("Khác", []).append(code)`. Cũng có thể dùng `if "Khác" not in groups: groups["Khác"] = []; groups["Khác"].append(code)`. Hai cách đều O(1) trung bình cho mỗi chuyến ngoài danh sách; tổng thời gian gom vẫn O(n) trung bình, ngoài chi phí khởi tạo O(k).

## 4. `max(groups, key=len)` so sánh gì

`max` duyệt các khóa của dict; `key=len` lấy độ dài **tên quận**, không phải độ dài list chuyến. `Hai Bà Trưng` có tên dài nhất nên bị chọn. Cách đúng là duyệt `groups.items()` và so sánh `len(codes)`.

## 5. Quy tắc khi bằng nhau

Dùng điều kiện `>` và duyệt theo thứ tự dict: chỉ cập nhật khi số chuyến lớn hơn, nên quận xuất hiện trước được giữ lại nếu hòa. Nếu đổi thành `>=`, mỗi quận hòa sau đó sẽ thay quận trước; kết quả là quận đứng sau cùng trong nhóm hòa. Quy tắc hòa cần rõ ràng để kết quả điều phối ổn định, có thể dự đoán và kiểm thử.

## 6. Độ phức tạp

Với `n` chuyến và `k` quận theo dõi, khởi tạo dict tốn O(k). Mỗi lần `district in groups` tra khóa dict O(1) trung bình, nên xử lý n chuyến tốn O(n) trung bình; tổng O(n + k). Trường hợp xấu của bảng băm có thể cao hơn. Không dùng `district in districts` vì `districts` là list, kiểm tra membership O(k) mỗi chuyến, dẫn đến O(nk); đồng thời dict đã là cấu trúc cần cập nhật và tra cứu.

## 7. Thứ tự khóa

Các quận trong `districts` được chèn theo đúng thứ tự đầu vào, kể cả quận không có chuyến. `Khác` chỉ được thêm khi gặp chuyến ngoài danh sách và khi đó được chèn sau các khóa đã khởi tạo, nên luôn đứng cuối theo thứ tự chèn của dict.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| `trips=[]`, `districts=["A", "B"]` | `{"A": [], "B": []}`; đông nhất `A` theo quy tắc hòa | Đúng |
| `[("X1", "Z"), ("X2", "Y")]`, `districts=["A"]` | `{"A": [], "Khác": ["X1", "X2"]}`; đông nhất `Khác` | Đúng |
| `[("X1", "A")]`, `districts=[]` | `{"Khác": ["X1"]}`; đông nhất `Khác` | Đúng |
| `[("X1", "A"), ("X2", "B")]`, `districts=["A", "B"]` | A và B mỗi quận 1 chuyến; đông nhất `A` | Đúng |
| `[("X1", "Q"), ("X2", "Tên quận rất dài") ]`, `districts=["Q", "Tên quận rất dài"]` | Mỗi quận 1 chuyến; đông nhất `Q`, không phụ thuộc độ dài tên | Đúng |

Ngoài ra, test 60.000 chuyến xác nhận gom được 2.000 chuyến ở Q0 và 20.000 chuyến ngoài danh sách trong `Khác`.
