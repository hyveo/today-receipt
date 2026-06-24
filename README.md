# 오늘의 영수증

순수 HTML/CSS/JavaScript로 만든 감성적인 미니멀 영수증 스타일의 지출 기록 웹페이지입니다. 서버, DB, 로그인, 빌드 도구 없이 `index.html` 파일 하나를 브라우저에서 바로 열어 사용할 수 있습니다.

## 주요 기능

- 오늘 날짜 자동 표시
- 지출 항목 입력
  - 항목명
  - 금액
  - 카테고리
  - 결제수단
  - 메모
- 지출 항목 추가 및 삭제
- 총액 자동 계산
- `localStorage`를 사용한 브라우저 자동 저장
- 영수증 형태 미리보기
- `html2canvas` CDN을 사용한 영수증 PNG 이미지 저장
- PNG 저장 시 프린트 후 종이를 찢는 듯한 애니메이션과 지지직 효과음
- 모바일 반응형 레이아웃

## 사용 방법

1. 이 저장소의 `index.html` 파일을 브라우저로 엽니다.
   - 파일을 더블 클릭하거나 브라우저에 드래그 앤 드롭해도 됩니다.
2. 지출 항목명, 금액, 카테고리, 결제수단, 메모를 입력합니다.
3. **항목 추가** 버튼을 눌러 영수증에 항목을 추가합니다.
4. 필요 없는 항목은 목록의 **삭제** 버튼으로 제거합니다.
5. **PNG로 저장** 버튼을 누르면 프린트가 출력되고 찢어지는 듯한 짧은 애니메이션과 효과음 후 현재 영수증 미리보기가 이미지 파일로 저장됩니다.
6. 입력한 지출 항목은 같은 브라우저의 `localStorage`에 저장되어 새로고침 후에도 유지됩니다.


## 휴대폰에서 접속하는 방법

`127.0.0.1`은 **접속한 기기 자기 자신**을 뜻합니다. 그래서 PC에서 서버를 켠 뒤 휴대폰 브라우저에 `http://127.0.0.1:8765/index.html`을 입력하면, PC가 아니라 휴대폰 자기 자신을 찾게 되어 접속되지 않습니다.

### 같은 Wi-Fi에서 임시로 열기

1. PC와 휴대폰을 같은 Wi-Fi에 연결합니다.
2. 이 저장소 폴더에서 아래 명령으로 모든 네트워크 인터페이스에 서버를 엽니다.

   ```bash
   python3 -m http.server 8765 --bind 0.0.0.0
   ```

3. PC의 내부 IP를 확인합니다.
   - macOS/Linux: `ipconfig getifaddr en0` 또는 `hostname -I`
   - Windows: `ipconfig` 실행 후 IPv4 주소 확인
4. 휴대폰 브라우저에서 아래처럼 접속합니다.

   ```text
   http://PC의-내부-IP:8765/index.html
   ```

   예: `http://192.168.0.23:8765/index.html`

> 회사/학교 Wi-Fi, 방화벽, VPN, 모바일 데이터 환경에서는 기기 간 접속이 차단될 수 있습니다. 이 경우 아래 GitHub Pages 배포 방식을 권장합니다.

### GitHub Pages로 배포해서 URL 만들기

이 저장소에는 `.github/workflows/pages.yml`이 포함되어 있어 GitHub Actions로 정적 파일을 GitHub Pages에 배포할 수 있습니다. 단, 실제 공개 URL은 GitHub 저장소에 푸시된 뒤 GitHub가 발급하므로 로컬/Codex 실행 환경만으로는 확정할 수 없습니다.

1. 이 프로젝트를 GitHub 저장소에 푸시합니다.
2. GitHub 저장소에서 **Settings → Pages**로 이동합니다.
3. **Build and deployment**의 Source를 **GitHub Actions**로 선택합니다.
4. `main` 브랜치에 푸시하거나 Actions 탭에서 **Deploy static app to GitHub Pages** 워크플로를 수동 실행합니다.
5. 배포가 완료되면 Actions 실행 결과 또는 Settings → Pages에서 아래 형식의 주소를 확인합니다.

   ```text
   https://사용자명.github.io/저장소명/
   ```

이 앱은 `index.html`과 `README.md`만으로 동작하므로 별도 빌드 명령 없이 GitHub Pages에서 바로 호스팅할 수 있습니다.

## 파일 구성

```text
.
├── index.html
└── README.md
```

## 참고

- 별도 설치 과정이 없습니다.
- PNG 저장 기능은 `html2canvas` CDN을 사용하므로 인터넷 연결이 필요합니다.
- 저장 효과음은 브라우저의 Web Audio API로 생성되어 별도 오디오 파일이 필요하지 않습니다.
- 브라우저의 사이트 데이터 또는 localStorage를 삭제하면 저장된 지출 항목도 삭제됩니다.
