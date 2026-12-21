# 🎮 끗마릳기 — C++ 끝말잇기 게임

![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat&logo=cplusplus&logoColor=white) ![SFML 3.0.2](https://img.shields.io/badge/SFML-3.0.2-578826?style=flat&logo=sfml&logoColor=white) ![Windows](https://img.shields.io/badge/Platform-Windows-0078D4?style=flat)

컴퓨터와 단어를 번갈아 잇는 한글 끝말잇기 게임입니다. 난이도와 사용 가능한 단어의 범위를 조합해 대전할 수 있습니다.

> 팀에서 **컴퓨터 상대의 단어 탐색과 난이도별 선택 전략**을 구현했습니다. 담당 코드는 [ComputerAI.cpp](src/ComputerAI.cpp)와 [ComputerAI.h](src/ComputerAI.h)입니다.

## 📌 프로젝트 개요

같은 글자로 시작하는 단어라도 끝 글자에 따라 다음 사람이 이어 갈 수 있는 답의 수가 달라집니다. 컴퓨터가 이 차이를 이용해 쉬움에서는 사용자의 선택 폭을 넓히고 어려움에서는 좁히도록 설계했습니다.

| 개발 기간 | 참여 형태 | 담당 범위 |
| --- | --- | --- |
| 2026.09.14 – 2026.09.17 | 6인 팀 프로젝트 | 컴퓨터 대전 AI |

## 🎥 시연

[**컴퓨터 대전과 두음법칙 · 1분 3초**](https://github.com/KimChaeYeon12/Korean-Word-Chain/releases/download/presentation/Korean-Word-Chain-ai.mp4)　·　[전체 영상 · 3분 12초](https://github.com/KimChaeYeon12/Korean-Word-Chain/releases/download/presentation/Korean-Word-Chain.mp4)　·　[발표 자료](https://github.com/KimChaeYeon12/Korean-Word-Chain/releases/download/presentation/Korean-Word-Chain.pptx)　·　[소스 코드](src/)

[![컴퓨터 대전과 두음법칙 · 1분 3초 미리보기](docs/demo/preview.gif)](https://github.com/KimChaeYeon12/Korean-Word-Chain/releases/download/presentation/Korean-Word-Chain-ai.mp4)

전체 영상 00:36~01:39 구간에서는 규칙 설정과 컴퓨터 대전을 볼 수 있습니다. 02:15부터는 어려움 난이도에서 선택 규칙을 적용합니다.

## ⚙️ 주요 기능 — 전체 프로젝트

| 구분 | 기능 |
| --- | --- |
| 단어 검증 | 사전 등재 여부, 시작 글자, 두음법칙, 사용 이력 확인 |
| 규칙 선택 | 우리말만 사용, 세 글자만 사용, 한방 단어 허용 여부 설정 |
| 컴퓨터 대전 | 난이도별 후보 평가와 시작 단어 선택 |
| 게임 진행 | 라운드 전환, 점수와 남은 기회 표시, 일시 정지 |
| 기록 관리 | 사용자 프로필과 난이도별 랭킹 조회 |

## 👩‍💻 담당 역할 — 컴퓨터 대전 AI

| 담당 영역 | 구현 내용 | 주요 코드 |
| --- | --- | --- |
| 후보 탐색 | 가능한 시작 글자별로 사전을 조회해 이미 쓴 단어와 중복 후보를 제외합니다. | [legalCandidatesWithCounts](src/ComputerAI.cpp#L135) |
| 규칙 적용 | 현재 설정에서 쓸 수 있는 단어와 한방 단어 제한을 확인합니다. | [getLegalCandidates](src/ComputerAI.cpp#L157) |
| 다음 답 계산 | 평가 중인 단어를 사용 이력에 임시로 넣고 다음 차례의 유효 후보 수를 계산합니다. | [countReplies](src/ComputerAI.cpp#L163) |
| 난이도별 선택 | 단어의 친숙도, 길이, 이어 갈 수 있는 답의 수를 난이도에 맞게 평가합니다. | [chooseWord](src/ComputerAI.cpp#L170) |
| 새 라운드 | 사전 버전과 게임 설정별로 시작 후보를 저장하고 남은 답이 있는지 재확인합니다. | [chooseOpening](src/ComputerAI.cpp#L219) |

## 🔄 컴퓨터의 단어 선택 흐름

```mermaid
flowchart TD
    A[직전 단어의 끝 글자] --> B[두음법칙을 반영한 시작 글자]
    B --> C[사전 조회 및 사용 단어 제외]
    C --> D{남은 유효 후보}
    D -->|없음| E[게임 진행 모듈에 응답 불가 전달]
    D -->|있음| F[난이도 기준으로 후보 평가]
    F --> G[한 단어 선택]
```

## 🎯 난이도별 선택 기준

| 난이도 | 컴퓨터의 선택 기준 |
| --- | --- |
| 쉬움 | 길이가 짧고 상대가 이어 갈 수 있는 답이 많은 단어를 우선합니다. |
| 보통 | 익숙한 네 글자 이하 단어에서 무작위로 고르고 해당 후보가 없으면 모든 유효 후보에서 고릅니다. |
| 어려움 | 상대가 이어 갈 수 있는 답이 적은 단어를 우선합니다. |

두 후보의 길이와 친숙도가 같고 다음 답이 각각 12개와 2개라면 쉬움에서는 답이 12개인 단어를, 어려움에서는 2개인 단어를 선택합니다.

## 💡 핵심 구현

### 다른 모듈과의 연결

[RuleChecker](src/RuleChecker.cpp)가 허용하는 시작 글자를 구하고 [Dictionary](src/Dictionary.cpp)에서 글자별 후보를 조회합니다. `chooseWord`의 반환값은 `optional<string>`입니다. 후보가 없으면 `nullopt`를 반환하고 이후 점수 처리와 라운드 전환은 [GameManager](src/GameManager.cpp)가 맡습니다.

## 🖥️ 기능별 화면

<details open>
<summary><strong>1. 규칙에 맞는 후보 탐색</strong></summary>

컴퓨터의 단어 선택 로직을 담당했습니다. 직전 단어의 끝 글자와 두음법칙으로 가능한 시작 글자를 구하고 사전 인덱스에서 후보를 찾습니다. 사용한 단어를 빼고 한방 단어 허용 여부, 우리말만, 세 글자만 설정을 반영합니다.

| 우리말만 사용 설정 | 어려움 난이도와 선택 규칙 |
| :---: | :---: |
| ![우리말만 사용 설정](docs/demo/option.jpg) | ![어려움 난이도와 선택 규칙](docs/demo/hard.jpg) |

| 세 가지 규칙을 적용한 게임 시작 | 미등록 단어 입력 안내 |
| :---: | :---: |
| ![세 가지 규칙을 적용한 게임 시작](docs/demo/rules.jpg) | ![미등록 단어 입력 안내](docs/demo/limit.jpg) |

</details>

<details>
<summary><strong>2. 컴퓨터의 응답과 두음법칙</strong></summary>

후보마다 상대방이 이어 말할 수 있는 답의 수를 계산합니다. 같은 점수를 받은 단어가 여럿이면 그중 하나를 무작위로 고릅니다. 오른쪽은 발표 영상에서 두음법칙 적용을 설명하는 장면입니다.

| 쉬움 난이도의 단어 대결 | 두음법칙이 적용된 대결 |
| :---: | :---: |
| ![쉬움 난이도의 단어 대결](docs/demo/answer.jpg) | ![두음법칙이 적용된 대결](docs/demo/initial.jpg) |

| 사용자와 컴퓨터의 교대 진행 | 차례와 다음 시작 글자 안내 |
| :---: | :---: |
| ![사용자와 컴퓨터의 교대 진행](docs/demo/counter.jpg) | ![차례와 다음 시작 글자 안내](src/docs/screenshots/redesign/02_word_chain.png) |

</details>

<details>
<summary><strong>3. 새 라운드의 시작 단어</strong></summary>

사전 버전과 적용 규칙, 난이도별로 시작 후보를 저장해 다시 사용합니다. 이전에 쓴 단어는 제외하고 다음 답이 남아 있는지 검사합니다. 우선 후보가 소진되면 전체 후보를 다시 평가합니다.

| 컴퓨터가 답하지 못해 새 라운드 시작 | 이전 라운드에서 쓴 단어의 재사용 제한 |
| :---: | :---: |
| ![컴퓨터가 답하지 못해 새 라운드 시작](docs/demo/round.jpg) | ![이전 라운드에서 쓴 단어의 재사용 제한](docs/demo/restart.jpg) |

</details>

## 🛠️ 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 게임 로직 | C++17 · STL 컨테이너 · 난수 생성기 |
| 그래픽과 입력 | SFML 3.0.2 · Windows |
| 빌드 환경 | Visual Studio 2022 · MSVC v143 · x64 |

## 📁 저장소 구조

```text
Korean-Word-Chain/
├── src/
│   ├── prototype.sln
│   ├── ComputerAI.cpp / .h    컴퓨터의 단어 선택
│   ├── RuleChecker.cpp        규칙 검사
│   ├── Dictionary.cpp         사전 인덱스
│   ├── GameManager.cpp        게임 진행과 점수
│   ├── data/                  사전과 게임 리소스
│   └── third_party/           SFML 라이브러리
├── docs/demo/                  기능별 이미지와 시연 미리보기
└── README.md
```

## 🔧 빌드 및 실행

Visual Studio 2022에서 C++ 데스크톱 개발 도구와 v143 도구 집합을 설치하고 [prototype.sln](src/prototype.sln)을 x64로 빌드합니다. [SFML 3.0.2](src/third_party/SFML-3.0.2/license.md)와 [사전 데이터](src/data/README.md)는 프로젝트에 포함되어 있습니다.

게임에서 ‘세 글자만’을 켜고 컴퓨터가 고르는 단어를 확인해 보세요. 한방 단어 허용 여부를 바꿔 같은 규칙에서 이어 갈 수 있는 단어가 어떻게 달라지는지도 살펴볼 수 있습니다.

[팀 프로젝트 실행 안내](src/README.md)
