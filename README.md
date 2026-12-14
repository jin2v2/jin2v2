# 최상진 · 데이터 엔지니어

**서비스 운영에 필요한 데이터를 직접 수집하고, 어떤 기록을 통계에 반영할지 검증합니다.**

6인 팀으로 운영한 3D 멀티플레이 서비스 [OnTop](https://github.com/jin2v2/OnTop)에서 **게임 매크로 탐지와 일별 통계 검증**을 맡았습니다.

**누적 가입자 461명**　·　정식 오픈 첫날 활성 이용자 **216명**　·　최대 동시 접속자 **약 80명**

🏆 삼성 청년 SW · AI 아카데미(SSAFY) 15기　·　**특화·자율 프로젝트 우수상 2회**

<img src="assets/python.png" height="21" alt="Python" /> <img src="assets/apachekafka.png" height="21" alt="Apache Kafka" /> <img src="assets/hadoop.png" height="21" alt="HDFS" /> <img src="assets/apachespark.png" height="21" alt="PySpark" /> <img src="assets/java.png" height="21" alt="Java" /> <img src="assets/spring.png" height="21" alt="Spring Boot" /> <img src="assets/postgresql.png" height="21" alt="PostgreSQL" /> <img src="assets/typescript.png" height="21" alt="TypeScript" />

## OnTop · 최고점만으로 매크로를 판단할 수 있을까?

팀이 두더지 게임에서 의심스러운 세 판의 표적 출현 순서를 재현해 보니, 세 판 모두 이론상 최고점이었습니다. 숙련된 플레이와 자동 입력을 구분할 근거가 필요해 **점수에 이르는 과정**을 기록했습니다.

[![일반·스피드 두더지의 타격 로그 수집 → 반응 시간과 명중률 기반 의심 패턴 탐지 → 운영자 검토 → 확정 기록 교차 검증 후 일별 통계 반영](assets/mole-audit.png)](https://github.com/jin2v2/OnTop#게임-매크로-탐지)

- **[수집](https://github.com/jin2v2/OnTop/blob/main/frontend/src/features/arcade/moleObservations.ts)**　일반·스피드 두더지의 타격 기록을 묶어 전송했습니다. 로그 전송이 실패해도 게임과 점수 정산은 계속됩니다.
- **[탐지](https://github.com/jin2v2/OnTop/blob/main/backend/src/main/java/com/ssafy/ontop/minigame/telemetry/MoleTimingSignals.java)**　여러 구간에서 짧은 반응 시간이 반복되거나 스피드 모드에서 빠른 타격과 높은 명중률이 이어지는 패턴을 탐지 규칙에 추가했습니다.
- **[검토](https://github.com/jin2v2/OnTop/blob/main/frontend/src/features/admin/MoleReviewPanel.tsx)**　최근 30일간의 의심 신호를 회원별로 모았습니다. 운영자는 각 판의 타격 내역을 시간순으로 보고, 이용자가 화면에 보이지 않는 함정 표적을 쳤는지 확인할 수 있습니다.

**의심 신호는 검토에만 쓰고, 자동 제재하지 않았습니다.** 운영자가 확정한 함정 표적 기록을 서버 탐지 로그, 정산 내역과 대조했습니다. **게임 종류·판 ID·회원 ID**가 모두 일치할 때만 해당 회원을 두더지 게임의 내부 일별 통계에서 제외했습니다.

[관리자 화면 보기 · 테스트 데이터](https://github.com/jin2v2/OnTop/blob/main/assets/readme/mole-review.jpg)　·　[판정 검증 코드](https://github.com/jin2v2/OnTop/blob/main/analytics/scripts/mole_review.py)　·　[게임·회원 불일치 테스트](https://github.com/jin2v2/OnTop/blob/main/analytics/scripts/test_mole_review.py)

## 프로젝트별 기여

<table>
<tr>
<td align="center" width="126"><a href="https://github.com/jin2v2/OnTop"><img src="assets/logo.webp" width="108" alt="온탑" /></a></td>
<td>
<strong><a href="https://github.com/jin2v2/OnTop">OnTop · 3D 멀티플레이 공원</a></strong>　<sub>프런트엔드 · 매크로 탐지 · 협동 게임 서버 · 6인</sub>
<p>협동 게임에서 정산 요청이 다시 와도 보상이 중복되지 않도록 경기 ID와 결과를 대조했습니다. 두 플레이어의 보상은 <strong>하나의 트랜잭션</strong>에서 지급했습니다.</p>
<a href="https://github.com/jin2v2/OnTop#게임-매크로-탐지">매크로 분석</a> · <a href="https://github.com/jin2v2/OnTop/blob/main/backend/src/main/java/com/ssafy/ontop/game/skewer/coop/repository/JdbcSkewerCoopResultStore.java#L80-L115">정산 코드</a> · <a href="https://github.com/jin2v2/OnTop#붕어빵-미니게임">붕어빵 미니게임</a>
</td>
</tr>
<tr>
<td align="center" width="126"><a href="https://github.com/jin2v2/PaceOn"><img src="assets/popo.webp" width="78" alt="Pace On의 러닝 코치 포포" /></a></td>
<td>
<strong><a href="https://github.com/jin2v2/PaceOn">Pace On · 맞춤형 러닝 코치</a></strong>　<sub>팀장 · 데이터 파이프라인 · 훈련 추천 · 6인</sub>
<p>러닝 원본을 <a href="https://github.com/jin2v2/PaceOn/blob/main/data/hadoop/paceon_hadoop/raw_lake.py#L71-L112">HDFS에 저장하고 체크섬을 검증</a>한 뒤에만 Kafka 오프셋을 확정했습니다. 개발용 Python 워커에서는 계산에 실패한 작업만 격리해 로컬 실험에서 첫 처리 주기에 발행한 결과를 <strong>49건에서 99건</strong>으로 늘렸습니다.</p>
<a href="https://github.com/jin2v2/PaceOn/blob/main/data/kafka/paceon_kafka/raw.py#L62-L90">오프셋 처리</a> · <a href="https://github.com/jin2v2/PaceOn#문제-해결">100건 중 50번째 작업에 오류를 넣은 실험</a>
</td>
</tr>
<tr>
<td align="center" width="126"><a href="https://github.com/jin2v2/EcoVillage"><img src="assets/characters.png" width="110" alt="이코빌리지 학생 캐릭터" /></a></td>
<td>
<strong><a href="https://github.com/jin2v2/EcoVillage">EcoVillage · 교실 경제교육</a></strong>　<sub>교사 웹 · 학생 앱 · 백엔드 · 4인</sub>
<p><strong>초등학교 5학년 24명과 이틀간</strong> 경제 수업을 진행했습니다. 교사가 인상률을 한 번 보내면 서버에서 학급 상점의 가격을 한 트랜잭션으로 변경하도록 구현해, 공개 상품 14개 기준 <strong>가격 변경 API 요청을 42회에서 1회</strong>로 줄였습니다.</p>
<a href="https://github.com/jin2v2/EcoVillage#서비스-소개">교실 운영</a> · <a href="https://github.com/jin2v2/EcoVillage/blob/main/backend/src/main/java/com/b201/ecovillage/store/application/StorePriceInflationService.java#L95-L205">일괄 변경 코드</a> · <a href="https://github.com/jin2v2/EcoVillage#문제-해결">요청 수 비교</a>
</td>
</tr>
</table>

## Pace On · 러닝 데이터를 집계하고 추천에 쓰는 기준

<details>
<summary><strong>PySpark 집계</strong> · 일요일 밤의 러닝을 월요일로 정정하면 어느 주에 집계될까?</summary>

주별로 먼저 나누면 이전 주에는 원본이, 새 주에는 정정본이 남아 같은 러닝이 두 번 집계됩니다. 별도 검증 배치에서 **러닝별 최신 버전을 먼저 고른 뒤** 한국 시간 기준으로 주를 나눴습니다.

[![일요일 23시 59분 59초의 3,000m 기록을 월요일 0시의 3,900.5m로 정정하고 원본을 다시 보내도 새 주에만 3,900.5m가 집계됩니다.](assets/weekly-run.png)](https://github.com/jin2v2/PaceOn/blob/main/data/pipeline-tests/test_weekly_runtime.py#L30-L64)

시작 시각을 1초 늦추고 거리도 정정한 뒤 원본을 재전송했습니다. 이전 주에 기록이 남지 않고 새 주에만 **3,900.5m**가 반영되는지 검증했습니다.

[주간 집계 코드](https://github.com/jin2v2/PaceOn/blob/main/data/spark/paceon_spark/weekly.py#L43-L57) · [정정·재전송 테스트](https://github.com/jin2v2/PaceOn/blob/main/data/pipeline-tests/test_weekly_runtime.py#L30-L64)

</details>

<details>
<summary><strong>팀장으로서 조율한 완료 기준</strong> · 첫 러닝을 마쳤는데 왜 다음 테스트를 시작할 수 없었을까?</summary>

모델이 첫 기록만으로 초기화를 마치면서 다음 테스트가 막혔습니다. 앱·백엔드 담당자와 **러닝 한 건의 완료**와 **맞춤 훈련을 추천할 준비가 된 상태**를 구분했습니다.

앱은 서버가 알려 주는 다음 테스트를 안내합니다. 저는 Python 모델에서 세 종류의 테스트를 모두 마쳤을 때만 추천 데이터를 만들고, Java 워커에서 저장 전에 세 기록의 러닝 ID가 모두 다른지 확인하도록 했습니다.

[역할 분담](https://github.com/jin2v2/PaceOn#개인-기여) · [모델과 서버의 입출력 규칙](https://github.com/jin2v2/PaceOn/blob/main/data/model-service/BACKEND-HANDOFF.md) · [저장 전 검증 코드](https://github.com/jin2v2/PaceOn/blob/main/backend/worker-app/src/main/java/com/isixs/paceon/worker/service/ServiceStateContract.java)

</details>
