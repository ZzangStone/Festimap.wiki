# 대규모 인파 군중 유동성 분석

## 개요

LG U+로부터 10분 간격으로 제공되는 5만 건의 유동인구 위치 정보를 활용해 대규모 이벤트 현장에서의 보행 인구 흐름을 시각화하고, 안전 관리 방안을 제시하는 프로젝트입니다. 대용량 데이터를 경로 단위의 그래프 구조로 변환하고, 중복 경로를 축소·병합하여 효율적 분석이 가능하도록 구현했습니다.

## 프로젝트 배경

대규모 이벤트와 군중 관리의 중요성: 특정 시간·장소에 수만 명이 밀집하는 축제나 불꽃놀이 등에서는 예측 불가능한 군중 행동이 사고로 이어질 수 있습니다.

<img width="656" alt="image" src="https://github.com/user-attachments/assets/d1868a5d-4503-434b-aa45-c6834946f3a2" />

안전사고 사례: 이태원 압사 사고, 아카시 불꽃축제 사고 등으로, 군중 밀집과 이동 경로 분석을 통한 예방 대책 필요성 대두

## 분석 필요성
<img width="408" alt="image" src="https://github.com/user-attachments/assets/3d67fc8f-d8dc-431a-ad1b-4895e581cecf" />

군중 밀도 임계치(4~5명/m²) 이상 시 이동 자유 제한, 사고 위험 급증 (출처: 관련 연구)

짧은 시간 간격(10분)·대규모 데이터(5만 건) 분석을 통해 실시간 모니터링 및 사전 대응 체계 구축 필요

## 데이터 선정 및 전처리

### 활용 데이터 목록
<img width="536" alt="image" src="https://github.com/user-attachments/assets/2ac5ea68-7b47-458f-8d54-e8868bae2d78" />

### 이상치 처리

<img width="288" alt="image" src="https://github.com/user-attachments/assets/f11ecd86-ce46-4f82-b571-99bb4a26a13a" />

서울 영등포구 이외의 좌표, 비정상적 보행 속도 데이터 제거

#### 결측치 처리

좌표(X, Y) 누락, 시간 정보(출발/도착) 누락, 유동인구 수 비정상 값 필터링

## 연도별 유동인구 흐름 비교

<img width="584" alt="image" src="https://github.com/user-attachments/assets/eb099098-d4b6-4759-8665-9078835601ed" />

2023년 vs 2024년 시간대별 전체 유동인구량 비교: 축제 종료 시점(21시)에 최고점 확인, 동일한 양상을 보임

## 데이터 스팟 필터링

### 시간별 유동인구가 혼잡한 장소
<img width="596" alt="image" src="https://github.com/user-attachments/assets/8288d23f-833d-4683-a6ab-d3ebedd8dd83" />

### 다중 밀집 인파사고 위험 요인 추가

<img width="596" alt="image" src="https://github.com/user-attachments/assets/b85fee22-7853-42f6-88c7-6874b6add8e2" />

유동인구 이외에도 유효 보도폭, 상업 시설, 공사 현장, 경사도의 4가지 안전 요인에 위험도 가중치를 부여하여 밀집 인파 사고에 취약한 위치를 드러낼 수 있도록 함
<img width="918" alt="image" src="https://github.com/user-attachments/assets/6c3b5023-5daa-470a-82fa-4da4167f22e9" />

### 밀집 인파사고에 취약한 상위 4 스팟
<img width="646" alt="image" src="https://github.com/user-attachments/assets/0f69c8cb-d04f-4c71-aaff-a869fa37c69d" />

#### 1. 마포대교 난간 위
<img width="500" alt="image" src="https://github.com/user-attachments/assets/e56277ba-780a-425a-9862-bf2defc59a1c" />

인접한 도로와 좁은 보행로가 난간과 함께 위치해 있어 보행자가 차도로 유입될 가능성이 큰 장소이며, 계단이 함께 배치되어 이동시 혼잡과 낙상등의 위험이 있음

#### 2. 여의나루역 3번 출구 앞 계단
<img width="500" alt="image" src="https://github.com/user-attachments/assets/ed97c47c-0f95-49f4-a5fe-fed295e245a5" />

