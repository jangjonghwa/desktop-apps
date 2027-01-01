# K-Office 데스크톱 수정 내역 (desktop-apps)

바탕: [ONLYOFFICE desktop-apps](https://github.com/ONLYOFFICE/desktop-apps) v10.0.0.169 (커밋 `bcc8b49fb`, GNU AGPL v3)

문서 암복호화, 저장 형식 제한, 맞춤법 검사, 윈도우 빌드와 버전 이력은 [desktop-sdk의 수정 내역](https://github.com/jangjonghwa/desktop-sdk/blob/koffice/KOFFICE-CHANGES.md)에 있습니다.

## ONLYOFFICE와 다른 점 (윈도우)

- **이름:** 창 제목과 프로그램 정보를 K-Office로 바꿨습니다.
- **로고와 아이콘:** 프로그램·메뉴·제거 아이콘, 창 왼쪽 위 로고(밝은 화면과 어두운 화면), 시작 페이지의 로고를 바꿨습니다.
- **'소개' 창:** ONLYOFFICE Desktop Editors를 수정한 버전이라는 안내와 수정한 날짜, 이 저장소의 링크를 넣었습니다. 라이선스가 요구하는 표시이므로 지우지 마세요.
- **자료와 설정 위치:** 자료 폴더, 레지스트리, 창 식별자를 따로 써서 ONLYOFFICE와 나란히 설치할 수 있습니다.

클라우드 연결 화면과 일부 안내 문구에는 ONLYOFFICE 이름이 남아 있습니다. 문서 아이콘은 바꾸지 않았습니다.

## 빌드

이 저장소만 푸시하면 빌드되지 않습니다. desktop-sdk의 Windows 작업이 이 저장소의 `koffice` 브랜치를 받아 함께 빌드하므로, 여기를 바꾼 뒤에는 그 작업을 실행하세요. 자동 업데이트가 원래 ONLYOFFICE로 되돌리지 않도록 `updmodule` 없이 빌드합니다.

## 변경 이력

| 날짜 | 커밋 | 바뀐 것 | 들어간 버전 |
|---|---|---|---|
| 2026-12-31 | `425c7fe97` | 로고와 아이콘, '소개' 창의 수정 버전 안내 | 1.0.2부터 |
| 2026-12-31 | `f152258ed` | 윈도우 프로그램 이름, 자료와 설정 위치 | 1.0.0부터 |
