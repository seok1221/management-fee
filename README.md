# 관리수수료

매월 초에 개통 달별 관리수수료를 입력하고 지난 입력과 비교(해지 · 미납 영향)하며,
개통 달별 비중으로 앞으로 받을 금액을 예상하는 페이지예요.

- 주소(GitHub Pages): https://seok1221.github.io/management-fee/
- 자료: `data.json` — 페이지에서 [저장하기]를 누르면 이 파일이 바뀌어요(커밋이 쌓여서 기록이 남아요)
- 화면: `index.html` 한 파일 (빌드 없음, 엑셀 · 이미지 저장은 cdnjs의 ExcelJS · html2canvas)

## 처음 한 번 설정 (GitHub 웹에서)

1. Settings → General → 맨 아래 Danger Zone → **Change repository visibility → Public**
   (무료 계정은 공개 저장소만 Pages를 쓸 수 있어요. 주소를 아는 사람은 금액을 볼 수 있어요)
2. Settings → **Pages** → Build and deployment: Source **Deploy from a branch** → Branch **main** / **(root)** → Save
3. 1~2분 뒤 위 주소로 열려요.

## 고치기 (본인만)

페이지 오른쪽 위 [수정하기 (본인)] → GitHub Fine-grained 토큰을 넣어요.

- https://github.com/settings/personal-access-tokens/new
- Repository access: Only select repositories → `seok1221/management-fee`
- Permissions: Contents **Read and write**

토큰은 그 PC 브라우저에만 저장돼요. 공용 PC에서는 다 쓴 뒤 [이 PC에서 로그아웃]을 눌러 주세요.
