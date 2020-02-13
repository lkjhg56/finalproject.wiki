- 기능 완료 사항 (개발 중인 항목은 BOLD 표시함) -

회원가입(이가영)
- 가입(Daum Library), 사용자 정보, 수정, 탈퇴
- 로그인(암호화 AES256)
- 필터

--------------2차 기능-----------------

- 이메일 인증
- 포인트 기능(회원 등급, 랭킹, 포인트 부여기준)
- 사용자가 본 시험 리스트

문제 업로드(김보경, 서종민, 이형주)
- 유저 문제

 (1) 등록, 수정, 삭제

 (2) 확인, 풀기(단일, 다중), 결과

 --------------2차 기능-----------------

 (3) 통계(통계 낼 항목 토의, 따로할지 아니면 통합하여 개발할지)

- 일반 문제

 (1) 등록, 수정, 삭제

 (2) 확인, 풀기(단일, 다중), 결과

 --------------2차 기능-----------------

 (3) 통계(통계 낼 항목 토의, 따로할지 아니면 통합하여 개발할지)


종합게시판(박성애)

 - 등록(SunEditor), 조회(검색, 네비게이터, 카테고리별 게시판), 수정, 삭제

 - 댓글(등록, 수정, 삭제)

 - 파일 등록(), 수정, 삭제



	- 기능 토의
결제 기능
- 어떻게 적용할지?

관리자 기능
- 관리자가 할 수 있는 기능, 관리자만의 새로운 기능

문제 기능 토의
- 통합 여부
- 한문제만 풀었는지 다중문제로 풀었는지 Result 결과에 넣을 것인가?
- 통계 : 넣을 것 리스트?

포인트 기능
- 포인트 부여 기준
- 회원 등급별 이름 ex)Q Beginner, Q Intermidiate(Level 1~10), Q Master

	- 디자인 토의
메인 프레임 결정 됨(로고(Q Master), 컬러(색상 개수), 메인 사진)
BootStrap을 이용
기타 사용된 라이브러리 : 
메인페이지 무엇을 놓아야 하는가?
ex) 출제된 문제 수, 동영상 강의, 총 사용자 수, 풀린 문제
헤더, 풋터
div or table



	- 설계 환경
	운영체제 : Window10
	IDE : STS 3.9.11, Eclipse
	Language  : Java 1.8, HTML5, CSS, Java Script, Ajax
	Framework : SpringFramework 5.2.2
	Database : Oracle 11g, sql Developer
	Server : Apache Tomcat 9
	Design Tool : Erdcloud, draw-io, kakaoOven
	Library : commons-fileupload, jackson, MyBatis, Maven, ojdbc6,Log4j, 
	JavaMail API, Bootstrap4, jQuery 3.4.1
	형상관리 : Git, GitHub 