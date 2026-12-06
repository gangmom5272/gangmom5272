# 김경민 (Gyeongmin Kim)

**Data Engineer**

---

## Projects

| 프로젝트 | 한 줄 소개 | 역할 | 성과 |
|---|---|---|---|
| **[CANDiY-FiT](https://github.com/gangmom5272/candiy-fit)** | 스마트워치로 수집한 건강 데이터를 대시보드에서 확인하고 AI 코칭을 받을 수 있는 서비스 | 팀장 · 데이터 · 인프라 | |
| **[ThisPatch](https://github.com/gangmom5272/thispatch)** | 스팀 리뷰 1억 7,100만 건을 분산 처리해 게임 개발사가 패치 반응을 진단하고 다음 패치를 기획할 수 있게 돕는 서비스 | 팀장 · 데이터 · 인프라 | |
| **[SAFY](https://github.com/gangmom5272/safy)** | 군중 밀집 위험을 실시간으로 파악하고 대응해 사고 예방에 도움을 주는 서비스 | 팀장 · 데이터 · AI | **우수상**<br/> |
| **[aemanbo](https://github.com/gangmom5272/aemanbo)** | 애니메이션과 원작 만화의 연결 지점을 찾아, 이어보기를 바로 시작할 수 있게 도와주는 서비스 | 팀장 · 백엔드 · 데이터셋 구축 | **최우수상**<br/> |

### CANDiY-FiT

#### 담당 작업

- 스마트워치 건강 데이터 대시보드 제안서를 작성하고 기업 미팅에서 설명. 제안이 반영된 뒤 팀원들과 기능을 개발
- 건강 지표 **13종**의 날짜·결측·중복 처리 기준을 정리하고, 대시보드와 AI 코칭에 데이터를 제공하는 파이프라인과 **PostgreSQL 테이블 10개**를 설계
- Docker Compose와 GitLab CI/CD로 개발·운영 환경을 구성하고 배포를 자동화

#### 트러블슈팅

- **조회 구간 경계의 수면 기록 누락** · 7일 단위로 조회하자 동일한 테스트 데이터의 수면 기록이 6건에서 5건으로 줄어듦. 조회 구간을 하루씩 겹치고 회원·지표·기록 ID로 중복을 처리해 **6건이 반환되는 것을 확인**

### ThisPatch

#### 담당 작업

- 제공받은 클라우드 인스턴스의 노드 간 통신 제약을 확인하고, 물리 머신 5대로 Hadoop·YARN·Spark 클러스터 구축
- Spring Batch 원격 파티셔닝과 RabbitMQ로 분산 수집기를 구성해 **스팀 리뷰 1억 7,100만 건**, 게임 11.7만 개, 공지 197만 건 수집
- Spark 집계 결과를 서비스 DB 10개 테이블에 외래키 참조 순서로 적재. 단일 트랜잭션으로 교체해 적재 실패 시 이전 데이터를 보존

#### 트러블슈팅

- **리뷰 수집 병목** · 외부 응답, HDFS 쓰기, DB 커밋 시간을 측정하고 코드 내부까지 계측해 병목 3개를 특정. 처리량을 **초당 425건 → 2,540건**으로 개선
- **Spark 전체 집계 실패** · 입력 검증을 통과하지 못한 리뷰 2건과 Executor 메모리 부족을 각각 확인. 오류 행의 제외 사유를 기록하고 집계 열과 파티션 설정을 조정해 **5시간 40분 만에 실패하던 배치를 52분에 완료**

<details>
<summary>인프라 구성, 성능 개선, 장애 대응·복구</summary>

- 마스터 1대·워커 4대, HDFS 4.92TB, 복제 계수 3으로 구성. 설치·운영 스크립트 24종을 작성하고 systemd 서비스로 등록
- 수집 최적화 전에는 전량 수집에 4~9일이 걸릴 것으로 추정. 한 페이지에 걸린 8.3초의 원인을 코드 계측으로 확인했고, 최적화 후 피크 처리량은 초당 3,090건
- 전체 집계 로그에서 제거된 Executor 64개 중 62개가 메모리 부족으로 종료된 것을 확인. 입력 검증 실패율이 0.5%를 넘으면 중단하고, 집계에 필요한 7개 열만 디스크에 캐시. 셔플 파티션을 240개로 고정하고 AQE 파티션 병합을 해제
- AppID 18만 개 조인에 Broadcast Hash Join을 적용해 **17분 → 3.5분**. AppID 인덱스로 일별 지표 1,833만 행 테이블의 전체 스캔을 해소
- 증분 수집 기준 시각의 공백으로 누락된 1,015개 게임을 발견해 시연 대상 15개를 표적 재수집. 기준 시각 산정 방식 수정은 후속 과제로 기록
- 드라이버 예외가 YARN의 성공 상태에 반영되지 않는 사례를 확인하고, 집계 결과와 DB 적재 행 수를 대조해 성공 여부를 검증
- **PostgreSQL 백업**을 테스트 DB에 복구하고 **테이블 23개의 행 수와 스키마**를 대조. **NameNode 메타데이터**는 별도로 복구하고 HDFS 상태와 파일 목록을 확인

</details>

### SAFY

#### 담당 작업

- 재난문자·서울시 혼잡도·행사 등 공공 API **3종**을 수집·정제하고, 외부 응답과 내부 데이터 모델을 분리
- 이미지를 8×8 격자로 나눠 혼잡도 지표를 정의하고 제보별 위험도 산정 방식을 설계
- P2PNet 미세 조정용 머리 좌표 데이터셋 **4,395장** 구축

#### 트러블슈팅

- **고밀도 장면의 인원 과소 탐지** · 장면 밀도별로 YOLO11n의 오차를 확인하고 P2PNet을 미세 조정. 고밀도 검증 이미지 1,154장에서 **인원수 평균 절대 오차 425.18 → 121.84**를 확인
- **저밀도 장면에서 배경을 사람으로 탐지** · 두 모델을 함께 실행하고, P2PNet의 오탐 가능성이 높은 장면에서는 YOLO11n의 혼잡도 결과를 사용하도록 분기 조건을 설계

<details>
<summary>데이터 처리, 혼잡도 모델 검증, 운영 성능</summary>

- 타임아웃, HTTP 오류, JSON 파싱 실패, 기관 오류 코드, 스키마 불일치로 공공데이터 수집 실패를 분류
- JHU-CROWD++ 이미지 4,344장과 사용 동의를 받은 팀 사진 51장을 데이터셋으로 사용. 팀 사진은 직접 라벨링했고, 전체 머리 좌표는 약 150만 개
- 고밀도 검증에서 전체 혼잡도 지표 C의 평균 절대 오차는 **44.15 → 5.55**
- P2PNet이 출력한 점 가운데 확률 0.5~0.6인 점의 비율이 **15% 이상**일 때 YOLO11n의 혼잡도만 사용. 그 외에는 두 모델의 혼잡도 중 큰 값을 적용. 인원수는 YOLO11n으로 산정
- 대형 오탐 23건과 정상 21건을 분류해 임계값을 조정했고, 이 표본에서 정확도 81.8%, 재현율 82.6%를 확인. 운영 데이터가 축적되면 재조정하도록 기록
- 운영 서버 평균 지연 **57ms**, P95 **69ms**, **17.4 FPS**. 546회 연속 요청에서 실패 0건
- 기술 검증 문서 31종과 테스트 83종 작성

</details>

### aemanbo

#### 담당 작업

- 수집부터 적재까지 ETL을 9개 스크립트로 나눠 **작품 1,001건·39개 필드**의 데이터셋을 구축

#### 트러블슈팅

- **외부 API 간 작품 식별자 불일치** · 번역 제목을 직접 검수하고 매핑을 보완해 **이어보기 지점 892건**을 확보. 작품 메타데이터 완성도는 항목 기준 99~100%
- **LLM이 DB에 없는 작품을 추천** · DB에 등록된 작품 목록에서만 추천 대상을 고르도록 제한


---

## Tech

**Language**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) ![Java](https://img.shields.io/badge/Java-437291?style=flat-square&logo=openjdk&logoColor=white)

**Data**

![Hadoop](https://img.shields.io/badge/Hadoop-66CCFF?style=flat-square&logo=apachehadoop&logoColor=black) ![Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white) ![Parquet](https://img.shields.io/badge/Parquet-50ABF1?style=flat-square&logo=apacheparquet&logoColor=white) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)

**Backend**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![Spring Batch](https://img.shields.io/badge/Spring%20Batch-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

**Database**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square)

**ML**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![YOLO11n](https://img.shields.io/badge/YOLO11n-042AFF?style=flat-square&logo=ultralytics&logoColor=white) ![P2PNet](https://img.shields.io/badge/P2PNet-5B21B6?style=flat-square) ![OpenAI API](https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square)

**Infra & CI**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![AWS EC2](https://img.shields.io/badge/AWS%20EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**Tools**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)


## Education

삼성 청년 SW 아카데미(SSAFY) 15기 · 2026.12 수료<br/>
한국외국어대학교 글로벌캠퍼스 프랑스학과 · 2026.02 졸업

---

## Contact

[![Gmail](https://img.shields.io/badge/gangmom5272@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:gangmom5272@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/%EA%B2%BD%EB%AF%BC-%EA%B9%80-31774b426/)
