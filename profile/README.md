# 신한투자증권 프로디지털아카데미 6기 최우수 프로젝트

<img src="../images/modular1-logo.png" alt="모듈러1 로고"/>

Block UI 기반 알고리즘 트레이딩 서비스 **"Modular1"**

### Team Member

|                                                    김지연                                                     |                                                     김준호                                                     |                                                    이광해                                                     |                                                     임채연                                                     |
| :-----------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------: |
|                                                  PM, Backend                                                  |                                                     Infra                                                      |                                                   Frontend                                                    |                                                    Backend                                                     |
| <img src="https://avatars.githubusercontent.com/u/72553506?v=4" alt="김지연 프로필" width="180" height="180"> | <img src="https://avatars.githubusercontent.com/u/154494090?v=4" alt="김준호 프로필" width="180" height="180"> | <img src="https://avatars.githubusercontent.com/u/62276222?v=4" alt="이광해 프로필" width="180" height="180"> | <img src="https://avatars.githubusercontent.com/u/127868594?v=4" alt="임채연 프로필" width="180" height="180"> |
|                                [todayiswindy](https://github.com/todayiswindy)                                |                                [Mr-Tongyoung](https://github.com/Mr-Tongyoung)                                 |                                     [Panghae](https://github.com/Panghae)                                     |                                    [isyoudwn](https://github.com/isyoudwn)                                     |

### Tech Stack

| 구분         | 활용 기술                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| :----------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **기획**     | ![Notion](https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white)                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **UI/UX**    | ![Figma](https://img.shields.io/badge/Figma-FF7262?style=for-the-badge&logo=figma&logoColor=white)                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **FE**       | ![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white) ![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge&logo=radix-ui&logoColor=white)                                                                                                                                                                                                                       |
| **BE**       | ![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white) ![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)                                                                                                           |
| **Database** | ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)                                                                                                                                                                                                                                                    |
| **Server**   | ![Amazon EKS](https://img.shields.io/badge/Amazon%20EKS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white) ![Amazon ECR](https://img.shields.io/badge/Amazon%20ECR-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white) |
| **API**      | ![한국투자증권 API](https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%ED%88%AC%EC%9E%90%EC%A6%9D%EA%B6%8C%20API-005BAC?style=for-the-badge&logo=api&logoColor=white)                                                                                                                                                                                                                                                                                                                                                                                                      |

# 프로젝트 소개

## 1. 서비스 소개

- 목표
  - 사용자는 코딩 지식이 없어도 자연어 기반 조건 블록 조합을 통해 원하는 전략을 구성할 수 있다.
  - 실행한 전략은 실시간으로 지표를 감시하고, 조건 충족 시 자동으로 매매 주문이 실행된다.
- 기대 효과
  - **알고리즘 트레이딩 진입장벽 완화** : 코딩 지식이 없는 투자자도 자연어 기반 블록을 조합해 직관적으로 전략을 설계하고 실행할 수 있음.
  - **기존 자동감시주문 서비스 한계 극복** : 제공되는 지표가 제한적이거나, 지표 간 조합이 불가능해 원하는 전략을 구현하기 어려웠던 불편함을 해소할 수 있음.
  - **기회의 손실 최소화** : 사용자가 조건을 충족하는 시점을 직접 모니터링하지 않아도 자동으로 주문을 실행해 놓치는 매매를 방지할 수 있음.

## 2. 주요 기능

- **내 계좌 요약 대시보드**: 자산 현황, 수익률, 주문 내역을 한 화면에서 모니터링합니다.
  ![내 계좌 요약 대시보드](../images/account.gif)
- **전략 실행/중지**: 전략별 상태를 확인하고 실행하거나 중지할 수 있습니다.
  ![전략 실행 및 중지](../images/run-stop-strategy.gif)
- **전략 목록**: 다수의 전략을 조회하고 핵심 지표를 비교할 수 있습니다.
  ![전략 화면](../images/strategy-interface.gif)
- **템플릿 기반 빠른 생성**: 기존 전략과 원클릭 템플릿을 활용해 신규 전략을 몇 번의 클릭으로 배포합니다.
  ![원클릭 템플릿 생성](../images/one-click-template.gif)

## 3. 아키텍처

![서비스 아키텍처](../images/architecture.webp)

## 4. 데이터 파이프라인

### 4.1 초기 데이터 구축

![초기 데이터 구축](../images/initial-data.png)

### 4.2 실시간 시세 및 일봉 파이프라인

![실시간 시세 및 일봉 파이프라인](../images/pipeline.png)

## 5. 주요 이슈

### 5.1. 프론트엔드

![프론트엔드 이슈 1](../images/frontend-issue-01.png)
![프론트엔드 이슈 2](../images/frontend-issue-02.png)
![프론트엔드 이슈 3](../images/frontend-issue-03.png)

### 5.2. 백엔드

![백엔드 이슈 1](../images/backend-issue-01.png)
![백엔드 이슈 2](../images/backend-issue-02.png)

### 5.3. 인프라

![인프라 이슈 1](../images/infra-issue-01.png)
![인프라 이슈 2](../images/infra-issue-02.png)
