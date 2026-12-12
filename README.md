# RPU 한국어 번역 — v2.4.34-native.5

**공식 RPU 2.4.34용 한국어 번역 및 글자 잘림 수정 통합 패키지**

[**정식 릴리즈 및 다운로드**](https://github.com/munument1/Fallout2-RPU-KR/releases/tag/v2.4.34-native.5)

## 이번 업데이트 (2026-12-11, v2.4.34-native.5)

- **대사 표시 오류 수정:** `{player_name}`이 직접 삽입된 4곳을 게임 스크립트의 이름 연결 방식에 맞게 수정했습니다. 상점 대사의 가격 연결 순서와 `--`가 `-?`로 깨진 대사 4줄도 수정했습니다.
- **누락된 메시지 번호 14개 복원:** misc, 수도원, 아로요, 클라마스, 크랩스 테이블 등의 누락 항목에 한국어 번역을 추가했습니다.
- **오역 및 수치 수정:** 휴식 중 회복 주기(3시간), 천부적 재능의 기술 -10%, 거래의 달인 25% 할인, 수리공·위생병 +10% 등 능력 설명과 장비·터미널·NPC 대사의 의미를 바로잡았습니다.
- **용어와 특전 이름 정리:** 뉴 레노, 브로큰 힐스, 클라마스, 엔클레이브, 강철의 형제단, 로봇개, 사이코, 선택받은 자, 볼트 13 등의 표기를 통일하고 특전 이름을 다듬었습니다.
- **조합형 글자 포함 145줄 수정:** 완성형 한글로 표기를 바꿔 조합형 글자를 제거했습니다(겍코 → 게코 등).

### 이전 업데이트에서 유지되는 내용

- **v2.4.34-native.4 (2026-12-11):** 영어로 남아 있던 대사 125줄을 한국어로 번역했습니다(리네트 83줄, 슐릭 25줄, 아로요 장로 14줄, 마이론 2줄, 뉴 레노 배우 1줄).
- **v2.4.34-native.3 (2026-10-26):** 누락됐던 도입부 `intro.sve` 한국어 자막을 남녀 자막 폴더에 각각 추가했습니다. 총 26개 SVE 파일을 배포 ZIP에 포함하고 타이밍·CP949·ZIP 무결성 검사에 등록했습니다.
- 기존 장로·꿈·유조선 영상용 자막 및 엔딩 동영상에서 영어로 남아 있던 자막 34종의 번역(`cuts` / `cuts_female`)을 유지합니다.
- 인종·외형 설명 잘림은 한국어 텍스트 엔진 v1.2.4에서 별도로 수정했습니다(공식 sfall 4.5.1).
- 하단 메시지 기록창의 긴 한글 오른쪽 잘림 수정을 유지합니다. 공식 RPU 2.4.34의 `f2_res.dll` 원본이 레저렉션 KR1.2 수정에 사용한 원본 DLL과 **SHA-256까지 동일**함을 확인하고, CP949 픽셀 폭 기준 줄바꿈 코드를 동일하게 적용했습니다.

## 다운로드 파일

- **[RPU-KR-v2.4.34-with-HRP-fix.zip](https://github.com/munument1/Fallout2-RPU-KR/releases/download/v2.4.34-native.5/RPU-KR-v2.4.34-with-HRP-fix.zip)** — 공식 RPU 2.4.34용 번역+글자 잘림 통합 패키지(권장)
- [korean-classic-data.zip](https://github.com/munument1/Fallout2-RPU-KR/releases/download/v2.4.34-native.5/korean-classic-data.zip) — 번역만 적용하는 패키지. HRP DLL 변경 없음
- [한국어 텍스트 엔진 v1.2.4](https://github.com/munument1/Fallout2-Korean-Text-Engine/releases/tag/v1.2.4) — 한글 출력 설치기

## 설치 방법

1. **공식 RPU 2.4.34가 설치된 Fallout 2 게임 폴더**를 백업하세요. 특히 `f2_res.dll` 원본을 보관하세요.
2. RPU 2.4.34에 다른 모드가 교체한 `f2_res.dll`이 없다면 권장 통합 ZIP을 `fallout2.exe`가 있는 폴더에 압축 해제하고 덮어씁니다.
3. 독립형 Korean Text Engine **v1.2.4** 설치기로 같은 폴더에 한글 출력을 적용합니다. 기존 엔진 설치본의 업그레이드는 해당 엔진 안내에 따라 복구 후 재설치합니다.
4. 기존 Fallout 2 / RPU 실행기로 게임을 시작합니다.

**중요:** 통합 ZIP의 수정된 `f2_res.dll`은 **공식 RPU 2.4.34** 전용입니다. 최신 HRP, 다른 모드팩, 자체 수정 DLL에는 호환성을 보장하지 않습니다. 그 경우에는 번역 전용 ZIP을 사용하세요.

게임 EXE와 기존 sfall `ddraw.dll`은 배포 ZIP에서 교체하지 않습니다.

## 검증 현황

### 자동 검증 및 정적 검사 완료

- 공식 RPU v2.4.34 영어 원문 대조 결과, 누락된 메시지 번호 0개, 문장 내부 중괄호 0개, 조합형 글자 0개를 확인했습니다. 변경 파일의 CP949 인코딩과 CRLF 줄바꿈을 유지했으며 기존 메시지 번호가 사라지지 않았습니다. 자세한 내용은 native.5 릴리스 노트를 참고하세요.
- GitHub Actions에서 공식 HRP 원본의 SHA-256, 수정 DLL의 PE 구조 및 함수 진입점 2곳을 검사했습니다.
- 번역 자동 테스트, 주요 영상 자막 검사, 번역 전용 ZIP 및 HRP 수정 통합 ZIP 생성, ZIP SHA-256 체크섬 생성을 완료했습니다. 기존 자막 및 패키지 검증과 남녀 도입부 `.sve` 회귀 검사도 유지합니다.
- [native.5 배포 빌드](https://github.com/munument1/Fallout2-RPU-KR/actions/runs/48714713547)는 성공했습니다.

### 실제 게임에서 추가 확인이 필요한 항목

- native.4 및 native.5에서 변경된 대사의 실제 표시, 플레이어 이름과 상점 가격 연결, 복원된 메시지와 조합형 글자 수정 결과.
- 도입부 영상의 한국어 자막 재생 및 타이밍.
- RPU 환경에서 해상도와 UI 설정에 따른 HRP 메시지 기록창의 줄바꿈 및 글자 잘림.

레저렉션 KR1.2에서는 같은 원본 DLL을 사용한 수정의 인게임 검증이 있었지만, **RPU 자체의 모든 플레이 환경에서 글자 잘림이 없어졌다고 전수 검증한 것은 아닙니다.** 재현되면 [이슈 #4](https://github.com/munument1/Fallout2-RPU-KR/issues/4)에 알려주세요.

[최신 릴리즈 노트 (native.5)](docs/RELEASE_NOTES_V2_4_34_NATIVE_5.md) · [이전 릴리즈 노트 (native.4)](docs/RELEASE_NOTES_V2_4_34_NATIVE_4.md) · [이전 릴리즈 노트 (native.3)](docs/RELEASE_NOTES_V2_4_34_NATIVE_3.md) · [세부 검증 기록](docs/ISSUE_4_SUBTITLE_AND_CLIPPING_QA.md) · [이전 설치 안내](docs/LEGACY_INSTALLATION_KO.md)

이 저장소는 원본 게임·RPU의 변경되지 않은 바이너리나 sfall DLL을 배포하지 않습니다. 한글 출력 엔진은 별도의 [Fallout2-Korean-Text-Engine](https://github.com/munument1/Fallout2-Korean-Text-Engine)에서 관리합니다.
