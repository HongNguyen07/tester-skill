# tester-skill — Bộ skill QA (tester) cho Claude Code

Bộ skill thứ 4 (song song `ba-skills` / `java-skill` / `fe-nextjs-skill`), prefix **`qa-`**.
Đưa **QA (kiểm thử)** vào pipeline BA → BE → FE → **QA gate**.

## Vai trò
- **Bổ sung, không thay** test của dev. Dev giữ unit/integration/contract (white-box);
  QA làm **black-box xuyên discipline**: acceptance · system · E2E · regression · exploratory · a11y · perf-smoke.
- Lấp gap test cho FE (FE harness không sinh test).
- **Gate cuối:** feature `done` toàn cục chỉ khi `status.qa=done` + `milestones.qa.signedOff=true`.

## Cài đặt

Bộ skill phát hành dưới dạng **plugin `tester-skill`** (14 skill + 14 agent). Mỗi tài khoản Claude tự cài một
lần; skill không tự có ở tài khoản khác khi một người đã cài. Chọn **một** trong hai cách — cài cả hai sẽ ra
hai bộ lệnh trùng nhau.

| Bạn dùng ở đâu | Cách cài |
|---|---|
| Web claude.ai | Cách A (bắt buộc — web chỉ nhận plugin từ thư viện tổ chức) |
| Claude Code / Cowork, tài khoản thuộc workspace **GOPANY.LTD** | Cách A hoặc Cách B |
| Claude Code, tài khoản khác (cá nhân, workspace khác) | Cách B |

### Cách A — từ thư viện tổ chức GOPANY.LTD

**Web claude.ai**
1. Đăng nhập, chọn đúng workspace **GOPANY.LTD** (workspace tên "Gopany" là workspace khác, không có bản mới).
2. Vào **Settings → Plugins**, bật `tester-skill`.
3. Mở hội thoại mới, gõ `/qa` để kiểm tra thấy skill.

Web dùng được: hỏi nhanh về tài liệu, `/qa-log-bug-web`, `/qa-log-bug-mobile`, `/qa-point-scoring`, và
`/qa-flow` đến bước debate. `/qa-orchestrator` và phần thiết kế test case của `/qa-flow` cần Claude Code hoặc
Cowork vì web không chạy được sub-agent.

**Claude Code**
1. Mở claude.ai trên trình duyệt ở workspace GOPANY.LTD, rồi trong terminal chạy `claude auth logout` và
   `claude auth login`. Chạy `claude auth status`, dòng `orgName` phải là GOPANY.LTD.
2. Trong Claude Code gõ `/plugin` → **Marketplaces** → thêm organization library.
3. Gõ `/plugin install tester-skill@claudeai-organization-library`.

### Cách B — từ repo GitHub (Claude Code, tài khoản nào cũng được)

Trong Claude Code gõ:

```
/plugin install tester-skill --marketplace HongNguyen07/tester-skill
```

Claude Code cũ hơn 2.1.275 thì gõ hai lệnh:

```
/plugin marketplace add HongNguyen07/tester-skill
/plugin install tester-skill@gopany-qa
```

Cập nhật khi có bản mới, chạy trong terminal:

```bash
claude plugin marketplace update gopany-qa
claude plugin update tester-skill@gopany-qa
```

### Sau khi cài

- Đóng hẳn Claude Code rồi mở lại. Lệnh có tiền tố tên plugin: `/tester-skill:qa-flow <ID>`,
  `/tester-skill:qa-orchestrator`, `/tester-skill:qa-log-bug-mobile`…
- Máy từng cài bằng `install.sh` / `install.bat`: gỡ bản cũ trước (`bash install.sh --uninstall` hoặc
  `install.bat -Uninstall`), nếu không sẽ có hai bộ skill song song.
