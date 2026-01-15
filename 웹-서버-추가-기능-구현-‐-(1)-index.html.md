### 1. index.html

- 요구 리스트
    
    <aside>
    
    1. **index.html**
    - 로그인 하지 않아도 볼 수 있는 메인 화면, 상단 GNB에는 서비스 로고, [로그인], [회원가입] 버튼이 있음. ✅
    - 화면에는 최신(마지막으로 업로드한) 게시물의 이미지, 내용, 댓글이 있음
        - 업로드를 한번도 한적이 없을 경우 빈 화면이 보일 수 있음.
        - [좋아요] 버튼(하트)은 로그인 유무 상관 없이 누구나 여러 번 누를 때마다 +1 카운트 됨(한 사람이 여러번 누르는 것 가능) ✅
        - [댓글] 아이콘(말풍선) 옆 숫자는 댓글에 달린 갯수만큼 카운트해서 보여줌 ✅
    - 댓글
        - 게시물 아래에 댓글은 기본으로 최대 3개가 보여지고, [모든 댓글 보기] 버튼을 누르면 작성된 모든 댓글들이 펼쳐짐 ✅
        - 로그인 하지 않은 사용자는 댓글을 달 수 없음. 댓글 작성 버튼을 누르면 로그인 화면으로 이동 ✅
        - [모든 댓글보기] 버튼 옆에는 노출된 3개를 포함한 전체 댓글의 개수가 보임 ✅
        - 만약 전체 댓글 숫자가 3개 이하이면 모든 댓글보기 버튼이 노출될 필요가 없음 ✅
    - 댓글 아래 쪽으로 [이전 글], [댓글 작성], [다음 글] 버튼이 있으며 ✅
        - 최신 게시물 상태에서는 [다음 글] 버튼이 비활성화, [이전 글] 버튼은 활성화 되어 있음 ✅
        - [다음 글],  [이전 글] 버튼을 누르면 이전 글(더 예전에 작성된 글), 다음 글(더 최근에 작성된 글)로 각각 이동함 ✅
    </aside>
    

1. **업로드된 게시글이 없을 경우 빈화면 노출**
2. **[좋아요] 버튼 카운트 추가** 
    1. **LikeHandler 구현**
        
        ```java
        package webserver.handler;
        
        import db.ArticleDao;
        import webserver.HttpRequest;
        import webserver.HttpResponse;
        import webserver.config.Config;
        
        public class LikeHandler implements Handler{
            private final ArticleDao articleDao;
        
            public LikeHandler(ArticleDao articleDao) {
                this.articleDao = articleDao;
            }
        
            @Override
            public void process(HttpRequest request, HttpResponse response) {
                String idParam = request.getParameter("id");
                if (idParam != null) {
                    Long articleId = Long.parseLong(idParam);
                    articleDao.updateLikeCount(articleId);
                }
                response.sendRedirect(Config.DEFAULT_PAGE);
            }
        }
        ```
        
    2. **ArticleDao 수정**
        - 최신 1개 게시물 조회
        - 좋아요 수 카운트
        
        ```java
        // 최신 게시글 1개 조회
          public Article selectLatest() {
              String sql = "SELECT * FROM ARTICLE ORDER BY id DESC LIMIT 1";
              try (Connection connection = ConnectionManager.getConnection();
                  Statement stmt = connection.createStatement();
                  ResultSet rs = stmt.executeQuery(sql)) {
                  if (rs.next()) {
                      return new Article(
                              rs.getLong("id"),
                              rs.getString("writer"),
                              rs.getString("title"),
                              rs.getString("contents"),
                              rs.getTimestamp("createdAt").toLocalDateTime(),
                              rs.getString("imagePath"),
                              rs.getInt("likeCount")
                      );
                  }
              } catch (SQLException e) {
                  logger.error("Failed to get recent article", e);
              }
              return null;
          }
        
          // 좋아요 수 증가
          public void updateLikeCount(Long id) {
              String sql = "UPDATE ARTICLE SET likeCount = likeCount + 1 WHERE id = ?";
              try (Connection connection = ConnectionManager.getConnection();
                  PreparedStatement pstmt = connection.prepareStatement(sql)) {
        
                      pstmt.setLong(1, id);
                      pstmt.executeUpdate();
              } catch (SQLException e) {
                  throw new RuntimeException("좋아요 업데이트 실패: " + e.getMessage());
              }
          }
        ```
        
