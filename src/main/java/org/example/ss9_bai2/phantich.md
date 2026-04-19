Đoạn kiểm tra if (guestName == null) trong hàm thực tế không bao giờ được thực thi trong trường hợp khách truy cập lần đầu.

Nguyên nhân là do Spring xử lý annotation @CookieValue trước khi phương thức controller được gọi. Mặc định, @CookieValue có thuộc tính required = true, nghĩa là cookie bắt buộc phải tồn tại.

Khi khách truy cập lần đầu, trình duyệt chưa có cookie guest_name, nên Spring không thể bind giá trị vào tham số guestName. Ngay lập tức, Spring sẽ ném ra exception MissingRequestCookieException và trả về lỗi 400 Bad Request.

Do exception xảy ra trước khi vào phương thức, nên toàn bộ code bên trong method, bao gồm cả câu lệnh if (guestName == null), sẽ không bao giờ được chạy tới.
Việc kiểm tra null trong method là vô nghĩa vì chương trình đã bị chặn từ trước ở bước binding của Spring.