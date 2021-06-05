# 📌 프로젝트 요구 사항
Bare minimum, Advanced를 모두 구현 완료하였고 Nightmare에서 일부 구현하였습니다.    

<br/>

## 💡 Bare minimum requirements
### 0. Landing(서비스 소개)
* 서비스 소개(interaction 구현)
### 1. Login(로그인)
* OAuth 인증 로그인(google, github)
* 이메일을 이용한 passwordless 방식 로그인 (nodemailer)
### 2. Profile(프로필)
* 내 프로필 정보 조회
* 프로필 정보 수정
### 3. Recruit(팀원모집)
* 팀원모집 게시글 리스트 조회(infinite scroll 구현)
* 팀원모집 게시글 내용 조회
* 게시글 작성 / 수정 / 삭제
* 게시글 내에서 댓글 작성 / 삭제
### 4. Project(프로젝트)
* 내가 속해있는 프로젝트 리스트 조회
* 프로젝트 생성
* 생성한 프로젝트에 팀원 초대(nodemailer)
* 프로젝트 수정 / 삭제
### 5. Workspace(협업 툴)
* Chat(채팅)
   * 팀원들과 채팅(대화)하기
* Tasks(칸반보드, 캘린더)
   * task 생성 / 수정 / 삭제
      * 할일, 세부 내용 작성
      * 일정(시작일~종료일) 작성
      * 체크리스트 작성
      * task에 assignees 설정(참여자 등록)
      * task에 댓글 작성 / 삭제
   * task를 box로 그룹화
   * drag and drop 가능
   * 기간이 있는 task를 달력에서 조회 가능
* member
   * 프로젝트에 새로운 팀원 초대

<br/>

## 💡 Advanced

### 1. Login(로그인)
* refresh token을 cookie에 저장
* refresh token을 사용하여 새로운 access token 발급
### 2. Profile(프로필)
* 프로필 이미지 업로드
* 프로필 정보 조회시, 현재 작업중인 프로젝트 리스트 조회 가능
* 다른 유저의 프로필 정보 조회 가능
### 3. Recruit(팀원모집)
* 특정 stack으로 게시글 검색 가능
* 게시글 이미지 업로드
### 5. Workspace(협업 툴)
* Chat(채팅)
   * 채팅방 생성 / 수정 / 삭제
   * 채팅방 이동 가능
   * 채팅방을 infinite scroll로 구현
* Tasks(칸반보드, 캘린더)
   * 파트 생성 / 수정 / 삭제
   * 파트 이동 가능
   * 다른 유저가 작업시 그 부분은 block 처리

<br/>

## 💡 Nightmare

### 3. Recruit(팀원모집)
* 책갈피 기능(게시글 즐겨찾기)
* 글 등록할 때 작성자 정보중 핸드폰 번호를 안심번호로 변경 가능
* 프로젝트 참여를 위해 작성자에게 DM으로 대화하기
### 5. Workspace(협업 툴)
* Chat(채팅)
   * 채팅에서 이미지, 파일 전송 가능
   * mention 기능
   * DM 기능
* Tasks(칸반보드, 캘린더)
   * 달력에서도 task 생성 / 수정 / 삭제 가능
* zoom(webRTC)
   * 화상회의 기능 추가
### 6.  ETC
* 도움말
   * workspace을 처음 이용하는 유저를 위한 도움말 띄우기
* 알람 기능
   * workspace에서 다른 팀원의 action에 대한 알람, 채팅 알람 등을 구현
* 결제 시스템
   * 과금 유저, 무과금 유저 차이점 두기
* 고객 센터
   * 서비스 피드백 + 발전을 위한 소통 창구 만들기