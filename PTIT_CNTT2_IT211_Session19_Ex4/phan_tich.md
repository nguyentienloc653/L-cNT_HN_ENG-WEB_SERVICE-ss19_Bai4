# Phần 1 — Phân tích logic

## 1. Kịch bản tấn công: cách thức Refresh Token bị đánh cắp

Do Refresh Token có thời gian sống dài (vài tuần đến vài tháng), kẻ tấn công có động cơ và nhiều cách để chiếm đoạt chuỗi token này nhằm duy trì quyền truy cập trái phép. Ba kịch bản phổ biến nhất gồm:

- Tấn công Cross-Site Scripting (XSS) khi lưu trữ ở localStorage/sessionStorage

  Nếu frontend lưu Refresh Token trong localStorage hoặc sessionStorage, mã JavaScript trên trang (bao gồm mã độc từ XSS) có thể đọc và gửi token này ra ngoài. Kẻ tấn công có thể lợi dụng lỗ hổng trong thư viện bên thứ ba hoặc đầu vào không được kiểm soát để chèn mã độc, từ đó trích xuất Refresh Token và gửi về máy chủ của họ.

- Man-in-the-Middle (MITM) do cấu hình bảo mật truyền tải lỏng lẻo

  Nếu kết nối không bắt buộc HTTPS, hoặc client không kiểm tra chứng chỉ SSL/TLS đúng cách (ví dụ thiếu SSL pinning trên mobile), kẻ tấn công trên cùng mạng có thể can thiệp (ARP spoofing, captive portal...) và trích xuất token khi client gửi yêu cầu làm mới.

- Lưu trữ không an toàn trên thiết bị (client-side storage malpractice)

  Trên mobile, lưu token ở dạng văn bản thuần trong SharedPreferences (Android) hoặc UserDefaults (iOS) thay vì Android Keystore / iOS Keychain sẽ khiến token dễ bị đánh cắp nếu thiết bị bị root/jailbreak hoặc có ứng dụng độc hại có quyền đọc dữ liệu.

## 2. Hậu quả khi Refresh Token bị lộ

Đối với ứng dụng Tài chính - Ngân hàng, hậu quả đặc biệt nghiêm trọng và có tính dây chuyền:

- Duy trì phiên truy cập (session hijacking)

  Kẻ tấn công dùng Refresh Token để liên tục đổi lấy Access Token mới. Ngay cả khi người dùng đổi mật khẩu, nếu hệ thống không có cơ chế liên kết/hủy token, kẻ tấn công vẫn có thể tiếp tục truy cập.

- Qua mặt xác thực đa yếu tố (MFA bypass)

  MFA thường được kích hoạt khi đăng nhập bằng ID/mật khẩu. Nếu đã có Refresh Token, kẻ tấn công chỉ cần gọi API làm mới để có Access Token mà không cần vượt qua bước MFA.

- Thực hiện giao dịch trái phép và thu thập dữ liệu

  Kẻ tấn công có thể thực hiện rút tiền, chuyển khoản, thay đổi cấu hình tài khoản hoặc thu thập lịch sử giao dịch để tống tiền hoặc lừa đảo.

## 3. Đánh giá cơ chế Revoke Token hiện tại và điểm yếu

Cơ chế Revoke truyền thống thường xóa hoặc đánh dấu vô hiệu Refresh Token trong cơ sở dữ liệu khi người dùng đăng xuất. Những điểm yếu chính:

- Bất đối xứng thông tin

  Revoke chỉ xảy ra khi hệ thống biết token cần bị thu hồi hoặc người dùng chủ động báo cáo. Nếu token bị đánh cắp một cách âm thầm, hệ thống có thể không biết để hành động.

- Race condition (chạy đua token)

  Giả sử kẻ tấn công chiếm được một token `T1`. Trước khi hệ thống kịp phát hiện và gọi revoke, kẻ tấn công dùng `T1` để lấy cặp token mới gồm Access Token `A2` và Refresh Token `T2`. Khi hệ thống revoke `T1`, kẻ tấn công đã có `T2` để tiếp tục truy cập.

# Phần 2 — Chiến lược bảo vệ nâng cao (Production)

Để bảo vệ ứng dụng tài chính/ngân hàng, Rikkei Academy đề xuất triển khai đồng thời ba chiến lược phòng vệ sau:

## Chiến lược 1 — Lưu trữ an toàn ở tầng Client bằng cookie bảo mật

Đối với Web/PWA, không lưu Refresh Token vào localStorage. Thay vào đó, server trả Refresh Token dưới dạng cookie với các thuộc tính bảo mật:

- HttpOnly: ngăn mã JavaScript (kể cả mã độc) truy cập cookie.
- Secure: cookie chỉ gửi qua kết nối HTTPS.
- SameSite=Strict hoặc SameSite=Lax: giảm rủi ro CSRF.

Trên mobile, bắt buộc lưu Refresh Token trong Android Keystore hoặc iOS Keychain.

## Chiến lược 2 — Refresh Token Rotation (RTR)

Nguyên lý:

- Mỗi lần client gửi Refresh Token `T1` để đổi access token, server vô hiệu hóa `T1` và trả về cặp mới (`A2`, `T2`).
- Mỗi Refresh Token chỉ dùng một lần (one-time use).

Phát hiện xâm nhập:

- Nếu token cũ `T1` bị gửi lại sau khi đã được xoá/vô hiệu, hệ thống coi đó là replay attack. Khi phát hiện, phải thực hiện hành động khẩn cấp: khoá tài khoản, thu hồi chuỗi token liên quan và yêu cầu người dùng đăng nhập lại bằng thông tin gốc và MFA.

## Chiến lược 3 — Ràng buộc ngữ cảnh và giám sát hành vi

Áp dụng mô hình Zero-Trust: gắn token với ngữ cảnh phát hành (fingerprint, môi trường mạng) và giám sát hành vi:

- Fingerprinting: khi cấp token, băm các thông số như User-Agent, hệ điều hành, độ phân giải, mã thiết bị và gắn vào payload. Khi làm mới, so sánh các thông số này; nếu thay đổi đột ngột thì từ chối.
- IP/địa lý: theo dõi hành vi 'impossible travel' (ví dụ token cấp tại Hà Nội, 5 phút sau yêu cầu làm mới từ IP ở nước khác). Khi phát hiện bất thường, hệ thống chặn và yêu cầu xác thực bổ sung (MFA, sinh trắc) trên thiết bị đã đăng ký.

---

Tài liệu này trình bày các kịch bản tấn công, hậu quả và đề xuất chiến lược bảo vệ cho Refresh Token trong môi trường sản phẩm. Các đề xuất nên được triển khai đồng bộ (client, server, chính sách) để đạt hiệu quả an toàn cao nhất.
