# 월드 엔드 신드롬 한국어 패치와 Windows PC 포팅 도구

**[v1.2.1 다운로드](https://github.com/sirecoymarsh/worldend-syndrome-korean-patch/releases/tag/v1.2.1)** · 이미 한국어 PC판을 만들었다면 **[PC판 업데이트](https://github.com/sirecoymarsh/worldend-syndrome-korean-patch/releases/latest/download/WorldEndSyndrome-PC-Update-KR.zip)** 하나만 받으세요.

「월드 엔드 신드롬」 Nintendo Switch 북미·유럽판 본편 1.0.0(v0, 타이틀 ID `010048900CF64000`)을 위한 비공식 한국어 패치입니다. Windows PC판에서 **확장 앨범**을 켜면 **앨범 → 4컷 만화**에서 「미하테 마을 4컷 신드롬」 한국어판 전 30화를 읽을 수 있습니다.

![월드 엔드 신드롬 한국어 타이틀 화면](docs/screenshots/01_title_ko.jpg)

## 필요한 파일 고르기

| 하려는 일 | 내려받기 | 준비물 |
| --- | --- | --- |
| 기존 한국어 PC판 업데이트 | **[PC판 업데이트](https://github.com/sirecoymarsh/worldend-syndrome-korean-patch/releases/latest/download/WorldEndSyndrome-PC-Update-KR.zip)** | v1.0.0, v1.0.1, v1.1.0 또는 v1.2.0으로 만든 PC판과 여유 공간 2GB |
| 처음부터 한국어 PC판 만들기 | **[PC 포팅 도구](https://github.com/sirecoymarsh/worldend-syndrome-korean-patch/releases/latest/download/WorldEndSyndrome-PC-Port-Tool-KR.zip)** | 보유한 본편과 여유 공간 9GB 이상. 파일로 입력할 때는 15GB 이상 |
| Nintendo Switch에서 한국어로 플레이 | **[Switch 한글패치](https://github.com/sirecoymarsh/worldend-syndrome-korean-patch/releases/latest/download/WorldEndSyndrome-Switch-Korean-Patch.zip)** | 본편에서 추출한 `romfs` 폴더와 여유 공간 5GB |
| 게임 밖에서 만화와 일본어 원문 비교 | [4컷 만화 별책](https://github.com/sirecoymarsh/worldend-syndrome-korean-patch/releases/latest/download/WorldEndSyndrome-Official-4Koma-KR-All30.zip) | 웹 브라우저. 압축을 풀고 `index.html` 열기 |

PC 포팅 도구에는 한글패치와 한국어 만화가 모두 포함됩니다. Switch판은 원작의 조작과 실행 코드를 유지하며 PC 전용 모드는 포함하지 않습니다.

> v1.0.1 도구에서 PC판 최종 검사 또는 Switch 패치 조립이 중단된 분은 최신 도구로 새 폴더에 다시 만들어 주세요. PC판 업데이트는 이미 생성된 게임에 적용합니다.

## 기존 PC판 업데이트

1. 게임을 종료한 뒤 PC판 업데이트 ZIP 전체를 새 폴더에 풉니다.
2. `월드 엔드 신드롬 PC판 업데이트.exe`를 실행하고 기존 `worldend.exe`가 있는 폴더를 선택합니다.
3. **업데이트**를 누르고 완료 안내가 뜨면 게임을 실행합니다.

기존 세이브와 설정은 유지됩니다. 개인 모드가 같은 파일을 바꿨다면 따로 보관하세요. `wes_runtime.dll`이 없는 초기 PC판은 최신 포팅 도구로 새 폴더에 만들어 주세요. [PC판 업데이트 안내](docs/PC_업데이트_안내.txt)

## 4컷 만화 읽기

1. **옵션 → 모드**에서 **확장 앨범**을 켭니다. 이미 켜져 있다면 이 단계는 건너뛰세요.
2. **가방 → 앨범**을 선택합니다.
3. **무비** 오른쪽에 있는 **4컷 만화** 탭을 엽니다. v1.1.0에서 모드 탭에 있던 바로가기를 이곳으로 옮겼습니다.

![4컷 만화 탭과 1~10화 목록](docs/screenshots/09_album_comic.png)

첫 컷과 제목을 보고 한 화를 선택하세요. 전 30화를 10화씩 나누었습니다. 붉은 책갈피는 마지막으로 읽던 화를 표시합니다. **이어 읽기**를 누르면 읽던 컷부터 볼 수 있습니다. 일부 에피소드에는 본편 내용이 나옵니다.

| 확장 앨범 켜기 | 제1화 「잠입☆미하테 마을」 |
| :---: | :---: |
| ![옵션의 모드 탭에서 확장 앨범 선택](docs/screenshots/07_mod.png) | ![4컷 만화 한 컷씩 보기](docs/screenshots/08_comic.png) |

방향키 **← →**로 화를, **↑ ↓**로 컷을 바꿉니다. 패드에서는 십자키와 왼쪽 스틱을 쓸 수 있습니다. 탭을 바꾸거나 전후 화로 이동할 때는 **L·R**도 쓸 수 있습니다. 그림 위에서 **휠**을 굴리면 위아래로 이동합니다. **Ctrl+휠**은 마우스 포인터를 중심으로 확대·축소합니다. **전체 보기**는 한 화를 한눈에 보여 줍니다. 우클릭이나 Esc를 한 번 누르면 방금 읽은 화가 선택된 목록으로 돌아가고, 한 번 더 누르면 앨범을 닫습니다.

**별책**에서도 그림 위의 휠 조작은 같습니다. 원문 비교에서는 두 그림을 함께 확대하고 드래그로 좌우로 옮길 수 있습니다. 그림을 더블클릭하면 원래 크기로 돌아갑니다.

## 처음 설치할 때

### Windows PC판

1. PC 포팅 도구 ZIP을 쓰기 가능한 폴더에 모두 풉니다.
2. `월드 엔드 신드롬 PC 포팅 도구.exe`에서 보유한 본편과 비어 있는 완성 폴더를 고릅니다. 추출된 본편은 `exefs`와 `romfs`가 나란히 있는 상위 폴더를 선택합니다.
3. **PC판 만들기**를 누릅니다. 완료되면 완성 폴더에서 `worldend.exe`를 실행하세요.

Windows 10·11 64비트, Vulkan 1.3 지원 그래픽 드라이버와 로컬 NTFS 또는 exFAT 드라이브를 사용하세요. 만화와 확장 메뉴에는 [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)이 필요합니다.

[PC 포팅 도구 안내](docs/PC_포팅_도구_안내.txt) · [플레이 안내와 단축키](docs/PC_플레이_안내.txt)

![한국어 PC 포팅 도구](docs/screenshots/06_pc_port_tool_gui.jpg)

### Nintendo Switch판

1. Windows 10·11 64비트 PC에서 Switch 한글패치 ZIP을 새 폴더에 모두 풉니다.
2. 보유한 본편의 `romfs` 폴더를 `Switch 한글패치 만들기.cmd` 위로 끌어 놓습니다.
3. 26개 파일의 조립과 검사가 끝나면 생성된 `atmosphere` 폴더를 SD 카드 최상위에 복사합니다.

[Switch 설치 및 되돌리기 안내](docs/Switch_한글패치_안내.txt)

## 한국어화 범위

- 시나리오 22,975행과 시스템 문구 522건을 한국어로 옮겼습니다. 지명은 ‘미하테 마을’, 제과사 이름은 ‘카미시로당’으로 통일했습니다. 도입부 두 곳에서는 ‘세상 끝’ 위에 ‘미하테’를 작게 표기해 이름의 뜻을 살렸습니다.
- 타이틀 승차권, 오색 가이드북, 마을 간판, 축제 노점과 카미시로당 과자 등 화면에 나오는 그래픽을 한국어로 바꿨습니다.
- 게임 내 영상 12편의 화면 글자를 한국어로 바꾸고 PC판 영상 17편에 자막을 넣었습니다.

| 대사와 ‘세상 끝’의 작은 덧글자 | 오색 가이드북과 카미시로당 소품 |
| :---: | :---: |
| ![특수 루비 및 한국어 대사 화면](docs/screenshots/02_dialogue_ruby_ko.jpg) | ![오색 가이드북 5권 및 소품 식질 화면](docs/screenshots/03_booklets_cleanplate.jpg) |

## PC판에서 쓸 수 있는 기능

- **엔딩 분기와 공략집**에서 엔딩 7개, 8월 달력, 서브 미션 10종과 선택지별 진행 상황을 볼 수 있습니다.
- **확장 앨범**에는 이벤트 CG 88장과 추가 그림 12장, 음악 31곡, 회상 240장면, 무비 14편, 4컷 만화 30화가 있습니다.
- **확장 저장·불러오기**는 목록과 격자 보기, 썸네일, 메모, 즐겨찾기, 잠금과 검색을 지원합니다. ‘어디서나 저장’을 켜면 저장이 허용된 장면에서 `S`는 빠른 저장, `Alt+S`는 저장 슬롯 선택, `L`은 불러오기입니다.
- 선택지와 지도에 루트 힌트를 표시할 수 있습니다. 이름은 한글 두벌식으로 입력하고 `F11`로 전체 화면을 전환합니다.

| 확장 앨범 | 확장 저장·불러오기 |
| :---: | :---: |
| ![확장 앨범 CG 뷰어](docs/screenshots/04_extended_album_cg.jpg) | ![확장 세이브 및 로드 화면](docs/screenshots/05_extended_save_load.jpg) |

## v1.2.1 검증 범위

v1.2.0에서 업데이트한 시험 사본으로 첫 대사와 다음 문장까지 진행했습니다. 게임에 들어간 만화 뷰어와 압축을 푼 별책에서 스크롤과 Ctrl+휠 확대·축소를 확인했습니다. 원문 비교의 동시 확대와 크기 복원, 게임 안에서 목차와 본문을 따로 스크롤하고 읽던 컷부터 다시 보는 동작도 확인했습니다.

그림과 게임 런타임은 v1.2.0과 같습니다. 30화 120컷 검사, 구버전 세 종류의 업데이트, 저장·재실행은 [이전 버전](https://github.com/sirecoymarsh/worldend-syndrome-korean-patch/releases/tag/v1.2.0)의 결과를 재사용했습니다. Switch 패치는 변경되지 않았습니다. 실물 Switch나 다른 PC, 이번 버전의 XCI·대용량 압축 입력은 시험하지 않았습니다.

## 저작권과 고지

제작사 및 배급사와 무관한 비공식 한국어 패치입니다. 게임 원본, 개인 키, 세이브는 배포물에 들어 있지 않습니다. 변환은 사용자 PC에서 진행됩니다. 오류를 제보할 때 원본이나 키를 첨부하지 마세요.

「미하테 마을 4컷 신드롬」 작화 G3이다 · © ARC SYSTEM WORKS / TOYBOX Inc. 한국어 번역은 비공식입니다. Kirikae, LLD, nsromexefs, xdelta3, Noto Sans KR 등 사용 구성 요소의 고지는 각 패키지에 수록했습니다.
