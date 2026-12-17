# 레이어의원 · 다국어 문진표 (LAYER CLINIC Intake Form)

레이어의원(Layer Clinic) 외국인 환자용 모바일 문진표입니다.
QR 코드를 찍으면 열리며, 작성된 내용은 아래 두 곳으로 동시에 전송됩니다.

- 배포 주소: https://layerclinic.github.io/intake/
- 지원 언어: English(기본) · 한국어 · 日本語 · 中文(简体) · 中文(繁體)
- 문진 항목: 이름, 생년월일, 연락처, WhatsApp, 방문 경로, 01 고민 부위, 02 최근 6개월 시술, 03 복용 중인 약, 04 알레르기/특이사항

## 전송 구조

1. **Google Forms** (`레이어의원 외국인 문진표`) → 연결된 Google Sheets `레이어의원 외국인 문진표(응답)` 에 실시간 행 추가
   - https://docs.google.com/forms/d/1xa6woW0gVnmwAvkdO7OzhjVlAnY3H6rqg43mn2ELSq4/edit
   - https://docs.google.com/spreadsheets/d/1SfHixKx4tX4-lksgEcCiQhFf0J8IQ-KXtldJcttIi4U/edit
2. **Formsubmit.co** → `layerclinickorea@gmail.com` 으로 한국어 라벨 정리 메일 발송
   - https://formsubmit.co/ajax/layerclinickorea@gmail.com (첫 제출 후 도착하는 Activate Form 메일에서 한 번 활성화)

## 파일

- `index.html` — 문진표 페이지 (단일 파일, 외부 라이브러리 없음)
- QR 이미지: `downloads/layer_clinic_intake_qr.png`
- A5 안내장: `downloads/레이어의원_문진표_안내장_A5.png` (1748×2480)
- A4 인쇄용: `downloads/레이어의원_문진표_안내장_A5_A4인쇄용.pdf`
