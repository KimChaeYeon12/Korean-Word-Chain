<div align="center">

# 끗마릳기

### C++ 한글 끝말잇기 게임

<img alt="C++17" src="https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square"> <img alt="SFML 3.0.2" src="https://img.shields.io/badge/SFML-3.0.2-578826?style=flat-square"> <img alt="Windows" src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square">

[**컴퓨터 대전과 두음법칙 · 1분 3초**](https://github.com/KimChaeYeon12/Korean-Word-Chain/releases/download/presentation/Korean-Word-Chain-ai.mp4) · [전체 영상 · 3분 12초](https://github.com/KimChaeYeon12/Korean-Word-Chain/releases/download/presentation/Korean-Word-Chain.mp4) · [발표 자료](https://github.com/KimChaeYeon12/Korean-Word-Chain/releases/download/presentation/Korean-Word-Chain.pptx) · [소스 코드](Korean-Word-Chain/src/)

</div>

## 프로젝트 개요

사용자와 컴퓨터가 번갈아 단어를 입력합니다. 게임을 시작할 때 난이도를 고르고 ‘우리말만’, ‘세 글자만’, ‘한방 단어 허용’ 규칙을 설정할 수 있습니다.

컴퓨터가 낼 단어를 고르는 부분을 맡았습니다. 같은 글자로 시작하는 단어라도 끝 글자에 따라 상대가 이어 갈 수 있는 단어 수가 달라집니다. 이 차이를 이용해 난이도별로 선택 기준을 정했습니다.

| 항목 | 내용 |
| --- | --- |
| 프로젝트명 | C++ 한글 끝말잇기 게임 |
| 개발 기간 | 2026.09.14 ~ 2026.09.17 |
| 개발 인원 | 6명 |
| 게임 규칙 | 두음법칙, 사용 단어 중복 제한, 단어 범위 설정 |
| 담당 업무 | 컴퓨터 대전 AI, 유효 단어 탐색, 난이도별 응답과 시작 단어 선택 |

## 개발 환경 / 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 개발 언어 | C++17 |
| 개발 환경 | Windows x64, Visual Studio 2022, MSVC v143 |
| 그래픽 및 입력 | SFML 3.0.2 |
| 단어 처리 | UTF-8, 시작 글자별 사전 인덱스 |
| 후보 관리 | C++ 표준 라이브러리의 vector, set, optional |

## 시연 영상

[![컴퓨터 대전과 두음법칙 · 1분 3초 미리보기](Korean-Word-Chain/docs/demo/preview.gif)](https://github.com/KimChaeYeon12/Korean-Word-Chain/releases/download/presentation/Korean-Word-Chain-ai.mp4)

전체 영상 00:36~01:39 구간에서는 규칙 설정과 컴퓨터 대전을 볼 수 있습니다. 02:15부터는 어려움 난이도에서 선택 규칙을 적용합니다.

## 주요 기능

| 구분 | 기능 |
| --- | --- |
| 단어 검증 | 사전 등재 여부, 시작 글자, 두음법칙, 사용 이력 확인 |
| 규칙 선택 | 우리말만 사용, 세 글자만 사용, 한방 단어 허용 여부 설정 |
| 컴퓨터 대전 | 난이도별 후보 평가와 시작 단어 선택 |
| 게임 진행 | 라운드 전환, 점수와 남은 기회 표시, 일시 정지 |
| 기록 관리 | 사용자 프로필과 난이도별 랭킹 조회 |

## 담당 기능

| 담당 영역 | 구현 내용 | 주요 코드 |
| --- | --- | --- |
| 후보 탐색 | 가능한 시작 글자별로 사전을 조회해 이미 쓴 단어와 중복 후보를 제외합니다. | [legalCandidatesWithCounts](Korean-Word-Chain/src/ComputerAI.cpp#L135) |
| 규칙 적용 | 현재 설정에서 쓸 수 있는 단어와 한방 단어 제한을 확인합니다. | [getLegalCandidates](Korean-Word-Chain/src/ComputerAI.cpp#L157) |
| 다음 답 계산 | 평가 중인 단어를 사용 이력에 임시로 넣고 다음 차례의 유효 후보 수를 계산합니다. | [countReplies](Korean-Word-Chain/src/ComputerAI.cpp#L163) |
| 난이도별 선택 | 단어의 친숙도, 길이, 이어 갈 수 있는 답의 수를 난이도에 맞게 평가합니다. | [chooseWord](Korean-Word-Chain/src/ComputerAI.cpp#L170) |
| 새 라운드 | 사전 버전과 게임 설정별로 시작 후보를 저장하고 남은 답이 있는지 재확인합니다. | [chooseOpening](Korean-Word-Chain/src/ComputerAI.cpp#L219) |

## 컴퓨터의 단어 선택 과정

```mermaid
flowchart TD
    A[직전 단어의 끝 글자] --> B[두음법칙을 반영한 시작 글자]
    B --> C[사전 조회 및 사용 단어 제외]
    C --> D{남은 유효 후보}
    D -->|없음| E[게임 진행 모듈에 응답 불가 전달]
    D -->|있음| F[난이도 기준으로 후보 평가]
    F --> G[한 단어 선택]
```

## 기능별 화면

<details open>
<summary><strong>1. 규칙에 맞는 후보 탐색</strong></summary>

규칙을 설정한 뒤 사전에 없는 단어를 입력했을 때의 화면입니다.

| 우리말만 사용 설정 | 어려움 난이도와 선택 규칙 |
| :---: | :---: |
| ![우리말만 사용 설정](Korean-Word-Chain/docs/demo/option.jpg) | ![어려움 난이도와 선택 규칙](Korean-Word-Chain/docs/demo/hard.jpg) |

| 세 가지 규칙을 적용한 게임 시작 | 미등록 단어 입력 안내 |
| :---: | :---: |
| ![세 가지 규칙을 적용한 게임 시작](Korean-Word-Chain/docs/demo/rules.jpg) | ![미등록 단어 입력 안내](Korean-Word-Chain/docs/demo/limit.jpg) |

</details>

<details>
<summary><strong>2. 컴퓨터의 응답과 두음법칙</strong></summary>

사용자와 컴퓨터가 차례를 주고받는 화면과 두음법칙 적용 예시입니다.

| 쉬움 난이도의 단어 대결 | 두음법칙이 적용된 대결 |
| :---: | :---: |
| ![쉬움 난이도의 단어 대결](Korean-Word-Chain/docs/demo/answer.jpg) | ![두음법칙이 적용된 대결](Korean-Word-Chain/docs/demo/initial.jpg) |

| 사용자와 컴퓨터의 교대 진행 | 차례와 다음 시작 글자 안내 |
| :---: | :---: |
| ![사용자와 컴퓨터의 교대 진행](Korean-Word-Chain/docs/demo/counter.jpg) | ![차례와 다음 시작 글자 안내](Korean-Word-Chain/src/docs/screenshots/redesign/02_word_chain.png) |

</details>

<details>
<summary><strong>3. 새 라운드의 시작 단어</strong></summary>

라운드가 바뀌어도 이전에 쓴 단어는 다시 쓸 수 없습니다.

| 컴퓨터가 답하지 못해 새 라운드 시작 | 이전 라운드에서 쓴 단어의 재사용 제한 |
| :---: | :---: |
| ![컴퓨터가 답하지 못해 새 라운드 시작](Korean-Word-Chain/docs/demo/round.jpg) | ![이전 라운드에서 쓴 단어의 재사용 제한](Korean-Word-Chain/docs/demo/restart.jpg) |

</details>

## 프로젝트 구조

아래 경로는 [`Korean-Word-Chain/`](Korean-Word-Chain/) 폴더를 기준으로 합니다.

| 경로 | 설명 |
| --- | --- |
| [`src/prototype.sln`](Korean-Word-Chain/src/prototype.sln) | 게임 솔루션 |
| [`src/ComputerAI.h`](Korean-Word-Chain/src/ComputerAI.h) | 컴퓨터 대전 인터페이스와 시작 단어 후보 저장 |
| [`src/ComputerAI.cpp`](Korean-Word-Chain/src/ComputerAI.cpp) | 후보 탐색, 난이도별 평가, 시작 단어 선택 |
| [`src/RuleChecker.cpp`](Korean-Word-Chain/src/RuleChecker.cpp) | 두음법칙과 단어 사용 규칙 판정 |
| [`src/Dictionary.cpp`](Korean-Word-Chain/src/Dictionary.cpp) | 사전 로딩과 시작 글자별 검색 |
| [`src/GameManager.cpp`](Korean-Word-Chain/src/GameManager.cpp) | 차례 및 라운드 진행, 점수 처리 |
| [`src/SfmlApplication.cpp`](Korean-Word-Chain/src/SfmlApplication.cpp) | 게임 화면과 입력 처리 |
| [`src/data/`](Korean-Word-Chain/src/data/) | 단어 사전과 게임 리소스 |
| [`src/third_party/SFML-3.0.2/`](Korean-Word-Chain/src/third_party/SFML-3.0.2/) | SFML 라이브러리 |
| [`docs/demo/`](Korean-Word-Chain/docs/demo/) | 기능별 화면과 시연 영상 미리보기 |

## 주요 코드 구성

### 직전 단어에 이어 답하기

[legalCandidatesWithCounts](Korean-Word-Chain/src/ComputerAI.cpp#L135)는 두음법칙을 적용해 가능한 첫 글자를 구합니다. 각 글자로 사전을 검색하고 이미 쓴 단어와 중복 후보를 뺍니다. 한방 단어를 금지한 경우에는 다음 사람이 이을 수 있는 답이 남는지도 확인합니다.

[chooseWord](Korean-Word-Chain/src/ComputerAI.cpp#L170)는 후보가 없으면 `std::nullopt`를 반환합니다. 이후 점수 계산과 라운드 전환은 [GameManager](Korean-Word-Chain/src/GameManager.cpp)에서 처리합니다.

### 난이도별 단어 선택

| 난이도 | 선택 기준 |
| --- | --- |
| 쉬움 | 우리말 목록에 있는 단어와 짧은 단어에 가산점을 주고, 상대가 이어 갈 수 있는 답의 수를 최대 2,000개까지 점수에 반영합니다. |
| 보통 | 우리말 목록에서 네 글자 이하인 후보를 무작위로 고릅니다. 조건에 맞는 단어가 없으면 전체 유효 후보에서 고릅니다. |
| 어려움 | 상대가 이어 갈 수 있는 답이 가장 적은 단어를 고릅니다. |

길이가 같고 둘 다 우리말 목록에 있는 후보 두 개만 남았다고 가정합니다. 한쪽은 다음 답이 12개, 다른 쪽은 2개라면 쉬움에서는 12개인 쪽을, 어려움에서는 2개인 쪽을 선택합니다.

### 새 라운드의 첫 단어

[chooseOpening](Korean-Word-Chain/src/ComputerAI.cpp#L219)은 사전 버전과 난이도, 선택 규칙을 기준으로 첫 단어 후보를 저장합니다. 같은 설정으로 다음 라운드를 시작하면 기존 목록에서 이미 쓴 단어를 제외합니다. 남은 후보가 없으면 전체 목록을 다시 평가합니다.

## 라이선스

게임 화면을 그리거나 사용자 입력을 처리할 때 SFML 3.0.2를 사용했습니다.

SFML 라이선스 원문은 [license.md](Korean-Word-Chain/src/third_party/SFML-3.0.2/license.md)에서 확인할 수 있습니다.
