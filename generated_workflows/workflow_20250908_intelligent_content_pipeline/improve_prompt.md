**여러 소스에서 콘텐츠를 수집하고 AI로 분석하여 다양한 채널에 자동 배포하는 지능형 콘텐츠 파이프라인을 위한 종합적인 n8n 워크플로우를 생성하세요**

### 트리거 구성
- **Schedule Trigger**: 매시간 정각(0분)에 실행하는 Cron 표현식 "0 * * * *" 설정
- **Webhook Trigger**: 외부 시스템에서 수동으로 파이프라인을 트리거할 수 있는 POST 엔드포인트 추가
- **Manual Trigger**: 테스트 및 디버깅을 위한 수동 실행 트리거 포함

### 데이터 수집 및 입력 처리
**RSS 피드 수집 설정**:
- **RSS Read Node**: 다수의 RSS 피드 URL을 배열로 설정 (최소 5-10개 피드)
- 각 피드별 최대 50개 아이템 제한, 24시간 이내 게시된 콘텐츠만 수집
- 중복 제거를 위한 GUID/URL 기반 필터링 로직 구현
- 피드별 카테고리 태깅 (technology, business, science, entertainment)

**Reddit API 통합**:
- **HTTP Request Node**: Reddit OAuth2 인증을 통한 API 접근 설정
- 특정 서브레딧들(r/technology, r/programming, r/MachineLearning 등)에서 hot posts 수집
- 최소 10개 업보트 이상의 게시물만 필터링
- 댓글 수, 점수, 작성자 정보 포함한 메타데이터 수집

