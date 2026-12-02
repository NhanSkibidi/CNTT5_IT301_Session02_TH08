Phân tích và thiết kế: kiểm tra voucher Lazada

1. Input / Output của từng chức năng

Chức năng 1 (Xem lô voucher):
- Nhập cách xem (1 hoặc 2). Nếu chọn 2 thì nhập số lượng voucher k (chuỗi đổi sang số nguyên dương).
- Khi hợp lệ: chọn 1 in toàn bộ lô dạng stt. mã | giá trịk và dòng cuối Tổng: n voucher, giá trị tổngk. Chọn 2 in k voucher phát gần nhất (mới nhất trước).
- Trong các bẫy: nếu lô đang rỗng thì in Lô voucher đang trống. Nếu k không phải số nguyên dương thì in Lỗi: Số voucher phải là số nguyên dương. Nếu chọn menu phụ sai thì in Lựa chọn không hợp lệ.

Chức năng 2 (Phát thêm voucher):
- Nhập mã voucher (chuỗi đúng 8 ký tự chữ hoặc số, bắt đầu bằng LZ, không phân biệt hoa thường) và giá trị (10, 20, 50 hoặc 100 nghìn đồng).
- Khi hợp lệ: thêm voucher vào cuối lô (mã đã có rồi vẫn cho phát trùng như thực tế) và in Đã phát MÃ trị giá xk. Lô có n voucher.
- Trong các bẫy: mã không đủ 8 ký tự, không bắt đầu bằng LZ hoặc có ký tự lạ (như dấu gạch ngang) in Lỗi: Mã voucher phải có 8 ký tự chữ hoặc số, bắt đầu bằng LZ. Giá trị khác 10, 20, 50, 100 in Lỗi: Giá trị phải là 10, 20, 50 hoặc 100 (nghìn đồng). Lô giữ nguyên khi có lỗi.

Chức năng 3 (Kiểm tra mã trùng):
- Nhập giải pháp muốn dùng (1 hoặc 2).
- Khi hợp lệ: nếu có mã phát từ 2 lần trở lên thì in Mã trùng: MÃ1 (k1 lần), MÃ2 (k2 lần)... xếp theo mã tăng dần; mỗi mã trùng chỉ xuất hiện một lần. Nếu lô rỗng, chỉ có 1 voucher hoặc không có mã nào trùng thì in Không có mã trùng. Lô voucher gốc giữ nguyên thứ tự.
- Trong bẫy menu phụ: nhập khác 1, 2 thì in Lựa chọn không hợp lệ.

Chức năng 4 (Đo so sánh hai giải pháp):
- Không cần nhập thêm dữ liệu, tự đo thời gian chạy của hai giải pháp trên lô giả lập n = 1.000, 2.000, 4.000 bằng timeit.
- Kết quả in ra bảng so sánh thời gian (ms) và tỉ lệ tăng so với n trước đó của cả hai giải pháp.

Chức năng 5 và menu chính:
- Nhập lựa chọn 1 đến 5. Chọn 5 in Đã khóa lô voucher. Tạm biệt! rồi dừng chương trình.
- Bẫy menu chính: nhập ngoài 1-5 in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. rồi lặp lại hỏi tiếp.

2. Luồng chương trình

Bước 1: Tạo lô voucher mẫu từ make_vouchers() gồm 7 voucher.
Bước 2: Lặp in menu chính 5 chức năng và đọc lựa chọn.
Bước 3: Chọn 1 thì kiểm tra lô rỗng, sau đó in toàn bộ kèm tổng giá trị hoặc in k voucher gần nhất.
Bước 4: Chọn 2 thì đọc mã và giá trị, kiểm tra hợp lệ rồi thêm vào cuối lô.
Bước 5: Chọn 3 thì chọn Giải pháp 1 hoặc Giải pháp 2 để tìm các mã xuất hiện từ 2 lần trở lên và in theo thứ tự mã tăng dần.
Bước 6: Chọn 4 thì chạy benchmark đo hai giải pháp với n = 1.000, 2.000, 4.000 và in bảng kết quả.
Bước 7: Chọn 5 thì in lời chào và kết thúc; chọn sai thì báo lỗi rồi quay lại Bước 2.

