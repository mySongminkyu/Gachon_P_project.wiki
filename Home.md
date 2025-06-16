# AI 기반 수어 번역 시스템 (AI-based Sign Language Translation System)

## 1. 프로젝트 개요 (Project Overview)
본 프로젝트는 컴퓨터 비전과 자연어 처리 기술을 활용하여 사용자의 수어 동작을 실시간으로 인식하고, 이를 자연스러운 한국어 문장으로 번역하는 시스템입니다. 사용자가 웹캠 앞에서 수어 동작을 하면, 시스템은 이를 단어 단위로 인식하고, 인식된 단어들을 문법적으로 올바르고 자연스러운 문장으로 교정하여 최종 결과물을 제공합니다.

이 시스템은 크게 두 가지 핵심 모듈로 구성됩니다.

Part 1: 수어 단어 인식 (Sign Language Word Recognition)

MediaPipe를 사용하여 웹캠 영상에서 사용자의 손과 상체 주요 키포인트(관절)를 실시간으로 추출합니다.
추출된 키포인트 시퀀스 데이터를 CNN + BiLSTM + Attention 기반의 딥러닝 모델에 입력하여 사용자가 어떤 수어 '단어'를 하고 있는지 예측합니다.
Part 2: 수어 문장 교정 및 생성 (Sign Language Sentence Correction & Generation)

수어 단어 인식 모델로부터 생성된 단어 시퀀스(예: "나", "내일", "학교", "가다")는 한국어의 일상적인 문법과 다를 수 있습니다.
이 단어 시퀀스를 Ko-T5 모델 기반의 문장 교정 모델에 입력하여, "저는 내일 학교에 갑니다."와 같이 자연스러운 한국어 문장으로 변환합니다.


## 2. 시스템 아키텍처 (System Architecture)
[웹캠 입력] -> [MediaPipe 키포인트 추출] -> [수어 단어 인식 모델 (CNN+BiLSTM+Attn)] -> [단어 시퀀스] -> [문장 교정 모델 (T5)] -> [최종 자연어 문장]

3. 설치 및 환경 설정 (Installation & Setup)
가. 사전 요구사항 (Prerequisites)

Python 3.8 이상
Git
(선택) CUDA 11.x 및 cuDNN (GPU 사용 시)
나. 설치 과정 (Installation Steps)

프로젝트 저장소 복제 (Clone Repository)

`git clone https://github.com/your-username/your-repository-name.git
cd your-repository-name`

 필요 라이브러리 설치 (Install Dependencies)

프로젝트에 필요한 모든 라이브러리는 requirements.txt 파일에 명시되어 있습니다.

`pip install -r requirements.txt`

## 3. 사전 학습된 모델 다운로드 (Download Pre-trained Models)

본 프로젝트를 실행하기 위해서는 학습된 모델 파일이 필요합니다.

수어 단어 인식 모델: CNN_LSTM_Attention.pth
문장 교정 모델: pko-t5-small-corrector 디렉토리
이 파일들을 다운로드하여 아래와 같이 프로젝트 내 models 디렉토리에 위치시킵니다.

`
├── models/
│   ├── sign_model/
│   │   └── CNN_LSTM_Attention.pth  <-- 단어 인식 모델
│   └── text_corrector/
│       ├── config.json             <-- 문장 설계 모델
│       ├── pytorch_model.bin
│       └── ... (기타 T5 모델 파일)
├── src/
│   └── ... (소스 코드)
└── main.py
`

## 4. API 및 사용법 (API & Usage)
가. 수어 번역 실행 (Inference)

프로젝트의 핵심 기능인 실시간 수어 번역을 실행하는 방법입니다. inference.py (또는 main.py) 파일을 실행하면 웹캠이 켜지고 번역을 시작합니다.

`python inference.py
`

사용 방법:

프로그램을 실행하면 웹캠 화면이 나타나며 "스페이스바를 누르면 수어 추론을 시작합니다." 라는 메시지가 콘솔에 출력됩니다.
번역을 시작하려면 스페이스바를 누릅니다. 콘솔에 " 수어 번역 시작" 메시지가 나타납니다.
정해진 프레임(기본값: 125) 동안 수어 동작을 수행합니다. 화면 좌측 상단에 Collecting: 1/125, 2/125, ... 와 같이 수집 현황이 표시됩니다.
키포인트 수집이 완료되면 모델이 "추론 중..." 메시지와 함께 단어를 예측합니다. 상위 3개의 예측 결과와 확률이 콘솔에 출력됩니다.
인식된 단어들은 자동으로 누적되며, 'q' 키를 누르면 누적된 단어들을 기반으로 최종 문장 교정을 수행합니다.
프로그램을 완전히 종료하려면 웹캠 창에서 ESC 키를 누릅니다.

