1. Prompt tối ưu
	# Role (Vai trò)
Hãy đóng vai một Chuyên viên Phân tích Hệ thống Cao cấp (Senior System Analyst) có chuyên môn sâu về kiến trúc bảo mật phần mềm, tiêu chuẩn OAuth2/JWT và phân quyền dựa trên vai trò (RBAC).

# Goal (Mục tiêu)
Viết một tài liệu Yêu cầu Chức năng (Functional Requirements - FR) cực kỳ chi tiết và chặt chẽ cho module Đăng nhập (Login flow) của dự án "Shop AI". Tài liệu này phải là bản thiết kế chuẩn xác để lập trình viên (Backend/Frontend) và đội ngũ QA có thể cài đặt, kiểm thử mà không gặp bất kỳ sự mơ hồ nào.

# Context (Ngữ cảnh)
Nền tảng Shop AI áp dụng chuẩn bảo mật JWT để quản lý phiên làm việc (bao gồm cặp Access Token ngắn hạn và Refresh Token dài hạn) và sử dụng RBAC để phân quyền người dùng. Logic xử lý hiện tại nằm rải rác từ bộ lọc bảo mật (Security Filter), các service xác thực cho đến tầng dữ liệu (Repository).

# Constraints & Edge Cases (Ràng buộc & Bẫy dữ liệu)
Tài liệu bắt buộc phải đặc tả chi tiết logic xử lý của hệ thống, sự thay đổi trạng thái trong DB và cấu trúc phản hồi API (HTTP Status, Error Code, Message) đối với 3 trường hợp ngoại lệ sau:
1. Chống Brute-force: Người dùng nhập sai mật khẩu liên tiếp quá 5 lần (Cần làm rõ thời gian khóa, cơ chế đếm ngược và thông báo).
2. Token hết hạn (Expired Token): Access Token hết hạn khi người dùng đang thao tác trong một phiên làm việc đang diễn ra (Cần làm rõ cơ chế làm mới mã ngầm - Silent Refresh bằng Refresh Token vs. bắt buộc đăng xuất nếu Refresh Token cũng hết hạn).
3. Tài khoản bị vô hiệu hóa (Inactive Account): Người dùng có tài khoản đang ở trạng thái "Inactive" hoặc "Suspended" nhưng cố tình đăng nhập bằng đúng mật khẩu (Cần đảm bảo không sinh token và ghi log bảo mật).

# Output Format (Định dạng)
Cấu trúc tài liệu chuyên nghiệp bằng Markdown. Tránh viết tóm tắt chung chung, hãy đi sâu vào các bước xử lý logic. Tài liệu phải bao gồm các phần sau:
- 1. Tổng quan chức năng (Functional Overview)
- 2. Luồng xử lý chuẩn (Happy Path)
- 3. Luồng xử lý ngoại lệ (Detail Handling cho 3 Edge Cases trên)
- 4. Thông số kỹ thuật & Log bảo mật (Mẫu cấu trúc JWT claims và HTTP Status Codes)


2. Tài liệu sinh ra 
# ĐẶC TẢ YÊU CẦU CHỨC NĂNG (FRS)
**Module:** Xác thực & Phân quyền (Luồng Đăng nhập)
**Dự án:** Shop AI
**Phiên bản:** 1.0.0

---

## 1. Tổng quan chức năng
Module Xác thực chịu trách nhiệm quản lý quyền truy cập an toàn của người dùng vào nền tảng Shop AI. Hệ thống tiến hành kiểm tra thông tin đăng nhập, cấp cặp mã token mã hóa (JWT) để duy trì phiên làm việc và gắn kèm danh sách vai trò (roles) vào bối cảnh người dùng nhằm thực thi phân quyền RBAC trên các API được bảo vệ.

---

## 2. Luồng xử lý chuẩn (Happy Path)
*   **Điều kiện tiên quyết:** Tài khoản người dùng đã tồn tại trong cơ sở dữ liệu và có trạng thái `ACTIVE`.
*   **Tác nhân:** Người dùng / Ứng dụng Client.
*   **Các bước thực hiện:**
    1. Client gửi một yêu cầu HTTP POST đến endpoint `/api/v1/auth/login` chứa `username` (email) và `password`.
    2. Hệ thống băm (hash) mật khẩu đầu vào và so sánh với mã băm đã lưu trong DB.
    3. Sau khi xác thực thành công, hệ thống reset bộ đếm số lần đăng nhập sai (`failed_login_attempts`) về 0.
    4. Hệ thống lấy danh sách vai trò (roles) và quyền hạn (permissions) của người dùng từ bảng RBAC.
    5. Hệ thống khởi tạo cặp mã JWT:
        *   **Access Token:** Thời gian sống ngắn (ví dụ: 15 phút), chứa định danh user và claims về `roles`.
        *   **Refresh Token:** Thời gian sống dài (ví dụ: 7 ngày), được lưu an toàn trong HttpOnly, SameSite=Strict cookie hoặc DB mã hóa.
    6. Hệ thống trả về trạng thái `HTTP 200 OK` kèm Access Token trong JSON payload.

---

## 3. Luồng xử lý ngoại lệ (Xử lý bẫy dữ liệu)

