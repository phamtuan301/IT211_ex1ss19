Nguyên nhân người dùng phải đăng nhập lại sau khoảng 30 giây nằm ở dòng cấu hình thời gian hết hạn của Access Token:

private final long ACCESS_TOKEN_EXPIRATION_MS = TimeUnit.SECONDS.toMillis(30);
Phân tích

TimeUnit.SECONDS.toMillis(30) sẽ chuyển đổi:

30 giây = 30.000 mili giây

Khi tạo token:

Date now = new Date();
Date expiryDate = new Date(now.getTime() + ACCESS_TOKEN_EXPIRATION_MS);

Giá trị expiryDate sẽ bằng:

Thời điểm hiện tại + 30 giây

Ví dụ:

Thời điểm đăng nhập: 10:00:00
Thời điểm hết hạn: 10:00:30

Sau 30 giây, khi người dùng gửi request đến API:

Jwts.parser()
.setSigningKey(SECRET_KEY)
.parseClaimsJws(token);

JWT sẽ kiểm tra trường exp (Expiration Time). Vì token đã quá hạn nên sẽ phát sinh ngoại lệ (ExpiredJwtException), dẫn đến:

return false;

Hệ thống xem token không hợp lệ và buộc người dùng phải đăng nhập lại.

So sánh với yêu cầu nghiệp vụ
Yêu cầu nghiệp vụ	Cấu hình hiện tại
15 phút	30 giây
900.000 ms	30.000 ms

Như vậy thời gian sống của Access Token đang bị cấu hình sai, ngắn hơn yêu cầu tới:

900 giây / 30 giây = 30 lần

Đây chính là nguyên nhân gốc rễ khiến người dùng liên tục bị đăng xuất.