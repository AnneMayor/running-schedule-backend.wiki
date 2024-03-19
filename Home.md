# 서비스 소개
안녕하세요. 달리기를 사랑하는 사람들을 위한 플랫폼 `잇츠러닝타임`입니다.<br>
대회 정보부터 시작하여 달리기에 대한 다양한 정보를 확인해보실 수 있습니다.<br>
추후 커뮤니티 기능까지 넣을 예정이니 많은 사랑과 관심 부탁드려요~😉<br>


# 아키텍처
- 자세한 사항은 [아키텍처](https://github.com/AnneMayor/running-schedule/wiki/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98) 페이지를 확인해주세요.


# ERD
![its_running_time_erd](https://github.com/AnneMayor/running-schedule-backend/assets/15176192/dea630ef-2b4b-4c33-8ccc-ba6b49b02810)


# 서비스 flow
## 배치
- [마라톤 대회 정보 Crawling](https://github.com/AnneMayor/running-schedule-backend/wiki/%EB%A7%88%EB%9D%BC%ED%86%A4-%EB%8C%80%ED%9A%8C-%EC%A0%95%EB%B3%B4-Crawling)

## 사용자
- [마라톤 대회 정보 조회](https://github.com/AnneMayor/running-schedule-backend/wiki/%EB%A7%88%EB%9D%BC%ED%86%A4-%EB%8C%80%ED%9A%8C-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C)

## 어드민
- [마라톤 대회 정보 입력](https://github.com/AnneMayor/running-schedule-backend/wiki/%EB%A7%88%EB%9D%BC%ED%86%A4-%EB%8C%80%ED%9A%8C-%EC%A0%95%EB%B3%B4-%EC%9E%85%EB%A0%A5)


# 테스트
- 개발 시 단위테스트 및 통합테스트 코드 작성으로 검증을 하고 있습니다.(각 모듈별 test 패키지 코드 확인)
- local 환경에서 실제 동작하는지 서버 실행 후 API 호출 테스트를 실행하고 있습니다.