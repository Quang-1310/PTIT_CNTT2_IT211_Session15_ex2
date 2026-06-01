1. So sánh

Cơ chế xác thực
Ứng dụng Web truyền thống: Sử dụng Session Cookie (thường là JSESSIONID). Khi người dùng đăng nhập thành công, một session được tạo trên RAM của Server và Cookie tương ứng được lưu tại trình duyệt.
Ứng dụng REST API: Sử dụng Token tự chứa (như JWT). Token được lưu ở phía Client (LocalStorage, Secure Storage của Mobile) và được đính kèm chủ động vào HTTP Header.

Cơ chế xác thực
Ứng dụng Web truyền thống:Trình duyệt có cơ chế tự động đính kèm Cookie vào mọi request gửi tới Domain đích, bất kể request đó xuất phát từ trang web nào (Cross-Site).
Ứng dụng REST API: Trình duyệt không tự động đính kèm Token trong Header. Mọi request muốn có Token đều phải do mã nguồn của Client chủ động chèn vào.

Cơ chế xác thực
Ứng dụng Web truyền thống:Rất cao. Kẻ tấn công chỉ cần lừa người dùng click vào link độc hại để mượn Cookie tự động của trình duyệt nhằm thực hiện request giả mạo.
Ứng dụng REST API: Hầu như không có. Kẻ tấn công có thể ép trình duyệt gửi request ngầm nhưng không thể ép trình duyệt tự lấy Token từ LocalStorage/Mobile Storage để đính vào Header.

Cơ chế xác thực
Ứng dụng Web truyền thống:Bắt buộc sử dụng CSRF Token đồng bộ với Session. Mỗi Form POST/PUT phải chứa một Token ẩn ngẫu nhiên được Server sinh ra để đối chiếu trực tiếp.
Ứng dụng REST API: Vô hiệu hóa CSRF (nếu Token nằm ở Header) HOẶC dùng CookieCsrfTokenRepository (nếu Token xác thực lưu ở Cookie) để Client đọc Token qua JavaScript và gửi ngược lại qua Header custom.

2. Nguy cơ khi vô hiệu hóa CSRF một cách mù quáng

Việc tắt hoàn toàn tính năng CSRF protection (csrf.disable()) mà không phân biệt rõ ràng kiến trúc hệ thống sẽ mở ra một lỗ hổng nghiêm trọng cho các ứng dụng Web truyền thống (Sử dụng Session/Cookie):

Bị mượn quyền thực thi trái phép: Nếu một ứng dụng Web có tính năng chuyển khoản hoặc đổi mật khẩu chạy bằng Session, khi tắt CSRF, kẻ tấn công có thể tạo một trang web giả mạo chứa thẻ <form> tự động submit đến API /api/account/transfer. Người dùng chỉ cần lướt qua trang web giả mạo này khi chưa đăng xuất Web chính, tiền sẽ lập tức bị chuyển đi do trình duyệt tự động nạp Session Cookie hợp lệ.

Sai lệch bản chất Stateless: Rất nhiều lập trình viên tắt CSRF trên ứng dụng Web vì nó gây ra lỗi 403 Forbidden khi submit Form, điều này vô tình triệt tiêu lớp phòng vệ mặc định vững chắc nhất của Spring Security, biến hệ thống thành "mồi ngon" cho các cuộc tấn công chiếm đoạt quyền thực thi.