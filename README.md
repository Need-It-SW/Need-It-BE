<p align="center">
  <img src="./needit_main.jpeg" width="100%" alt="NEED IT 서비스 메인 이미지" />
</p>



# 🌱 NEED IT

> **필요한 물건을 요청하고, 이웃과 나누다.**
>
> 로그 데이터 기반 개인화 광고를 제공하는 요청자 중심의 지역 기반 역나눔 매칭 플랫폼

## 🚀 Deployment

> 🌐 **NEED IT 서비스를 직접 만나보세요!**  
> [**NEED IT 바로가기**](https://needit-web.vercel.app/)

## 📌 프로젝트 주제

**로그 데이터 수집을 통한 고객 데이터 활용 및 분석**

Kafka 기반 실시간 사용자 행동 분석을 통한 개인화 광고 시스템

## 💡 서비스 소개

**NEED IT**은 기존 제공자 중심의 나눔 서비스에서 벗어나, 필요한 물품을 사용자가 먼저 요청하고 지역 내 이웃이 나눔을 제안하는 **요청자 중심의 역나눔 매칭 플랫폼**입니다.

사용자는 활동 지역을 설정하고 필요한 물품을 요청할 수 있으며, 이웃의 나눔 제안을 수락하여 실시간 채팅을 통해 거래를 진행할 수 있습니다.

또한 Apache Kafka를 활용하여 검색, 게시글 조회, 카테고리 선택 등의 **사용자 행동 데이터를 비동기적으로 수집**하고, 검증 및 분석을 거쳐 개인화 광고와 관리자 통계에 활용합니다.

> **필요한 물건과 나눔의 가치를 연결하고, 사용자 행동 데이터를 새로운 서비스 가치로 활용합니다.**

## ✨ 주요 기능

### 01. 지역 기반 역나눔 매칭

사용자는 필요한 물품을 요청하고, 지역 내 이웃은 요청글을 확인하여 나눔을 제안할 수 있습니다.

- 물품 요청글 등록·수정·삭제
- 활동 지역 설정 및 변경
- 지역·카테고리별 게시글 필터링
- 나눔 제안 및 수락
- 거래 완료 처리

<p align="left">
  <img src="./request.jpeg" width="70%" alt="역나눔 매칭 화면" />
</p>

### 02. WebSocket 기반 실시간 서비스

Spring Boot와 WebSocket(STOMP)을 활용하여 서비스 변경 사항을 실시간으로 전달합니다.

- 실시간 채팅 및 이미지 전송
- 메시지 읽음 표시
- 게시글 및 나눔 제안 실시간 반영
- 실시간 알림
- 사용자 간 채팅방 관리

<p align="left">
  <img src="./chat.jpeg" width="70%" alt="실시간 채팅 화면" />
</p>

### 03. Kafka 기반 사용자 행동 데이터 수집

사용자의 서비스 이용 과정에서 발생하는 행동 데이터를 Kafka 이벤트로 발행합니다.

Producer와 Consumer를 활용하여 핵심 비즈니스 로직과 데이터 수집 로직을 분리하고, 비동기적으로 데이터를 처리합니다.

**사용자 행동 → Producer → Kafka Topic → Consumer → 데이터 검증 및 필터링 → MySQL 저장**

#### 수집 대상

- 검색 (SEARCH)
- 게시글 조회 (VIEW)
- 카테고리 선택 (CATEGORY_CLICK)
- 요청글 등록 (REQUEST_CREATE)
- 관심 등록 (FAVORITE)


### 04. 사용자 행동 데이터 검증 및 필터링

수집된 사용자 행동 데이터를 검증하고, 분석에 활용할 데이터와 제외할 데이터를 구분합니다.

- 사용자 행동 이벤트 검증
- 데이터 필터링 결과 관리
- 필터링 제외 사유 기록
- 사용자 행동 이력 저장
- 관리자 데이터 조회 및 분석

<p align="left">
  <img src="filter.jpeg" width="70%" alt="사용자 행동 데이터 필터링 화면" />
</p>

### 05. 사용자 행동 기반 개인화 광고

수집된 사용자 행동 데이터를 분석하여 사용자와 관련성이 높은 광고를 우선적으로 제공합니다.

광고 캠페인의 조건과 사용자 행동 이력을 기반으로 가중치를 적용하여 광고 노출 우선순위를 결정합니다.

- 사용자 활동 지역 기반 타겟팅
- 관심 카테고리 기반 광고 추천
- 검색 키워드 기반 광고 추천
- 사용자 행동 유형 및 최근 행동 이력 분석
- 사용자별 광고 노출 횟수 제한
- 광고 노출 및 클릭 이벤트 기록

<p align="left">
  <img src="./personal.jpeg" width="70%" alt="개인화 광고 화면" />
</p>

### 06. 광고 캠페인 및 배너 관리

관리자는 광고 캠페인과 배너를 등록하고 광고의 노출 조건을 설정할 수 있습니다.

- 광고 캠페인 등록 및 상태 관리
- 일반 광고 및 개인화 광고 관리
- 광고 배너 등록 및 관리
- 광고 노출 기간 및 타겟 조건 설정
- 광고 노출 횟수 제한 설정

<p align="left">
  <img src="./campaign.jpeg" width="70%" alt="광고 캠페인 관리 화면" />
</p>

### 07. 관리자 데이터 분석 대시보드

Kafka를 통해 수집된 사용자 행동 데이터를 기반으로 서비스 이용 현황과 광고 성과를 분석할 수 있습니다.

- 사용자 행동 유형별 통계
- 카테고리별 관심도 분석
- 기간별 사용자 행동 데이터 분석
- 이전 기간 대비 관심도 변화 분석
- 광고 노출 수 및 클릭 수 집계
- CTR(Click Through Rate) 분석
- 통계 데이터 CSV 내보내기

<p align="left">
  <img src="./dashboard.jpeg" width="70%" alt="관리자 데이터 분석 대시보드" />
</p>

### 08. 사용자 신고 및 차단

안전한 나눔 환경을 제공하기 위해 사용자 신고 및 차단 기능을 구현했습니다.

관리자는 접수된 신고 내역을 조회하고 처리할 수 있습니다.

## 🏗️ 시스템 아키텍처

<p align="center">
  <img src="./system.jpeg" width="100%" alt="NEED IT 시스템 아키텍처" />
</p>

React 기반 프론트엔드는 Vercel에 배포하고, 백엔드는 AWS EC2 환경에서 운영합니다.

Spring Boot, MySQL, Kafka를 독립적인 Docker 컨테이너로 구성하고 Docker Compose를 통해 통합 관리합니다.

Nginx와 Let's Encrypt를 활용하여 HTTPS 및 WSS 통신 환경을 구성했으며, 이미지 파일은 AWS S3에 저장합니다.

## 📊 Kafka 데이터 처리 흐름

```mermaid
flowchart TD
    A["User Action"] --> B["Kafka Producer"]
    B --> C

    subgraph K["Kafka Broker"]
        C["Topic: needit-user-actions"]
        C --> P0["Partition 0"]
        C --> P1["Partition 1"]
        C --> P2["Partition 2"]
    end

    P0 --> D["Kafka Consumer"]
    P1 --> D
    P2 --> D

    D --> E["Validation and Filtering"]
    E --> F[("MySQL")]
    F --> G["Personalized Ads"]
    F --> H["Admin Dashboard"]

    classDef green fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20,stroke-width:2px;
    class A,B,C,P0,P1,P2,D,E,F,G,H green;
```

## 🚀 CI/CD

GitHub Actions와 Docker Hub를 활용하여 백엔드 빌드 및 배포 과정을 자동화했습니다.

```mermaid
flowchart LR
    A["Local"] --> B["GitHub"]
    B --> C["GitHub Actions"]
    C --> D["Gradle Build"]
    D --> E["Docker Build"]
    E --> F["Docker Hub"]
    F --> G["AWS EC2"]
    G --> H["Docker Compose"]

    classDef green fill:#E8F5E9,stroke:#2E7D32,color:#1B5E20,stroke-width:2px;
    class A,B,C,D,E,F,G,H green;
```

1. GitHub Main Branch에 코드 반영
2. GitHub Actions를 통한 Gradle 빌드 검증
3. Docker 이미지 생성
4. Docker Hub에 이미지 등록
5. AWS EC2에서 최신 이미지 Pull
6. 백엔드 컨테이너 재배포

## ⚡ Kafka 부하 테스트


Kafka Producer를 통해 사용자 행동 이벤트를 대량으로 발행하고, 이벤트 증가에 따른 처리 성능을 측정했습니다.

01. 테스트 환경

<table>
  <thead>
    <tr>
      <th>구분</th>
      <th>내용</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>테스트 도구</td><td>Kafka Console Producer</td></tr>
    <tr><td>Kafka Topic</td><td><code>needit-user-actions</code></td></tr>
    <tr><td>Consumer Group</td><td><code>needit-user-actions-group</code></td></tr>
    <tr><td>Partition 수</td><td>3개</td></tr>
    <tr><td>이벤트 종류</td><td>SEARCH</td></tr>
    <tr><td>테스트 방식</td><td>UUID 기반 대량 이벤트 발행</td></tr>
  </tbody>
</table>

02. 이벤트 발행량별 처리 성능

<table>
  <thead>
    <tr>
      <th align="center">이벤트 수</th>
      <th align="center">소요 시간</th>
      <th align="center">초당 처리량</th>
    </tr>
  </thead>
  <tbody>
    <tr><td align="center">1,000건</td><td align="center">4.073초</td><td align="center">약 246건/s</td></tr>
    <tr><td align="center">5,000건</td><td align="center">17.056초</td><td align="center">약 293건/s</td></tr>
    <tr><td align="center">10,000건</td><td align="center">32.897초</td><td align="center">약 304건/s</td></tr>
    <tr><td align="center">50,000건</td><td align="center">163.970초</td><td align="center">약 305건/s</td></tr>
  </tbody>
</table>

03. 테스트 결과

* 이벤트 발행량을 1,000건부터 50,000건까지 단계적으로 증가시키며 성능을 측정했습니다.
* 10,000건 이상부터 초당 약 300건의 발행 처리 속도를 기록했습니다.
* 50,000건 테스트에서 약 305건/s의 발행 처리 속도를 확인했습니다.

04. Consumer 처리 상태 확인

50,000건 테스트 이후 Kafka Consumer Group의 Partition별 Offset과 Lag을 확인했습니다.

<table>
  <thead>
    <tr>
      <th align="center">Partition</th>
      <th align="center">Current Offset</th>
      <th align="center">Log End Offset</th>
      <th align="center">Consumer Lag</th>
    </tr>
  </thead>
  <tbody>
    <tr><td align="center">0</td><td align="center">21,471</td><td align="center">21,471</td><td align="center">0</td></tr>
    <tr><td align="center">1</td><td align="center">21,142</td><td align="center">21,142</td><td align="center">0</td></tr>
    <tr><td align="center">2</td><td align="center">24,065</td><td align="center">24,065</td><td align="center">0</td></tr>
  </tbody>
</table>

모든 Partition에서 Consumer Lag 0을 확인하여 조회 시점에 미처리 메시지가 남아 있지 않음을 검증했습니다.

API 테스트 시나리오

<table>
  <thead>
    <tr>
      <th align="center">테스트 API</th>
      <th align="center">검증 항목</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">로그인 API</td>
      <td align="center">로그인 성공</td>
    </tr>
    <tr>
      <td align="center">게시글 조회 API</td>
      <td align="center">게시글 조회 성공</td>
    </tr>
    <tr>
      <td align="center">인기 검색어 API</td>
      <td align="center">인기 검색어 조회 성공</td>
    </tr>
    <tr>
      <td align="center">광고 조회 API</td>
      <td align="center">광고 조회 성공</td>
    </tr>
  </tbody>
</table>

03. 부하 테스트 결과

<table>
  <thead>
    <tr>
      <th>측정 항목</th>
      <th>측정 결과</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>최대 가상 사용자 (VUs)</td><td>50명</td></tr>
    <tr><td>총 HTTP 요청 수</td><td>5,716건</td></tr>
    <tr><td>초당 요청 수 (RPS)</td><td>31.67건/s</td></tr>
    <tr><td>평균 응답 시간</td><td>16.56ms</td></tr>
    <tr><td>중앙값 응답 시간 (Median)</td><td>18.13ms</td></tr>
    <tr><td>최소 응답 시간</td><td>1.27ms</td></tr>
    <tr><td>최대 응답 시간</td><td>234.27ms</td></tr>
    <tr><td>P90 응답 시간</td><td>27.24ms</td></tr>
    <tr><td>P95 응답 시간</td><td>29.35ms</td></tr>
    <tr><td>HTTP 요청 실패율</td><td>0%</td></tr>
    <tr><td>Check 성공률</td><td>100% (5,716 / 5,716)</td></tr>
  </tbody>
</table>




## 🛠 기술 스택

| 구분 | 기술 |
| --- | --- |
| **Backend** | Java 17, Spring Boot, Spring Security, Spring Data JPA |
| **Database** | MySQL |
| **Event Streaming** | Apache Kafka |
| **Real-time Communication** | WebSocket, STOMP |
| **Authentication** | JWT |
| **Cloud & Infrastructure** | AWS EC2, AWS S3 |
| **Container** | Docker, Docker Compose |
| **Reverse Proxy** | Nginx |
| **SSL/TLS** | Let's Encrypt |
| **CI/CD** | GitHub Actions, Docker Hub |
| **API Documentation** | Swagger UI, springdoc-openapi |
| **Build Tool** | Gradle |
| **Collaboration** | Git, GitHub |


## 👨‍💻 개발자

![BE](https://img.shields.io/badge/BE-남궁강-2E7D32?style=for-the-badge)

## 📂 Repository

### ⚙️ Backend

> [**Backend Repository**](https://github.com/Need-It-SW/Need-It-BE)

---

### 🌱 NEED IT | 필요한 물건과 나눔의 가치를 연결하다.


