# RPU 한국어 번역 — v2.4.35-native.1

**공식 RPU 2.4.35 원문 기준 한국어 번역 데이터 업데이트**

[정식 릴리즈 및 다운로드](https://github.com/munument1/Fallout2-RPU-KR/releases/tag/v2.4.35-native.1) · [공식 RPU 2.4.35](https://github.com/BGforgeNet/Fallout2_Restoration_Project/releases/tag/v2.4.35)

## 이번 업데이트 (2026-12-28)

- 공개된 RPU 2.4.34와 2.4.35의 영어 MSG를 대조했습니다. 새 메시지 5개, 기존 원문 수정 57개, 문맥 메타데이터 변경 217개를 확인했습니다.
- 레베카의 경고 대사 5개를 기존 동일 대사에 맞춰 추가하고, 바탕이 된 한국어판에서 관련 기존 번역 10개를 수정했습니다. 나머지 47개 원문 변경은 기존 한국어가 의미를 충족하여 유지했습니다. 문맥용 메타데이터 변경은 기존 한국어 런타임 필드를 유지했습니다.
- v2.4.34-native.6의 인물별 말투 통일 및 이전 번역·영상 자막 개선을 유지합니다.
- 이번 배포는 **번역 데이터 전용**입니다. sfall/HRP DLL 및 게임 실행 파일을 포함하거나 교체하지 않습니다.

## 다운로드 및 설치

1. 공식 RPU **2.4.35**가 설치된 게임 폴더와 세이브를 백업합니다.
2. [korean-classic-data.zip](https://github.com/munument1/Fallout2-RPU-KR/releases/download/v2.4.35-native.1/korean-classic-data.zip)을 게임 실행 폴더에 압축 해제합니다.
3. 한글 표시를 위해 [별도 한국어 텍스트 엔진](https://github.com/munument1/Fallout2-Korean-Text-Engine/releases/latest)을 해당 엔진의 안내에 따라 설치합니다. **RPU 2.4.35의 sfall 4.5.2 조합은 인게임 호환성을 확인하지 않았습니다.**
4. 기존 RPU 실행기로 게임을 시작합니다. 공식 RPU 업그레이드 및 기존 세이브 관련 제한은 [원본 안내](https://github.com/BGforgeNet/Fallout2_Restoration_Project/blob/v2.4.35/docs/update.md)를 참고하세요.

**주의:** 2.4.34 전용 HRP 수정 DLL을 2.4.35에 사용하지 마세요. 원본 HRP DLL이 바뀌었으므로 이전 글자 잘림 통합 패키지의 호환성을 보장하지 않습니다.

## 검증 범위

- 공식 태그 원문과 변경 경로 58개, 메시지 ID 11,880개를 대조했습니다. 누락 ID와 중복 ID 없이 CP949 인코딩 및 CRLF를 확인했습니다.
- 기존 자동 테스트 8개 및 영상 자막 254개 검사, 번역 ZIP 무결성 및 바이너리 미포함 검사를 통과했습니다.
- 실제 게임 실행, 공식 설치판과의 전체 런타임 호환, 새 sfall/HRP와 한글 표시·줄바꿈은 미검증입니다.

## 이전 버전

공식 RPU 2.4.34 사용자는 [v2.4.34-native.6](https://github.com/munument1/Fallout2-RPU-KR/releases/tag/v2.4.34-native.6)을 계속 사용하세요. 기존 2.4.34 전용 HRP 통합 ZIP과 릴리스는 유지됩니다.

[이번 릴리즈 노트](docs/RELEASE_NOTES_V2_4_35_NATIVE_1.md) · [이전 릴리즈 노트 (native.6)](docs/RELEASE_NOTES_V2_4_34_NATIVE_6.md) · [세부 검증 기록](docs/ISSUE_4_SUBTITLE_AND_CLIPPING_QA.md) · [이전 설치 안내](docs/LEGACY_INSTALLATION_KO.md)
