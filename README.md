# 월드 엔드 신드롬 (World End Syndrome) 한국어 패치 & Windows PC 포팅 도구

**[▶ GitHub 릴리즈 페이지에서 최신 패치 · PC 포팅 도구 · 4컷 만화 완역집 내려받기](https://github.com/sirecoymarsh/worldend-syndrome-korean-patch/releases)**

Nintendo Switch 북미·유럽판 본편 **1.0.0 (v0 / 타이틀 ID `010048900CF64000`)** 전용 비공식 한국어 패치(Switch) 및 한국어 Windows 64비트 네이티브 PC 포팅 도구입니다.  
게임 원본 ROM, 개인 키(`prod.keys`), 세이브 데이터는 배포 파일에 전혀 포함하지 않으며, 모든 변환과 패치 조립은 사용자 PC 로컬에서만 수행됩니다.

![월드 엔드 신드롬 한국어 메인 타이틀 화면](docs/screenshots/01_title_ko.jpg)

---

## 배포 패키지 구성

[GitHub 릴리즈 페이지](https://github.com/sirecoymarsh/worldend-syndrome-korean-patch/releases)에서 용도에 맞는 최신 압축 파일을 받아 사용하세요. 세 패키지는 서로 독립적으로 동작합니다.

| 패키지 | 대상 환경 | 준비물 | 포함 내용 |
| :--- | :--- | :--- | :--- |
| **Nintendo Switch 한글패치** | LayeredFS 적용 Switch | 본편에서 추출한 `romfs` 폴더 (빈 공간 3GB+) | 한국어 대본·UI·글꼴·그래픽·영상 26개 RomFS 차분 조립기 (원작 ExeFS·조작 유지, PC 전용 기능 제외) |
| **한국어 Windows PC 포팅 도구** | Windows 10/11 64비트 (Vulkan 1.3) | 추출 폴더(`exefs`+`romfs`) 또는 본편 NSP·XCI + 개인 `prod.keys` (빈 공간 9~15GB+) | 한국어 패치 + Windows 네이티브 실행 파일 생성기 + PC 전용 편의 기능 일체 (Python·개발 도구 별도 설치 불필요) |
| **공식 4컷 만화 한국어 완역집 (선택)** | 웹 브라우저 | 별도 준비물 없음 | 공식 웹 4컷 만화 『미하테 마을 4컷 신드롬』 전 30화 한국어 식질판 + 원문 비교 오프라인 HTML 뷰어 |

---

## 주요 한국어화 내역

- **시나리오 전편 완역**: 일본어 원문 `wes_all` 22,975행(런타임 대사 22,571행 · 선택지 137건 · 보이스 14,602건, 누락 글리프 0건). 지명 **‘미하테 마을’** · 제과사 **‘카미시로당’** 전편 통일, 도입부 핵심 2곳에 전용 글리프 기반 **‘세{미}상{하} 끝{테}’** 특수 루비 조판.
- **메뉴 · UI · 그래픽 (Clean Plate)**: `global-metadata.dat` 522건 완역, 총 408개 표시 경로 Clean Plate 한국어 조판(시작 화면 **‘미하테 마을행’** 승차권, **오색 가이드북 5권** 붓글씨 식질, 카미시로당 소품 12종, 마을 간판·축제 노점·관광 지도 포함).
- **영상 · 자막**: 게임 내 영상 12편 직접 식질(5,472개 차분 패킷) + PC판 이중언어 자막 17편(OP 「Brand-New World」 일·한 2단 가사, 캐릭터 인트로 12편 원근 추적 이름, 구~초코 판다 TVCM, 진상 편 OP 크레딧).

| 특수 루비 및 한국어 대사 | 오색 가이드북 5권 · 카미시로당 소품 식질 |
| :---: | :---: |
| ![특수 루비 및 한국어 대사 화면](docs/screenshots/02_dialogue_ruby_ko.jpg) | ![오색 가이드북 5권 및 소품 식질 화면](docs/screenshots/03_booklets_cleanplate.jpg) |

---

## Windows PC판 전용 편의 기능 (옵션 ‘모드’ 탭 통합)

Switch 원본을 Windows 네이티브 실행 파일(`worldend.exe`)로 변환하면서, 옵션의 **‘모드’** 탭에서 취향대로 켜고 끌 수 있는 PC 전용 기능을 통합했습니다.

- **인게임 16:9 「엔딩 분기 플로차트 & 공략집」**: 7개 엔딩 로드맵, 8월 달력, 5색 오라, 서브 미션 10종 및 스포일러 접기 퀴즈 정답, 전체 선택지 52곳 추적.
- **확장 앨범 (CG 100장 · 사운드 31곡 · 단일 창 240장면 회상)**: 1080p CG 뷰어(`Ctrl+휠` 포인터 중심 확대/축소, `휠` CG/차분 이동), 공식 OST 27곡 + 변주 4곡 심리스 루프 및 맞춤 썸네일, 원작 스레드 단일 창 직접 로딩 회상 모드(세이브·플래그 격리).
- **확장 세이브/로드 UI & 어디서나 저장**: 목록(Master-Detail) · 3×2 그리드 전환, 실시간 Vulkan 썸네일 캡처 & 구판 슬롯 배경 자동 복원, 메모·즐겨찾기·잠금·복사·삭제·검색, 더블클릭 즉시 로드, **`S` 빠른 저장 / `Alt+S` 슬롯 선택 / `L` 불러오기**.
- **루트 표시 모드 & 한글 두벌식 이름 입력기**: 선택지 52곳·8월 지도 루트 배지(분기 영향 없는 선택지 11곳 별도 안내), 전입학 원서 한글 두벌식 직접 타자, 백로그 보이스 재생, 전 화면 마우스/키보드 조작, `F11` 전체 화면.

| 확장 앨범 (1080p CG · OST · 회상) | 확장 세이브/로드 (목록 · 그리드 · 썸네일) |
| :---: | :---: |
| ![확장 앨범 CG 뷰어](docs/screenshots/04_extended_album_cg.jpg) | ![확장 세이브 및 로드 화면](docs/screenshots/05_extended_save_load.jpg) |

---

## 적용 방법 요약

### 1. 한국어 Windows PC판 만들기
1. [GitHub 릴리즈 페이지](https://github.com/sirecoymarsh/worldend-syndrome-korean-patch/releases)에서 최신 **PC 포팅 도구** 압축 파일을 받아 쓰기 가능한 새 폴더에 모두 풉니다.
2. `월드 엔드 신드롬 PC 포팅 도구.exe`를 실행하고 보유한 원본(추출 폴더 `exefs`+`romfs`, 또는 본편 NSP/XCI + 개인 `prod.keys`)과 비어 있는 완성 폴더를 고른 뒤 **‘PC판 만들기’**를 누릅니다.
3. 완료되면 완성 폴더의 `worldend.exe`를 실행합니다. 상세 조작법은 완성 폴더의 `플레이 안내.txt` 및 [PC 포팅 도구 안내](docs/PC_포팅_도구_안내.txt) · [PC판 플레이 안내](docs/PC_플레이_안내.txt)를 참고하세요.

![한국어 PC 포팅 도구 GUI](docs/screenshots/06_pc_port_tool_gui.jpg)

### 2. Nintendo Switch 한글패치 만들기
1. [GitHub 릴리즈 페이지](https://github.com/sirecoymarsh/worldend-syndrome-korean-patch/releases)에서 최신 **Switch 한글패치** 압축 파일을 받아 새 폴더에 모두 풉니다.
2. 보유한 본편에서 추출한 `romfs` 폴더를 `Switch 한글패치 만들기.cmd` 위로 끌어 놓습니다.
3. 26개 차분 조립이 끝나면 생성된 `atmosphere` 폴더를 SD 카드 최상위에 복사합니다. 상세 내용은 [Switch 한글패치 안내](docs/Switch_한글패치_안내.txt)를 참고하세요.

---

## 권장 환경 및 검증 범위

- **지원 원본**: Nintendo Switch 북미·유럽판 본편 1.0.0 (`v0`, Title ID `010048900CF64000`) 전용 *(일본판·업데이트 혼합 덤프 미지원)*
- **PC 권장 사양**: Windows 10/11 64비트, Vulkan 1.3 지원 그래픽 드라이버, [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (확장 메뉴용), 로컬 NTFS/exFAT 드라이브
- **검증 및 미실측 경계**: Windows PC판은 냉시동 10회, 30분 연속 진행, 추출 폴더 및 RAR 안 NSP 변환 일치(240파일), 확장 앨범(100 CG · 31곡 PCM), 단일 창 회상, 확장 세이브/로드(`S`/`Alt+S`/`L`, 더블클릭 즉시 로드), 작업 표시줄·판다 아이콘까지 실기 검증을 마쳤습니다. 실물 Nintendo Switch 기기 실기 구동, 실제 `.xci` 및 원본 크기 대형 `.7z`/`.zip` 전체 변환, 코드 서명 없는 타 PC 환경 SmartScreen 경고는 미실측 범위입니다.

---

## 저작권 및 라이선스 고지

- 본 프로젝트는 원작 제작사·배급사(ARC SYSTEM WORKS / TOYBOX Inc.)와 무관한 비공식 한국어 패치 및 개인용 포팅 도구입니다.
- 사용한 오픈소스 구성 요소(Kirikae, LLD, nsromexefs, xdelta3, Noto Sans KR 등)의 라이선스와 고지서는 각 배포 패키지 내부의 `licenses`·`notices`·`tools` 폴더에 함께 수록되어 있습니다.
