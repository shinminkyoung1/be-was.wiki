## 4. index.html
1. **로그인 후 메인 화면, 상단 GNB에 ‘안녕하세요, {닉네임}님!’이라는 메세지가 추가됨**
    
    render 멘트 변경
    
    ```java
    public static String renderHeader(User loginUser) {
            StringBuilder sb = new StringBuilder();
    
            if (loginUser != null) {
                // 로그인 상태: 글쓰기 + 이름(마이페이지) + 로그아웃
                // [사용자 이름] 클릭 시 마이페이지 이동
                sb.append("<li class=\"header__menu__item\">")
                        .append("<a class=\"btn btn_ghost btn_size_s\" href=\"/mypage\">") // 여기서 링크 시작
                        .append("<strong>").append("안녕하세요, ").append(loginUser.name()).append("님!</strong>")
                        .append("</a>") // 링크 끝
                        .append("</li>");
    ```
    

**결과**

<img width="957" height="165" alt="스크린샷 2026-01-15 오후 6 25 47" src="https://github.com/user-attachments/assets/a3f6f325-0d31-495c-a922-46232af37786" />


## 5. comment.html

1. **댓글을 작성하고 [작성 완료]를 누르면 보고 있던 게시물 화면으로 이동함** 
    
    현재 작성 완료하면 가장 최근 게시물 화면으로 이동함
    
    작성 완료 후 보고있던 게시물로 돌아가려면, 댓글 작성 요청 시점에 어떤 게시물이었는지(articleId)를 함께 보내고, 서버에서 해당 ID를 이용해 상세 페이지로 리다이렉트 해야함
    
    1. **html에서 데이터 전달**
        
        ```java
        <h2 class="page-title">댓글 작성</h2>
        <form class="form" action="/comment/write" method="POST">
          <input type="hidden" name="articleId" value="{{articleId}}">
        ```
        
    2. **CommentWriteHandler에서 리다이렉트 수정**
        
        ```java
        @Override
        public void process(HttpRequest request, HttpResponse response) {
            String sessionId = request.getCookie("sid");
            User loginUser = SessionManager.getLoginUser(sessionId, AppConfig.getUserDao());
        
            String contents = request.getParameter("contents");
            String articleIdStr = request.getParameter("articleId");
        
            if (articleIdStr == null || articleIdStr.isEmpty()) {
                logger.error("Failed to send articleId");
                response.sendRedirect(Config.DEFAULT_PAGE);
                return;
            }
        
            try {
                Long articleId = Long.parseLong(articleIdStr);
                commentDao.insert(new Comment(articleId, loginUser.userId(), contents));
            } catch (NumberFormatException e) {
                logger.error("Not correct format to articleId: {}", articleIdStr);
            }
        
            response.sendRedirect("/article/index?id=" + articleIdStr);
        }
        ```


## 6. write.html
    1. **파일을 첨부하지 않으면 글을 입력했더라도 게시물이 작성되지 않도록 함**
        1. **ArticleWriteHandler 검증 로직 추가**
            
            ```java
            @Override
            public void process(HttpRequest request, HttpResponse response) {
                String sessionId = request.getCookie("sid");
                User loginUser = SessionManager.getLoginUser(sessionId, userDao);
            
                if (loginUser == null) {
                    response.sendRedirect("/login");
                    return;
                }
            
                String title = request.getParameter("title");
                String contents = request.getParameter("contents");
                String writer = loginUser.userId();
                String imagePath = null;
            
                for (MultipartPart part : request.getMultipartParts()) {
                    if (part.isFile() && "image".equals(part.name()) && part.data().length > 0) {
                        imagePath = saveUploadedFile(part);
                    }
                }
                
                // 이미지 첨부 여부 검증
                if (imagePath == null || imagePath.isEmpty()) {
                    logger.warn("Article write failed: Image is missing.");
                    response.addHeader("Set-Cookie", "article_error=no_image; Path=/; Max-Age=5");
                    response.sendRedirect(Config.ARTICLE_PAGE);
                    return;
                }
            ```
            
        2. **html 내 스크립트 알림 추가**
            
            ```java
            <script>
                  function getCookie(name) {
                    const value = `; ${document.cookie}`;
                    const parts = value.split(`; ${name}=`);
                    if (parts.length === 2) return parts.pop().split(';').shift();
                  }
            
                  const articleError = getCookie('article_error');
            
                  if (articleError === 'no_image') {
                      alert("이미지를 반드시 첨부해야 게시글을 작성할 수 있습니다.");
                      // 확인 후 쿠키 즉시 만료
                      document.cookie = "article_error=; Path=/; Max-Age=0";
                  }
                </script>
            ```
            
    
    **결과**
    
    <img width="948" height="231" alt="스크린샷 2026-01-15 오후 6 27 37" src="https://github.com/user-attachments/assets/1b9cde21-d744-466d-86b6-c569bad157e6" />

    
