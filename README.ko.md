# SUD — 뇌 데이터 기반 Capstone

[English (default)](README.md) | **한국어**

연구 계획 v0.2 · 2026-12-21 · 기획 단계: 데이터 다운로드, 모델 학습, 실험 결과는 아직 없다.

## 연구 질문

**데이터 분할, 신호 표현, 채널 선택에 따라 알코올 관련 EEG 모델의 새로운 사람에 대한 성능과 안정성이 어떻게 달라지는가?**

가제: *정확도 너머 — 알코올 관련 EEG 분류 모델의 일반화 검증*.

공개 데이터로 재현 가능한 연구를 수행하고 해석 가능한 ML과 소형 DL 하나를 비교한 뒤 영한 research explorer로 결과를 설명한다. 교육자료는 연구의 산출물로 연결한다.

## 데이터 후보

| 우선순위 | 자료 | 적합성 | 확정 전 조건 |
| --- | --- | --- | --- |
| 시작 | [UCI EEG Database](https://archive.ics.uci.edu/dataset/121/eeg+database) | 알코올 관련 EEG; 122명, 64전극, 256 Hz; CC BY 4.0 | 유효 인원·과제·오류 trial 확인. 제공된 large-set train/test는 참여자를 공유함 |
| 확장 | [OpenNeuro ds005907](https://openneuro.org/datasets/ds005907), [원본 README](https://github.com/OpenNeuroDatasets/ds005907) | 지역사회 참여자 53명; 알코올·음료 단서와 three-armed-bandit 과제 | event dictionary·음주 변수·집단 정의·이용조건·파일 확인. 위험 음주는 임상 SUD 진단과 다름 |
| 고난도 대안 | [SUDMEX CONN / ds003346](https://openneuro.org/datasets/ds003346), [논문](https://www.nature.com/articles/s41597-022-01251-3), [저자 리포](https://github.com/neuropsytox/SUDMEX_CONN) | 논문 기준 CUD 74명·대조군 64명; 구조·확산·휴지기 MRI와 임상·인지 자료 | 전처리 부담이 큼. 릴리스·QC 제외·교란변수·데이터 라이선스를 확인하고 코드 라이선스와 구별 |

### Kaggle 경로

- [EEG-Alcohol](https://www.kaggle.com/datasets/nnair25/Alcoholics)
- [CSV 버전](https://www.kaggle.com/datasets/yahamid/eeg-alcohol-normal-combined)
- [Spectrogram 이미지](https://www.kaggle.com/datasets/sayeemmohammed/eeg-spectrogram-images)

페이지 존재는 확인했지만 파일 목록·라이선스·참여자 매핑은 이번 검토에서 확인하지 못했다. 원본 UCI를 우선한다. 변환본은 subject ID와 전처리 이력이 보존될 때만 검토한다. 같은 코호트의 재포장본끼리는 외부 검증이 되지 않는다.

### Roboflow 판단

확인한 [Drug Addiction 프로젝트](https://universe.roboflow.com/new-srfiv/drug-addiction)는 이미지 80장과 얼굴 특징 라벨이며 뇌 신호나 확립된 SUD 결과 라벨이 아니다. 이번 연구에서 제외한다. 이번 검색에서 적합한 Roboflow 뇌·SUD 자료는 검증하지 못했다.

## 첫 실험

UCI 하나와 과제 조건 하나로 시작한다. subject ID는 분할에만 사용하고 라벨이 드러나는 파일명·ID는 모델 입력에서 제거한다.

1. subject·trial·조건·라벨·품질·제외 이유를 담은 버전별 manifest를 만든다. 사람 수와 trial·window 수를 구별한다.
2. epoch 길이·자극 시점을 확인한 뒤 소수의 band-power·ERP 특징을 사전 선정한다. 1초 신호의 주파수 해상도 한계를 고려한다.
3. 다수 클래스 기준선과 표준화 logistic regression을 grouped validation으로 재현한다.
4. 소형 1D CNN 또는 EEG용 구조 하나를 비교한다. Spectrogram CNN은 subject 추적과 시간·주파수 설정 검증 뒤 선택한다.
5. 사람 분할과 trial 분할, 전체와 사전 지정 축소 채널, ML과 DL을 비교한다. 결과를 미리 단정하지 않는다.

## 평가 원칙

튜닝 전에 사람 단위 최종 test를 고정한다. train 내부에서 grouped validation을 사용하고 같은 사람의 trial·window·증강본은 함께 둔다. 표준화·특징 선택·재표집·학습 전처리는 train fold에만 fit한다.

balanced accuracy, macro-F1, 정의 가능한 ROC-AUC, confusion matrix, sensitivity·specificity, 제외 내역과 집단별 인원을 보고한다. trial 예측의 사람별 집계 규칙을 미리 정하고 사람 단위 지표를 낸다. 불확실성은 사람을 재표집해 추정한다. 모델 간 대상과 튜닝 예산을 맞춘다.

trial 무작위 분할은 동일 코호트 내부 비교다. 메타데이터가 허용하면 인구학적 특성·과제·품질의 교란을 점검한다. 사례·대조군 라벨만으로 원인·미래 중독·재발·청소년 적용성을 입증하지 않는다.

## 24주 제안

| 주차 | 작업 | 산출물 |
| --- | --- | --- |
| 1–2 | 소량 파일, 파싱, 이용조건·출처 점검 | Data card와 실행 가능한 질문 |
| 3–5 | QC·EDA·제외 기준·사람 분할 고정 | Manifest와 전처리 명세 |
| 6–9 | ML 기준 실험 재현 | Notebook·지표·오류 분석 |
| 10–13 | 소형 DL 하나와 계획된 비교 | 설정과 학습 로그 |
| 14–17 | 채널·표현·불확실성 분석 | 그래프와 한계 메모 |
| 18–21 | 사전 계산 예제로 영한 연구 화면 제작 | 코호트·신호·분할·오류 보기 |
| 22–24 | 보고서·영문 초록·발표·인계 | 재현 패키지와 기여 기록 |

직전 산출물이 작동한 뒤 다음 단계로 간다. subject 매핑이 없는 변환본은 제외하고, 데이터가 질문을 지지하지 못하면 연산 규모를 늘리기 전에 질문을 조정한다.

## 서비스·증빙·데이터 관리

제안 서비스는 영어 기본·한국어 선택 연구 대시보드다. 사용성 검증 전에 대상과 사용 과제를 정한다. 개인 진단과 학생 건강자료 업로드 기능은 제공하지 않는다.

실제 시간·결정·코드 기여·실패 실험·피드백·수정을 기록한다. 입시 서술은 증빙을 따르며 새로움·영향력·임상 효용을 미리 주장하지 않는다.

실제 작업이 생기면 data card·notebook·코드·보고서를 추가한다. 재배포 근거 없이 원본·가공 뇌 데이터를 Git에 넣지 않는다. 출처 URL·버전·checksum·manifest·seed·설정·실행시간·패키지 버전을 보존한다. 비공개 문서 링크나 개인정보를 공개하지 않는다.

## 언어와 갱신 원칙

README.md는 영어 기본, README.ko.md는 한국어 대응본이다. 두 문서 모두 언어 링크를 제공하고 연구 상태를 일치시킨다. 향후 화면도 영어 기본·한국어 선택으로 만든다. Google Docs는 English·한국어 탭, 원본 발표는 Legacy로 보존한다.

## 변경 기록

- 2026-12-21 v0.2: 데이터 기반 연구로 중심을 전환하고 후보 출처·평가 설계·영한 문서를 추가함.
- 2026-12-21 v0.1: 교육 중심 초기 계획. Git 이력과 작업 문서에 보존됨.