3. **[댓글] 개수 카운트 표시**
    1. **Comment 모델 구현**
        
        ```java
        package model;
        
        import java.time.LocalDateTime;
        
        public record Comment(Long id, Long articleId, String writer, String text, LocalDateTime createdAt) {
            public Comment(Long articleId, String writer, String text) {
                this(null, articleId, writer, text, LocalDateTime.now());
            }
        }
        ```
        
    
    b. **CommentDao 구현** 
    
    - 특정 게시글의 댓글 목록 조회 (최신순)
        
        ```java
        package db;
        
        import model.Comment;
        
        import java.sql.Connection;
        import java.sql.PreparedStatement;
        import java.sql.ResultSet;
        import java.sql.SQLException;
        import java.util.ArrayList;
        import java.util.List;
        
        public class CommentDao {
        
            // 특정 게시글의 댓글 목록 조회 (최신순)
            public List<Comment> findAllByArticleId(Long articleId) {
                String sql = "SELECT * FROM COMMENT WHERE articleId = ? ORDER BY id DESC";
                List<Comment> comments = new ArrayList<>();
        
                try (Connection connection = ConnectionManager.getConnection();
                     PreparedStatement pstmt = connection.prepareStatement(sql)) {
        
                    pstmt.setLong(1, articleId);
                    try (ResultSet rs = pstmt.executeQuery()) {
                        while (rs.next()) {
                            comments.add(new Comment(
                                    rs.getLong("id"),
                                    rs.getLong("articleId"),
                                    rs.getString("writer"),
                                    rs.getString("text"),
                                    rs.getTimestamp("createdAt").toLocalDateTime()
                            ));
                        }
                    }
                } catch (SQLException e) {
                    throw new RuntimeException("Failed to get comment", e);
                }
                return comments;
            }
        }
        
        ```
        
    
    c. **ArticleIndexHandler 수정**
    
    - 메인 화면 구성 변경
        
        ```java
        public class ArticleIndexHandler implements Handler {
            private static final Logger logger = LoggerFactory.getLogger(ArticleIndexHandler.class);
        
            private final ArticleDao articleDao;
            private final UserDao userDao;
            private final CommentDao commentDao;
        
            public ArticleIndexHandler(ArticleDao articleDao, UserDao userDao, CommentDao commentDao) {
                this.articleDao = articleDao;
                this.userDao = userDao;
                this.commentDao = commentDao;
            }
        
            @Override
            public void process(HttpRequest request, HttpResponse response) {
                String sessionId = request.getCookie("sid");
                User loginUser = SessionManager.getLoginUser(sessionId, AppConfig.getUserDao());
        
                try {
                    Article latest = articleDao.selectLatest();
        
                    Map<String, String> model = new HashMap<>();
                    model.put("header_items", PageRender.renderHeader(loginUser));
        
                    if (latest != null) {
                        User writer = userDao.findUserById(latest.writer());
                        List<Comment> comments = commentDao.findAllByArticleId(latest.id());
        
                        model.put("posts_list", PageRender.renderLatestArticle(latest, writer, comments.size()));
                        model.put("comment_list", PageRender.renderComments(comments));
                    } else {
                        model.put("posts_list", "<div class='post'><p class='post__article'>등록된 게시글이 없습니다.</p></div>");
                        model.put("comment_list", "");
                    }
        
                    File file = new File(Config.STATIC_RESOURCE_PATH + "/index.html");
                    String content = new String(Files.readAllBytes(file.toPath()), Config.UTF_8);
                    String renderedHtml = TemplateEngine.render(content, model);
        
                    response.sendHtmlContent(renderedHtml);
        
                } catch (IOException e) {
                    logger.error("Index rendering error: ", e);
                    response.sendError(HttpStatus.INTERNAL_SERVER_ERROR);
                }
            }
        }
        ```
        
    
    - 화면 렌더링까지 완료
    
    (사진 생략)
    
    d. **좋아요 수 핸들러 연결 (AppConfig)**
    
    ```java
    public static Map<String, Handler> getRouteMappings() {
            Map<String, Handler> mappings = new HashMap<>();
    
            mappings.put("/user/create", userHandler);
            mappings.put("/user/login", loginHandler);
            mappings.put("/user/logout", logoutHandler);
    
            mappings.put("/article/write", articleWriteHandler);
            mappings.put("/", articleIndexHandler);
            mappings.put("/index.html", articleIndexHandler);
            mappings.put("/article/like", articleLikeHandler);
    ```
    
    **구현 완료**
    
    <img width="375" height="87" alt="스크린샷 2026-01-15 오후 3 34 27" src="https://github.com/user-attachments/assets/9397775d-a3bd-424c-b053-e2f78381693e" />

    <img width="954" height="35" alt="스크린샷 2026-01-15 오후 3 34 45" src="https://github.com/user-attachments/assets/46223281-0155-4f34-b0d6-7be71b6729d5" />

    
    
