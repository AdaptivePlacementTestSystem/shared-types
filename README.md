# `@apt/shared-types` (v3.1.0)

Gói TypeScript chia sẻ dùng chung giữa `backend` (NestJS) và `frontend` (Next.js) cho hệ thống **Adaptive Placement Test System**. Gói chỉ chứa **enum nghiệp vụ**, **reason codes**, **mã lỗi API (`ErrorCode`)**, **interface thân lỗi (`ApiError`)** và **literal union / danh sách giá trị** (`values.ts`). Các DTO request/response của API được sinh tự động từ `openapi.json` nên không đặt ở đây.

## 1. Cấu trúc gói

```text
shared-types/
├── package.json
├── tsconfig.json
└── src/
    ├── index.ts
    ├── values.ts
    ├── enums/
    │   ├── candidate-rejection-reason.enum.ts
    │   ├── cefr-confidence.enum.ts
    │   ├── cefr-level.enum.ts
    │   ├── check-level.enum.ts
    │   ├── check-point.enum.ts
    │   ├── exam-round-status.enum.ts
    │   ├── item-batch-source.enum.ts
    │   ├── item-batch-status.enum.ts
    │   ├── item-check-reason-code.enum.ts
    │   ├── item-status.enum.ts
    │   ├── package-status.enum.ts
    │   ├── review-action.enum.ts
    │   ├── session-status.enum.ts
    │   ├── skill.enum.ts
    │   ├── stopping-reason.enum.ts
    │   └── user-role.enum.ts
    └── errors/
        ├── api-error.ts
        └── error-code.ts
```

## 2. Danh sách Enum & Reason Codes

### 2.1. Enum cốt lõi (`src/enums/`)

| Enum | Giá trị | Ghi chú |
| --- | --- | --- |
| `UserRole` | `STUDENT`, `TEACHER`, `ADMIN`, `EDUZ_SERVICE` | Vai trò người dùng & dịch vụ tích hợp |
| `ExamRoundStatus` | `DRAFT`, `SCHEDULED`, `OPEN`, `CLOSED` | Trạng thái kỳ thi |
| `ItemStatus` | `DRAFT`, `FIRST_APPROVED`, `SECOND_APPROVED`, `FINAL_APPROVED`, `REJECTED`, `AI_REJECTED` | Trạng thái câu hỏi trong quy trình duyệt |
| `Skill` | `VOCABULARY`, `GRAMMAR` | Kỹ năng câu hỏi |
| `CEFRLevel` | `PRE_A1`, `A1`, `A2`, `B1`, `B2`, `C1_PLUS` | Khung năng lực CEFR |
| `CEFRConfidence` | `LOW`, `MEDIUM`, `HIGH` | Độ tin cậy kết quả xếp loại CEFR |
| `SessionStatus` | `IN_PROGRESS`, `COMPLETED`, `ABANDONED` | Trạng thái phiên làm bài |
| `StoppingReason` | `MAX_ITEMS_REACHED`, `SE_THRESHOLD`, `ITEM_BANK_BOUNDARY`, `TIMEOUT` | Lý do dừng phiên CAT |
| `ItemBatchSource` | `AI_GENERATED`, `IMPORTED` | Nguồn gốc lô câu hỏi |
| `ItemBatchStatus` | `GENERATING`, `IMPORTING`, `CHECKING`, `READY_TO_ASSIGN`, `IN_REVIEW`, `READY_TO_FINALIZE`, `FINAL_CHECKED`, `DONE`, `FAILED`, `PARTIAL`, `PARTIALLY_IMPORTED` | Trạng thái xử lý lô câu hỏi |
| `CheckLevel` | `PASS`, `SOFT`, `HARD` | Mức cảnh báo kiểm tra AI |
| `CheckPoint` | `C1`, `C2`, `C3` | Điểm AI kiểm (`C1`, `C2` trước giao; `C3` kiểm cuối của Admin) |
| `ReviewAction` | `APPROVE`, `REJECT`, `CONFIRM`, `REMOVE`, `CONFIRM_ALL`, `IMPORT`, `ASSIGN`, `REASSIGN`, `REASSIGN_CONFIRMER`, `UPDATE_DUE_DATE`, `ACCEPT_FLAG`, `CANCEL_PENDING` | Hành động ghi vết `ItemReviewEvent` |
| `PackageStatus` *(deprecated)* | `OPEN`, `SENT`, `DONE` | `@deprecated` (đã bỏ `ItemPackage`; giữ tương thích ngược, không dùng cho mã mới) |

### 2.2. Reason Codes (`src/enums/`)

- **`ItemCheckReasonCode`** (`ItemCheckResult.reasonCodes` tại các điểm kiểm `C1` / `C2` / `C3`):
  - `DUPLICATE_EXACT`
  - `DUPLICATE_NEAR`
  - `DUPLICATE_NEAR_SUSPECT`
  - `DUPLICATE_SEMANTIC_SUSPECT`
  - `INDEPENDENT_ANSWER_CHECKED`
  - `INDEPENDENT_ANSWER_MISMATCH`
