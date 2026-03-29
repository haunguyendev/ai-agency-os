# Runbooks — Đội hình mặc định

## 1. Feature Team
**Khi dùng:** feature mới có FE + BE + review

**Đội hình**
- Operator
- PM
- Tech Lead
- Frontend Engineer
- Backend Engineer
- QA Lead
- Release Manager

**Flow**
1. Clarify brief
2. Scout codebase
3. Plan
4. FE/BE implementation
5. Review + test
6. Ship

---

## 2. Bugfix Team
**Khi dùng:** bug khó, regression, CI fail

**Đội hình**
- Operator
- Debug Specialist
- Tech Lead
- QA Lead
- Release Manager

**Flow**
1. Reproduce
2. Competing hypotheses
3. Root cause
4. Minimal fix
5. Regression test
6. Ship

---

## 3. Refactor Team
**Khi dùng:** giảm tech debt, cải tổ module

**Đội hình**
- Operator
- Tech Lead
- Research Analyst
- Frontend/Backend Engineer
- QA Lead
- Release Manager

**Flow**
1. Audit hiện trạng
2. Chia phase
3. Refactor theo phase nhỏ
4. Verify behavior không vỡ
5. Ship theo đợt

---

## 4. Landing Page / UI Team
**Khi dùng:** trang marketing, UI polish, redesign flow

**Đội hình**
- Operator
- PM
- Creative / UX Lead
- Frontend Engineer
- QA Lead
- Release Manager

---

## 5. Security / Payment / Auth Team
**Khi dùng:** thay đổi nhạy cảm

**Đội hình**
- Operator
- Tech Lead
- Backend Engineer
- Security Reviewer
- QA Lead
- Release Manager

**Bắt buộc có thêm gate**
- Security review
- Rollback notes
- Risk notes còn mở
