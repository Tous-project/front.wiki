# Tous

tours to us(Traveling Of Universe to us)

## 협업 방식

- 모든 문서관리는 Github에서 하도록
- 프로젝트 관련 알림를 위한 툴은? (e.g. slack, kakaotalk 등)
- Github에서의 협업 방식
    - branch 전략
    - review, merge 방식
    - eslint, prettier

## 기술 스택

### Front-End
- language: [typescript](https://www.typescriptlang.org/)
- style: [chakra ui](https://chakra-ui.com/)
- framework: [React](https://ko.reactjs.org/)
- data visualization: [d3.js](https://github.com/d3/d3)

### Back-End
- language: [python](https://www.python.org/)
- framework: [FastAPI](https://fastapi.tiangolo.com/)

## 배포
- AWS Lightsail 사용하여 개발 및 PoC
- Github Actions를 사용하여 CI 환경 구성
- Webhook을 사용하여 CD 환경 구성

## 역할
- 백엔드, 프론트엔드 구분 없이 다같이 참여 (프로젝트의 전체 흐름을 파악하기 위해서)

## 1차 목표
- 제한된 환경에서 제 3자에게 시연할 수 있을 정도
    - 고정된 데이터에서 보여주기
- 데드라인
    - 22년 12월 30일까지

## Release

### v0.1.a
- 지도 그리기
    - 서울의 임의의 3개 구를 선택해서 각자 지도 그리기
        - 서영: 강남
        - 도희: 성동
        - 미르: 강북
    - merge
    - 확대 / 축소 기능
    - 지정된 좌표에 선 그리기
        - 가능하면 애니메이션도
- 게시판 기능 (post), 팝업(get)
    - 게시판 생성 / 수정 / 삭제
    - 지도에 그려져 있는 선과 연동

### v0.1.a 이후
- 이미지에서 원하는 데이터 뽑아내기
- 지도 주기적으로 업데이트 되어야 함
- 필터링 조건 (사용자가 없을때 / 많을때)
- 이미지 용량 처리 (압축?)

## Reference

### 지도 데이터

- [**http://www.gisdeveloper.co.kr/?p=2332**](http://www.gisdeveloper.co.kr/?p=2332)
- 기타
    - [https://www.ngii.go.kr/world/mapdownload05.html](https://www.ngii.go.kr/world/mapdownload05.html)
    - [http://data.nsdi.go.kr/dataset](http://data.nsdi.go.kr/dataset)

### mapshaper (지도 데이터 변환)

- [mapshaper](https://mapshaper.org/)

### d3 사용관련 참고 자료 (d3.js)

- [https://myhappyman.tistory.com/97](https://myhappyman.tistory.com/97)
- [https://teeeeeeemo.tistory.com/35](https://teeeeeeemo.tistory.com/35)
    
### load with python

- https://gis.stackexchange.com/questions/113799/reading-shapefile-in-python