4. **댓글 작성 구현**
    1. **CommentDao 저장 기능 구현**
        
        ```java
        // 댓글 작성
        public void insert(Comment comment) {
            String sql = "INSERT INTO COMMENT (articleId, writer, text, createdAt) VALUES (?, ?, ?, ?)"; 
            try (Connection connection = ConnectionManager.getConnection();
                 PreparedStatement pstmt = connection.prepareStatement(sql)) {
                
                pstmt.setLong(1, comment.articleId());
                pstmt.setString(2, comment.writer());
                pstmt.setString(3, comment.text());
                pstmt.setTimestamp(4, Timestamp.valueOf(comment.createdAt()));
                pstmt.executeUpdate();
            } catch (SQLException e) {
                throw new RuntimeException("Failed to save comment", e);
            }
        }
        ```
        
    2. **AppConfig 내 정적 파일 연결 추가**
        
        ```java
        Map<String, String> staticPages = Map.of(
                "/registration", Config.REGISTRATION_PAGE,
                "/login", Config.LOGIN_PAGE,
                "/article", Config.ARTICLE_PAGE,
                "/comment", Config.COMMENT_PAGE
        );
        ```
        
    3. **댓글 작성 핸들러 구현**
        
        ```java
        package webserver.handler;
        
        import db.CommentDao;
        import model.Comment;
        import model.User;
        import webserver.HttpRequest;
        import webserver.HttpResponse;
        import webserver.SessionManager;
        import webserver.config.AppConfig;
        import webserver.config.Config;
        
        public class CommentWriteHandler implements  Handler{
            private final CommentDao commentDao;
        
            public CommentWriteHandler(CommentDao commentDao) {
                this.commentDao = commentDao;
            }
        
            @Override
            public void process(HttpRequest request, HttpResponse response) {
                String sessionId = request.getCookie("sid");
                User loginUser = SessionManager.getLoginUser(sessionId, AppConfig.getUserDao());
        
                if (loginUser == null) {
                    response.sendRedirect("/login");
                    return;
                }
                
                String contents = request.getParameter("contents");
                String articleId = request.getParameter("articleId");
                
                commentDao.insert(new Comment(Long.parseLong(articleId), loginUser.userId(), contents));
                
                response.sendRedirect(Config.DEFAULT_PAGE);
            }
        }
        ```
        
    4. **AppConfig 내 댓글 작성 핸들러 연결**
        
        ```java
        public static Map<String, Handler> getRouteMappings() {
                Map<String, Handler> mappings = new HashMap<>();
        
                mappings.put("/user/create", userHandler);
                mappings.put("/user/login", loginHandler);
                mappings.put("/user/logout", logoutHandler);
        
                mappings.put("/article/write", articleWriteHandler);
                mappings.put("/", articleIndexHandler);
                mappings.put("/index.html", articleIndexHandler);
                mappings.put("/article/like", articleLikeHandler);
                mappings.put("/comment/write", commentWriteHandler);
        ```
        
    5. **댓글 작성 핸들러 수정**
        
        ```java
        public class CommentWriteHandler implements  Handler{
            private static final Logger logger = LoggerFactory.getLogger(CommentWriteHandler.class);
        
            private final CommentDao commentDao;
        
            public CommentWriteHandler(CommentDao commentDao) {
                this.commentDao = commentDao;
            }
        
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
        
                response.sendRedirect(Config.DEFAULT_PAGE);
            }
        }
        ```
        
    6. **comment 페이지 핸들러 추가** 
        
        ```java
        package webserver.handler;
        
        import model.User;
        import webserver.HttpRequest;
        import webserver.HttpResponse;
        import webserver.SessionManager;
        import webserver.config.AppConfig;
        import webserver.config.Config;
        
        import java.util.HashMap;
        import java.util.Map;
        
        public class CommentPageHandler implements Handler {
        
            @Override
            public void process(HttpRequest request, HttpResponse response) {
                String articleId = request.getParameter("articleId");
        
                Map<String, String> model = new HashMap<>();
                model.put("articleId", articleId);
        
                String sessionId = request.getCookie("sid");
                User loginUser = SessionManager.getLoginUser(sessionId, AppConfig.getUserDao());
        
                response.fileResponse(Config.COMMENT_PAGE, loginUser, model);
            }
        }
        ```
        

