## I. Các loại Commit phổ biến

Danh sách các loại commit thường dùng và ý nghĩa của chúng:

- **feat**: Thêm một tính năng mới cho người dùng hoặc hệ thống.  
  **Ví dụ:** `feat: allow users to upload profile pictures` — thêm tính năng cho phép người dùng tải ảnh đại diện.

- **fix**: Sửa một lỗi trong mã nguồn.  
  **Ví dụ:** `fix: resolve alignment issue on the login button` — sửa lỗi căn chỉnh nút đăng nhập.

- **refactor**: Thay đổi cấu trúc code nhưng không sửa lỗi và không thêm tính năng.  
  **Ví dụ:** `refactor: simplify user service logic` — đơn giản hóa logic của user service.

- **docs**: Thay đổi liên quan đến tài liệu (README, tài liệu API, hướng dẫn...).  
  **Ví dụ:** `docs: update installation guide in README.md` — cập nhật hướng dẫn cài đặt.

- **chore**: Thay đổi nhỏ không ảnh hưởng tới mã chạy thực tế (build scripts, cấu hình...).  
  **Ví dụ:** `chore: add prettier configuration file` — thêm file cấu hình Prettier.

- **style**: Thay đổi liên quan đến định dạng, không ảnh hưởng logic (format code, khoảng trắng, CSS nhẹ...).  
  **Ví dụ:** `style: format code according to project guidelines` — format code theo quy chuẩn.

- **perf**: Cải thiện hiệu năng.  
  **Ví dụ:** `perf: optimize database query for user dashboard` — tối ưu truy vấn cho dashboard.

- **vendor**: Cập nhật hoặc thay đổi dependencies của bên thứ ba.  
  **Ví dụ:** `vendor: upgrade react to version 18.3.0` — nâng cấp React.

---

## II. Quy tắc đặt tên nhánh (Branch Naming)

Sử dụng commit type như trên.

**Regex:** &lt;commit type&gt;/&lt;name&gt;-...-&lt;name&gt;
**Ví dụ: **feat/create-common-components

---

## III. Nguyên tắc dùng repo github

### 1. Cấu trúc nhánh
- main: Nhánh này dùng để release
- dev: Nhánh production
- feat/**, refactor/**,...: Các nhánh làm việc riêng

### 2. Khi code
1. Khi code 1 tính năng, hoặc sửa code, tạo nhánh mới và đặt tên nhánh theo đúng quy tắc được đặt tên phía trên. Sau đó tạo Pull Request (PR) vào nhánh dev. **Chú ý:** Phải mô tả rõ phần mình PR có nội dung là gì. Chi tiết có thể xem PR đầu tiên
2. Khi PR, định danh rõ ràng label, ký tên (Assignee), gắn thẻ người review (HoanTXHE)
3. Nếu có vấn đề gì như câu hỏi, phát hiện bug,... Nói chung là có bất cứ vấn đề phát sinh trong source code thì tạo issue trong tab Issue, gắn label, gắn người trả lời vào
4. Nếu có issue về bug, defect, tạo nhánh từ issue đó rồi xử lý
5. Định danh milestone theo đúng giai đoạn của mình. Milestone được chia thành các Iteration, đọc thêm trong tài liệu Project Management Plan

**Lưu ý**: Sau khi được merge, xóa nhánh luôn chứ không để lại
