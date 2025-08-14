# 프로젝트 정보
## 1. 프로젝트 개요

프로젝트명: MSP Frontend

버전: 0.1.0

프라이빗 여부: true (사내/내부 프로젝트용)

프레임워크: Next.js (React 기반)

### 주요 기능:

서버 사이드 렌더링(SSR) 및 정적 사이트 생성(SSG) 지원

사용자 인증 및 API 연동

차트/데이터 시각화 기능

## 2. 실행 스크립트

<table data-start="361" data-end="613" class="w-fit min-w-(--thread-content-width)"><thead data-start="361" data-end="386"><tr data-start="361" data-end="386"><th data-start="361" data-end="380" data-col-size="sm">명령어</th><th data-start="380" data-end="386" data-col-size="sm">설명</th></tr></thead><tbody data-start="417" data-end="613"><tr data-start="417" data-end="463"><td data-start="417" data-end="438" data-col-size="sm"><code data-start="419" data-end="432">npm run dev</code></td><td data-col-size="sm" data-start="438" data-end="463">개발 서버 실행 (<code data-start="450" data-end="460">next dev</code>)</td></tr><tr data-start="464" data-end="514"><td data-start="464" data-end="485" data-col-size="sm"><code data-start="466" data-end="481">npm run build</code></td><td data-col-size="sm" data-start="485" data-end="514">프로덕션 빌드 생성 (<code data-start="499" data-end="511">next build</code>)</td></tr><tr data-start="515" data-end="565"><td data-start="515" data-end="536" data-col-size="sm"><code data-start="517" data-end="528">npm start</code></td><td data-col-size="sm" data-start="536" data-end="565">프로덕션 서버 시작 (<code data-start="550" data-end="562">next start</code>)</td></tr><tr data-start="566" data-end="613"><td data-start="566" data-end="587" data-col-size="sm"><code data-start="568" data-end="582">npm run lint</code></td><td data-col-size="sm" data-start="587" data-end="613">코드 린트 검사 (<code data-start="599" data-end="610">next lint</code>)</td></tr></tbody></table>

## 3. 사용 모듈 설명
<table data-start="636" data-end="1061" class="w-fit min-w-(--thread-content-width)"><thead data-start="636" data-end="653"><tr data-start="636" data-end="653"><th data-start="636" data-end="642" data-col-size="sm">모듈명</th><th data-start="642" data-end="647" data-col-size="sm">버전</th><th data-start="647" data-end="653" data-col-size="md">설명</th></tr></thead><tbody data-start="679" data-end="1061"><tr data-start="679" data-end="733"><td data-start="679" data-end="691" data-col-size="sm"><strong data-start="681" data-end="690">axios</strong></td><td data-col-size="sm" data-start="691" data-end="701">^1.10.0</td><td data-col-size="md" data-start="701" data-end="733">HTTP 클라이언트 라이브러리, API 요청에 사용</td></tr><tr data-start="734" data-end="778"><td data-start="734" data-end="749" data-col-size="sm"><strong data-start="736" data-end="748">chart.js</strong></td><td data-col-size="sm" data-start="749" data-end="758">^4.5.0</td><td data-col-size="md" data-start="758" data-end="778">차트/그래프 시각화 라이브러리</td></tr><tr data-start="779" data-end="829"><td data-start="779" data-end="790" data-col-size="sm"><strong data-start="781" data-end="789">next</strong></td><td data-col-size="sm" data-start="790" data-end="799">15.3.5</td><td data-col-size="md" data-start="799" data-end="829">React 기반 프레임워크, SSR/SSG 지원</td></tr><tr data-start="830" data-end="906"><td data-start="830" data-end="846" data-col-size="sm"><strong data-start="832" data-end="845">next-auth</strong></td><td data-col-size="sm" data-start="846" data-end="857">^4.24.11</td><td data-col-size="md" data-start="857" data-end="906">Next.js 전용 인증 라이브러리 (OAuth, Credentials 등 지원)</td></tr><tr data-start="907" data-end="944"><td data-start="907" data-end="919" data-col-size="sm"><strong data-start="909" data-end="918">react</strong></td><td data-col-size="sm" data-start="919" data-end="929">^19.0.0</td><td data-col-size="md" data-start="929" data-end="944">UI 구성 라이브러리</td></tr><tr data-start="945" data-end="994"><td data-start="945" data-end="961" data-col-size="sm"><strong data-start="947" data-end="960">react-dom</strong></td><td data-col-size="sm" data-start="961" data-end="971">^19.0.0</td><td data-col-size="md" data-start="971" data-end="994">React DOM 렌더링 라이브러리</td></tr><tr data-start="995" data-end="1061"><td data-start="995" data-end="1016" data-col-size="sm"><strong data-start="997" data-end="1015">tailwind-merge</strong></td><td data-col-size="sm" data-start="1016" data-end="1025">^3.3.1</td><td data-col-size="md" data-start="1025" data-end="1061">Tailwind CSS 클래스 병합 및 중복 제거 유틸리티</td></tr></tbody></table>


## 4. 프로젝트 구조
<img width="268" height="515" alt="image" src="https://github.com/user-attachments/assets/1eeb25c4-9754-4bb4-9a4d-ba8bb019f47f" />

## 5. 개발 환경
Node.js 버전: 18.x 이상 권장

패키지 매니저: npm

스타일링: 자체 CSS파일 렌더링

빌드 도구: Next.js 내장 빌드 시스템

## 6. npm 설치 및 실행 방법

```bash
# 의존성 설치
npm install

# 개발 서버 실행
npm run dev

# 빌드
npm run build

# 프로덕션 서버 실행
npm start
```

## 7. 비고


# UI 구성

## 로그인
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/fc63debe-5cbb-461b-825e-c617af4927ef" />

## 회원가입
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/6cc24672-11c7-41a9-bbe0-5c2e4f2ac166" />

## 비밀번호 재설정
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/e9543b91-8c4b-41ea-b830-6e276bc0e17b" />

## 사용자 / 대시보드
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/dce5547c-c25b-4e2d-8bd6-53dd08babf3c" />

## 사용자 / 프로젝트
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/01370820-1e1a-45a6-811b-e9eb3078253f" />

## 사용자 / AI 어시스턴트 (멀티 에이전트)
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/76c6114f-51e2-4666-9c71-16a10427bc2d" />

## 사용자 / AI 어시스턴트 (단일 대화)
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/391ab16c-79d0-4978-b4c4-cfe0cb7c1e22" />

## 사용자 / 히스토리
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/17225193-7820-44c1-bc60-74915d4fa71e" />

## 사용자 / 설정 / AI Agent 관리
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/2d0a2383-af6e-4a27-9170-0d81fc03d95e" />


## 사용자 / 설정 / 지식베이스 관리
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/3e9ac637-b861-4ae9-94d1-65f289cbee16" />

## 사용자 / 설정 / API 키 관리
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/b7e341be-9f59-4e78-abfd-c749121a6b7f" />

## 사용자 / 설정 / MCP 관리
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/ee66a959-d4ac-4773-999f-aa0c13131bbc" />

## 사용자 / 설정 / 프로필
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/f89b9ae9-20d3-470c-8721-814f67a22589" />










