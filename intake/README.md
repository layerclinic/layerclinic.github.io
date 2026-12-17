# 레이어의원 · 다국어 문진표 (LAYER CLINIC Intake Form)

레이어의원(Layer Clinic) 외국인 환자용 모바일 문진표입니다.
QR 코드를 찍으면 열리며, 작성된 내용은 Google Form(연결된 시트)으로 전송됩니다.

- 배포 주소: https://layerclinic.github.io/intake/
- 지원 언어: English(기본) · 한국어 · 日本語 · 中文(简体) · 中文(繁體)
- 로고: `assets/logo.png` (공식 로고, 투명 PNG)
- 문진 항목: 이름, 생년월일, 연락처(국가코드 선택), WhatsApp, 방문 경로,
  01 고민 부위, 02 받아본 시술, 03 최근 6개월 내 시술, 04 현재 복용 중인 약,
  05 알레르기/특이사항, 06 목·바디 관심(목 / 바디 / 관심없음 체크박스)

## 전송 구조

1. **Google Forms** (`레이어의원 외국인 문진표`) → 연결된 Google Sheets `레이어의원 외국인 문진표(응답)` 에 실시간 행 추가
   - https://docs.google.com/forms/d/1xa6woW0gVnmwAvkdO7OzhjVlAnY3H6rqg43mn2ELSq4/edit
   - https://docs.google.com/spreadsheets/d/1SfHixKx4tX4-lksgEcCiQhFf0J8IQ-KXtldJcttIi4U/edit
   - `차트 복사용` 탭에서 환자별 6줄 차트 템플릿을 자동 생성(중국어·일본어는 `원문 (한국어 번역)`).
2. **Formsubmit.co** → `layerclinickorea@gmail.com` 으로 한국어 라벨 정리 메일 발송
   - https://formsubmit.co/ajax/layerclinickorea@gmail.com (첫 제출 후 도착하는 Activate Form 메일에서 한 번 활성화)
   - 현재 페이지는 Formsubmit 호출을 하지 않고 Google Form으로만 전송합니다(코드에 URL 상수만 남아 있음).

## 동작 규칙

- 06 목/바디 관심: `목`·`바디` 복수 선택 가능, `관심없음`과는 서로 자동 해제. 전송값은 항상 한국어
  (`목`, `바디`, `목, 바디`, `관심없음`, 미선택 시 `-`)이며, 시트에서는 `관심없음`/빈칸 → `x`로 표시됩니다.
- 연락처: 국가코드 드롭다운(+82/+86/+81/+1/+886/+852/+65/+84/+66/+44/+61/+49/+33/직접입력) +
  번호를 합쳐 `+82 010-0000-0000` 형태로 전송. 이미 `+`로 시작하는 번호는 그대로 전송합니다.
  언어를 바꾸면 기본 국가코드가 자동으로 맞춰집니다(ko +82 · ja +81 · zh-Hans +86 · zh-Hant +886 · en +1).

## 파일

- `index.html` — 문진표 페이지 (단일 파일, 외부 라이브러리 없음)
- `../assets/logo.png` — 공식 로고(투명 PNG, 1253×374)
- QR 이미지: `downloads/layer_clinic_intake_qr.png`
- A5 안내장: `downloads/레이어의원_문진표_안내장_A5.png` (1748×2480)
- A4 인쇄용: `downloads/레이어의원_문진표_안내장_A5_A4인쇄용.pdf`
