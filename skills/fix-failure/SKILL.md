---
name: fix-failure
description: 테스트 실패, 타입 오류, 실행 오류가 발생했을 때 가장 작은 수정으로 원인을 해결할 때 사용한다.
---

# fix-failure

## When to use
- 테스트 실패
- 린트 실패
- 타입 오류
- 실행 오류

## Instructions
1. 첫 번째 핵심 오류를 찾는다.
2. 증상과 원인을 분리한다.
3. 가장 작은 수정안을 먼저 적용한다.
4. 다시 `verify-task` 방식으로 검증한다.

## Output
- Error summary
- Root cause
- Smallest fix
- Verification result
