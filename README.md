# of the Devil 한글 패치 v1.0.3

**번역 : 컬리비(curlyB)**

[of the Devil](https://store.steampowered.com/app/2739630/of_the_Devil/) Steam Windows판 **Build 27716096** 기준입니다.  
Steam Deck에서는 SteamOS에서 Proton으로 실행하는 Windows판에 적용합니다.

게임 폴더에 파일을 덮어쓰면 영어 문구가 한국어로 표시됩니다. 별도 설치 프로그램이나 언어 설정은 필요 없습니다.

## 패치 파일

[Windows용 한글 패치 다운로드](https://github.com/CurlyR/OfTheDevil_Korean/releases/download/v1.0.3/OfTheDevil_Korean_v1.0.3.zip)

[Steam Deck용 한글 패치 다운로드](https://github.com/CurlyR/OfTheDevil_Korean/releases/download/v1.0.3/OfTheDevil_Korean_v1.0.3_SteamDeck.zip)

사용 환경에 맞는 ZIP 하나만 받으세요.

| 사용 환경 | 파일명 |
| --- | --- |
| Windows PC / Windows를 설치한 Steam Deck | `OfTheDevil_Korean_v1.0.3.zip` |
| Steam Deck 기본 SteamOS | `OfTheDevil_Korean_v1.0.3_SteamDeck.zip` |

## v1.0.3 변경 사항

- 스테이와 레이즈, 추궁 등 선택지의 상세 설명 129개를 번역했습니다. 원래의 글자 표시 효과와 분기 순서를 유지했습니다.
- 재판 질문, 장면명, 인물 표시, 입력 안내 등 420곳의 문구를 추가로 번역했습니다.
- ‘내기할래요?’, ‘승부 포기’, 여신의 리본, 블랙잭, 일부 증거품과 안내 화면에 한글을 넣었습니다.
- v1.0.2에서 조정한 대사창 본문 크기 48을 유지했습니다.

같은 빌드에서 이전 패치를 사용했다면 그대로 덮어쓰세요. 처음 설치할 때 보관한 원본 백업은 유지해 주세요.

## 한글화 내용

- 에피소드 0~3의 대사, 선택지, 조사와 재판 안내, 보너스 시나리오
- 메뉴와 설정, 조작 안내, 인물 소개, 증거품 설명, 기사, 용어집
- 한글 글꼴 적용 및 버튼과 조작 안내의 글자 크기 조정

에피소드 1~3을 플레이하려면 해당 DLC를 보유해야 합니다. 일부 배경 간판과 삽화 속 영문, 로고, 실행 중 생성되는 설정값과 빈 저장 슬롯 문구는 원문으로 표시될 수 있습니다.

## 설치 전 공통 안내

- 게임을 완전히 종료하세요. Steam Deck에서는 **Steam 메뉴 → 전원 → 데스크톱으로 전환**을 선택하세요.
- Steam 라이브러리에서 **of the Devil → 톱니바퀴 → 관리 → 로컬 파일 보기**로 설치 폴더를 엽니다.
- 설치 폴더에서 두 단계 위로 올라가 `steamapps` 폴더의 `appmanifest_2739630.acf`를 텍스트 편집기로 엽니다. **`"buildid"` 옆 숫자가 27716096일 때만 적용하세요.**
- 처음 적용한다면 원본 `of the Devil_Data` 폴더를 게임 설치 폴더 밖에 백업해 두세요. 자동 백업과 호환성 검사 기능은 없습니다.

**기존 `of the Devil_Data` 폴더를 지우지 마세요.** 패치에는 변경된 파일만 들어 있습니다. 폴더 안에 같은 이름의 폴더가 하나 더 생기면 적용되지 않습니다.

## Windows 설치 방법

1. Windows용 ZIP을 별도 폴더에 압축 해제합니다.
2. 압축을 푼 `of the Devil_Data` 폴더를 `of the Devil.exe`가 있는 게임 설치 폴더에 복사합니다.
3. 이름이 같은 파일은 **모두 덮어쓰기** 한 뒤 Steam에서 게임을 실행합니다.

## Steam Deck 설치 방법 — SteamOS

1. 데스크톱 모드에서 Steam Deck용 ZIP을 별도 폴더에 압축 해제합니다.
2. 파일 관리자(Dolphin)에서 압축을 푼 `of the Devil_Data` 폴더를 `of the Devil.exe`가 있는 게임 설치 폴더에 복사합니다. 폴더 이름의 대소문자를 그대로 유지하세요.
3. 같은 이름의 폴더는 **병합**하고 중복된 파일은 **모두 덮어쓰기** 합니다.
4. 게임 모드로 돌아가 Steam에서 게임을 실행합니다.

Steam Deck용은 파일 경로와 덮어쓰기, 복원을 확인했습니다. Steam Deck 실기에서의 실행은 확인하지 못했습니다.

## 복원

게임을 종료한 뒤 같은 빌드의 원본 백업을 다시 덮어쓰세요. 백업이 없거나 게임이 업데이트됐다면 Steam에서 **속성 → 설치된 파일 → 게임 파일 무결성 검사**를 실행하세요. Steam에서 제공하는 현재 버전으로 복구되며 다른 모드가 바꾼 파일도 원본으로 돌아갈 수 있습니다.

패치에는 세이브나 사용자 설정 파일이 들어 있지 않습니다.

## 글꼴 및 라이선스

도현체와 Sixtyfour를 바탕으로 만든 OTD KO Display, 프리텐다드와 Liberation Sans를 바탕으로 만든 OTD KO Fallback을 사용합니다. 일부 연출에는 검은고딕을 사용했습니다. 저작권 고지와 SIL Open Font License 1.1 전문은 각 ZIP의 `LICENSES` 폴더에 있습니다.

게임과 원작 자산의 권리는 원저작자에게 있습니다.
