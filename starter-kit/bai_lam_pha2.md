# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:Nguyễn Trung Hiếu**
- **Lớp:B25DTCN102**
- **Link repository:https://github.com/hieusleep070610/HN-K25-CNTT4_NguyenTrungHieu_008**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):ChatGPT**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**
- **https://chatgpt.com/share/6b2b7e05-1dc8-83e8-b7db-ef56c7a52ae6**

## 4.6. Đơn giặt rời hàng chờ

> Chấm trực tiếp trên file cleanpro/hang_doi.py (phương thức roi_hang).

- [ ]  roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file cleanpro/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

2 passed in 0.03s

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
TH1. Hàng rỗng, gọi roi_hang("DG-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có DG-111, đơn giặt đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng DG-111, DG-222, DG-333; đơn giặt cuối rời hàng, sau đó thêm DG-444
   roi_hang trả True; to_list() = ['DG-111', 'DG-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm DG-444: to_list() = ['DG-111', 'DG-222', 'DG-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng DG-111, DG-222; gọi roi_hang("DG-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['DG-111', 'DG-222']; size() = 2; head is None: False; tail is None: False

```


| Trường hợp                                                        | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
| -------------------------------------------------------------------- | --------------------------- | ------------------ |
| TH1. Hàng rỗng                                                     | Đúng                      |                    |
| TH2. Hàng chỉ có 1 đơn giặt, đơn giặt đó rời hàng       | Đúng                      |                    |
| TH3. Đơn giặt cuối rời hàng, sau đó thêm 1 đơn giặt mới | Đúng                      |                    |
| TH4. Mã đơn giặt không có trong hàng                          | Đúng                      |                    |

### b) Độ phức tạp của roi_hang


| Bước                                                              | Độ phức tạp (xấu nhất) | Lý do (một câu)                                                                   |
| ------------------------------------------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------ |
| Tìm node có giá trị value                                       | O(n)                         | Có thể phải duyệt toàn bộ hàng nếu node nằm cuối hoặc không tồn tại.   |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1)                         | Chỉ cần thay đổi một số con trỏ`head`, `next`, `tail` và cập nhật `_size`. |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Bốn trường hợp trên kiểm tra các tình huống quan trọng của phương thức `roi_hang()`, bao gồm hàng rỗng, hàng có một node, xóa node cuối và mã cần xóa không tồn tại. Nếu cả bốn trường hợp đều đạt yêu cầu thì phương thức hoạt động đúng, đồng thời đảm bảo cập nhật chính xác `head`, `tail` và `_size`.
