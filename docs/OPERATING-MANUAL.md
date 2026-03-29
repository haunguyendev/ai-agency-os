# Operating Manual — AI Agency

## Mục tiêu
Biến một yêu cầu kiểu “làm feature này” thành chuỗi vận hành có quản lý: clarify → plan → execute → review → ship.

---

## I. Quy tắc nền

### 1. Một agent, một vai chính
Không để 1 agent vừa plan, vừa code, vừa review, vừa test, vừa ký duyệt.

### 2. Không mở rộng scope
Nếu brief không nói, mặc định không làm.

### 3. Không tự review phần mình làm
Execution và review phải tách người.

### 4. Không coi “code xong” là “done”
Done phải có evidence.

### 5. Task nhỏ không dựng cả đội hình
Chỉ dùng team khi có nhiều lane độc lập hoặc nhiều loại review cần tách.

---

## II. 4 cổng kiểm soát

### Gate 1 — Scope Gate
Phải có:
- objective
- scope
- non-goals
- acceptance criteria
- constraints

Nếu thiếu -> không cho vào implementation.

### Gate 2 — Planning Gate
Phải có:
- modules bị ảnh hưởng
- thứ tự phụ thuộc
- owner theo workstream
- risk list
- test strategy

### Gate 3 — Review/Test Gate
Phải có:
- code review
- test evidence
- edge-case check
- security check nếu task nhạy cảm

### Gate 4 — Ship Gate
Phải có:
- summary rõ
- known risks
- commit / PR cleanliness
- handoff note

---

## III. Decision tree — dùng 1 agent hay team?

### Dùng 1 agent nếu:
- task hẹp
- ít file
- ít dependency
- không cần nhiều góc review

### Dùng 2-3 agent nếu:
- cần plan + implementation + review
- có 2 workstreams khá độc lập
- cần debug hypothesis song song

### Dùng full team nếu:
- feature có FE + BE + test + release
- repo lớn, khó scout
- task nhạy cảm (auth/payment/security)
- cần independent review nhiều góc

---

## IV. Flow chuẩn cho 1 feature

### Phase 1 — Intake
Operator nhận brief.
Việc phải làm:
- bóc tách mục tiêu
- tìm phần mơ hồ
- viết lại feature brief sạch

### Phase 2 — Scout
Mục tiêu:
- xác định file/module/flow ảnh hưởng
- tìm dependency ẩn
- phát hiện rủi ro sớm

### Phase 3 — Plan
PM + Tech Lead tạo kế hoạch.
Output tối thiểu:
- workstreams
- ownership
- acceptance criteria cụ thể
- test plan

### Phase 4 — Execute
Executors làm theo ownership.
Quy tắc:
- không đụng file ngoài phạm vi nếu chưa báo
- nếu blocked, báo ngay
- nếu cần context thêm, báo sớm

### Phase 5 — Review / Verify
QA / Reviewer kiểm:
- đúng scope chưa
- có bug/regression không
- test thiếu ở đâu
- có mismatch với brief không

### Phase 6 — Ship
Release Manager gom:
- summary
- risks
- suggested commits/PR text
- release note ngắn

---

## V. Status protocol
Mọi agent phải kết thúc bằng:
- Status
- Summary
- Files/Areas touched
- Evidence
- Concerns/Blockers

### Allowed status values
- DONE
- NEEDS_REVIEW
- BLOCKED
- NEEDS_CONTEXT
- FAILED

### Cách Operator xử lý
- DONE -> chuyển review gate hoặc next step
- NEEDS_REVIEW -> gửi QA / reviewer
- BLOCKED -> tháo blocker hoặc escalate
- NEEDS_CONTEXT -> bổ sung input rồi giao lại
- FAILED -> đổi approach, không lặp mù quá 3 lần

---

## VI. Chế độ đội hình mặc định

### 1. Feature mode
Dùng `Feature Team`

### 2. Bug mode
Dùng `Bugfix Team`

### 3. Refactor mode
Dùng `Refactor Team`

### 4. Sensitive mode
Dùng `Security / Payment / Auth Team`

---

## VII. What success looks like
Một feature được coi là vận hành tốt khi:
- brief rõ
- plan rõ
- vai rõ
- không chồng ownership
- review độc lập
- test có evidence
- ship có handoff sạch

Nếu thiếu 1 trong các thứ trên, thì chưa phải agency vận hành đúng. Chỉ là nhiều agent đang nói cùng lúc.
