# n8n 워크플로우 자동 생성 시스템

## 목적

이 프로젝트는 사용자가 간단한 자연어로 n8n 워크플로우를 요청하면, 자동으로 production-ready한 워크플로우 JSON을 생성하는 시스템입니다.

## 자동 실행 트리거

사용자가 다음과 같은 요청을 하면 자동으로 3단계 파이프라인이 실행됩니다:

- "n8n 워크플로우 만들어줘"
- "워크플로우 생성해줘"
- "자동화 워크플로우 만들어줘"
- "[무엇]을 하는 n8n 워크플로우 만들어줘"

## 3단계 파이프라인 실행 프로세스

### 자동 실행 순서

1. **Phase 1: 프롬프트 향상** (n8n-prompt-enhancer)

   - 입력: 사용자의 간단한 한국어 요청
   - 처리: Sequential Thinking MCP와 n8n MCP 활용하여 상세 사양 확장
   - 출력: `improve_prompt.md` (한국어 버전 + `---ENGLISH VERSION---` + 영어 버전)
   - **→ 영어 버전만 Phase 2로 전달**

2. **Phase 2: 워크플로우 설계** (n8n-workflow-architect)

   - 입력: Phase 1에서 생성된 **영어 향상된 프롬프트**
   - 처리: Sequential Thinking MCP와 n8n MCP 활용하여 완전한 설계서 작성
   - 출력: `scenario.md` (한국어 버전 + `---ENGLISH VERSION---` + 영어 버전)
   - **→ 영어 버전만 Phase 3으로 전달**

3. **Phase 3: JSON 생성** (n8n-json-generator)
   - 입력: Phase 2에서 생성된 **영어 시나리오**
   - 처리: n8n MCP 필수 활용하여 production-ready JSON 생성
   - 특징: Sticky Note로 한국어 설명, 모든 노드에 한국어 notes 추가
   - 출력: `workflow.json`

## 파일 저장 구조

생성된 파일들은 다음 경로에 자동 저장됩니다:

```
/Users/sonny/Desktop/n8n_test/generated_workflows/
├── workflow_[날짜]_[주제]/
│   ├── original_request.txt    # 원본 요청
│   ├── improve_prompt.md       # Phase 1 출력
│   ├── scenario.md             # Phase 2 출력
│   ├── workflow.json           # Phase 3 최종 출력
│   └── validation_report.md    # 검증 결과
```

### 파일명 규칙

- 폴더명: `workflow_YYYYMMDD_[주제]` (예: workflow_20250126_email_automation)
- 주제는 요청에서 자동 추출 (예: "이메일 발송" → "email")

## 실행 지침

### 워크플로우 요청 감지 시 자동 실행

```javascript
// 사용자 메시지에 트리거 키워드가 포함되면
if (
  userMessage.includes("n8n 워크플로우") ||
  userMessage.includes("워크플로우 만들어") ||
  userMessage.includes("워크플로우 생성")
) {
  // 1. 날짜와 주제로 폴더 생성
  const date = new Date().toISOString().slice(0, 10).replace(/-/g, "");
  const topic = extractTopic(userMessage);
  const folderPath = `generated_workflows/workflow_${date}_${topic}`;

  // 2. 원본 요청 저장
  saveFile(`${folderPath}/original_request.txt`, userMessage);

  // 3. 3단계 파이프라인 자동 실행
  // Phase 1: 프롬프트 향상 (한국어/영어 버전 생성)
  const enhancedPrompt = await runAgent("n8n-prompt-enhancer", userMessage);
  saveFile(`${folderPath}/improve_prompt.md`, enhancedPrompt);
  const englishPrompt = extractEnglishVersion(enhancedPrompt);

  // Phase 2: 워크플로우 설계 (영어 프롬프트 입력, 한국어/영어 버전 생성)
  const design = await runAgent("n8n-workflow-architect", englishPrompt);
  saveFile(`${folderPath}/scenario.md`, design);
  const englishScenario = extractEnglishVersion(design);

  // Phase 3: JSON 생성 (영어 시나리오 입력, n8n MCP 필수 사용)
  const json = await runAgent("n8n-json-generator", englishScenario);
  saveFile(`${folderPath}/workflow.json`, json);

  // 4. 검증 실행
  const validation = await validateWorkflow(json);
  saveFile(`${folderPath}/validation_report.md`, validation);

  // 5. 결과 보고
  showResults(folderPath);
}
```

## 결과 제공 형식

파이프라인 완료 후 사용자에게 다음 정보를 제공:

```markdown
n8n 워크플로우가 성공적으로 생성되었습니다!

생성된 파일:

- 원본 요청: [original_request.txt]
- 향상된 프롬프트: [improve_prompt.md]
- 워크플로우 설계서: [scenario.md]
- 최종 워크플로우: [workflow.json]

워크플로우 정보:

- 노드 수: X개
- 연결 수: X개
- 복잡도: X/10
- 검증 상태: ✅ 통과

사용 방법:

1. workflow.json 파일을 n8n에서 Import
2. 필요한 인증 정보 설정
3. 환경 변수 구성
4. 워크플로우 활성화

저장 위치: generated*workflows/workflow*[날짜]\_[주제]/
```

## 에러 처리

각 단계에서 에러 발생 시:

1. 에러 단계와 내용을 사용자에게 알림
2. 이전 단계까지의 산출물은 저장
3. 에러 로그를 `error_log.md`에 기록
4. 사용자에게 재시도 또는 수동 진행 옵션 제공

```markdown
Phase 2에서 오류가 발생했습니다.

오류 내용: [에러 메시지]
완료된 단계: Phase 1 (프롬프트 향상)
실패한 단계: Phase 2 (워크플로우 설계)

다음 옵션을 선택하세요:

1. 재시도
2. Phase 1 결과로 수동 진행
3. 취소
```

## 주제 추출 규칙

사용자 요청에서 주제를 자동 추출:

- "이메일" → "email"
- "데이터베이스", "DB" → "database"
- "API" → "api"
- "모니터링" → "monitoring"
- "알림", "노티" → "notification"
- "동기화", "sync" → "sync"
- "백업" → "backup"
- 기타 → "general"

## 검증 체크리스트

생성된 워크플로우는 자동으로 다음 항목 검증:

- [ ] JSON 구조 유효성
- [ ] 노드 타입 및 버전 호환성
- [ ] 연결 무결성
- [ ] 표현식 문법 정확성
- [ ] 필수 파라미터 존재 여부
- [ ] 오류 처리 로직 포함 여부
- [ ] Sticky Note에 한국어 워크플로우 설명 포함
- [ ] 모든 노드에 한국어 notes 및 Display Note in Flow 활성화
- [ ] n8n MCP 도구를 통한 노드 생성 검증

## 성능 모니터링

각 실행에 대해 다음 메트릭 기록:

- 각 Phase별 처리 시간
- 생성된 파일 크기
- 노드 및 연결 수
- 검증 통과율
- 사용자 피드백

## 지속적 개선

- 실패 케이스를 분석하여 에이전트 프롬프트 개선
- 자주 요청되는 워크플로우 패턴을 템플릿화
- 검증 규칙 업데이트 및 최적화

---

## Quick Start

사용자가 "매일 아침 이메일 보내는 n8n 워크플로우 만들어줘"라고 요청하면:

1. 자동으로 3단계 파이프라인 실행
2. `generated_workflows/workflow_20250126_email/` 폴더에 모든 파일 저장
3. 검증 완료 후 결과 보고
4. 즉시 사용 가능한 workflow.json 제공

---
