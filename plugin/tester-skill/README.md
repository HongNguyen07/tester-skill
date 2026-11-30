# tester-skill — bộ skill QA (tester) Gopany

Nguồn: repo `tester-skill` (`build-plugin.sh`). Sửa rule/template trong repo rồi publish lại plugin; không sửa bản cài.

- `skills/qa-flow/` — luồng từ tài liệu BA (SKILL.md + CLAUDE.md + rules/ + templates/)
- `skills/qa-orchestrator/` — luồng từ FEAT, điều phối các agent `qa-*`
- `skills/qa-test-case-writing/` — template test case 15 cột, Expected Result theo bước
- `skills/qa-point-scoring/` — chấm point theo Business Rule
- `skills/qa-test-design|types|data`, `qa-e2e-playwright`, `qa-api-test`, `qa-defect`, `qa-exit-criteria` — rule skill
- `skills/qa-log-bug-mobile|web`, `qa-testcase-mobile` — log bug / testcase Gopany theo template
- `agents/` — sub-agent (`qa-*`, `cx-reviewer`)

## Cài trong Claude Code (từ GitHub)

```
/plugin install tester-skill --marketplace HongNguyen07/tester-skill
```

Claude Code cũ hơn 2.1.275 thì gõ hai lệnh: `/plugin marketplace add HongNguyen07/tester-skill` rồi
`/plugin install tester-skill@gopany-qa`.
