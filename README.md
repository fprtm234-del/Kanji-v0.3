# 봇치의 한자 v0.3 — 이미지 내장 웹앱

PC에서 index.html을 더블클릭하면 미리 볼 수 있습니다. 이미지 6종과 UI, 학습 로직은 HTML에 내장되어 있습니다. 파일 미리보기에서 로컬 저장은 브라우저 정책에 따라 제한될 수 있으며 오프라인 설치는 HTTPS 배포가 필요합니다.

## GitHub Pages
1. ZIP을 풀고 index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png 및 가능하면 .nojekyll을 기존 저장소 최상단에 업로드합니다. ZIP 자체나 바깥 폴더를 올리지 않습니다. README는 선택입니다.
2. Commit changes 후 Settings → Pages → Deploy from a branch → main / (root) → Save. 기존 설정이 같다면 유지합니다.
3. Pages의 Visit site로 접속. 기존 학습 기록 유지를 위해 동일 주소를 유지하고 업데이트 전에 백업하세요.
4. 아이폰 Safari에서 사이트를 열고 공유 → 홈 화면에 추가 → 웹 앱으로 열기(표시 시) → 추가. 최초 온라인 실행 후 오프라인 상태를 더보기에서 확인하고 비행기 모드에서 재실행하세요.

무료 GitHub Pages는 공개 배포이므로 캐릭터 사용 권한과 공개 범위를 확인하세요.

## 범위 및 제한
기존 v0.2의 110자 학습 초안, 21자 근사 획순, 자체 FSRS-5 참고 스케줄러, 퀴즈 4종, 검색, 즐겨찾기, 통계, 보상, IndexedDB, 백업을 유지했습니다. 전체 2,136자, 정식 KanjiVG 및 외부 사전 검증은 미완료입니다. 잠금화면 위젯과 자체 예약 알림은 미지원입니다.