### EX-01: Bảo vệ chống Brute-force (Sai mật khẩu 5 lần liên tiếp)
*   **Tác nhân kích hoạt:** Người dùng nhập sai mật khẩu lần thứ 5 liên tiếp trong vòng 24 giờ.
*   **Logic hệ thống & Thay đổi trạng thái:**
    1. Với mỗi lần đăng nhập thất bại, hệ thống tăng giá trị cột `failed_login_attempts` trong DB lên 1.
    2. Khi bộ đếm đạt giá trị 5, hệ thống tự động chuyển trạng thái tài khoản sang `TEMPORARILY_LOCKED`.
    3. Hệ thống ghi nhận thời gian bắt đầu khóa (`lockout_started_at`) và tính toán thời gian mở khóa (`lockout_until` = thời gian hiện tại + 15 phút).
*   **Đặc tả phản hồi API:**
    *   **HTTP Status:** `423 Locked`
    *   **Payload:**
        ```json
        {
          "success": false,
          "error_code": "AUTH_ACCOUNT_TEMPORARILY_LOCKED",
          "message": "Tài khoản của bạn đã bị khóa tạm thời do nhập sai mật khẩu quá 5 lần.",
          "details": {
            "lockout_duration_minutes": 15,
            "unlock_at": "2026-06-30T12:30:00Z"
          }
        }
        ```
*   **Hành vi sau khi khóa:** Mọi yêu cầu đăng nhập trong 15 phút này sẽ bị từ chối ngay lập tức bằng lỗi `HTTP 423` mà không cần kiểm tra mật khẩu đúng/sai. Sau 15 phút, nếu người dùng nhập đúng credentials, hệ thống sẽ tự động mở khóa và reset bộ đếm.

### EX-02: Xử lý Access Token hết hạn (Khi đang trong phiên làm việc)
*   **Tác nhân kích hoạt:** Client gửi yêu cầu lấy dữ liệu (vị dụ: `/api/v1/cart`) bằng một Access Token đã hết hạn, nhưng phiên làm việc của người dùng vẫn đang hoạt động.
*   **Logic hệ thống & Cơ chế Silent Refresh:**
    1. `JWT Security Filter` chặn request, phân tích token và bắt được ngoại lệ `ExpiredJwtException`.
    2. Thay vì ngắt quãng trải nghiệm của người dùng, interceptor phía Frontend sẽ bắt mã lỗi hết hạn token và tự động gọi ngầm endpoint `/api/v1/auth/refresh`.
    3. Backend kiểm tra Refresh Token gửi kèm trong HttpOnly cookie:
        *   **Kịch bản 2A (Refresh Token hợp lệ):** Backend xác thực chữ ký token, đảm bảo chưa bị thu hồi, sinh ra một Access Token *mới* và trả về `HTTP 200 OK`. Frontend lấy token mới và thực hiện lại request `/api/v1/cart` một cách mượt mà.
        *   **Kịch bản 2B (Refresh Token cũng hết hạn):** Hệ thống hủy bỏ toàn bộ phiên làm việc.
*   **Đặc tả phản hồi API (Đối với Kịch bản 2B - Bắt buộc đăng xuất):**
    *   **HTTP Status:** `401 Unauthorized`
    *   **Payload:**
        ```json
        {
          "success": false,
          "error_code": "AUTH_SESSION_EXPIRED",
          "message": "Phiên làm việc của bạn đã hết hạn hoàn toàn. Vui lòng đăng nhập lại."
        }
        ```
    *   **Hành động phía Client:** Xóa bỏ token lưu trong bộ nhớ tạm và chuyển hướng người dùng về trang `/login`.

### EX-03: Cố định đăng nhập vào tài khoản bị vô hiệu hóa (Inactive)
*   **Tác nhân kích hoạt:** Người dùng có tài khoản lưu trong DB với trạng thái `INACTIVE` hoặc `SUSPENDED` thực hiện đăng nhập bằng đúng mật khẩu.
*   **Logic hệ thống:**
    1. Hệ thống xác thực thông tin tài khoản và mật khẩu trùng khớp thành công.
    2. Trước khi tiến hành tạo mã token, hệ thống thực hiện bước kiểm tra điều kiện (Guard Clause): Kiểm tra cờ trạng thái `account_status`.
    3. Do trạng thái là `INACTIVE`, hệ thống lập tức chặn luồng xử lý. **Tuyệt đối không** sinh ra bất kỳ Access Token hay Refresh Token nào.
*   **Đặc tả phản hồi API:**
    *   **HTTP Status:** `403 Forbidden`
    *   **Payload:**
        ```json
        {
          "success": false,
          "error_code": "AUTH_ACCOUNT_INACTIVE",
          "message": "Tài khoản này đã bị vô hiệu hóa. Vui lòng liên hệ bộ phận hỗ trợ."
        }
        ```

---

## 4. Thông số kỹ thuật & Log bảo mật

### Cấu trúc dữ liệu JWT mẫu (Claims Payload)
```json
{
  "sub": "user_123456789",
  "email": "linh.nguyen@example.com",
  "status": "ACTIVE",
  "roles": ["ROLE_CUSTOMER"],
  "permissions": ["cart:write", "checkout:process"],
  "iat": 1782820330,
  "exp": 1782821230
}