1. **로그인 하지 않은 사용자는 댓글을 달 수 없음. 댓글 작성 버튼을 누르면 로그인 화면으로 이동**
    1. **SecurityInterceptor에 댓글 작성 url 추가**
        
        ```java
        public class SecurityInterceptor {
            // 권한을 제한할 경로
            private static final List<String> restrictedPaths = List.of("/mypage", "/user/logout", "/article/write", "/comment");
        
            public static boolean preHandler(String path, User loginUser) {
                if (restrictedPaths.contains(path)) {
                    return loginUser != null;
                }
                return true;
            }
        }
        ```
        
2. **댓글 아래 기본 3개 표시** 
    1. **댓글 목록 조회 PageRender 메서드 추가**
        
        ```java
        // 댓글 목록 렌더링 (최대 3개 노출 및 모든 댓글 보기 버튼)
        public static String renderComments(List<model.Comment> comments) {
            if (comments == null || comments.isEmpty()) {
                return "<li class=\"comment__item\"><p class=\"comment__item__article\">아직 댓글이 없습니다.</p></li>";
            }
        
            StringBuilder sb = new StringBuilder();
            int totalCount = comments.size();
            int displayLimit = Math.min(totalCount, 3); // 기본 3개만 노출
        
            for (int i = 0; i < displayLimit; i++) {
                model.Comment c = comments.get(i);
                sb.append("<li class=\"comment__item\">")
                        .append("  <div class=\"comment__item__user\">")
                        .append("    <img class=\"comment__item__user__img\" src=\"/img/basic_profileImage.svg\" />")
                        .append("    <p class=\"comment__item__user__nickname\">").append(c.writer()).append("</p>")
                        .append("  </div>")
                        .append("  <p class=\"comment__item__article\">").append(c.text()).append("</p>")
                        .append("</li>");
            }
        
            // 3개를 초과할 경우에만 '모든 댓글 보기' 버튼 추가
            if (totalCount > 3) {
                sb.append("<button id=\"show-all-btn\" class=\"btn btn_ghost btn_size_m\">")
                        .append("모든 댓글 보기(").append(totalCount).append("개)")
                        .append("</button>");
            }
        ```
        
3. **[모든 댓글 보기]**
    1. **모든 댓글 보기를 위한 PageRender 내 form 변경**
        
        ```java
        StringBuilder sb = new StringBuilder();
        	  int totalCount = comments.size();
        	
        	  for (int i=0; i<totalCount; i++) {
        	      Comment c = comments.get(i);
        	
        	      String hiddenClass = (i >= 3) ? "comment__item--hidden" : "";
        	      String hiddenStyle = (i >= 3) ? "style=\"display: none;\"" : "";
        	
        	      sb.append("<li class=\"comment__item ").append(hiddenClass).append("\" ").append(hiddenStyle).append(">")
        	              .append("  <div class=\"comment__item__user\">")
        	              .append("    <img class=\"comment__item__user__img\" src=\"/img/basic_profileImage.svg\" />")
        	              .append("    <p class=\"comment__item__user__nickname\">").append(c.writer()).append("</p>")
        	              .append("  </div>")
        	              .append("  <p class=\"comment__item__article\">").append(c.text()).append("</p>")
        	              .append("</li>");
        	  }
        ```
        
    2. **index.html 모든 댓글 볼 수 있는 스크립트 추가**
        
        ```java
        </div>
            <script>
              function showAllComments() {
                  // 숨겨져 있던 모든 댓글
                  const hiddenComments = document.querySelectorAll('.comment__item--hidden');
        
                  // 각 아이템의 display를 block으로 변경하여 노출
                  hiddenComments.forEach(item => {
                      item.style.display = 'flex';
                  });
        
                  const btnContainer = document.getElementById('show-all-container');
                  if (btnContainer) {
                      btnContainer.style.display = 'none';
                  }
              }
            </script>
          </body>
        ```
        
    
4. **전체 댓글 수가 3개 이하이면 모든 댓글보기 버튼 노출 X**
    1. **댓글 수가 3개 초과할 때만 [모든 댓글 보기] 활성화를 위한 PageRender 내 수정**
        
        ```java
        // 3개를 초과할 경우에만 '모든 댓글 보기' 버튼 추가
        if (totalCount > 3) {
            sb.append("<li class=\"comment__item\" style=\"list-style: none;\">")
                    .append("  <button id=\"show-all-btn\" class=\"btn btn_ghost btn_size_m\" style=\"width: 100%;\">")
                    .append("    모든 댓글 보기(").append(totalCount).append("개)")
                    .append("  </button>")
                    .append("</li>");
        ```
        
    - 댓글 3개 이하
        
        <img width="943" height="498" alt="스크린샷 2026-01-15 오후 3 35 21" src="https://github.com/user-attachments/assets/ed8ce6be-0856-4fcd-ab41-f016ec25a4ae" />

        
    - 댓글 3개 초과
        

        <img width="941" height="579" alt="스크린샷 2026-01-15 오후 3 35 36" src="https://github.com/user-attachments/assets/37256589-95dd-4d3b-bb3b-7da2ab01aa1f" />

 
        
