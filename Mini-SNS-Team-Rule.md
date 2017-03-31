## Project management
1. versition control system<br>
   github
2. Issue/Feature tracker<br>
   github issue
3. Task manager<br>
   github project
4. team communication<br>
   slack
5. document<br>
   google docs

## Common Rule
1. 매일 오전에 10분수준의 스탠드업 미팅. (업무보고가 아니다) 10시, 최대한 개인 작업 전 진행
   <br>어제 한일
   <br>오늘 할일
2. 도움이 필요한 것을 짧게 공유.
3. 매일 오후에 회고(느낀점) 미팅. 6시
4. 우리팀 활동에 대해 잘한점, 개선할점을 이야기.
5. 팀이 모든 것을 변경할 수 있고, 지속적으로 개선하려고 노력.

## Team Rule
- 출석 : 참석하지 못할시 전날 저녁에 공유. 만약 어길시 커피한잔(스타벅스)
- daily note : 12시 전까지 작성해서 슬랙 업로드. 다음날 목표, done, ready, doing,  궁금한점, 회고 2~4줄
- 코드리뷰 : 3일에 한번은 코드리뷰를 진행
- 힘든점 이야기 : 3일에 한번 자신이 힘든 점을 이야기 하고 같이 공유
- working time : 7시까지, 7시 이후 공부 수행

## Team code convention
- editor는 자유
- commit 로그 통일
- 메소드별 주석 작성
- github tag 정하기
- 기본 카멜케이스 작성, db는 _ 로 작성  ex) getName(), board_tb
- 변수는 명사, 메소드는 동사 + 명사
- CRUD 메소드 작성법 : get(검색), update(수정), delete(삭제), create(생성)
- 같은 라인의 statement에 {} 작성
- html, css 기본 작성 룰을 따른다.
- github flow를 따른다. 기본적인 develop branch에서 개발, branch의 이름은 [기능명]-implement로 작성
ex)login-implement
tip. https://ujuc.github.io/2015/12/16/git-flow-github-flow-gitlab-flow/
- 이슈 close 이후 완성된 내용 comment
- 백로그(엑셀) 있는 것을 GITHUB이슈에 작성한다. 설명에 기능, 소요시간, 완료조건등 작성

## Design
- ui flow chart를 설계
- 백로그 작성 -> 프로젝트, 이슈, 마일스톤 작성 -> 코드
- 클래스 , 시퀀스 다이어그램을 만든다.

## Commit log Rule
- major : [], minor : ()
- 1.추가, 2.수정, 3.삭제
- Commit Tip 참조.

ex) `[1.추가] README파일 추가`, `(2.수정) README파일 수정`

#### Commit Tip.
1. 제목과 본문을 빈 행으로 분리한다.

2. 제목 행을 50자로 제한한다.

3. GitHub UI는 이런 관례를 잘 알고 있다. 만약 50자 이상을 입력하려고 시도하면 경고 표시가 나타난다.
69자 이상 제목 행이라면 다음처럼 줄임 표시가 나타난다.
50자를 기준으로 적되, 최대 상한선은 69자임을 염두에 두자.
제목 행 첫 글자는 대문자로 쓴다.

4. 제목 행 끝에 마침표를 넣지 않는다.

5. 제목 행에 명령문을 사용한다.(동사의 현재형으로 시작한다.)
 네 방을 치운다 (Clean your room)
 문을 닫는다 (Close the door)
 쓰레기를 갖다 버린다 (Take out the trash)
 본문을 72자 단위로 개행한다.

6. vim 에디터에서 72자가 넘으면 자동으로 개행이 되는 관습에서 나오게 되었다.
   어떻게 보다는 무엇과 왜를 설명한다.

7. 한글로 쓰는 것이 좋다.