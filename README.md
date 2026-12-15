# HTML Helper

Windows PowerShell 개발 명령어 생성기. `index.html`을 브라우저에서 열고 명령어를 복사하여 PowerShell에서 실행합니다. 서버나 패키지 설치는 필요하지 않습니다(각 CLI 도구 자체는 별도 설치).

## 탭
- Ollama 관리: 기본 CLI, 모델 유지, 로컬 API 프리로드
- Ollama 이어받기: 기존 5단계 다운로드, 선택적 정리, SHA256 검증
- llama.cpp: GGUF 다운로드, CLI, 텍스트/비전 서버
- Modelfile: 파라미터, SYSTEM, MESSAGE, UTF-8 파일 생성

## 확장 구조
1. main에 고유 ID를 가진 `.tab-content` 패널 추가
2. 스크립트 상단 `tabs` 배열에 `{id, label}` 추가
3. 해당 기능의 생성 함수와 초기화 코드를 별도 MODULE 구역에 추가
4. 공통 `copyText`, `copyValue`, `psQuote` 재사용. ID와 함수 이름은 충돌하지 않게 작성

기존 HTML은 main 및 Git 이력에 보존됩니다. 테스트 브랜치에서 단일 HTML로 통합했습니다. 실제 PowerShell/모델 실행 검증은 사용자 PC에서 필요합니다.

## v1.1 Git 도구
- Git Helper: 공통 입력값, 8개 명령 분류, 작업 Workflow, 위험 명령 별도 확인.
- Git Help: 연결, 동기화, 브랜치, 저장, 병합, 비교, stash, 복구의 기본 원리와 reset 비교표.
- 실제 명령 실행은 PowerShell에서 수행하며, 브라우저와 Git 실행 테스트는 별도로 필요합니다.
