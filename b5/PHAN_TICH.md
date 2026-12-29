# Phân tích và thiết kế: đối soát hai khoản đặt cọc

## 1. Chạy tay mã hiện tại với khoản chuyển 700

Sổ: `[900, 350, 1250, 600, 350, 800]`.

Lúc tra là trạng thái của `seen` **trước** phép tra `need in seen`.

| j | `amounts[j]` | `seen` lúc tra | `need` | Kết quả tra |
|---|---:|---|---:|---|
| 0 | 900 | `[]` | 600? Không, `700 - 900 = -200` | Không |
| 1 | 350 | `[900]` | 350 | Có, nhưng `seen` đã được thêm `350` ở dòng `seen.append(amounts[j])` trước đó |

Mã dừng ở `j = 1` và trả `((1, 1), 2)`.

## 2. Lỗi ghép một đơn với chính nó

Dòng `seen.append(amounts[j])` nằm trước `need in seen`, nên phần tử đang xét đã có trong `seen` trước khi tra. Điều này trái với bước “tra trước, ghi sau” của giải thuật: lúc tra, `seen` chỉ được chứa các phần tử đứng trước phần tử đang xét.

Vì `need == amounts[j]` khi `transfer == 2 * amounts[j]`, mã tìm chính phần tử vừa thêm và ghép một đơn với chính nó.

Khoản 1500 tìm được `need = 900` ở `j = 3`, và 900 đã đứng ở vị trí 0. Khoản 1600 tìm được `need = 350` ở `j = 2`, và 350 đã đứng ở vị trí 1. Vì hai cặp này không có `need == amounts[j]`, lỗi ghép một đơn với chính nó không làm sai kết quả.

## 3. Độ phức tạp của mã hiện tại

Với 60.000 đơn không có cặp, mỗi lần tra `need in seen` phải dò một danh sách. Tổng số phép so ở các lần tra gần đúng là:

`0 + 1 + 2 + ... + 59999 = 59.999 * 60.000 / 2 ≈ 1.799.970.000`.

Dù chỉ có một vòng `for`, chi phí của thao tác trong vòng không phải O(1): `need in seen` trên list có thể dò tới `j` phần tử ở vòng j. Tổng là O(n²), nên hàm có thể không hoàn thành trong 2 giây.

## 4. Vì sao dùng từ điển ánh xạ số tiền → vị trí

Sau khi tra `need`, mã ghi `seen[amounts[j]] = j`. Từ điển cho phép tra trung bình O(1), còn giá trị `j` phải được lưu để đầu ra biết đúng vị trí trong sổ.

Chỉ ghi số tiền không đủ vì hàm cần trả cặp chỉ số, không chỉ hai giá trị. Khi có nhiều bản sao, giá trị trong `seen` được cập nhật là vị trí cuối cùng đã gặp; tra trước ghi sau vẫn bảo đảm phần tử được ghép chỉ đứng trước phần tử đang xét.

## 5. Chạy tay khoản 700 sau khi sửa

Sổ `[900,350,1250,600,350,800]`, `seen = {}`:

| j | `amounts[j]` | `seen` lúc tra | `need` | Kết quả |
|---|---:|---|---:|---|
| 0 | 900 | `{}` | -200 | Ghi `{900:0}` |
| 1 | 350 | `{900:0}` | 350 | Ghi `{900:0,350:1}` |
| 2 | 1250 | `{900:0,350:1}` | -550 | Ghi 1250 |
| 3 | 600 | `{900:0,350:1,1250:2}` | 100 | Ghi 600 |
| 4 | 350 | `{900:0,350:1,1250:2,600:3}` | 350 | Tìm thấy `seen[350]=1`, dừng |

Hàm dừng tại `j = 4`, trả `((1, 4), 5)`.

## 6. Các đơn có cùng số tiền

Khi `j = 4` trong sổ có hai đơn 350 ở vị trí 1 và 4, `seen[350]` đang là `1`.

Nếu sổ có ba đơn 350 ở vị trí 1, 4, 5, hàm vẫn dừng tại `j = 4` và trả cặp `(1,4)`, vì chỉ tra các phần tử đứng trước. Không xảy ra ghép tự phần tử.

## 7. Độ phức tạp và vì sao không dùng hai con trỏ

Sau sửa:

- Thời gian trung bình: O(n), vì mỗi phần tử tra và ghi trong từ điển trung bình O(1).
- Bộ nhớ phụ: O(n), do từ điển `seen` có thể lưu tối đa n phần tử.
- Số khoản đã xét `steps` là số phần tử đã duyệt, tối đa n.

Hai con trỏ cần sổ đã được sắp thứ tự; nếu sắp lại `amounts` thì vị trí gốc bị đổi, trái yêu cầu “đúng vị trí trong sổ”. Từ điển giữ nguyên thứ tự và vị trí gốc, đồng thời tra số còn thiếu trong O(1) trung bình.

## 8. Dữ liệu thử và kết quả chạy thật

Đoạn chạy thật dùng mã đã sửa và `py -m pytest -q`.

| Bộ dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `[], transfer=1500` | `(None, 0)` | `(None, 0)` |
| `[900], transfer=1500` | `(None, 1)` | `(None, 1)` |
| `[350,350], transfer=700` | `((0,1),2)` | `((0,1),2)` |
| `[900], transfer=1800` là trường hợp chuyển bằng hai lần một đơn duy nhất | `(None,1)` | `(None,1)` |
| `[900,350,1250,600,350,800], transfer=1800` | `(None,6)` | `(None,6)` |

Năm dòng trên tương ứng đủ: sổ rỗng; một đơn; hai đơn cùng số tiền; chuyển bằng hai lần một đơn duy nhất; không có cặp.
