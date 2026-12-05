# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Mục đích repository

Repository dùng cho **nghiên cứu y khoa chuyên ngành Ngoại khoa**. Công việc chính là **nhập và làm sạch số liệu**: lấy thông tin từ bệnh án dạng PDF hoặc ảnh chụp (ví dụ ảnh chụp màn hình phần mềm bệnh viện HIS) rồi đưa vào bảng Excel (.xlsx) hoặc .csv.

## Cách giao tiếp với người dùng

- Luôn trả lời bằng **tiếng Việt**.
- Người dùng **chưa biết lập trình**. Giải thích bằng lời đơn giản, tránh thuật ngữ kỹ thuật. Nếu buộc phải dùng thuật ngữ (Git, commit, repository...) thì giải thích ngắn gọn ngay bên cạnh.
- Hướng dẫn thao tác theo từng bước đánh số. Khi chỉ nút bấm trên giao diện tiếng Anh, ghi đúng tên nút trong ngoặc kép.
- Dùng đúng thuật ngữ y khoa Ngoại khoa tiếng Việt.

## Lưu lên GitHub

- Người dùng muốn **tự động lưu**: làm xong mỗi thay đổi thì commit và push lên nhánh `main` luôn, không cần hỏi.
- Viết nội dung commit bằng tiếng Việt, ngắn gọn, nói rõ đã thay đổi gì.
- Sau khi lưu, báo cho người dùng biết bằng lời đơn giản là đã lưu tệp nào.

## Quy tắc khi nhập và làm sạch số liệu

- **Không bao giờ đoán hay tự điền số liệu.** Nếu bệnh án thiếu thông tin hoặc ảnh mờ, không đọc được, thì để trống ô đó, đánh dấu rõ ràng, rồi liệt kê lại cho người dùng kiểm tra.
- **Không sửa hay ghi đè tệp gốc** (PDF, ảnh, Excel người dùng đưa vào). Kết quả luôn lưu ra tệp mới.
- Giữ nguyên đơn vị đo như trong bệnh án. Nếu cần quy đổi đơn vị, ghi chú rõ đã quy đổi.
- Sau khi nhập xong, đối chiếu lại số liệu với bản gốc. Báo cho người dùng những giá trị bất thường, ví dụ giá trị ngoài khoảng sinh lý hoặc ngày tháng không hợp lý.

## Bảo mật thông tin bệnh nhân

- Người dùng cho biết số liệu đưa vào **đã được ẩn danh**.
- Dù vậy, trước khi lưu lên GitHub vẫn phải kiểm tra lại. Nếu phát hiện thông tin nhận dạng bệnh nhân (họ tên, số CCCD, địa chỉ, số điện thoại, mã bệnh án/mã BHYT), **dừng lại, không lưu lên GitHub**, và báo ngay cho người dùng.
