# Qwen LLMOps · 설계와 검증

## 데이터 구조

독립 API의 피드백 경로는 키–값 모델입니다. 피드백 종류와 보정값을 JSON으로 보관하고, 집계 카운터 스냅샷은 별도의 Redis 해시에 기록합니다.

```mermaid
flowchart LR
    N0["피드백 종류와 보정값"] --> N1["mqtt:feedback:last"] --> N2["TTL 안의 후속 평가"]
```

## 데이터 흐름

```mermaid
flowchart LR
    N0["피드백 요청"] --> N1["값 검사"] --> N2["Redis 키"] --> N3["다음 추론"]
```

POST /feedback은 false_alarm, missed_alert, confirm을 검사하고 보정값과 함께 mqtt:feedback:last에 최대 3,600초 보관합니다. 응답의 persisted_to_redis가 저장 성공을 나타냅니다. Redis를 연결했을 때 다음 평가에서 보정값을 읽습니다.

## 어디서 확인할 수 있나

| 단계 | 구현·기록 |
|---|---|
| 합성 사례 생성 | [scripts/gen_golden_set_v3.py](https://github.com/jinsan02/qwen-llmops/blob/4c54f2520710b1a0a25d6de14823a712a22c6d12/scripts/gen_golden_set_v3.py) |
| 모델 판정 기준 | [docs/model_card.md](https://github.com/jinsan02/qwen-llmops/blob/4c54f2520710b1a0a25d6de14823a712a22c6d12/docs/model_card.md) |
| API와 피드백 | [service/api.py](https://github.com/jinsan02/qwen-llmops/blob/4c54f2520710b1a0a25d6de14823a712a22c6d12/service/api.py) |

## 검증 결과와 범위

개발 PC x86에서 튜닝에 사용한 합성 1,000건 중 모델 호출 328건의 규칙 준수는 strict 317건, grounded 323건이었습니다. RPi5 실측과 임상 정확도는 이 평가 범위 밖입니다.

[검증 근거표](https://github.com/jinsan02/qwen-llmops/blob/4c54f2520710b1a0a25d6de14823a712a22c6d12/docs/evidence_matrix.md) · [기존 상세 문서](https://github.com/jinsan02/qwen-llmops/blob/4c54f2520710b1a0a25d6de14823a712a22c6d12/README.md)

## 결과를 다시 확인하는 방법

Redis를 연결한 경우와 끊은 경우에 같은 피드백을 보냅니다. HTTP 요청 성공과 실제 저장 성공을 구분해 응답의 persisted_to_redis를 비교합니다. 합성 평가 점수를 서비스 가용성 지표로 사용하지 않습니다.