3. Hai giải pháp tìm mã trùng

Giải pháp 1 (Dò trực tiếp hai vòng lặp lồng nhau):
- Ý tưởng: Với mỗi voucher ở vị trí i, trước tiên kiểm tra ngược từ 0 đến i - 1 xem mã này đã được xét trước đó chưa; nếu rồi thì bỏ qua để không đếm lặp. Nếu chưa, dò tiếp từ i + 1 đến cuối lô để đếm số lần xuất hiện của mã đó; nếu tổng số lần >= 2 thì đưa (mã, số lần) vào danh sách kết quả. Cuối cùng sắp xếp danh sách kết quả tăng dần theo mã.
- Minh họa trên lô mẫu [LZ8K2Q1A, LZ3M9P0B, LZ8K2Q1A, LZ7T4R2C, LZ3M9P0B, LZ1X5W6D, LZ8K2Q1A]:
  + i = 0 (LZ8K2Q1A): chưa gặp trước đó; đếm về sau thấy thêm 2 lần ở i = 2 và i = 6 -> tổng 3 lần -> ghi (LZ8K2Q1A, 3).
  + i = 1 (LZ3M9P0B): chưa gặp trước đó; đếm về sau thấy thêm 1 lần ở i = 4 -> tổng 2 lần -> ghi (LZ3M9P0B, 2).
  + i = 2 (LZ8K2Q1A): đã gặp ở i = 0 -> bỏ qua.
  + i = 3 (LZ7T4R2C): chưa gặp; đếm về sau được tổng 1 lần -> không trùng.
  + i = 4 (LZ3M9P0B): đã gặp ở i = 1 -> bỏ qua.
  + i = 5 (LZ1X5W6D): chưa gặp; đếm về sau được tổng 1 lần -> không trùng.
  + i = 6 (LZ8K2Q1A): đã gặp ở i = 0 -> bỏ qua.
  + Sắp xếp kết quả theo mã tăng dần được: [(LZ3M9P0B, 2), (LZ8K2Q1A, 3)].
- Mã giả:
  ket_qua = []
  cho i chạy từ 0 đến n - 1:
      ma = vouchers[i][0]
      nếu ma đã xuất hiện trong đoạn 0..i-1 thì bỏ qua, sang i tiếp theo
      dem = 1
      cho j chạy từ i + 1 đến n - 1:
          nếu vouchers[j][0] == ma thì dem = dem + 1
      nếu dem >= 2 thì thêm (ma, dem) vào ket_qua
  sắp xếp ket_qua tăng dần theo mã và trả về

Giải pháp 2 (Đếm tần suất bằng từ điển dict):
- Ý tưởng: Dùng một từ điển (bảng băm) để đếm số lần xuất hiện của từng mã chỉ trong một lượt duyệt lô. Sau đó lọc ra những mã có số lần >= 2 rồi sắp xếp tăng dần theo mã.
- Minh họa trên lô mẫu:
  + Duyệt qua 7 phần tử và cập nhật từ điển dem:
    Sau bước 1: {LZ8K2Q1A: 1}
    Sau bước 2: {LZ8K2Q1A: 1, LZ3M9P0B: 1}
    Sau bước 3: {LZ8K2Q1A: 2, LZ3M9P0B: 1}
    Sau bước 4: {LZ8K2Q1A: 2, LZ3M9P0B: 1, LZ7T4R2C: 1}
    Sau bước 5: {LZ8K2Q1A: 2, LZ3M9P0B: 2, LZ7T4R2C: 1}
    Sau bước 6: {LZ8K2Q1A: 2, LZ3M9P0B: 2, LZ7T4R2C: 1, LZ1X5W6D: 1}
    Sau bước 7: {LZ8K2Q1A: 3, LZ3M9P0B: 2, LZ7T4R2C: 1, LZ1X5W6D: 1}
  + Lọc các mục có giá trị >= 2 và sắp xếp theo mã được [(LZ3M9P0B, 2), (LZ8K2Q1A, 3)].
