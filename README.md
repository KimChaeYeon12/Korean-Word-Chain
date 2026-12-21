# 끗마릳기 | C++ 끝말잇기 게임

두음법칙과 사용자 설정을 반영해 컴퓨터와 대결하는 한글 끝말잇기 게임입니다.

- **개발 기간** 2026.09.14 ~ 2026.09.17
- **참여 형태** 6인 팀 프로젝트
- **사용 기술** C++17 · SFML 3.0.2 · Visual Studio

**담당 역할**　컴퓨터가 게임 규칙에 맞는 단어를 찾고 난이도에 따라 다음 단어와 새 라운드의 제시어를 고르는 로직을 구현했습니다.

[**컴퓨터 대전과 두음법칙 · 1분 3초**](https://github.com/KimChaeYeon12/Korean-Word-Chain/releases/download/presentation/Korean-Word-Chain-ai.mp4)　·　[전체 영상 · 3분 12초](https://github.com/KimChaeYeon12/Korean-Word-Chain/releases/download/presentation/Korean-Word-Chain.mp4)　·　[발표 자료](https://github.com/KimChaeYeon12/Korean-Word-Chain/releases/download/presentation/Korean-Word-Chain.pptx)　·　[소스 코드](src/)

[![컴퓨터 대전과 두음법칙 · 1분 3초 미리보기](docs/demo/preview.gif)](https://github.com/KimChaeYeon12/Korean-Word-Chain/releases/download/presentation/Korean-Word-Chain-ai.mp4)

전체 영상 00:36~01:39는 규칙 설정과 컴퓨터 대전, 02:15부터는 어려움 난이도와 선택 규칙을 보여 줍니다.

## 기능별 화면

### 1. 규칙에 맞는 후보 탐색

컴퓨터의 단어 선택 로직을 담당했습니다. 직전 단어의 끝 글자와 두음법칙으로 가능한 시작 글자를 구하고 사전 인덱스에서 후보를 찾습니다. 사용한 단어를 빼고 한방 단어 허용 여부, 우리말만, 세 글자만 설정을 반영합니다.

| 우리말만 사용 설정 | 어려움 난이도와 선택 규칙 |
| :---: | :---: |
| ![우리말만 사용 설정](docs/demo/option.jpg) | ![어려움 난이도와 선택 규칙](docs/demo/hard.jpg) |

| 세 가지 규칙을 적용한 게임 시작 | 미등록 단어 입력 안내 |
| :---: | :---: |
| ![세 가지 규칙을 적용한 게임 시작](docs/demo/rules.jpg) | ![미등록 단어 입력 안내](docs/demo/limit.jpg) |

### 2. 컴퓨터의 응답과 두음법칙

후보마다 상대방이 이어 말할 수 있는 답의 수를 계산합니다. 같은 점수를 받은 단어가 여럿이면 그중 하나를 무작위로 고릅니다. 오른쪽은 발표 영상에서 두음법칙 적용을 설명하는 장면입니다.

| 쉬움 난이도의 단어 대결 | 두음법칙이 적용된 대결 |
| :---: | :---: |
| ![쉬움 난이도의 단어 대결](docs/demo/answer.jpg) | ![두음법칙이 적용된 대결](docs/demo/initial.jpg) |

| 사용자와 컴퓨터의 교대 진행 | 차례와 다음 시작 글자 안내 |
| :---: | :---: |
| ![사용자와 컴퓨터의 교대 진행](docs/demo/counter.jpg) | ![차례와 다음 시작 글자 안내](src/docs/screenshots/redesign/02_word_chain.png) |

### 3. 새 라운드의 시작 단어

사전 버전과 적용 규칙, 난이도별로 시작 후보를 저장해 다시 사용합니다. 이전에 쓴 단어는 제외하고 다음 답이 남아 있는지 검사합니다. 우선 후보가 소진되면 전체 후보를 다시 평가합니다.

| 컴퓨터가 답하지 못해 새 라운드 시작 | 이전 라운드에서 쓴 단어의 재사용 제한 |
| :---: | :---: |
| ![컴퓨터가 답하지 못해 새 라운드 시작](docs/demo/round.jpg) | ![이전 라운드에서 쓴 단어의 재사용 제한](docs/demo/restart.jpg) |

## 난이도별 선택 기준

| 난이도 | 컴퓨터의 선택 기준 |
| --- | --- |
| 쉬움 | 길이가 짧고 상대가 이어 갈 수 있는 답이 많은 단어를 우선합니다. |
| 보통 | 익숙한 네 글자 이하 단어에서 무작위로 고르고 해당 후보가 없으면 모든 유효 후보에서 고릅니다. |
| 어려움 | 상대가 이어 갈 수 있는 답이 적은 단어를 우선합니다. |

두 후보의 길이와 친숙도가 같고 다음 답이 각각 12개와 2개라면 쉬움에서는 답이 12개인 단어를, 어려움에서는 2개인 단어를 선택합니다.

## 코드 살펴보기

[ComputerAI.cpp](src/ComputerAI.cpp)에서 단어 탐색과 선택 과정을 확인할 수 있습니다.

| 함수 | 역할 |
| --- | --- |
| `getLegalCandidates` | 직전 단어와 현재 게임 규칙에 맞는 후보를 찾습니다. |
| `chooseWord` | 후보별 점수나 가능한 답의 수를 비교합니다. 동점이면 무작위로 선택합니다. |
| `chooseOpening` | 새 라운드를 시작할 수 있는 단어를 고릅니다. |

## 실행과 확인

Visual Studio 2022에서 C++ 데스크톱 개발 도구와 v143 도구 집합을 설치하고 [prototype.sln](src/prototype.sln)을 x64로 빌드합니다. [SFML 3.0.2](src/third_party/SFML-3.0.2/license.md)와 [사전 데이터](src/data/README.md)는 프로젝트에 포함되어 있습니다.

게임에서 ‘세 글자만’을 켜고 컴퓨터가 고르는 단어를 확인해 보세요. 한방 단어 허용 여부를 바꿔 같은 규칙에서 이어 갈 수 있는 단어가 어떻게 달라지는지도 살펴볼 수 있습니다.

[팀 프로젝트 실행 안내](src/README.md)
