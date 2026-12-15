# Việc đang chờ

1. Đổi chữ nút "Đặt phòng này" thành "Chọn phòng".
2. Cho đặt phòng hộ đồng nghiệp.
3. Thêm lời nhắn "Đang lưu..." khi bấm Đặt phòng.
4. Không cho đặt phòng vào cuối tuần, trừ trường hợp đặc biệt.
5. Sắp xếp phòng ở màn Phòng họp theo sức chứa tăng dần.
6. Tự hủy lịch nếu không ai đến.
7. Sửa lời báo "Thông tin chưa hợp lệ" thành câu nói rõ ô nào còn thiếu.
8. Ngừng sử dụng một phòng.

## Phân loại việc cần spec

| Việc | Cần spec? | Hai cách làm hợp lý (nếu cần) | Chọn sai thì hỏng gì |
| --- | --- | --- | --- |
| 1 | Không | không có | sửa lại chữ là xong |
| 2 | Có | (1) Chọn đồng nghiệp từ danh sách tài khoản và chuyển quyền quản lý lịch/thông báo cho họ; (2) Chỉ ghi thêm tên người dùng phòng vào ghi chú, người đặt vẫn giữ quyền sửa/hủy và nhận thông báo. | Sai phân quyền sửa/hủy lịch, gửi thông báo nhầm người, lệch trách nhiệm sử dụng phòng và phải sửa lại cấu trúc dữ liệu lịch đặt. |
| 3 | Không | không có | chỉ là trạng thái hiển thị tạm lúc lưu, đổi chữ hoặc vị trí rất nhanh, không ảnh hưởng dữ liệu |
| 4 | Có | (1) Chặn người dùng thường đặt cuối tuần, chỉ cho quản trị viên đặt trực tiếp; (2) Cho người dùng gửi yêu cầu đặt cuối tuần kèm lý do ở trạng thái chờ duyệt để quản lý phê duyệt. | Chặn nhầm các cuộc họp/sự kiện khẩn cấp cuối tuần hoặc xây thừa luồng phê duyệt phức tạp, tốn công sửa lại trạng thái đặt phòng. |
| 5 | Không | không có | tiêu chí sắp xếp đã rõ, nếu cần thêm tiêu chí phụ (như theo tên khi cùng sức chứa) chỉ sửa rất gọn |
| 6 | Có | (1) Yêu cầu người đặt check-in thủ công trên ứng dụng/màn hình cửa phòng trong X phút đầu, quá hạn thì tự hủy; (2) Dựa vào cảm biến hiện diện trong phòng, không có người sau X phút thì tự hủy. | Hủy nhầm phòng đang có người họp nếu quên check-in, hoặc xây thừa tính năng check-in/tích hợp phần cứng không phù hợp thực tế. |
| 7 | Không | không có | chỉ là câu thông báo lỗi trên biểu mẫu, nếu câu chữ chưa rõ chỉ cần chỉnh lại nội dung hiển thị, không ảnh hưởng nghiệp vụ |
| 8 | Có | (1) Ẩn phòng khỏi danh sách đặt mới nhưng giữ nguyên các lịch đã đặt từ trước và dữ liệu lịch sử; (2) Ngừng ngay lập tức, tự động hủy toàn bộ lịch tương lai của phòng đó và gửi thông báo cho người đặt. | Hủy mất lịch họp quan trọng mà không xử lý thỏa đáng, hoặc để người dùng đến họp ở phòng đang sửa/ngừng hoạt động, hoặc làm mất dữ liệu lịch sử. |

## Bộ câu hỏi quyết định có viết spec hay không

1. Nếu giao nguyên yêu cầu này cho hai người khác nhau, họ có thể làm theo hơn hai cách hợp lý không?
2. Nếu làm sai hướng đó, hậu quả có chạm tới dữ liệu, phân quyền hay luồng nghiệp vụ khiến việc sửa lại tốn kém (thay vì chỉ đổi chữ/UI vài phút) không?
3. Việc này có chứa luật nghiệp vụ hoặc trường hợp ngoại lệ cần cả nhóm chốt thống nhất trước khi code không?
