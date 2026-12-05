## 2026-12-04 — 오늘의 문제 리다이렉트로 복원 (Code 75 는 code75 repo 로 분리)
- **요청**: leetcode.daiyongkim.com 은 오늘의 릿코드 사이트 그대로, leetcode.thedailyutils.com 을 LeetCode 75 풀이로.
- **결과**: 이 repo 를 c8b3b47(매시간 빌드·주간 keepalive) 상태로 되돌림. 12/1~12/4 의 Code 75 작업 이력은 `daiyongg-kim/code75`(~/Public/WebProject/code75)로 옮김.

## 2026-11-30 — Scheduled workflow auto-disabled again → weekly API keepalive
- **요청**: GitHub 메일 "Build & Deploy daily redirect workflow has been disabled" (60일 비활성).
- **결과**: 워크플로 재활성(`gh workflow enable`). 10/1 빈 커밋으로 넘긴 뒤 60일 만에 재발 → `deploy.yml` 에 주 1회(월 06:30 UTC) `keepalive` 잡 추가: `actions: write` 토큰으로 enable API 호출 → 커밋 없이 비활성 타이머 초기화.
