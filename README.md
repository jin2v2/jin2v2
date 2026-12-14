# 최상진 · 데이터 엔지니어

**러닝 기록이 두 번 도착해도 뛴 거리는 한 번만 더해져야 합니다.**<br>
워치에서 수집한 러닝 기록을 분석해 다음 훈련을 추천하는 파이프라인을 구현했습니다. 원본을 [HDFS에 저장하고 체크섬을 검증](https://github.com/jin2v2/PaceOn/blob/main/data/hadoop/paceon_hadoop/raw_lake.py#L71-L112)한 뒤에만 [Kafka 오프셋](https://github.com/jin2v2/PaceOn/blob/main/data/kafka/paceon_kafka/raw.py#L62-L90)을 확정해, 저장에 실패한 기록을 다시 처리할 수 있게 했습니다.

삼성 청년 SW · AI 아카데미(SSAFY) 15기　·　**특화·자율 프로젝트 우수상 2회**

<img src="assets/python.png" height="21" alt="Python" /> <img src="assets/apachekafka.png" height="21" alt="Apache Kafka" /> <img src="assets/hadoop.png" height="21" alt="HDFS" /> <img src="assets/apachespark.png" height="21" alt="PySpark" /> <img src="assets/java.png" height="21" alt="Java" /> <img src="assets/spring.png" height="21" alt="Spring Boot" /> <img src="assets/postgresql.png" height="21" alt="PostgreSQL" /> <img src="assets/typescript.png" height="21" alt="TypeScript" />

## 대표 프로젝트

<table>
<tr>
<td align="center" width="126"><a href="https://github.com/jin2v2/PaceOn"><img src="assets/popo.webp" width="78" alt="Pace On의 러닝 코치 포포" /></a></td>
<td>
<strong><a href="https://github.com/jin2v2/PaceOn">Pace On · 맞춤형 러닝 코치</a></strong>　<sub>팀장 · 데이터 파이프라인과 훈련 추천 · 6인</sub>
<p>Python 분석 워커에서 오류가 난 작업만 격리했습니다. 로컬 실험에서 100건 중 50번째에 오류를 넣었을 때 첫 처리 주기에 발행한 분석 결과가 <strong>49건에서 99건</strong>으로 늘었습니다.</p>
<a href="https://github.com/jin2v2/PaceOn#개인-기여">담당 업무</a> · <a href="https://github.com/jin2v2/PaceOn#문제-해결">실험 조건과 결과</a> · <a href="https://github.com/jin2v2/PaceOn/blob/main/data/analysis-worker/paceon_analysis/worker.py#L139-L155">예외 처리 코드</a>
</td>
</tr>
<tr>
<td align="center" width="126"><a href="https://github.com/jin2v2/OnTop"><img src="assets/logo.webp" width="108" alt="온탑" /></a></td>
<td>
<strong><a href="https://github.com/jin2v2/OnTop">OnTop · 3D 멀티플레이 공원</a></strong>　<sub>공원·VR 조작과 협동 게임 서버 · 6인</sub>
<p>협동 게임의 보상 정산을 경기 진행과 분리했습니다. 정산을 재시도할 때 경기 ID와 결과를 대조하고, <strong>두 사람의 보상을 한 트랜잭션에서 지급</strong>해 중복 지급을 막았습니다.</p>
<a href="https://github.com/jin2v2/OnTop#개인-기여">담당 업무</a> · <a href="https://github.com/jin2v2/OnTop/blob/main/backend/src/main/java/com/ssafy/ontop/game/skewer/coop/repository/JdbcSkewerCoopResultStore.java#L80-L115">정산 코드</a> · <a href="https://github.com/jin2v2/OnTop#문제-해결">첫 이동 146 → 55 ms와 로딩 시간 변화</a>
</td>
</tr>
<tr>
<td align="center" width="126"><a href="https://github.com/jin2v2/EcoVillage"><img src="assets/characters.png" width="110" alt="이코빌리지 학생 캐릭터" /></a></td>
<td>
<strong><a href="https://github.com/jin2v2/EcoVillage">EcoVillage · 교실 경제교육</a></strong>　<sub>교사 웹·학생 앱·백엔드 · 4인</sub>
<p>교사가 인상률을 한 번 보내면 서버가 학급 상점에 공개된 상품 가격을 한 트랜잭션에서 변경하도록 구현했습니다. 공개 상품 14개 기준 <strong>가격 변경 요청을 42회에서 1회</strong>로 줄였습니다.</p>
<a href="https://github.com/jin2v2/EcoVillage#개인-기여">담당 업무</a> · <a href="https://github.com/jin2v2/EcoVillage/blob/main/backend/src/main/java/com/b201/ecovillage/store/application/StorePriceInflationService.java#L95-L205">가격 일괄 변경 코드</a> · <a href="https://github.com/jin2v2/EcoVillage#문제-해결">요청 수 비교</a>
</td>
</tr>
</table>

## 러닝 시작 시각을 1초 고치면 어느 주에 집계될까요?

Pace On의 **PySpark 주간 집계 테스트**에서 같은 러닝의 시작 시각을 1초 늦추고 거리도 정정했습니다. 주별로 먼저 나누면 이전 주에는 원본이, 새 주에는 정정본이 남아 같은 러닝이 두 번 집계됩니다.

[![일요일 23시 59분 59초의 3,000m 기록을 월요일 0시의 3,900.5m로 정정하고 원본을 다시 보내도 새 주에만 3,900.5m가 집계됩니다.](assets/weekly-run.png)](https://github.com/jin2v2/PaceOn/blob/main/data/pipeline-tests/test_weekly_runtime.py#L30-L64)

그래서 **러닝별로 최신 버전을 먼저 고른 뒤** 한국 시간 기준으로 주를 나눴습니다. 원본을 다시 보내도 이전 주에 기록이 남지 않고 새 주에만 **3,900.5m**가 반영되는지 검증했습니다.

[주간 집계 코드](https://github.com/jin2v2/PaceOn/blob/main/data/spark/paceon_spark/weekly.py#L43-L57) · [정정·재전송 테스트](https://github.com/jin2v2/PaceOn/blob/main/data/pipeline-tests/test_weekly_runtime.py#L30-L64)

## 팀과 함께 정한 완료 기준

Pace On에서 첫 러닝을 마친 사용자가 다음 테스트를 시작할 수 없었습니다. 모델이 첫 기록만으로도 초기화를 마칠 수 있었기 때문입니다.

팀장으로서 앱·백엔드 담당자와 **러닝 한 건의 완료**와 **맞춤 훈련을 추천할 준비가 된 상태**를 구분했습니다. 앱은 서버가 알려 주는 다음 테스트를 안내합니다. 저는 Python 모델에서 세 종류의 테스트를 모두 마쳤을 때만 추천 데이터를 만들고, Java 워커에서 저장 전에 세 기록의 러닝 ID가 모두 다른지 확인하도록 했습니다.

[역할 분담](https://github.com/jin2v2/PaceOn#개인-기여) · [모델과 서버의 입출력 규칙](https://github.com/jin2v2/PaceOn/blob/main/data/model-service/BACKEND-HANDOFF.md) · [저장 전 검증 코드](https://github.com/jin2v2/PaceOn/blob/main/backend/worker-app/src/main/java/com/isixs/paceon/worker/service/ServiceStateContract.java)
