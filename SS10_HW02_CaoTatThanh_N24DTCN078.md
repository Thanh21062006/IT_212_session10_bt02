Bài 2: Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng
1. Nội dung Prompt tối ưu
Vai trò:
Bạn là System Analyst kiêm Security Business Analyst có kinh nghiệm viết tài liệu Functional Requirements cho hệ thống thương mại điện tử sử dụng JWT Authentication và RBAC Authorization.

Mục tiêu:
Hãy phân tích module Authentication của dự án Shop AI và viết tài liệu Functional Requirements chi tiết cho chức năng Đăng nhập. Tài liệu cần đủ rõ để Developer, Tester và Business Analyst có thể hiểu đúng nghiệp vụ, triển khai đúng logic và viết test case tương ứng.

Ngữ cảnh:
Shop AI là hệ thống thương mại điện tử có nhiều vai trò người dùng như CUSTOMER, STAFF, ADMIN và SUPER_ADMIN. Hệ thống sử dụng JWT để xác thực phiên đăng nhập và RBAC để kiểm soát quyền truy cập theo vai trò.
Người dùng đăng nhập bằng email/username và password. Sau khi đăng nhập thành công, hệ thống trả về JWT access token, thông tin người dùng và danh sách quyền/role tương ứng.
Module Authentication cần đảm bảo an toàn bảo mật, xử lý lỗi rõ ràng và không tiết lộ thông tin nhạy cảm như mật khẩu hoặc chi tiết nội bộ của hệ thống.

Ràng buộc:
1. Tài liệu phải mô tả đầy đủ các luồng:
   - Đăng nhập thành công.
   - Đăng nhập thất bại do sai thông tin.
   - Tài khoản bị khóa hoặc Inactive.
   - Người dùng nhập sai mật khẩu quá 5 lần.
   - Token JWT hết hạn trong lúc phiên làm việc đang diễn ra.
   - Người dùng có token hợp lệ nhưng không đủ quyền RBAC để truy cập tài nguyên.
2. Bắt buộc đặc tả rõ cách hệ thống xử lý 3 edge cases sau:
   - Người dùng nhập sai mật khẩu quá 5 lần.
   - Token JWT hết hạn trong lúc phiên làm việc đang diễn ra.
   - Tài khoản người dùng ở trạng thái Inactive nhưng cố tình thực hiện đăng nhập.
3. Không được mô tả chung chung. Mỗi yêu cầu chức năng phải có:
   - Mã yêu cầu, ví dụ AUTH-FR-01.
   - Tên yêu cầu.
   - Mô tả.
   - Input.
   - Processing.
   - Output.
   - Exception/Edge cases.
   - Priority.
4. Không được đề xuất lưu password dạng plain text. Phải giả định password đã được hash.
5. Không được trả về thông báo lỗi quá chi tiết làm lộ thông tin tài khoản. Ví dụ không trả lời “email tồn tại nhưng sai mật khẩu”.
6. Nếu đăng nhập thất bại, hệ thống phải ghi nhận số lần thất bại và có cơ chế khóa tạm thời sau quá 5 lần.
7. Nếu token expired, API phải trả về HTTP 401 và hướng dẫn client gọi refresh token hoặc yêu cầu đăng nhập lại tùy thiết kế.
8. Nếu tài khoản Inactive, hệ thống phải từ chối đăng nhập và không cấp JWT.
9. Tài liệu phải viết bằng tiếng Việt, rõ ràng, có cấu trúc chuẩn nghiệp vụ.

Định dạng đầu ra:
Hãy xuất tài liệu Functional Requirements theo cấu trúc sau:

1. Tổng quan module Authentication.
2. Actor liên quan.
3. Assumptions.
4. Functional Requirements dạng bảng.
5. Business Rules.
6. Error Handling & Edge Cases.
7. Acceptance Criteria.
8. Gợi ý test case chính cho QA.
2. Tài liệu Functional Requirements do AI sinh ra
# Functional Requirements - Module Authentication Shop AI

## 1. Tổng quan module Authentication

