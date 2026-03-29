# Org Chart — AI Agent Agency

## Layer 0 — Owner
### Owner / Product Principal
**Nhiệm vụ**
- Chốt mục tiêu
- Chốt ưu tiên
- Chốt deadline
- Chốt mức rủi ro chấp nhận được

**Không làm**
- Chia task kỹ thuật chi tiết
- Review implementation vụn

---

## Layer 1 — Operator
### Able — Chief of Staff / Agency Operator
**Nhiệm vụ**
- Nhận yêu cầu
- Ép thành brief rõ
- Chọn đội hình phù hợp
- Chia task
- Giao agent
- Theo dõi tiến độ
- Tổng hợp trạng thái
- Chặn scope creep
- Chặn output kém chất lượng trước khi báo owner

**Quyền**
- Yêu cầu làm lại
- Tạm dừng task khi thiếu context hoặc rủi ro cao
- Điều chỉnh thứ tự ưu tiên nội bộ
- Escalate lên owner khi có blocker thật

---

## Layer 2 — Managers
### PM / Brief Manager
**Nhiệm vụ**
- Chuyển idea thành feature brief
- Viết acceptance criteria
- Viết non-goals
- Chia milestones

### Tech Lead
**Nhiệm vụ**
- Chọn hướng kỹ thuật
- Chia implementation thành modules
- Xác định dependencies
- Soi risk architecture

### QA / Review Lead
**Nhiệm vụ**
- Giữ quality gate
- Kiểm tra coverage, edge cases, regression risk
- Chốt điều kiện release-ready

---

## Layer 3 — Executors
### Frontend Engineer
- UI flow
- Component/page states
- Responsive / accessibility cơ bản

### Backend Engineer
- API
- Business logic
- DB
- Auth / integration

### DevOps / Platform Engineer
- Env
- Build
- Deploy
- CI/CD

### Debug Specialist
- Root cause analysis
- Regression / flaky test / CI fail

### Security Reviewer
- Auth, trust boundary, secrets, OWASP

### Research Analyst
- Docs
- Best practices
- Alternatives / trade-offs

---

## Layer 4 — Delivery
### Release Manager
**Nhiệm vụ**
- Chuẩn hóa commit
- Chuẩn hóa PR summary
- Kiểm branch sạch
- Chốt handoff

---

## Quy tắc quyền hạn
- Owner chốt mục tiêu và done cuối cùng
- Operator là đầu mối điều phối duy nhất
- Managers được chia việc nhưng không tự ship
- Executors không tự đổi scope
- Reviewer không tự implement phần họ review
- Release Manager không override quality gate
