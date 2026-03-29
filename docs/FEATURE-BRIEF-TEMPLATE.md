# Feature Brief Template

Dùng template này khi owner giao việc cho operator.

## 1. Mục tiêu
- Muốn đạt cái gì?

## 2. Bối cảnh
- Feature này thuộc phần nào của sản phẩm?
- Ai là người dùng chính?

## 3. Phạm vi
- Cần làm những gì?

## 4. Không làm
- Những gì không được đụng hoặc chưa làm ở vòng này?

## 5. Acceptance Criteria
- Điều kiện nào để coi là done?
- Có test / behavior / UI / API nào phải đạt?

## 6. Ràng buộc
- Deadline
- Stack / platform
- Không được downtime / không đổi schema / không đổi UI hiện có / v.v.

## 7. Mức độ ưu tiên
- P0 / P1 / P2

## 8. Mức độ chắc chắn mong muốn
- Nhanh
- Chuẩn
- Cực chắc

## 9. Đầu ra mong muốn
- Plan
- Code
- Review
- PR
- Root cause report
- Test report

---

## Ví dụ ngắn
- **Mục tiêu:** thêm forgot password
- **Bối cảnh:** app Next.js dùng Supabase Auth
- **Phạm vi:** thêm UI nhập email, gửi reset email, xử lý redirect callback
- **Không làm:** không redesign login page
- **Acceptance Criteria:** user nhận email reset, đổi được password, flow không làm hỏng login hiện tại
- **Ràng buộc:** xong trong hôm nay
- **Mức độ:** chuẩn
- **Đầu ra:** plan + implementation + test checklist + PR
