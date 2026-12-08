# DataAnalysis2026-Final-Project
### Inhatc 2026 DataAnalysis Final Project
#### 프로젝트 배경
- 캐글의 작물 추천 데이터셋을 이용하여 작물 추천 예측 모델을 학습하고, 최종적으로 한국의 일부 지역의 실제 데이터를 이용하여 모델의 성능을 평가하는 프로젝트를 진행한다.
#### 데이터셋
- 캐글의 데이터셋은 2개를 이용한다.
    1. 22개 작물의 2200건의 작물 데이터셋
        - 작물: 쌀, 옥수수, 병아리콩, 강낭콩, 비둘기콩, 녹두, 검은콩, 렌틸콩, 석류, 바나나, 망고, 포도, 수박, 멜론, 사과, 오렌지, 파파야, 코코넛, 면화, 황마, 커피 등 22가지
        - (22 possible labels, such as rice, maize, chickpea, kidney beans, pigeon peas, moth beans, mung bean, black gram, lentil, pomegranate, banana, mango, grapes, watermelon, muskmelon, apple, orange, papaya, coconut, cotton, jute, and coffee.)
        - 피처: 질소(N), 인(P), 칼륨(K), 산성도(ph), 온도(°C), 습도(%), 강우량(in millimeters), 작물 라벨
            - [N, P, K, pH, Humidity, Temperature, Rainfall, label]
        - 특이사항: 각 작물 별 100건의 데이터
    2. 22개 작물의 69718건의 작물 데이터셋
        - 작물: 사과, 바나나, 검은콩, 병아리콩, 코코넛, 커피, 면화, 포도, 황마, 강낭콩, 렌틸콩, 옥수수, 망고, 모스빈, 녹두, 머스크멜론, 오렌지, 파파야, 비둘기콩, 석류, 쌀, 수박.
        - (Apple, Banana, Blackgram, Chickpea, Coconut, Coffee, Cotton, Grapes, Jute, Kidneybeans, Lentil, Maize, Mango, Mothbeans, Mungbean, Muskmelon, Orange, Papaya, Pigeonpeas, Pomegranate, Rice, and Watermelon.)
        - 피처: N, Fe, Mn, S, Mg, C, P, K, 온도, 습도, pH, 강우, 라벨 – 권장 작물 분류
            - [N, Fe, Mn, S, Mg, C, P, K, Temperature, Humidity, pH, Rainfall, label]
- 2개의 데이터셋 모두 결측치가 없다.

# 모델 학습 과정
####
- 학습 환경: 코랩

#### 전처리
- 2번 데이터셋에서 1번 데이터셋의 피처와 중복되는 피처만 사용한다. 즉, 질소(N), 인(P), 칼륨(K), 산성도(ph), 온도(°C), 습도(%), 강우량(in millimeters), 작물 라벨 만 사용하고 나머지 피처는 제외한다.
- 2개의 데이터셋을 합쳐 데이터 수를 늘린다.
- 한국의 실제 데이터를 이용할 예정이기 때문에 한국에서 자라지 않는 작물은 제외한다. 한국에서 재배 가능한 주력 작물만 남긴다.
    - 최종 작물: 'rice', 'maize', 'kidneybeans', 'mungbean', 'grapes', 'watermelon', 'muskmelon', 'apple', 'orange'

| 영문명 (데이터셋) | 한국어명 | 대표 지역 (시/군) | 확인된 재배 위치 (시/군/읍면동) |
| --- | --- | --- | --- |
| rice | 벼 (쌀) | 경기 이천시 | 경기도 이천시 대월면 / 경기도 이천시 송정동 |
| maize | 옥수수 | 강원 홍천군 | 강원특별자치도 홍천군 남면 |
| kidneybeans | 강낭콩 | 충북 제천시 | 충청북도 제천시 백운면 / 충청북도 제천시 하소동 |
| mungbean | 녹두 | 전남 무안군 | 전라남도 무안군 |
| grapes | 포도 | 경북 영천시 | 경상북도 영천시 화북면 / 경상북도 영천시 화남면 / 경상북도 영천시 임고면 |
| watermelon | 수박 | 전북 고창군 | 전북특별자치도 고창군 대산면 |
| muskmelon | 멜론 | 충남 부여군 | 충청남도 부여군 |
| apple | 사과 | 경북 청송군 | 경상북도 청송군 파천면 / 경상북도 청송군 주왕산면 / 경상북도 청송군 부남면 |
| orange | 감귤 (오렌지류) | 제주 서귀포시 | 제주특별자치도 서귀포시 남원읍 / 제주특별자치도 서귀포시 호근동 |


#### EDA
- 결측치는 없다.
- 이상치를 분석한다.
- 작물별 수치 비교 시각화: X축을 매개변수로, Y축을 작물로 설정
    - 매개변수들이 작물에 얼마나 영향을 끼치는지 확인
        - 예: 사과는 다른 작물에 비해 칼륨이 높은 환경이 최적인 것을 확인 가능
- 차원 축소(t-SNE) 2D 군집 시각화: "7개 변수만으로 9개 작물이 실제로 잘 분리되는 데이터인가?"를 모델 학습 전에 미리 검증

#### 모델 정의
- 모델(알고리즘) 정의: Decision Tree / Random Forest / Logistic Regression / XGBOOST / LGBM

