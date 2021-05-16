# 📌 프로젝트 요구 사항

### Bare minimum requirements
* 로그인
   * OAuth 인증 로그인(google, github)
   * 이메일을 이용한 passwordless 방식 로그인 (nodemailer)
* profile(유저 프로필)
   * 프로필 상세 정보 조회
   * 프로필 수정
* recruit(팀원모집)
   * 팀원모집 리스트 조회
   * 팀원모집 세부 정보 조회
   * 팀원모집 작성
* project(프로젝트-레시피)
   * 프로젝트 리스트 조회
   * 프로젝트 생성
* workspace
   * calendar
      * task들을 날짜별로 조회
      * 일정 변경 가능
   * kanban
      * task 생성/수정/삭제
         * 할일, 세부 내용 작성
         * 일정(시작일~종료일) 작성
         * 체크리스트 작성
      * 그룹별로 task 조회(part, task box)
         * drag and drop 가능
   * member
      * 프로젝트에 참여하는 팀원 정보 조회
   * chat
      * 팀원들과 채팅 가능

### Advanced
* profile(유저 프로필)
   * 이미지 업로드
* recruit
   * 책갈피 기능
   * 이미지 업로드
   * 글 등록시 핸드폰 번호를 안심번호로 자동 변경
* chat
   * 채팅방 나누기


### Nightmare
* recruit
   * [지원하기] 버튼 추가
   * [workspace] 외에도 DM으로 대화하기
* workspace
   * 알람 기능
   * chat
      * 채팅에서 이미지, 파일 전송 가능
      * DM기능 추가
   * zoom
      * 화상회의 기능