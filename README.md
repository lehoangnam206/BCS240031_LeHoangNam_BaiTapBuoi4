# BCS240031_LeHoangNam_BaiTapBuoi4

1. File Book.cs (Đóng vai trò là Model)
File này định nghĩa cấu trúc dữ liệu cho một thực thể là cuốn sách. Khi chương trình chạy, mỗi cuốn sách sẽ là một đối tượng chứa 3 thông tin chính:

Id: Mã định danh của sách (kiểu số nguyên).

Name: Tên cuốn sách. Bạn đã dùng tính năng Data Annotations bằng cách gắn thẻ [Required(ErrorMessage = "Không được để trống")] ngay phía trên. Điều này giúp thiết lập quy tắc xác thực (validation): nếu người dùng cố tình gửi form mà không nhập tên sách, hệ thống sẽ tự động chặn lại và văng ra câu thông báo lỗi kia.

Price: Giá tiền. Tương tự, thẻ [Range(0.01, double.MaxValue, ...)] ép buộc người nhập phải điền một mức giá lớn hơn 0.

2. File HomeController.cs (Đóng vai trò là Controller)
Đây là "người điều phối" tiếp nhận yêu cầu từ trình duyệt của người dùng và quyết định sẽ trả về kết quả gì. Hiện tại, nó đang có 3 hành động (Action):

Index() và Privacy(): Xử lý những truy cập vào trang chủ và trang chính sách bảo mật. Code ở đây rất đơn giản, nó chỉ gọi return View(); để tìm và hiển thị các file giao diện HTML tương ứng (như Index.cshtml và Privacy.cshtml) cho người dùng xem.

AddBook(): Đây là Action quan trọng nhất trong ảnh, được gắn thẻ [HttpGet].

Khi người dùng gõ đường dẫn /Home/AddBook lên thanh địa chỉ của trình duyệt, yêu cầu sẽ chạy vào hàm này.

Lệnh return View(new Models.Book()); sẽ khởi tạo một đối tượng sách mới hoàn toàn và chưa có dữ liệu (new Models.Book()), sau đó truyền đối tượng rỗng này sang giao diện AddBook.cshtml. Việc này nhằm mục đích "trải sẵn" một cái khuôn lên form giao diện, giúp form biết nó cần nhận những thông tin gì (Tên, Giá) để người dùng điền vào.