- Mã giả:
  dem = từ điển rỗng {}
  với mỗi voucher trong vouchers:
      ma = voucher[0]
      dem[ma] = dem.get(ma, 0) + 1
  ket_qua = danh sách (ma, so_lan) trong dem với so_lan >= 2
  sắp xếp ket_qua tăng dần theo mã và trả về

4. So sánh 5 tiêu chí và số đo trên máy

So sánh 5 tiêu chí (gọi k là số mã bị trùng):
- Tốc độ:
  Giải pháp 1 có độ phức tạp O(n^2) do hai vòng lặp lồng nhau; khi n tăng gấp đôi thì thời gian tăng khoảng 4 lần.
  Giải pháp 2 có độ phức tạp O(n + k log k), thực tế gần như O(n) khi số mã trùng nhỏ hơn nhiều so với n (như 1% ở lô giả lập); chạy rất nhanh và ổn định.
- Bộ nhớ phụ:
  Giải pháp 1 dùng O(k) cho danh sách kết quả (không cần bảng đếm trung gian).
  Giải pháp 2 dùng O(n) bộ nhớ phụ cho từ điển lưu tối đa n mã phân biệt.
- Độ dễ đọc:
  Giải pháp 1 dài hơn vì phải tách hai vòng kiểm tra đã xét trước đó và đếm về sau.
  Giải pháp 2 rất ngắn gọn, đọc vào hiểu ngay là đếm tần suất bằng từ điển rồi lọc >= 2.
- Dễ bảo trì:
  Giải pháp 1 khó mở rộng nếu sau này muốn thêm thống kê giá trị trùng hay nhóm theo điều kiện khác.
  Giải pháp 2 dễ chỉnh sửa, tách rõ bước đếm và bước lọc/sắp xếp.
- Phù hợp lô 200.000 mã:
  Giải pháp 1 không phù hợp (với n = 200.000 thì 200.000^2 lớn gấp 2.500 lần so với n = 4.000, tức mất khoảng hơn 1.200 giây ~ 20 phút).
  Giải pháp 2 rất phù hợp, chỉ mất chưa tới 0.1 giây cho 200.000 mã, kịp xa trước giờ mở bán 11.11.

Số đo thực tế trên máy (Python 3.12.10 trên Windows):
- n = 1.000: Giải pháp 1 mất 30.9 ms | Giải pháp 2 mất 0.2 ms
- n = 2.000: Giải pháp 1 mất 115.0 ms (x3.7) | Giải pháp 2 mất 0.2 ms (x1.0)
- n = 4.000: Giải pháp 1 mất 492.5 ms (x4.3) | Giải pháp 2 mất 0.6 ms (x3.1)
(Ở mức n nhỏ như 1.000 hay 2.000, Giải pháp 2 chạy dưới 1 ms nên số đo bị ảnh hưởng bởi dao động hệ thống khi chạy number=1; ở lô 200.000 mã Giải pháp 2 vẫn hoàn thành trong chưa tới 1 giây theo đúng bài kiểm tra).

Lựa chọn và lý do:
Chọn Giải pháp 2 (dùng dict đếm tần suất) cho lô thật 200.000 mã vì tốc độ O(n) vượt trội hơn hẳn O(n^2) của Giải pháp 1 (xử lý xong trong tích tắc thay vì chờ hàng chục phút), mã nguồn gọn dễ bảo trì, và lượng RAM cho từ điển 200.000 chuỗi chỉ vài chục MB hoàn toàn chấp nhận được trên máy chủ hiện nay.