**Twitter/X API 연동**:
- **HTTP Request Node**: Twitter API v2를 통한 트윗 수집 설정
- 키워드 기반 검색 (#AI, #tech, #innovation 등) 및 인플루언서 타임라인 모니터링
- 리트윗 수, 좋아요 수, 답글 수 메트릭 포함
- 스팸 및 광고성 트윗 필터링을 위한 정규식 패턴 적용

### 핵심 처리 파이프라인
**데이터 정규화 및 전처리**:
- **Function Node**: 모든 소스의 데이터를 통합된 스키마로 변환
  ```javascript
  // 표준 데이터 구조: title, content, source, url, publishedAt, metadata
  ```
- **HTML 태그 제거 및 텍스트 클리닝**: 불필요한 문자 제거 및 인코딩 표준화
- **언어 감지**: 영어, 한국어 외 콘텐츠 필터링 로직

**AI 분석 파이프라인**:
- **OpenAI Node**: GPT-4를 활용한 콘텐츠 분석
  - 주제 분류 (기술, 비즈니스, 과학, 엔터테인먼트 등)
  - 중요도 점수 산정 (1-10 스케일)
  - 핵심 키워드 추출 (최대 5개)
  - 200자 요약문 생성

- **Claude API 통합** (HTTP Request Node):
  - 감정 분석 (긍정, 부정, 중립) 및 강도 측정
  - 트렌드 예측 점수 계산
  - 바이럴 가능성 예측
  - 타겟 오디언스 분석

**콘텐츠 품질 평가**:
- **Function Node**: AI 분석 결과를 종합한 품질 점수 계산
- 중복도 검사: 기존 저장된 콘텐츠와의 유사성 비교
- 신뢰도 평가: 소스의 신뢰성 및 콘텐츠 검증

### 비즈니스 로직 구현
**조건부 라우팅 시스템**:
- **IF Node**: 품질 점수 8점 이상 → 프리미엄 처리 파이프라인
- **IF Node**: 품질 점수 5-7점 → 표준 처리 파이프라인
- **IF Node**: 품질 점수 5점 미만 → 저품질 콘텐츠 아카이브

**카테고리별 처리 로직**:
- **Switch Node**: 콘텐츠 카테고리에 따른 분기 처리
  - 기술 관련: 개발자 채널 우선 배포
  - 비즈니스: 경영진 채널 및 이메일 다이제스트 포함
  - 긴급 뉴스: 즉시 알림 채널 활성화

**배치 처리 최적화**:
- **Loop Over Items**: 대용량 데이터 처리를 위한 배치 단위 처리
- 배치 크기: 50개 아이템씩 처리
- 각 배치 간 2초 대기시간으로 API 레이트 제한 준수

### 데이터 플로우 시각화
```
Schedule Trigger → RSS Read → HTTP Request (Reddit) → HTTP Request (Twitter) → 
Function (Data Merge) → OpenAI (Content Analysis) → HTTP Request (Claude API) → 
Function (Quality Score) → IF (Quality Check) → Switch (Category Route) →
[High Quality] → Notion (Store) → WordPress (Publish) → Slack (Notify)
[Medium Quality] → Airtable (Store) → Discord (Notify)
[Low Quality] → Archive Database
```

### 통합 포인트
**Notion 데이터베이스 연동**:
- **Notion Node**: "Content Pipeline" 데이터베이스에 구조화된 데이터 저장
- 필드: Title, Summary, Category, Quality Score, AI Analysis, Source URLs
- 자동 태깅: AI 분석 결과 기반 태그 생성
- 관계형 연결: 작성자, 키워드, 트렌드 데이터베이스와 연동

**Airtable 통합**:
- **Airtable Node**: 메트릭 및 성능 데이터 추적
- 테이블: Daily Metrics, Source Performance, AI Analysis Results
- 자동 차트 및 대시보드 업데이트

**WordPress 자동 발행**:
- **WordPress Node**: 고품질 콘텐츠 자동 블로그 포스트 생성
- 템플릿 기반 포스트 포맷: 제목, 요약, 원문 링크, AI 분석 결과
- SEO 최적화: 메타 태그, 카테고리, 태그 자동 설정
- 예약 발행: 매일 오전 9시 자동 발행 스케줄

### 에러 핸들링 전략
**다단계 재시도 메커니즘**:
- **Error Trigger**: 각 API 호출 실패 시 자동 재시도 (최대 3회)
- **Exponential Backoff**: 첫 번째 재시도 10초, 두 번째 30초, 세 번째 60초 대기
- **Fallback Options**: 주 API 실패 시 대체 API 자동 전환

**데이터 무결성 보장**:
- **Validate Node**: 각 처리 단계에서 데이터 유효성 검사
- **Dead Letter Queue**: 처리 실패한 아이템들을 별도 큐에 저장
- **Alert System**: 중요한 실패에 대해 관리자 이메일 알림

**모니터링 및 로깅**:
- **Function Node**: 각 단계별 처리 시간 및 성공률 로깅
- **Webhook Node**: 외부 모니터링 시스템으로 메트릭 전송
- **Error Log**: 모든 에러를 시간대별로 분류하여 저장

### 출력 및 결과 관리
**알림 시스템**:
- **Slack Node**: 고품질 콘텐츠 발견 시 즉시 알림 (중요도 8점 이상)
- **Discord Node**: 커뮤니티 대상 일반 콘텐츠 공유 (중요도 5-7점)
- **Email Node**: 주간/월간 트렌드 리포트 자동 발송

**데이터 내보내기**:
- **CSV Export**: 분석 결과를 CSV 파일로 내보내기
- **API Webhook**: 외부 시스템으로 실시간 데이터 스트리밍
- **Archive System**: 30일 이상 데이터 자동 압축 및 아카이브

### 모니터링 및 최적화
**성능 메트릭 수집**:
- 시간당 처리된 아이템 수
- API 응답 시간 모니터링
- AI 분석 정확도 추적
- 사용자 참여도 메트릭 (클릭률, 공유율)

**자동 최적화 로직**:
- **A/B Testing**: 다양한 AI 프롬프트 버전 테스트
- **Dynamic Threshold**: 품질 임계값 자동 조정
- **Source Ranking**: 소스별 성능 기반 우선순위 자동 조정

**대시보드 및 리포팅**:
- 실시간 파이프라인 상태 대시보드
- 일일/주간 성과 리포트 자동 생성
- 트렌드 분석 및 예측 리포트

모든 노드에 적절한 인증을 구성하고, 멱등성이 적용 가능한 곳에서는 이를 구현하며, 완전한 관찰 가능성을 갖춘 production-ready 워크플로우가 되도록 설정하세요.

---ENGLISH VERSION---

**Create a comprehensive n8n workflow for intelligent content pipeline automation that collects content from multiple sources, analyzes it with AI, and automatically distributes it across various channels**

### Trigger Configuration
- **Schedule Trigger**: Set Cron expression "0 * * * *" to execute every hour at the top of the hour
- **Webhook Trigger**: Add POST endpoint for external systems to manually trigger the pipeline
- **Manual Trigger**: Include manual execution trigger for testing and debugging purposes

### Data Collection & Input Processing
**RSS Feed Collection Setup**:
- **RSS Read Node**: Configure array of multiple RSS feed URLs (minimum 5-10 feeds)
- Limit 50 items per feed, collect only content published within last 24 hours
- Implement GUID/URL-based filtering logic for duplicate removal
- Category tagging per feed (technology, business, science, entertainment)

**Reddit API Integration**:
- **HTTP Request Node**: Reddit OAuth2 authentication for API access setup
- Collect hot posts from specific subreddits (r/technology, r/programming, r/MachineLearning, etc.)
- Filter only posts with minimum 10 upvotes
- Collect metadata including comment count, score, author information

**Twitter/X API Connection**:
- **HTTP Request Node**: Twitter API v2 tweet collection setup
- Keyword-based search (#AI, #tech, #innovation, etc.) and influencer timeline monitoring
- Include metrics: retweet count, like count, reply count
- Apply regex patterns for spam and promotional tweet filtering

### Core Processing Pipeline
**Data Normalization & Preprocessing**:
- **Function Node**: Convert all source data into unified schema
  ```javascript
  // Standard data structure: title, content, source, url, publishedAt, metadata
  ```
- **HTML tag removal and text cleaning**: Remove unnecessary characters and standardize encoding
- **Language detection**: Filter content other than English and Korean

**AI Analysis Pipeline**:
- **OpenAI Node**: Content analysis using GPT-4
  - Topic classification (technology, business, science, entertainment, etc.)
  - Importance score calculation (1-10 scale)
  - Key keyword extraction (maximum 5)
  - Generate 200-character summary

- **Claude API Integration** (HTTP Request Node):
  - Sentiment analysis (positive, negative, neutral) and intensity measurement
  - Trend prediction score calculation
  - Viral potential prediction
  - Target audience analysis

**Content Quality Assessment**:
- **Function Node**: Calculate quality score combining AI analysis results
- Duplicate check: Similarity comparison with existing stored content
- Reliability evaluation: Source trustworthiness and content verification

### Business Logic Implementation
**Conditional Routing System**:
- **IF Node**: Quality score 8+ → Premium processing pipeline
- **IF Node**: Quality score 5-7 → Standard processing pipeline  
- **IF Node**: Quality score under 5 → Low-quality content archive

**Category-based Processing Logic**:
- **Switch Node**: Branch processing based on content category
  - Technology related: Priority distribution to developer channels
  - Business: Include executive channels and email digest
  - Breaking news: Activate immediate notification channels

**Batch Processing Optimization**:
- **Loop Over Items**: Batch processing for large-scale data handling
- Batch size: Process 50 items at a time
- 2-second wait time between batches to comply with API rate limits

### Data Flow Visualization
```
Schedule Trigger → RSS Read → HTTP Request (Reddit) → HTTP Request (Twitter) → 
Function (Data Merge) → OpenAI (Content Analysis) → HTTP Request (Claude API) → 
Function (Quality Score) → IF (Quality Check) → Switch (Category Route) →
[High Quality] → Notion (Store) → WordPress (Publish) → Slack (Notify)
[Medium Quality] → Airtable (Store) → Discord (Notify)
[Low Quality] → Archive Database
```

### Integration Points
**Notion Database Connection**:
- **Notion Node**: Store structured data in "Content Pipeline" database
- Fields: Title, Summary, Category, Quality Score, AI Analysis, Source URLs
- Auto-tagging: Generate tags based on AI analysis results
- Relational connections: Link with author, keyword, trend databases

**Airtable Integration**:
- **Airtable Node**: Track metrics and performance data
- Tables: Daily Metrics, Source Performance, AI Analysis Results
- Auto-update charts and dashboards

**WordPress Auto-publishing**:
- **WordPress Node**: Generate automatic blog posts for high-quality content
- Template-based post format: title, summary, source links, AI analysis results
- SEO optimization: Auto-set meta tags, categories, tags
- Scheduled publishing: Auto-publish daily at 9 AM

### Error Handling Strategy
**Multi-tier Retry Mechanism**:
- **Error Trigger**: Auto-retry on each API call failure (maximum 3 times)
- **Exponential Backoff**: First retry 10s, second 30s, third 60s wait
- **Fallback Options**: Auto-switch to alternative API when primary fails

**Data Integrity Assurance**:
- **Validate Node**: Data validation check at each processing step
- **Dead Letter Queue**: Store failed processing items in separate queue
- **Alert System**: Administrator email alerts for critical failures

**Monitoring and Logging**:
- **Function Node**: Log processing time and success rate for each step
- **Webhook Node**: Send metrics to external monitoring systems
- **Error Log**: Categorize and store all errors by time period

### Output & Results Management
**Notification System**:
- **Slack Node**: Immediate alerts when high-quality content discovered (importance 8+)
- **Discord Node**: Community-targeted general content sharing (importance 5-7)
- **Email Node**: Auto-send weekly/monthly trend reports

**Data Export**:
- **CSV Export**: Export analysis results as CSV files
- **API Webhook**: Real-time data streaming to external systems
- **Archive System**: Auto-compress and archive data older than 30 days

### Monitoring & Optimization
**Performance Metrics Collection**:
- Items processed per hour
- API response time monitoring
- AI analysis accuracy tracking
- User engagement metrics (click rate, share rate)

**Auto-optimization Logic**:
- **A/B Testing**: Test various AI prompt versions
- **Dynamic Threshold**: Auto-adjust quality thresholds
- **Source Ranking**: Auto-prioritize based on source performance

**Dashboard & Reporting**:
- Real-time pipeline status dashboard
- Auto-generate daily/weekly performance reports
- Trend analysis and prediction reports

Configure all nodes with proper authentication, implement idempotency where applicable, and ensure the workflow is production-ready with full observability.