Module Authentication của Shop AI chịu trách nhiệm xác thực danh tính người dùng khi đăng nhập vào hệ thống. Sau khi xác thực thành công, hệ thống cấp JWT access token cho người dùng và sử dụng RBAC để xác định các quyền truy cập tương ứng với vai trò của người dùng.

Module này cần đảm bảo:
- Chỉ người dùng hợp lệ mới được đăng nhập.
- Không cấp token cho tài khoản bị khóa hoặc Inactive.
- Không để lộ thông tin nhạy cảm khi đăng nhập thất bại.
- Kiểm soát số lần đăng nhập sai.
- Xử lý trường hợp JWT hết hạn trong phiên làm việc.
- Hỗ trợ phân quyền truy cập theo vai trò.

---

## 2. Actor liên quan

| Actor | Mô tả |
|---|---|
| Guest/User chưa đăng nhập | Người dùng nhập email/username và password để đăng nhập |
| Customer | Người dùng mua hàng trên hệ thống |
| Staff | Nhân viên xử lý đơn hàng hoặc hỗ trợ vận hành |
| Admin | Người quản trị hệ thống |
| Super Admin | Người có quyền cao nhất trong hệ thống |
| System | Hệ thống xác thực, cấp token và kiểm tra quyền truy cập |

---

## 3. Assumptions

| Mã | Giả định |
|---|---|
| AS-01 | Password của người dùng được lưu dưới dạng hash, không lưu plain text |
| AS-02 | Hệ thống sử dụng JWT access token để xác thực request |
| AS-03 | Hệ thống sử dụng RBAC để kiểm tra quyền truy cập theo role |
| AS-04 | Mỗi user có trạng thái tài khoản như ACTIVE, INACTIVE hoặc LOCKED |
| AS-05 | Hệ thống có cơ chế ghi nhận số lần đăng nhập thất bại |
| AS-06 | Token hết hạn sẽ bị từ chối ở tầng security filter hoặc authentication middleware |

---

## 4. Functional Requirements

| Mã yêu cầu | Tên yêu cầu | Mô tả | Input | Processing | Output | Exception/Edge Cases | Priority |
|---|---|---|---|---|---|---|---|
| AUTH-FR-01 | Đăng nhập bằng tài khoản hợp lệ | Hệ thống cho phép người dùng đăng nhập bằng email/username và password hợp lệ | email/username, password | Kiểm tra input, tìm user, kiểm tra trạng thái tài khoản, so khớp password hash, lấy role/permission, tạo JWT | JWT access token, thông tin user, role/permission | Nếu input rỗng thì trả lỗi validation | High |
| AUTH-FR-02 | Kiểm tra thông tin đăng nhập sai | Hệ thống từ chối đăng nhập nếu email/username hoặc password không chính xác | email/username, password | Kiểm tra thông tin đăng nhập, tăng số lần đăng nhập sai nếu xác thực thất bại | HTTP 401, thông báo lỗi chung | Không trả lời chi tiết email sai hay password sai | High |
| AUTH-FR-03 | Giới hạn số lần nhập sai mật khẩu | Nếu người dùng nhập sai mật khẩu quá 5 lần, hệ thống khóa tạm thời tài khoản hoặc chặn đăng nhập trong một khoảng thời gian | email/username, password sai | Tăng failedLoginAttempts. Nếu số lần sai > 5 thì cập nhật trạng thái khóa tạm thời hoặc set lockUntil | HTTP 423 hoặc HTTP 401 với thông báo tài khoản tạm thời bị khóa | Không cấp JWT dù password sau đó được nhập đúng trong thời gian khóa | High |
| AUTH-FR-04 | Không cho tài khoản Inactive đăng nhập | Nếu tài khoản ở trạng thái Inactive, hệ thống từ chối đăng nhập và không cấp JWT | email/username, password | Sau khi tìm thấy user, kiểm tra status trước khi tạo token | HTTP 403, thông báo tài khoản chưa được kích hoạt hoặc đang bị vô hiệu hóa | Không tạo access token và không tạo refresh token | High |
| AUTH-FR-05 | Cấp JWT access token sau khi đăng nhập thành công | Sau khi xác thực thành công, hệ thống tạo JWT chứa userId, role và thời gian hết hạn | User hợp lệ | Tạo claims, ký token bằng secret/private key, thiết lập expiration time | Access token và metadata liên quan | Nếu lỗi tạo token thì trả HTTP 500 có kiểm soát | High |
| AUTH-FR-06 | Reset số lần đăng nhập sai sau khi đăng nhập thành công | Khi user đăng nhập thành công, hệ thống reset failedLoginAttempts về 0 | User hợp lệ | Cập nhật failedLoginAttempts = 0 | Đăng nhập thành công | Nếu cập nhật thất bại thì ghi log và xử lý theo transaction policy | Medium |
| AUTH-FR-07 | Kiểm tra JWT trong các request sau đăng nhập | Với các API cần xác thực, hệ thống kiểm tra token trước khi cho truy cập | Authorization header Bearer token | Parse token, kiểm tra chữ ký, kiểm tra expiration, lấy userId và role | Cho phép request đi tiếp nếu hợp lệ | Token thiếu, sai định dạng, sai chữ ký hoặc expired thì trả 401 | High |
| AUTH-FR-08 | Xử lý JWT expired trong phiên làm việc | Nếu access token hết hạn trong lúc người dùng đang thao tác, hệ thống từ chối request hiện tại | Expired JWT | Security Filter phát hiện token hết hạn | HTTP 401, mã lỗi TOKEN_EXPIRED | Client gọi refresh token nếu có, hoặc yêu cầu đăng nhập lại | High |
| AUTH-FR-09 | Kiểm tra quyền truy cập RBAC | Sau khi xác thực JWT hợp lệ, hệ thống kiểm tra role/permission trước khi truy cập tài nguyên | JWT hợp lệ, endpoint cần quyền | So sánh role/permission của user với quyền yêu cầu của API | Cho phép truy cập nếu đủ quyền | Nếu không đủ quyền thì trả HTTP 403 Forbidden | High |
| AUTH-FR-10 | Ghi log sự kiện đăng nhập | Hệ thống ghi log các sự kiện đăng nhập thành công, thất bại, tài khoản bị khóa và token expired | Thông tin request đăng nhập | Ghi log có kiểm soát, không ghi password/token đầy đủ | Log phục vụ audit | Không được log password hoặc full JWT | Medium |

