# 단체협약 데이터베이스 시스템 구축

> 이 시스템 구축은 전국공공운수노조의 요청에 의해 진보넷이 제작하였습니다. 하지만 범용적인 단협데이터베이스 시스템을 지향하여 만들어졌습니다.
>
>이 시스템이 필요한 모든 단체는 소스를 사용하여 구축할 수 있으며, 시스템을 업그레이 하실 수 있습니다.
>* 이 프로젝트를 fork 하여 새프로젝트로 만드는 것도 허용합니다.
>* 이 프로젝트에 직접 참여 하실 수도 있습니다. 그럴경우 개발자 참여 신청을 truesig@jinbo.net 으로 해주세요.
>
>이 문서는 단체협약 데이터베이스 시스템 구축을 위해 현재까지 사용되었던 모든 기술문서들입니다.

## 1. 목표
1. 업종조직, 사업장 특성, 단체협약 조문 등 다양한 조건에 따라 수백 개의 단체협약을 검색하여 한 눈에 비교할 수 있도록 하고, 검색 내용을 저장 및 출력도 가능하도록 지원
2. 사업장별 단체교섭 준비 및 진행과정에서 타 사업장 단체협약을 손쉽게 확인할 수 있고, 여러 조건에 따라 비교하여 교섭과정에서 다양하게 활용하도록 지원.
3. 노동조합들의 종합적인 단체협약 분석, 변화과정 추적 등을 통하여 사업장별 단협 요구안 마련 및 현안 대응 등에 활용
4. 이후 데이터가 충분히 축적되면 연구자료 등으로 활용할 수 있도록 구현.

## 2. 시스템 특징
1. 조직 DB와 연계된 단체협약 데이터베이스 검색 시스템 구축.
2. 단협 조항별로 비교분석 할 수 있도록 전체단협을 모범단협을 기준으로 조항들을 분류.
3. history 관리로 데이터가 누적될 수 있도록 구축.

## 3. 시스템 개요
![시스템 개요](https://github.com/jinbonetwork/collective-agreement-database/blob/master/document/images/1.jpg?raw=true)

## 4. 목차
1. [시스템 요구사항](https://github.com/jinbonetwork/collective-agreement-database/wiki/1.-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD)
2. [시스템 설계](https://github.com/jinbonetwork/collective-agreement-database/wiki/2.-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%84%A4%EA%B3%84)
3. [필드관리 및 Taxonomy 시스템](https://github.com/jinbonetwork/collective-agreement-database/wiki/3.-%ED%95%84%EB%93%9C%EA%B4%80%EB%A6%AC-%EB%B0%8F-Taxonomy-%EC%8B%9C%EC%8A%A4%ED%85%9C)
4. [조직관리시스템](https://github.com/jinbonetwork/collective-agreement-database/wiki/4.-%EC%A1%B0%EC%A7%81%EA%B4%80%EB%A6%AC%EC%8B%9C%EC%8A%A4%ED%85%9C)
5. [회원관리시스템](https://github.com/jinbonetwork/collective-agreement-database/wiki/5.-%ED%9A%8C%EC%9B%90%EA%B4%80%EB%A6%AC%EC%8B%9C%EC%8A%A4%ED%85%9C)
6. [단체협약 DB 시스템](https://github.com/jinbonetwork/collective-agreement-database/wiki/6.-%EB%8B%A8%EC%B2%B4%ED%98%91%EC%95%BD-DB-%EC%8B%9C%EC%8A%A4%ED%85%9C)
7. [로그 및 통계 시스템](https://github.com/jinbonetwork/collective-agreement-database/wiki/7.-%EB%A1%9C%EA%B7%B8-%EB%B0%8F-%ED%86%B5%EA%B3%84-%EC%8B%9C%EC%8A%A4%ED%85%9C)

## 5. 관리자 메뉴얼
1. https://www.icloud.com/pages/0o1jbSApRzOEi7mJyWVDWayxg#%EB%A7%A4%EB%89%B4%EC%96%BC%5Fmedia