#  🎫 티켓킹 : 통합 티켓 예매 웹사이트

# ✨ 프로젝트 소개
<details>
<summary>주제</summary>
<div markdown="1">
통합 티켓예매 웹사이트
</div>
<summary>선정 이유</summary>
<div markdown="1">
* 코로나 종식 후 문화생활이 활발해지면서 온라인 예매 사이트의 이용이 빈번해졌지만,
점유율이 높은 기존 사이트들은 UI가 너무 복잡하게 되어 있어 불편함을 느끼는 경우가 많았습니다.
이에 따라, 기존 사이트들의 UI를 개선하고 다양한 REST API의 활용 방안으로 티켓 예매 사이트를 선정하게 되었습니다. <br>
* UI는 타임티켓과 메가박스를 벤치마킹하였습니다
</div>

<summary>담당 기능</summary>
<div markdown="1">
* 양서열 : 팀장, 메인페이지, 간편로그인, 마이페이지[개인정보 수정], 고객센터[공지사항], 고객센터[자주하는질문]  <br>
* 권영준 : header, footer, 관리자[공지사항 관리] <br>
* 김수진 : 상세페이지, 결제, 마이페이지[나의 예매내역], 마이페이지[나의 환불내역], 관리자[환불 관리] <br>
* 박정준 : 상세페이지, 마이페이지[나의후기] <br>
* 이종현 : 로그인, 회원가입, 고객센터[1:1문의], 관리자[API관리], 관리자[통계], 관리자[1:1문의] <br>
* 이희정 : 검색, 작품 리스트 페이지, 찜하기, 마이페이지[나의 Q&A], 마이페이지[나의 찜목록], 관리자[Q&A 관리] <br>
</div>
<summary>Used API</summary>
<div markdown="1">
* Kopis API 
[https://www.kopis.or.kr/](https://www.kopis.or.kr/por/main/main.do) 

* 공공데이터 API 
[https://www.data.go.kr/](https://www.data.go.kr/data/15000120/openapi.do?recommendDataYn=Y#/tab_layer_prcuse_exam)

* Naver SMS 
[https://api.ncloud-docs.com/](https://api.ncloud-docs.com/docs/ai-application-service-sens-smsv2)

* KakaoMap 
[https://apis.map.kakao.com/](https://apis.map.kakao.com/)

* PortOne 
[https://portone.io/korea/ko](https://portone.io/korea/ko)

</div>
</details>

# 🔹 전체 개발일정 계획
## ◾ 프로젝트 전체 일정
![image](https://github.com/AmuGeoNaHae/project-workspace/assets/132882291/3e7da34c-b323-4488-95ae-53a205b0f3d2)
## ◾ 타임라인
![image](https://github.com/AmuGeoNaHae/project-workspace/assets/132882291/8bf02aec-cb7b-4193-b08e-5aa956ef245f)


# 🔹 협업 규칙 
## ◾ Git 규칙
- 브랜치를 **Main / Update / Backup**으로 나누어 팀장이 관리
- 팀원들은 Update에서 브랜치를 새로 따서 개발하고 매일 변경 사항을 Update 브랜치에 Merge
- Update에 Merge 된 내용을 팀장이 확인 후 Backup에 Merge (매일)
- Backup에서 문제가 없으면 팀장이 Main에 Merge (이틀 간격)
- commit 메세지는 날짜(YYMMDD), 커밋한 사람 이름, 변경 내용을 넣어서 한글로 작성합니다
- 프로젝트 진행사항은 칸반보드로 관리합니다

## ◾ 코드 규칙
### - 폴더/클래스 규칙
- 폴더명/클래스명은 소문자로 작성합니다 (폴더명은 아래를 참고)
- 컨트롤러의 이름은 페이지이름+Controller로 작성합니다
- Service는 하나의 Service로 모두 관리합니다
- 페이지 별 jsp는 view폴더에 페이지 이름의 폴더를 만들어 해당 폴더 내부에 생성하여 사용합니다
- webapp/resources 아래에 페이지 별 폴더를 만들어 페이지 별로 css, js를 개별적으로 관리합니다(css, js 폴더 생성)
- DTO는 DTO 패키지 하나로 관리합니다
- 여러 페이지에서 공통으로 사용하는 기능과 자원들은 webapp/resources/common 폴더에서 관리합니다
- 여러 클래스에서 공통으로 사용하는 코드는 root패키지 아래의 common패키지에서 관리합니다

### - 각 페이지 별 폴더명
- 메인 : main
- 공연, 전시, 체험, 키즈 상세페이지 : product-list
- 상품 상세페이지(상, 하단) : detail
- 결제완료 : after-payment
- 마이페이지 : mypage
- 고객센터 : as
- 로그인 : login
- 회원가입 : join
- 관리자 : admin

### - 변수명 규칙
- DTO는 DB와의 연동성을 위해 스네이크 케이스로 작성합니다
```java
String user_id
```
- 나머지 변수, 함수, 상수의 이름에는 모두 소문자 카멜케이스를 사용합니다
```java
String userID
```
- 클래스 이름은 대문자 카멜케이스를 사용합니다

### - 화면 규칙
- 폰트 : Noto Sans
- 색상 (메인: #46c8b4/ 배경: #f4f4f4)

# 🔹 협업 환경
## ◾ 개발환경
* 개발도구  <br>
: Eclipse(ver-2023-06), VS Code
* Front-End  <br>
: HTML, CSS, JavaScript, jQuery(ver-3.7.0)
* Back-End  <br>
: Java(ver-JDK11)
* DBMS  <br>
: Oracle
* DB GUI  <br>
: SQL Developer
* Web service hosting and infrastructure  <br>
: AWS
* Framework <br>
: SpringBoot(ver-2.7.13), Spring WebClient(ver-2.7.13), Mybatis(ver-3.5.13)
* API <br>
: PortOne, kakaoMap, KOPIS 공연예술통합전산망, 공공데이터포털, Naver Simple & Easy Notification Service


## ◾ 협업도구 
- 형상관리 : Git
- 수시의견공유 : Kakaotalk
- 일정관리 : Github

# 🔹 자료_모아보기
* [스토리보드](https://drive.google.com/file/d/1dpwZ6RSm_LbYeQefhA2cu5Wa-EyjZf3r/view?usp=sharing)
* [발표PPT](https://drive.google.com/file/d/157JN0OymTJTJ5l0VPaxA94YwXgVSyFiR/view?usp=sharing)
* [🚀 티켓킹_바로가기](http://3.39.232.202/main)