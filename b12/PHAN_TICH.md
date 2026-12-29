# Phân tích và thiết kế: báo cáo doanh thu theo tuần và so với kỳ trước

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `build_prefix` | `revenue: list[number]` | `prefix: list[number]` dài n + 1, prefix[0] = 0 | Sổ rỗng trả `[0]` |
| `period_total` | `prefix: list[number]`, `first_day: int`, `last_day: int` | Tổng từ ngày first_day đến last_day | Ngoài `1 <= first_day <= last_day <= n` thì `ValueError("khoảng ngày không hợp lệ")` |
| `week_totals` | `prefix: list[number]` | List tổng tuần 7 ngày; tuần cuối có thể ngắn | Sổ rỗng trả `[]` |
| `growth` | `prefix: list[number]`, `first_day: int`, `last_day: int` | `(tổng kỳ này, tổng kỳ trước, chênh lệch)` | Khoảng sai: `ValueError`; kỳ trước thiếu đầu sổ: `(tổng kỳ này, None, None)` |
| `period_line` | `prefix: list[number]`, `first_day: int`, `last_day: int` | Một dòng có tổng/kỳ trước/chênh lệch | Khoảng sai: dòng `Ngày ...: khoảng ngày không hợp lệ`; kỳ trước thiếu: dòng "chưa đủ dữ liệu kỳ trước" |
| `report` | `revenue: list[number]`, `periods: list[tuple[int, int]]` | List dòng: tiêu đề tuần rồi một dòng mỗi kỳ | Sổ rỗng: dòng đầu `Chưa có doanh thu`; kỳ sai chỉ làm dòng đó sai |

## 2. Đổi ngày trên lịch sang phép trừ trên prefix

Gọi n là số ngày trong sổ.

| Cần tính | Đoạn revenue[lo:hi] | Phép trừ | Điều kiện |
|---|---|---|---|
| kỳ first_day đến last_day | `revenue[first_day - 1:last_day]` | `prefix[last_day] - prefix[first_day - 1]` | `1 <= first_day <= last_day <= n` |
| tuần thứ w (w tính từ 1) | `revenue[(w-1)*7 : min(w*7, n)]` | `prefix[min(w*7,n)] - prefix[(w-1)*7]` | `1 <= w <= ceil(n/7)` |
| kỳ liền trước của first_day đến last_day | `revenue[previous_first_day - 1:previous_last_day]` | `prefix[previous_last_day] - prefix[previous_first_day - 1]` | `previous_first_day = first_day - (last_day - first_day + 1) >= 1` |

Kỳ trước luôn có cùng số ngày và kết thúc ở `first_day - 1`.

## 3. Mảng cộng dồn của 16 ngày và ba kỳ chạy tay

Doanh thu mẫu:

`[42,38,51,60,75,80,47,39,55,63,70,88,91,52,44,58]`

Prefix:

`[0,42,80,131,191,266,346,393,432,487,550,620,708,799,851,895,953]`

- Ngày 8 đến 14: `prefix[14] - prefix[7] = 851 - 393 = 458`; kỳ trước ngày 1 đến 7: `393 - 0 = 393`; chênh `458 - 393 = +65`.
- Ngày 15 đến 16: `prefix[16] - prefix[14] = 953 - 851 = 102`; kỳ trước cùng số ngày là ngày 13 đến 14: `prefix[14] - prefix[12] = 851 - 708 = 143`; chênh `102 - 143 = -41`.
- Ngày 3 đến 5: `prefix[5] - prefix[2] = 266 - 80 = 186`; kỳ trước cùng số ngày sẽ là ngày 0 đến 2, nên không đủ dữ liệu.

## 4. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `[]`, kỳ `(1,1)` | `["Chưa có doanh thu", "Ngày 1 đến 1: khoảng ngày không hợp lệ"]` | pytest test_tuan_cuoi_thieu_ngay_va_so_rong |
| 16 ngày mẫu, `(8,14)` | `458`, kỳ trước `393`, chênh `+65` | pytest test_kich_ban_cua_de |
| 16 ngày mẫu, `(15,16)` | `102`, kỳ trước `143`, chênh `-41` | pytest test_kich_ban_cua_de |
| 16 ngày mẫu, `(3,5)` | `186`, chưa đủ dữ liệu kỳ trước | pytest test_kich_ban_cua_de |
| 16 ngày mẫu, `(5,3)` | `Ngày 5 đến 3: khoảng ngày không hợp lệ` | pytest test_khoang_ngay_khong_hop_le |
| 16 ngày mẫu, `(10,17)` | `Ngày 10 đến 17: khoảng ngày không hợp lệ` | pytest test_khoang_ngay_khong_hop_le |
| 16 ngày mẫu, `(2,2)` | `38`, kỳ trước `42`, chênh `-4` | pytest test_ky_truoc_vua_khit_dau_so |
| 16 ngày mẫu, tuần | `[393,458,102]` | pytest test_tuan_cuoi_thieu_ngay_va_so_rong |

Các kết quả chạy thật được xác nhận bằng toàn bộ bộ test trong `test_bao_cao_ky.py`.

## 5. Độ phức tạp

`build_prefix` dựng mảng cộng dồn trong O(n), `week_totals` dùng O(n/7) phép trừ (O(n)), và mỗi kỳ trong `report` dùng O(1). Vì `period_line` gọi `growth`, tổng kỳ hiện tại được tính bằng một phép trừ và kỳ trước dùng thêm một phép trừ. Tổng `report` là O(n + q), bộ nhớ O(n + q) cho prefix và các dòng (prefix O(n), kết quả O(q)).

Cộng lại từ đầu mỗi kỳ trên revenue có chi phí O(k) cho kỳ dài k. Với q kỳ, trường hợp xấu có thể O(qn), vượt quá giới hạn 2 giây với n=q=100.000.