#### 모델 학습 및 검증
- 작물 라벨은 라벨 인코딩하여 학습한다.
- 각 알고리즘 별 Stratified K-Fold 검증 및 Classification Report (Precision, Recall, F1-Score) 비교
    1. Stratified K-Fold: 5개의 폴드로 나눠 5개의 알고리즘을 검증한다. 
    2. 5개의 폴드(Fold)마다 전체 데이터셋 중 80%는 학습, 20% 검증 데이터로 사용한다.
        - 데이터셋 특성상 학습 결과가 모든 모델이 100%가 나오기 때문에 검증 데이터에 노이즈를 준다. 노이즈는 [0.0, 0.1, 0.2, 0.3]으로 단계별로 주어 모델별 노이즈 강건성을 테스트한다.
            - 고려할 점: 노이즈는 표준편차의 비율로 계산한다. 그런데 작물마다 피처의 수치 차이가 심한 피처가 존재하기 때문에 문제가 생길 수 있다.
            - 해결: 학습 데이터에서 각 작물별 피처의 표준편차를 구한다. 해당 표준편차로 테스트 데이터의 각 작물별 피처에 노이즈를 준다.
    3. 각 알고리즘별 + 노이즈별 모델을 학습한다.
        - 모델 학습 시간을 출력한다.
        - 각 모델별의 노이즈별 성능과 Classification Report로 비교한다.
        - 각 모델별 평균 성능과 학습 시간 기준으로 각각 순위를 매긴다.

#### 모델 시각화
- 각 알고리즘별 노이즈 단계 차이 시각화
- 각 알고리즘별 학습 결과를 Confusion Matrix로 시각화
    - 가장 변별력이 있을 노이즈 0.3을 기준으로 시각화

#### 모델 저장
- 노이즈 없이 새롭게 전체 원본 데이터로 학습
- 알고리즘별 모든 모델 저장
    - 이후 가장 성능이 좋다고 판단되는 모델로 실제 데이터로 검증
        - ※ 데이터 특성상 실제 데이터에도 모든 모델이 비슷한 성능을 보여줄 것으로 예상되지만, 그럼에도 가장 좋은 데이터를 선택

# 실제 데이터셋 정리
- 공공데이터포털 api를 사용하여 특정 지역별 토양 영양 데이터 수집
- Open-Meteo API를 사용해 작물별 생육기에 따른 평균 기상 데이터 수집

#### 토양 영양 데이터
- 데이터 수집: 공공데이터포털 (데이터명: 농촌진흥청 국립농업과학원_토양검정 화학성 상세정보 V2)
- 수집 방법: 공공데이터포털의 api를 사용. 행정표준코드관리시스템의 법정동 코드를 입력하여 해당 지역의 토양 정보 수집
- pH, 유기물, 유효인산, 칼륨 카테고리별 데이터를 수집한다.
- 수집한 데이터의 형태가 비전공자 및 도메인 지식이 부족한 사람이 해석하기 어려운 형태이기 때문에 ai에게 맡겨 데이터를 정리한다.

#### 기상 데이터
- 데이터 수집 방법: Open-Meteo API
- 토양 영양 데이터를 수집한 지역의 위도/경도로 기상 데이터 수집
- 해당 지역의 주류 작물을 기반으로 작물 생육기의 평균 수치 수집
- 최종적으로 기온, 습도, 강수량을 수집한다.

# 학습된 모델에 실제 데이터 검증
- 가장 성능이 좋게 학습된 모델에 수집한 실제 데이터로 예측하여 성능을 검증한다.
- 모델이 예측한 결과는 해당 데이터에 가장 적합한 Top-3 작물 추천도를 출력한다. (실제로 사용할 때 여러 작물 후보를 추천해주기 위함)
- 가장 높은 추천도(%)를 가진 작물과 실제 데이터의 정답 작물이 일치하다면 성능이 좋은 모델이라고 생각할 수 있다.
- 검증 결과 성능이 좋게 나온다면 해당 모델을 사용하여 토양 영양 정보와 기상 정보를 입력해 작물을 쉽게 추천 받을 수 있을 것으로 기대된다.

# 출처
#### 데이터
- 22개 작물의 2200건의 작물 데이터셋
    - 데이터셋 명: smart crop recommendation
    - 주소: https://www.kaggle.com/datasets/karimipavan/smart-crop-recommendation
- 22개 작물의 69718건의 작물 데이터셋
    - 데이터셋 명: Advanced Crop Recommendation Dataset
    - 주소: https://www.kaggle.com/datasets/dstheengineer/advanced-crop-recommendation-dataset
- 실제 토양 데이터
    - 공공데이터포털: https://www.data.go.kr/data/15144647/openapi.do
    - 행정표준코드관리시스템: https://www.code.go.kr/stdcode/regCodeL.do
- 실제 기상 데이터
    - Open-Meteo API

#### AI 활용
- Gemini
    - 전처리 계획
        - 남길 국내 주류 작물 및 해당 지역 구하기
    - EDA 방법 추천
        - 차원 축소(t-SNE) 2D 군집 시각화 추천 및 코드 작성
    - 모델링 코드
        - 모델 검증 코드
            - 본래 알고 있던 k-fold cross validation 대신에 Stratified K-Fold을 추천받음 (이유: 폴드마다 작물이 고르게 분포되도록)
            - 성능 비교를 위해 Classification Report (Precision, Recall, F1-Score) 방법을 추천받음
        - 모델 학습 코드
            - 미리 세운 학습 과정 계획 토대로 학습 코드 작성
        - 모델 테스트 코드
            - 위에 학습한 모델과 실제 데이터셋으로 테스트
    - 실제 데이터셋 정리
        - 토양 정보 수집: 공공데이터포털 api 사용하여 정보 수집 → 작물별 데이터 종합
        - 기상 정보 수집 방법: Open-Meteo API 사용