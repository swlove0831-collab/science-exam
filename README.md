# 통합과학2 시험 대비 사이트 배포 가이드

1. **GitHub Pages 배포**
   - GitHub 저장소(Repository)를 만들고 `index.html` 파일을 업로드합니다.
   - `Settings > Pages > Branch`에서 `main`을 선택해 저장하면 사이트 주소가 생성됩니다.

2. **Google Apps Script(GAS) 실시간 접속자 & 잠금 연동**
   - 구글 시트(Google Sheets)를 새로 만들고 상단 메뉴 `확장 프로그램 > Apps Script`를 엽니다.
   - `Code.gs` 파일 내용을 붙여넣고 저장한 뒤, `배포 > 새 배포`를 클릭합니다.
   - 유형을 **웹 앱**, 액세스 권한을 **모든 사용자**로 설정하고 배포해 `.../exec` URL을 복사합니다.
   - 사이트에서 `전시우` / `0529`로 운영자 로그인 후 상단의 **Apps Script URL 설정** 버튼을 눌러 URL을 입력하거나, `index.html` 코드 내 `CONFIG.GAS_WEBAPP_URL`에 직접 넣어두면 모든 접속자에게 자동 적용됩니다.