유동인구가 가장 많은 장소이며, 계단과 경사도가 있어 보행자들이 이동 시 혼잡이 발생하여 넘어짐 사고의 위험이 높다.

#### 3. 원효대교 교차로 계단
<img width="500" alt="image" src="https://github.com/user-attachments/assets/d2a72b96-a3f8-440b-ab6c-192c0b8a6aa6" />

계단을 통해 다리 위와 공원이 연결되는 장소이며,높은 밀도와 넘어지는 사람이 있으면 연쇄적 사고가 발생할 가능성이 존재함

#### 4. 한강공원 내 상업구역
<img width="500" alt="image" src="https://github.com/user-attachments/assets/9bf6034f-c0e1-4116-aff4-3ab55fefbf5d" />

상업 구조물들이 밀집해 있어 많은 이용자가 방문하는 장소이며, 계단이 함께 배치되어 있어 이동 시 혼잡과 낙상 등의 위험이 존재함

## 경로 분해
<img width="1061" alt="image" src="https://github.com/user-attachments/assets/812438fc-c467-454e-85bc-f5ea24b3b62c" />

OSRM 오픈소스를 활용하여 산개된 이산형 데이터를 경로 분해를 통해, 보간점을 확보함으로써 선형화함

<img width="952" alt="image" src="https://github.com/user-attachments/assets/0563a735-3f5c-4b17-8c48-877c8a9e3406" />

동일한 시작·종료 노드를 공유하는 엣지(경로)는 가중치(빈도) 기반 병합하여 데이터 단위를 축소함

## 차원 축소 및 클러스터링

병합된 경로들을 DBSCAN 등 클러스터링 알고리즘으로 그룹화

대표 경로 수천 개로 축소하여 분석 효율성 확보

## 경로 분석

### 스팟별 메인 경로의 유동인구 변화율 측정
<img width="821" alt="image" src="https://github.com/user-attachments/assets/7367cba4-9439-4a21-a139-ce98116ffb05" />

가장 인구 변화율이 큰 시간대를 추출함

### 추출된 시간대의 메인 경로의 이동속도 흐름
<img width="1067" alt="image" src="https://github.com/user-attachments/assets/e991dd91-ffd8-49d3-a35d-6072aae99a63" />

앞서 가장 인구 변화율이 가장 큰 시간대인 18:30분의 속도 흐름을 측정했을때, 이동속도가 급격히 감소하는 것을 보아 군중이 현성됨을 알 수 있음

### 길목의 방향성 파악

<img width="1093" alt="image" src="https://github.com/user-attachments/assets/25675a02-e061-476d-80f6-b5b6cc27cadd" />

## 스팟 분석 결과
<img width="1013" alt="image" src="https://github.com/user-attachments/assets/71b80ad1-62c0-4909-a1eb-757144dec720" />

<img width="1013" alt="image" src="https://github.com/user-attachments/assets/d3aab11e-fef2-4c1d-88ad-aad1e1c8cdf6" />

## 군중 밀집도와 안전 관리

### 진행 방향: 양방향 압력
<img width="439" alt="image" src="https://github.com/user-attachments/assets/b066723c-16c8-4386-8f37-e27dc98f78b4" />

양방향에서 몰린 인원이 교차

### 진행 방향: 단방향 흐름
<img width="392" alt="image" src="https://github.com/user-attachments/assets/85631ef6-dadf-46a1-bbdc-58f215b4e3a0" />

한쪽으로 진행하다가 넘어지면서 연쇄적인 쓰러짐

### 진행 방향: 정지 및 이동
<img width="392" alt="image" src="https://github.com/user-attachments/assets/de4b705e-326a-421d-93f2-4888b2df2f56" />

물결처럼 이동하는 형태가 나타나며, 일부 군중이 뒤로 밀려나면서 사고 유발
### 통행
<img width="626" alt="image" src="https://github.com/user-attachments/assets/d1dcce05-9a1b-43df-adaf-c2e97dd4b309" />

우측통행으로 유도하여 군중난류가 생기지 않게 원활한 흐름 통제

### 대기열
<img width="462" alt="image" src="https://github.com/user-attachments/assets/7f44ec2d-f916-416b-b099-62e30978b2b1" />

장기, 단기 대기열에 따라 대기열 차단선을 구성하여 군중을 통제