- **`CandidateRejectionReason`** (`rejected[].reasons` khi validate candidate sinh lô AI hoặc parse file Excel import):
  - `CANDIDATE_INVALID`, `CONTENT_REQUIRED`, `EXPLANATION_REQUIRED`, `OPTIONS_INVALID`, `OPTIONS_DUPLICATE`, `ANSWER_INVALID`, `SKILL_INVALID`, `SKILL_MISMATCH`, `CEFR_INVALID`, `CEFR_MISMATCH`, `TOPIC_INVALID`, `IRT_B_INVALID`, `UNSUPPORTED_CELL_VALUE`, `DUPLICATE_IN_FILE`, `DUPLICATE_IN_BATCH`

### 2.3. Kiểu literal union & mảng giá trị (`src/values.ts`)

`src/values.ts` xuất các literal union (`UserRoleValue`, `SessionStatusValue`, `StoppingReasonValue`, `CefrLevelValue`, `CefrConfidenceValue`, `SkillValue`, `ItemStatusValue`, `ItemBatchSourceValue`, `ItemBatchStatusValue`, `ReviewActionValue`, `CheckLevelValue`, `CheckPointValue`, `ExamRoundStatusValue`, `ItemCheckReasonCodeValue`, `CandidateRejectionReasonValue`, `ErrorCodeValue`) và các mảng giá trị tương ứng (`USER_ROLES`, `SESSION_STATUSES`, `STOPPING_REASONS`, `CEFR_LEVELS`, `CEFR_CONFIDENCES`, `SKILLS`, `ITEM_STATUSES`, `ITEM_BATCH_SOURCES`, `ITEM_BATCH_STATUSES`, `REVIEW_ACTIONS`, `CHECK_LEVELS`, `CHECK_POINTS`, `EXAM_ROUND_STATUSES`, `ITEM_CHECK_REASON_CODES`, `CANDIDATE_REJECTION_REASONS`, `ERROR_CODES`) phục vụ `zod`, select option và mock trên Frontend.

## 3. Mã lỗi & Thân lỗi API (`src/errors/`)

### 3.1. Interface thân lỗi (`src/errors/api-error.ts`)

- `ApiError<TDetails = unknown>`: `{ code: ErrorCode; message: string; details?: TDetails }`
- `SessionInProgressDetails`: `{ sessionId: string }` (đi kèm `SESSION_IN_PROGRESS` HTTP 409)

### 3.2. `ErrorCode` (`src/errors/error-code.ts`)

- **Chung:** `VALIDATION_FAILED`, `UNAUTHENTICATED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT`, `RATE_LIMITED`
- **Tài khoản / mật khẩu:** `INVALID_CREDENTIALS`, `ACCOUNT_LOCKED`, `PASSWORD_CHANGE_REQUIRED`, `INVALID_RESET_OTP`
- **Kỳ thi / phiên làm bài:** `NOT_IN_ROUND`, `ROUND_NOT_OPEN`, `ROUND_ALREADY_COMPLETED`, `SESSION_IN_PROGRESS`, `SESSION_ITEM_MISMATCH`, `SESSION_EXPIRED`, `NO_ITEMS_AVAILABLE`, `REVIEW_DISABLED`, `PROFILE_PENDING`
- **Import danh sách (lưới tạm Redis):** `IMPORT_GRID_EMPTY`, `IMPORT_GRID_EXPIRED`, `IMPORT_FILE_INVALID`
- **Lô câu hỏi / duyệt A-B:** `NOT_ASSIGNED`, `PACKAGE_INCOMPLETE`, `CONFIRMER_IN_REVIEW_GROUP`, `DUPLICATE_AFTER_EDIT`, `INVALID_AFTER_EDIT`, `FINAL_CHECK_REQUIRED`, `FINAL_CHECK_STALE`, `BATCH_NOT_READY_TO_FINALIZE`, `BATCH_BUDGET_EXCEEDED`, `AI_BUDGET_EXCEEDED`

## 4. Cài đặt & Build

### 4.1. Ghim tag Git trong `backend` và `frontend`

Trong `package.json` của cả `backend` và `frontend`, khai báo dependency trỏ đúng tag phát hành:

```json
{
  "dependencies": {
    "@apt/shared-types": "git+https://github.com/AdaptivePlacementTestSystem/shared-types.git#v3.1.0"
  }
}
```

### 4.2. Build gói

```bash
npm install
npm run build   # chạy tsc -p tsconfig.json, xuất ra dist/
```

Script `prepare` (`npm run build`) tự động biên dịch TypeScript sang `dist/` khi cài đặt từ Git tag.