5. **최신 게시글 상태에서 [다음 글] 버튼 비활성화**
    
    ```java
    // [다음 글] 버튼
    if (nextId != null) {
        sb.append("    <li class=\"nav__menu__item\">")
                .append("      <a class=\"nav__menu__item__btn\" href=\"/article/index?id=").append(nextId).append("\">")
                .append("        다음 글 <img class=\"nav__menu__item__img\" src=\"./img/ci_chevron-right.svg\" />")
                .append("      </a>")
                .append("    </li>");
    } else {
        sb.append("    <li class=\"nav__menu__item disabled\"><span class=\"nav__menu__item__btn\">다음 글 없음</span></li>");
    }
    ```
    
6. **최신 게시글 상태에서 [이전 글] 버튼 활성화**
    
    ```java
    // [이전 글] 버튼
    if (prevId != null) {
        sb.append("    <li class=\"nav__menu__item\">")
                .append("      <a class=\"nav__menu__item__btn\" href=\"/article/index?id=").append(prevId).append("\">")
                .append("        <img class=\"nav__menu__item__img\" src=\"./img/ci_chevron-left.svg\" /> 이전 글")
                .append("      </a>")
                .append("    </li>");
    } else {
        // 이전 글이 없으면 비활성화 스타일 (또는 빈 태그)
        sb.append("    <li class=\"nav__menu__item disabled\"><span class=\"nav__menu__item__btn\">이전 글 없음</span></li>");
    }
    ```
    
7. **[다음 글], [이전 글]로 이동**
    
    **(?) 이동되지 않고 무한루프에 빠짐**
    
    `articleDao.selectLatest()`를 호출하고 있는데 사용자가 [이전 글]을 눌러서 `?id=10`으로 들어와도, 코드에서 항상 `selectLatest()`(가장 최신글)만 가져오게 되어 있다면 계속 똑같은 글만 보여주거나 로직이 꼬이게 됨
    
    **→ URL에 id 파라미터로 id의 글을 가져오고, 없으면 최신글을 가져오도록 로직을 분기**
    
    - ArticleIndexHandler
        
        ```java
        @Override
            public void process(HttpRequest request, HttpResponse response) {
                String sessionId = request.getCookie("sid");
                User loginUser = SessionManager.getLoginUser(sessionId, AppConfig.getUserDao());
        
                try {
                    String idParam = request.getParameter("id");
                    Article targetArticle;
        
                    if (idParam != null && !idParam.isEmpty()) {
                        targetArticle = articleDao.findById(Long.parseLong(idParam));
                    } else {
                        targetArticle = articleDao.selectLatest();
                    }
        
                    Map<String, String> model = new HashMap<>();
                    model.put("header_items", PageRender.renderHeader(loginUser));
        
                    if (targetArticle != null) {
                        User writer = userDao.findUserById(targetArticle.writer());
                        List<Comment> comments = commentDao.findAllByArticleId(targetArticle.id());
        
                        model.put("posts_list", PageRender.renderLatestArticle(targetArticle, writer, comments.size()));
                        model.put("comment_list", PageRender.renderComments(comments));
        
                        Long prevId = articleDao.findPreviousId(targetArticle.id());
                        Long nextId = articleDao.findNextId(targetArticle.id());
                        model.put("post_nav", PageRender.renderPostNav(prevId, nextId, targetArticle.id()));
        
                    } else {
                        model.put("posts_list", "<div class='post'><p class='post__article'>등록된 게시글이 없습니다.</p></div>");
                        model.put("comment_list", "");
                        model.put("post_nav", "");
                    }
        
                    File file = new File(Config.STATIC_RESOURCE_PATH + "/index.html");
                    String content = new String(Files.readAllBytes(file.toPath()), Config.UTF_8);
                    String renderedHtml = TemplateEngine.render(content, model);
        
                    response.sendHtmlContent(renderedHtml);
        
                } catch (IOException e) {
                    logger.error("Index rendering error: ", e);
                    response.sendError(HttpStatus.INTERNAL_SERVER_ERROR);
                } catch (NumberFormatException e) {
                    logger.error("Invalid ID format: ", e);
                    response.sendRedirect(Config.DEFAULT_PAGE);
                }
            }
        ```