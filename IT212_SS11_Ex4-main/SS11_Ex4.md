
---

# BÀI 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

### 1. Mega-Prompt Thiết kế

Dưới đây là Mega-Prompt duy nhất, áp dụng chuẩn cấu trúc 5 thành phần để yêu cầu AI thực hiện đồng thời cả việc sinh dữ liệu giả lập và mã nguồn kiểm thử:

> **[Role]** Hãy đóng vai trò là một Senior QA Automation Engineer kiêm Java Developer chuyên nghiệp.
> **[Context]** Tôi đang xây dựng bộ kiểm thử (Unit Test) cho class `UserAuthentication` chứa phương thức `login(String username, String password)`. Do chưa có môi trường Database test, tôi cần giả lập toàn bộ dữ liệu kiểm thử (Mock Data). 
> **[Goal]** Nhiệm vụ của bạn là sinh một bộ dữ liệu Mock Data chuẩn JSON và viết một class JUnit 5 hoàn chỉnh để đọc/test bộ dữ liệu này.
> **[Constraints]** > 1. **Về Mock Data:** Sinh một mảng JSON chứa chính xác 5 đối tượng đại diện cho 5 kịch bản: (1) Thông tin đúng (Happy Path), (2) Sai mật khẩu, (3) Tài khoản bị khóa (Locked), (4) Có chứa mã độc SQL Injection ở username, (5) Mật khẩu bị rỗng. Mỗi object cần có các trường: `scenario`, `username`, `password`, và `expectedResult`.
> 2. **Về Mã nguồn Test:** Sử dụng JUnit 5. Hãy giả định (mock) một class `UserAuthentication` nhúng ngay trong file với logic xử lý cơ bản để test có thể biên dịch và chạy thành công.
> 3. **Về Xử lý dữ liệu:** Hardcode chuỗi JSON vào một biến `String` tĩnh trong class Test, sau đó sử dụng thư viện `Jackson ObjectMapper` để parse chuỗi này thành danh sách đối tượng (hoặc dùng `@MethodSource` kết hợp Stream) và thực hiện `Assert` cho từng kịch bản.
> **[Format]** Trình bày đầu ra gồm 2 phần rõ rệt: Đầu tiên là khối code block chứa riêng bộ JSON Mock Data. Thứ hai là khối code block chứa toàn bộ mã nguồn Java JUnit 5. Không giải thích dông dài.

---

### 2. Bộ dữ liệu giả lập (JSON Mock Data)

Dưới đây là bộ dữ liệu JSON đại diện cho 5 kịch bản kiểm thử (Edge Cases) do AI sinh ra:

```json
[
  {
    "scenario": "Thông tin đăng nhập hoàn toàn chính xác (Happy Path)",
    "username": "admin_user",
    "password": "SecurePassword123!",
    "expectedResult": "SUCCESS"
  },
  {
    "scenario": "Sai mật khẩu",
    "username": "admin_user",
    "password": "WrongPassword456",
    "expectedResult": "WRONG_PASSWORD"
  },
  {
    "scenario": "Tài khoản đang bị khóa do nhập sai nhiều lần",
    "username": "locked_user",
    "password": "AnyPassword",
    "expectedResult": "ACCOUNT_LOCKED"
  },
  {
    "scenario": "Tấn công SQL Injection thông qua Username",
    "username": "admin' OR '1'='1",
    "password": "AnyPassword",
    "expectedResult": "INVALID_INPUT"
  },
  {
    "scenario": "Mật khẩu bị bỏ trống",
    "username": "valid_user",
    "password": "",
    "expectedResult": "EMPTY_CREDENTIALS"
  }
]