---

## 5. Business Rules

| Mã rule | Nội dung |
|---|---|
| BR-01 | Password phải được so sánh bằng cơ chế hash matching, không so sánh plain text |
| BR-02 | Hệ thống không được trả về thông báo phân biệt “email đúng nhưng password sai” |
| BR-03 | Người dùng nhập sai mật khẩu quá 5 lần sẽ bị khóa tạm thời hoặc chặn đăng nhập theo chính sách bảo mật |
| BR-04 | Tài khoản Inactive không được cấp access token trong mọi trường hợp |
| BR-05 | JWT access token phải có thời gian hết hạn |
| BR-06 | Token expired phải bị từ chối với HTTP 401 |
| BR-07 | User đã xác thực nhưng không đủ quyền truy cập API phải nhận HTTP 403 |
| BR-08 | Không log password, refresh token hoặc full access token |
| BR-09 | Sau khi đăng nhập thành công, số lần đăng nhập sai phải được reset |
| BR-10 | RBAC phải được kiểm tra sau bước xác thực token |

---

## 6. Error Handling & Edge Cases

### 6.1. Người dùng nhập sai mật khẩu quá 5 lần

| Nội dung | Đặc tả |
|---|---|
| Điều kiện | Người dùng nhập sai password liên tiếp quá 5 lần |
| Hành vi hệ thống | Tăng biến failedLoginAttempts sau mỗi lần sai |
| Khi vượt ngưỡng | Khóa tạm tài khoản hoặc đặt lockUntil |
| Response | HTTP 423 Locked hoặc HTTP 401 tùy quy ước API |
| Message | “Tài khoản tạm thời bị khóa do đăng nhập sai quá nhiều lần. Vui lòng thử lại sau.” |
| Bảo mật | Không tiết lộ password sai hay email tồn tại |
| Token | Không cấp JWT |

### 6.2. Token JWT hết hạn trong lúc phiên làm việc đang diễn ra

