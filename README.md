# AI Agent에게 일 제대로 시키는 법 배우기

**과업**: 교육 과정 과제 안내서를 받아, 제출해야 할 산출물별로 해야 할 일을 체크리스트로 정리하기

**선정 모델**: Claude Opus 5.5 (비교 모델: Gemini 4 Hydrogen, GPT-6)

## 문서 순서

| 순서 | 문서 | 한 줄 소개 |
|---|---|---|
| 1 | [model-comparison.md](docs/model-comparison.md) | 같은 프롬프트를 모델 3종에 넣고 6개 기준으로 점수를 매겨 Claude Opus 5.5를 선정한 보고서 |
| 2 | [system-design.md](docs/system-design.md) | 페르소나 "체크메이트", 시스템 프롬프트 v1·v2, Few-shot 예시, 입력 템플릿, 검증 전략과 환각 검증 결과를 담은 설계 문서 |
| 3 | [run-log.md](docs/run-log.md) | 시스템 프롬프트 v1으로 22턴 대화한 원문 로그와 작업 기록 |
| 4 | [unresolved.md](docs/unresolved.md) | 프롬프트를 바꿔도 끝내 원하는 결과를 얻지 못한 과업 2건(배점 순위, 마감일 일정표) |

## 폴더 구조

```
.
├── docs/
│   ├── model-comparison.md
│   ├── system-design.md
│   ├── run-log.md
│   └── unresolved.md
└── README.md
```
