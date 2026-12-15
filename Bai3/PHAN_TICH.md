PHÂN TÍCH BÀI 3 - LỖI HOÀN TÁC, LÀM LẠI

1. Chạy tay kịch bản mã cũ
Ban đầu:
- parts = []
- undo_stack = []
- redo_stack = []
Sau khi viết "Tai nghe":
- parts = ["Tai nghe"]
- undo_stack = ["Tai nghe"]
- redo_stack = []
Sau khi viết "không dây":
- parts = ["Tai nghe", "không dây"]
- undo_stack = ["Tai nghe", "không dây"]
- redo_stack = []
Sau khi viết "chống ồn":
- parts = ["Tai nghe", "không dây", "chống ồn"]
- undo_stack = ["Tai nghe", "không dây", "chống ồn"]
- redo_stack = []
Sau lần undo đầu tiên:
- parts = ["Tai nghe", "không dây"]
- undo_stack = ["Tai nghe", "không dây"]
- redo_stack = ["chống ồn"]

Lỗi của redo cũ là chỉ đưa phần tử trở lại parts mà không đưa vào undo_stack. Vì vậy hai danh sách không còn đồng bộ.
Khi tiếp tục undo, undo_stack có thể rỗng trong khi parts vẫn còn phần tử. Lệnh pop() tiếp theo gây lỗi IndexError.

2. Sửa redo()
Sau khi lấy phần tử từ redo_stack và thêm vào parts, cần thêm phần tử đó vào undo_stack.
Kiểm tra:
- Viết A, B.
- Undo: còn A.
- Redo: trở lại A B.
- Undo: trở lại A.
Kết quả đúng: A.

3. Sửa write()
Khi người dùng viết nội dung mới sau khi undo, lịch sử redo cũ không còn phù hợp.
Ví dụ:
- Viết A, B.
- Undo: còn A.
- Viết X: nội dung thành A X.
- Redo: không làm gì vì lịch sử redo đã bị xóa.
Nếu không xóa redo_stack, chương trình có thể thêm lại B sai thứ tự.
Cách sửa: gọi self.redo_stack.clear() trong write().

4. Sửa undo() khi không có gì để hoàn tác
Cần kiểm tra undo_stack trước khi gọi pop().
Nếu danh sách rỗng thì undo() không thực hiện thao tác nào.
Không nên đặt try/except quanh toàn bộ hàm vì có thể che giấu những lỗi khác trong chương trình. Kiểm tra điều kiện trước khi pop() giúp xử lý đúng trường hợp danh sách rỗng.

5. Độ phức tạp thời gian
- write(): O(1), thêm một phần tử vào cuối danh sách và xóa redo_stack.
- undo(): O(1), lấy và xóa phần tử cuối danh sách.
- redo(): O(1), lấy và thêm phần tử cuối danh sách.
- text(): O(n), phải ghép tất cả phần tử trong parts thành chuỗi.

6. Các bộ dữ liệu kiểm thử
Bộ 1: Undo trước khi viết
- Dữ liệu: tạo editor rỗng rồi gọi undo().
- Kết quả mong đợi: chuỗi rỗng.
- Kết quả: đúng, không phát sinh lỗi.
Bộ 2: Redo trước khi undo
- Dữ liệu: viết A rồi gọi redo().
- Kết quả mong đợi: A.
- Kết quả: đúng, nội dung không thay đổi.
Bộ 3: Undo tất cả rồi redo tất cả
- Dữ liệu: viết A, B; undo hai lần; redo hai lần.
- Kết quả mong đợi: A B.
- Kết quả: đúng.
Bộ 4: Viết mới khi đang có lịch sử undo
- Dữ liệu: viết A, B; undo; viết X; redo.
- Kết quả mong đợi: A X.
- Kết quả: đúng, nội dung B không được làm lại.

7. Vì sao dùng hai stack thay vì queue?
Undo và redo cần xử lý theo nguyên tắc LIFO (Last In, First Out).
Nghĩa là thao tác gần nhất sẽ được hoàn tác hoặc làm lại trước.
Stack phù hợp vì có thể thêm và lấy phần tử ở cuối danh sách. Queue hoạt động theo FIFO (First In, First Out), không phù hợp với yêu cầu này.