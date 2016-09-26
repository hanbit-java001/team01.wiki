서비스에 맞는 기능 정의
#   서비스명 : BlogService
*  서비스 역할 : +1: 블로그 기본 기능 제공

### 기능
* 글 추가:addWrite
* 글 수정:modifyWrite
* 글 삭제:removeWrite
* 글 목록 조회:listWrite
* 글 상세 조회:getDetailWrite

#  서비스명 : ReplyService
*  서비스 역할 : +1: 블로그 댓글 기능 제공

### 기능
* 글에 댓글 달기:addReply
* 글에 댓글 수정:modifyReply
* 글에 댓글 삭제:removeReply

#  서비스명 : PageService
*  서비스 역할 : +1: 블로그 글 및 댓글 페이지 기능 제공

### 기능
* 페이지:pagination

***
가능할시
* 블로그 안부 게시판 작성