| Nội dung | Đặc tả |
|---|---|
| Điều kiện | User gửi request với access token đã expired |
| Vị trí xử lý | JWT Security Filter |
| Hành vi hệ thống | Từ chối request hiện tại |
| Response | HTTP 401 Unauthorized |
| Error code | TOKEN_EXPIRED |
| Client action | Gọi refresh token nếu hệ thống hỗ trợ, nếu không thì yêu cầu đăng nhập lại |
| Bảo mật | Không xử lý tiếp business logic khi token đã expired |

### 6.3. Tài khoản Inactive cố tình đăng nhập

| Nội dung | Đặc tả |
|---|---|
| Điều kiện | User tồn tại nhưng status = INACTIVE |
| Hành vi hệ thống | Từ chối đăng nhập trước khi tạo token |
| Response | HTTP 403 Forbidden |
| Message | “Tài khoản không hoạt động. Vui lòng liên hệ quản trị viên.” |
| Token | Không cấp access token hoặc refresh token |
| Log | Ghi log cảnh báo đăng nhập bằng tài khoản Inactive |

---

## 7. Acceptance Criteria

| Mã | Tiêu chí chấp nhận |
|---|---|
| AC-01 | Người dùng ACTIVE nhập đúng tài khoản và mật khẩu thì đăng nhập thành công |
| AC-02 | Đăng nhập thành công phải trả về JWT access token |
| AC-03 | Đăng nhập sai thông tin phải trả HTTP 401 |
| AC-04 | Hệ thống không tiết lộ cụ thể email sai hay password sai |
| AC-05 | Nhập sai mật khẩu quá 5 lần phải bị khóa tạm thời hoặc bị chặn đăng nhập |
| AC-06 | Tài khoản INACTIVE không được đăng nhập dù password đúng |
| AC-07 | Token expired phải bị từ chối với HTTP 401 |
| AC-08 | User có token hợp lệ nhưng không đủ quyền phải nhận HTTP 403 |
| AC-09 | Hệ thống không log password hoặc full JWT |
| AC-10 | Số lần đăng nhập sai được reset sau khi đăng nhập thành công |

---

## 8. Gợi ý test case chính cho QA

| Test Case ID | Mô tả | Input | Expected Result |
|---|---|---|---|
| TC-AUTH-01 | Đăng nhập thành công | ACTIVE user, đúng password | HTTP 200, trả JWT |
| TC-AUTH-02 | Sai password | ACTIVE user, sai password | HTTP 401 |
| TC-AUTH-03 | Sai password 5 lần | Nhập sai liên tục 5 lần | failedLoginAttempts tăng |
| TC-AUTH-04 | Sai password quá 5 lần | Lần sai thứ 6 | Tài khoản bị khóa tạm thời |
| TC-AUTH-05 | Tài khoản Inactive đăng nhập | INACTIVE user, đúng password | HTTP 403, không trả JWT |
| TC-AUTH-06 | Token expired gọi API | Expired token | HTTP 401, TOKEN_EXPIRED |
| TC-AUTH-07 | Token hợp lệ nhưng thiếu quyền | Role CUSTOMER gọi API ADMIN | HTTP 403 |
| TC-AUTH-08 | Thiếu Authorization header | Không gửi token | HTTP 401 |
| TC-AUTH-09 | Token sai chữ ký | Token bị chỉnh sửa | HTTP 401 |
| TC-AUTH-10 | Đăng nhập thành công sau khi từng sai mật khẩu | Đúng password | failedLoginAttempts reset về 0 |
3. Kết luận
Prompt tối ưu cần có đủ 5 thành phần: Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc và Định dạng. Với module Authentication, prompt không thể chỉ yêu cầu “viết Functional Requirement cho đăng nhập” vì dễ bỏ sót các bẫy bảo mật quan trọng.

Ba edge cases bắt buộc gồm sai mật khẩu quá 5 lần, JWT expired và tài khoản Inactive đều là các tình huống có rủi ro cao trong hệ thống thật. Khi prompt yêu cầu AI đặc tả rõ các tình huống này, tài liệu Functional Requirements sẽ chặt chẽ hơn, dễ triển khai hơn và dễ viết test case hơn.