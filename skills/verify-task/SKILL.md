---
name: verify-task
description: 구현 후 테스트, 린트, 타입체크, 실행 확인 등 검증 작업을 수행할 때 사용한다.
---

# verify-task

## When to use
- 구현 직후
- 수정 후 회귀 확인
- 완료 여부 판단 전

## Instructions
1. 변경 범위에 맞는 테스트를 실행한다.
2. 가능하면 전체 테스트도 확인한다.
3. 린트와 타입체크를 돌린다.
4. 실패 시 핵심 오류를 요약한다.

## Output
- Commands run
- Pass or fail
- Key errors
- Next action
