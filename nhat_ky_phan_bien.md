# Nhật ký giữ – sửa – loại bỏ (Phần C, Mức AI: AI-2)

Họ tên: Trần Nhật Long  Mã sinh viên: B25DTCN310

Quyết định: **giữ** (đúng ở mọi trường hợp biên, giữ nguyên), **sửa** (giữ cách làm của AI, thêm hoặc thay vài dòng), **loại bỏ** (bỏ cách làm của AI, viết lại).
Bằng chứng: tên test `test_em_` em viết, kết quả của test đó với bản của AI (xanh hay đỏ, dòng thông báo của pytest) và với bản em đã sửa.

| Hàm | Trường hợp biên em thử | Test em viết | Kết quả với bản AI | Quyết định | Dòng gây lỗi và cách sửa | Kết quả sau khi sửa |
| ----- | ------------------------ | -------------- | -------------------- | ------------ | -------------------------- | --- |
| `remove_all` | Hai node trùng đứng cạnh nhau ở cuối danh sách | test_em_remove_all_adjacent_and_tail | Đỏ (AttributeError: 'NoneType' object has no attribute 'next') và không cập nhật board.tail khi node cuối bị xóa. | sửa | Dòng 24: đặt prev = prev.next vào else; trước dòng 25 thêm board.tail = prev | Xanh |
| `count_with_prefix` | Tiền tố rỗng "" và không có phần tử khớp | test_em_count_with_prefix_empty_and_all | Xanh(2 và 0) | giữ | giữ nguyên | Xanh |
| `oldest` | Danh sách rỗng | test_em_oldest_empty | Đỏ (AttributeError: 'NoneType' object has no attribute 'value' khi bảng tin rỗng (board.tail is None), trong khi docstring yêu cầu trả None) | sửa | Dòng 14: thêm return None khi board.tail là None | Xanh |

Kết quả cuối cùng của `python -m pytest -q test_ai_bang_tin.py`: 7 passed in 0.02s

Vì sao 4 test AI viết sẵn đều xanh mà module vẫn sai? Trả lời trong 1-2 câu:

Vì 4 test do AI làm thì chỉ kiểm tra các trường hợp thường mà ko kiểm tra hết các trường hợp khác và ko kiểm tra lại các trường hợp biên đã có

Nếu em dùng AI trong phần này, ghi lại câu lệnh đã gửi và chỗ em không đồng ý với câu trả lời:

- Câu lệnh:
- Chỗ không đồng ý và bằng chứng:
