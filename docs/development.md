# 코드 실행 및 검증 방법

Next.js 15 · React 19 · TypeScript · Tailwind CSS 3 기반 모바일 웹 프로토타입입니다. fixture와 로컬 상태만 사용하며 로그인·결제·서버 연동은 없습니다.

## 로컬 실행

Node.js와 npm이 설치된 환경에서 저장소를 내려받은 후 실행합니다.

```bash
npm install
npm run build
npm start
```

`http://localhost:3100`에서 확인할 수 있습니다.

| 경로 | 화면 |
|---|---|
| `/` | 간병비 조정 |
| `/cancellation` | 환불 안내 |
| `/payment` | 결제 정보 |

## 검증

```bash
npm run typecheck
npm run verify:calc
npm run verify:e2e
```

`verify:calc`는 fixture 기대값과 계산 결과를 비교합니다. `verify:e2e`는 간병비 조정 흐름을 확인합니다. 브라우저 검증은 로컬 서버가 실행 중이고 Google Chrome이 설치된 환경을 전제로 합니다. 실행 환경 설정은 각 스크립트를 참고하세요.

환불 안내와 결제 정보의 별도 검증 스크립트:

- `scripts/e2e-refund-notice.ts`
- `scripts/e2e-payment.ts`

실행 조건과 검증 한계는 [간병비 조정 기록](../validation/runs/PA-B-20261029-02/run.md), [환불 안내 기록](../validation/runs/RF-B-20261029-01/run.md), [결제 정보 기록](../validation/runs/PY-B-20261029-01/run.md)을 참고하세요.

[README로 돌아가기](../README.md)
