# Marketing-Agent
flowchart TD
    A[Lib / 문서 / 마케팅 방법론 / 기존 글] --> B[Campaign Brief 생성]
    B --> C[Research Agent]
    C --> D[Draft Agent]
    D --> E[초안 5개 생성]
    E --> F[Virtual Blog Context 저장]

    F --> G1[AI Customer Agent 1]
    F --> G2[AI Customer Agent 2]
    F --> G3[Marketing Expert Agent]

    G1 --> H[Evaluation Store]
    G2 --> H
    G3 --> H

    H --> I[Scoring Agent]
    I --> J{최종 후보 결정}

    J -->|명확한 1위| K[Editor Agent]
    J -->|점수 충돌 / 동점| L[Marketing Expert 재검토]
    L --> K

    K --> M[SEO / Brand / Tone 보완]
    M --> N[Guardrail Agent]

    N --> O{위험 여부 판단}
    O -->|통과| P[Human Approval]
    O -->|수정 필요| K
    O -->|발행 불가| Q[Reject / 보류]

    P --> R{승인 여부}
    R -->|승인| S[Publisher Agent]
    R -->|수정 요청| K
    R -->|거절| Q

    S --> T[API / CLI / MCP Dry-run]
    T --> U{Dry-run 성공?}
    U -->|성공| V[Publish]
    U -->|실패| W[Error Handling / 재시도]

    V --> X[Analytics Agent]
    X --> Y[성과 데이터 저장]
    Y --> Z[다음 Campaign에 반영]