- **Chỉ khi dùng `/qa-orchestrator`**: lệnh này cần thêm bộ khung project, không nằm trong plugin. Lấy repo về
  rồi chép hai thư mục vào `~/.claude/skills/` (Windows: `C:\Users\<tên>\.claude\skills\`, chạy trong Git Bash):

  ```bash
  git clone https://github.com/HongNguyen07/tester-skill.git
  mkdir -p ~/.claude/skills
  cp -r tester-skill/project-template ~/.claude/skills/qa-project-template
  cp -r tester-skill/shared-wiki-template ~/.claude/skills/shared-wiki-template
  ```

  `/qa-flow` không cần bước này.

### Dành cho người sửa bộ skill

Sửa rule/template **trong repo** (`qa-*/`, `agents/`), không sửa bản đã cài — bản cài bị ghi đè ở lần cập nhật kế
tiếp. Phát hành:

1. `PLUGIN_VERSION=x.y.z ./build-plugin.sh` — dựng plugin ra `~/.cache/tester-skill-plugin/tester-skill/` và chép
   một bản vào `plugin/tester-skill/` trong repo.
2. Commit cả thư mục `plugin/` rồi push — người cài theo Cách B nhận bản mới.
3. Publish thư mục trong `~/.cache/…` lên thư viện tổ chức GOPANY.LTD — người cài theo Cách A nhận bản mới.

`install.sh` / `install.ps1` / `install.bat` là cách cài cũ (chép từng skill vào `~/.claude/`, lệnh không có tiền
tố). Vẫn chạy được nhưng không dùng chung với plugin.

Hướng dẫn cho team: [`HUONG-DAN-SU-DUNG.md`](HUONG-DAN-SU-DUNG.md) (bộ `qa-*` / `/qa-orchestrator`) ·
[`HUONG-DAN-QA-AI-AGENTS.md`](HUONG-DAN-QA-AI-AGENTS.md) (bộ qa-ai-agents / `/qa-flow`).

## Dùng trong project
```bat
bash ~/.claude/skills/qa-project-template/bootstrap.sh D:\path\to\project
```
Bootstrap **non-clobber**: nếu BA/BE/FE đã tạo AGENTS.md/CLAUDE.md/config → KHÔNG ghi đè;
chỉ thêm overlay `wiki/qa/` + `QA_COVERAGE_MATRIX.md`. Rồi mở Claude Code → `/qa-flow <ID>` (luồng mặc định
của team, từ tài liệu BA) hoặc `/qa-orchestrator` (khi đã có FEAT + wiki git chung).

## Cấu trúc
```
tester-skill/
  install.sh/.ps1/.bat        # cài global + copy template + vendored shared-wiki
  build-plugin.sh             # dựng plugin: ~/.cache/tester-skill-plugin/ (publish thư viện tổ chức) + plugin/ (GitHub)
  .claude-plugin/marketplace.json  # khai báo marketplace "gopany-qa" để cài từ GitHub (Cách B)
  plugin/tester-skill/        # bản plugin do build-plugin.sh sinh ra — KHÔNG sửa tay
  qa-orchestrator/skill.md     # entry point (thin dispatcher) — luồng từ FEAT
  qa-*/skill.md                # rule skills (P2–P6)
  qa-log-bug-mobile|web/       # log bug Gopany theo template (mobile / web)
  qa-testcase-mobile/          # testcase + checklist app mobile Gopany
  qa-flow/                     # bộ qa-ai-agents — luồng từ tài liệu BA (SKILL.md + CLAUDE.md + rules/ + templates/)
  agents/qa-*.md               # sub-agents của qa-orchestrator (P2–P4)
  agents/qa-test-designer.md   # sub-agent của qa-flow
  agents/cx-reviewer.md        # sub-agent của qa-flow
  shared-wiki-template/        # vendored (đồng bộ qua ../sync-shared-wiki.*)
  project-template/
    _project-root/             # .project-config.yml + AGENTS.md + CLAUDE.md (QA)
    bootstrap.sh/.ps1/.bat     # non-clobber, wiki = shared + qa overlay
    wiki/qa/ + QA_COVERAGE_MATRIX.md
  PLAN.md                      # kế hoạch build P1–P4
```

## Trạng thái — HOÀN CHỈNH (P1–P4)
- **P1 khung** — template, bootstrap, orchestrator, wiki/qa overlay, FEAT thêm `qa`, install.
- **P2 lõi manual** — qa-intake-classifier · qa-test-planner · qa-test-case-writer · qa-reviewer(scoring) · qa-wiki-logger.
- **P3 execution+defect** — qa-test-executor · qa-bug-reporter · qa-initiative-builder + FEAT QA-gate wiring vào be/fe orchestrator.
- **P4 automation** — qa-automation-builder (Playwright + REST-assured/Karate) · qa-regression-manager · qa-git-committer · qa-release-notes-builder + 7 rule skill (test-design/types/e2e-playwright/api-test/defect/test-data/exit-criteria).
- **P5 quản trị đầu việc** — `qa-point-scoring`: bóc tách đầu việc QA + chấm point (Size × Effort,
  0.125–2). Độc lập, không dùng commit làm căn cứ; đơn vị chấm là **cơ chế nghiệp vụ**, không phải
  số test case. Báo cáo ghi ở `wiki/qa/point-reports/`.

- **P6 rule viết test case** — `qa-test-case-writing`: template 15 cột cố định (Test Case ID · Purpose ·
  Category · **Trace BR** · Precondition · Steps · Data · Expected Result · Round 1–3 · Error Code · Note ·
  Date · Tester) + khối thông tin + Manual test theo Round + tách nhóm A (theo requirement) / nhóm B (QA bổ
  sung). Mỗi case bắt buộc có Trace BR. Template chuẩn của team = mẫu `qa-flow`, dùng chung cho
  `/qa-flow` và `/qa-orchestrator`: `project-template/wiki/qa/test-cases/_template.md` (bản sao nguyên văn
  của `qa-flow/templates/testcase-template.md` — sửa một thì sửa cả hai).

- **P7 bộ qa-ai-agents** — `qa-flow` + 2 agent `qa-test-designer`, `cx-reviewer`. Luồng **từ tài liệu BA**
  (không cần FEAT / wiki git): Requirement Analysis → Câu hỏi BA → Debate QA ↔ AI → **người dùng mở cổng** → Test
  Design + CX Review song song → Unified QA Review. Kết quả `wiki/qa/features/<ID>/01…06-*.md`. Đứng riêng
  với `/qa-orchestrator`, không gọi lẫn agent trong cùng feature. Chi tiết: `qa-flow/CLAUDE.md`.

**Tổng:** 14 agent (12 `qa-*` + `qa-test-designer` + `cx-reviewer`) + 11 skill (`qa-orchestrator` + 9 rule + `qa-flow`).

Luồng `/qa-orchestrator` (từ FEAT, đóng vòng):
intake → plan → case (shift-left) → *(BE/FE build)* → automation → execute+evidence → defect/loop-back → review(score) → log + sign-off gate → commit/push.

Luồng `/qa-flow` (từ tài liệu BA):
phân tích → câu hỏi gửi BA → debate QA ↔ AI (bắt đầu ngay với phần không cần BA) → mở cổng → thiết kế case ‖ CX review → unified review.

## Đồng bộ shared-wiki
Sửa canonical tại `java-skill/shared-wiki-template/` → chạy `../sync-shared-wiki.sh` (đã gồm tester-skill).

- **P7 skill Gopany nghiệp vụ** — `qa-log-bug-mobile`, `qa-log-bug-web`, `qa-testcase-mobile`: gộp từ bản tải lẻ trên
  claude.ai (workspace Gopany) để repo là nguồn duy nhất. Phát hành lên claude.ai bằng plugin `tester-skill`
  (thư viện tổ chức), không tải lẻ từng skill nữa.
