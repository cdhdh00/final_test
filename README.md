# 🗺️ 가고 싶은 여행지 보관함 (Travel Wishlist App)

한국관광공사 국문 관광정보 Open API와 카카오지도(Kakao Maps), Firebase를 연동하여 지역별 관광지를 탐색하고 나만의 가고 싶은 여행지를 저장·관리할 수 있는 **Flutter Web** 애플리케이션입니다.

- **배포 페이지 (GitHub Pages):** https://cdhdh00.github.io/final_test/
- **GitHub 저장소:** https://github.com/cdhdh00/final_test

---

## ✨ 주요 기능

1. **회원가입 및 로그인 (Firebase Authentication)**
   - 이메일 ID, 비밀번호, 이름을 입력해 회원가입 및 로그인할 수 있습니다.
   - 로그인한 사용자의 이름이 상단 앱바에 실시간으로 표시됩니다.

2. **지역별 관광지 조회 (한국관광공사 Open API)**
   - 서울, 인천, 대전, 대구, 광주, 부산, 울산, 세종, 경기도, 강원특별자치도, 충청북도, 충청남도, 경상북도, 경상남도, 전북특별자치도, 전라남도, 제주도 등 전국 17개 시·도별 관광지 목록을 조회합니다.
   - 관광지 대표 이미지(썸네일), 관광지명, 주소, 위·경도 좌표를 카드 형태로 제공합니다.

3. **카카오지도 연동 및 위치 시각화 (Kakao Maps JS SDK)**
   - 조회된 관광지 목록 또는 내 보관함 목록의 좌표를 지도에 마커로 일괄 표시합니다.
   - 하단 관광지 카드를 클릭하면 지도 중심이 해당 위치로 이동하며 인포윈도우로 관광지명을 안내합니다.

4. **사용자별 개인 여행지 보관함 (Cloud Firestore)**
   - 각 관광지 카드의 하트 버튼을 눌러 개인 보관함(`users/{uid}/wishlist`)에 찜하기 및 찜 취소를 할 수 있습니다.
   - `내 보관함` 탭에서 저장한 여행지 목록과 지도 마커를 실시간으로 확인할 수 있습니다.

---

## 📸 실행 화면

<p align="center">
  <img width="300" alt="로그인 화면" src="https://github.com/user-attachments/assets/0fc97795-44f1-4b7e-ab86-f6dc4effea09" />
</p>

<p align="center">
  <img width="800" alt="지역별 관광지 조회" src="https://github.com/user-attachments/assets/293af14d-450c-48bb-85db-994b10f0b64f" />
</p>

<p align="center">
  <img width="800" alt="내 여행지 보관함" src="https://github.com/user-attachments/assets/2d870d70-59f3-4a1f-bf76-c1171296ed9b" />
</p>


---

## 🛠️ 기술 스택

- **Frontend:** Flutter (Web), Dart
- **Backend / BaaS:** Firebase Authentication, Cloud Firestore
- **External API & SDK:**
  - 공공데이터포털 `한국관광공사_국문 관광정보 서비스_GW` (`KorService2/areaBasedList2`)
  - Kakao Maps JavaScript SDK (`dapi.kakao.com`)
- **Deployment:** GitHub Pages (`--base-href "/final_test/"`)

---

## 📂 주요 파일 구성

- `lib/main.dart` : 앱 진입점, 로그인/회원가입 UI, 관광지 API 호출, Firestore 보관함 및 지도 연동 로직
- `web/index.html` : Kakao Maps JavaScript SDK 로드 및 마커 제어 함수 정의
- `pubspec.yaml` : Flutter 패키지 의존성 설정 (`firebase_core`, `firebase_auth`, `cloud_firestore`, `http`, `web`)
- `README.md` : 프로젝트 설명 문서
