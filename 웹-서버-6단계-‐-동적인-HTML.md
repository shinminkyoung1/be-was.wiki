

### 세션 식별 로직 구현

- **[1단계] 로그인 상태 판별 유틸리티 구현**

현재 SessionManager에 있는 `getSessionUser()`

```java
public static User getSessionUser(String sessionId) {
    SessionEntry entry = SessionDatabase.find(sessionId);
    if (entry == null) return null;

    if (isExpired(entry)) {
        SessionDatabase.remove(sessionId);
        return null;
    }

    entry.updateLastAccessedTime();
    return entry.getUser();
}
```

`/webserver/enging/SessionManager.java`

```java
public static User getLoginUser(HttpRequest request) {
    String sessionId = request.getCookie("sid");

    if (sessionId == null) {
        return null;
    }

    return getSessionUser(sessionId);
}
```

<aside>

**(?) 세션을 통한 유저와 요청을 통한 유저를 알아내는 클래스의 분리를 두어야 하는가**

→ getSessionUser로 데이터를 전달하기 위한 클래스를 만들어야 함

- `getSessionUser(sessionId)`
    
    데이터 중심, ID 문자열을 주면 DB 조회로 만료를 체크하고 유저를 반환
    
- `getLoginUser(request)`
    
    HTTP 통신 중심, 요청 객체 전체를 주면 거기서 쿠키를 찾고, 쿠키 안의 ID를 꺼내서 `getSessionUser()`로 전달하는 것으로 역할 분담
    
</aside>

- 전달을 위한 유틸리티 코드 (2개)
    
    ```java
    public static User getSessionUser(String sessionId) {
        SessionEntry entry = SessionDatabase.find(sessionId);
        if (entry == null) return null;
    
        if (isExpired(entry)) {
            SessionDatabase.remove(sessionId);
            return null;
        }
    
        entry.updateLastAccessedTime();
        return entry.getUser();
    }
    
    public static User getLoginUser(HttpRequest request) {
        String sessionId = request.getCookie("sid");
    
        if (sessionId == null) {
            return null;
        }
    
        return getSessionUser(sessionId);
    }
    ```
    

### 로그인 상태열 `index.html` 분기 처리

- **[2단계] index.html 동적 변환 로직**
    - 사용자가 로그인 상태일 경우 /index.html에서 사용자 이름을 표시해 준다.
    - 사용자가 로그인 상태가 아닐 경우 /index.html에서 [로그인] 버튼을 표시해 준다.
    - 로그인 상태에서 사용자 이름을 클릭하는 경우 유저의 개인정보 수정 페이지('/mypage')로 연결된다. 로그인 상태가 아닐 경우 해당 페이지에는 접근할 수 없다(회원 가입 또는 로그인 페이지 등으로 Redirection).

1. **index.html 치환자 삽입**
    
    현재 로그인 됐을 때의 index.html이랑 로그인 안 됐을 때의 index.html이 다름 → **정적 응답 방식**
    
    이를 동적으로 바뀌게 만드는 것
    
    → StringBuilder를 활용해 동적으로 생성
    
    - 기존 (정적 방식) header 구현
        
        ```java
        <header class="header">
          <a href="/"><img src="./img/signiture.svg" /></a>
          <ul class="header__menu">
            <li class="header__menu__item">
              <a class="btn btn_contained btn_size_s" href="/login">로그인</a>
            </li>
            <li class="header__menu__item">
              <a class="btn btn_ghost btn_size_s" href="/registration">
                회원 가입
              </a>
            </li>
          </ul>
        </header>
        ```
        
    
    - 치환자(Placeholder)로 변경
        
        ```java
        <header class="header">
          <a href="/"><img src="./img/signiture.svg" /></a>
          <ul class="header__menu">
            {{header_items}} // 치환자
          </ul>
        </header>
        ```
        
    
2. **동적 분기 로직 구현**
    - StringBuilder를 활용해 동적 메뉴 조립
        
        `/webserver/engine/pageRender.java`
        
        ```java
        package webserver.engine;
        
        import model.User;
        
        public class PageRender {
            public static String renderHeader(User loginUser) {
                StringBuilder sb = new StringBuilder();
        
                if (loginUser != null) {
                    // 로그인 상태: 글쓰기 + 이름(마이페이지) + 로그아웃
                    sb.append("<li class=\"header__menu__item\">")
                            .append("<strong>").append(loginUser.name()).append("님</strong>")
                            .append("</li>")
                            .append("<li class=\"header__menu__item\">")
                            .append("<a class=\"btn btn_ghost btn_size_s\" href=\"/mypage\">")
                            .append("<a class=\"btn btn_contained btn_size_s\" href=\"/article\">글쓰기</a>")
                            .append("</a></li>")
                            .append("<li class=\"header__menu__item\">")
                            .append("<a class=\"btn btn_ghost btn_size_s\" href=\"/user/logout\">로그아웃</a>")
                            .append("</li>");
                } else {
                    // 비로그인 상태: 로그인 + 회원가입
                    sb.append("<li class=\"header__menu__item\">")
                            .append("<a class=\"btn btn_contained btn_size_s\" href=\"/login\">로그인</a>")
                            .append("</li>")
                            .append("<li class=\"header__menu__item\">")
                            .append("<a class=\"btn btn_ghost btn_size_s\" href=\"/registration\">회원 가입</a>")
                            .append("</li>");
                }
                return sb.toString();
            }
        }
        ```
        
3. **RequestHandler 연결**
    - 마이페이지 접근 제어
        
        `/webserver/engine/RequestHandler.java`
        
        ```java
        public void run() {
            logger.debug("New Client Connect! Connected IP : {}, Port : {}", connection.getInetAddress(),
                    connection.getPort());
        
            try (InputStream in = connection.getInputStream(); OutputStream out = connection.getOutputStream()) {
                // 요청 객체 생성
                HttpRequest request = new HttpRequest(in);
        
                // 응답 객체 생성
                HttpResponse response = new HttpResponse(out);
        
                User loginUser = null;
                String sid = request.getCookie("sid");
        
                if (sid != null) {
                    db.SessionEntry entry = db.SessionDatabase.find(sid);
        
                    if (entry != null) {
                        loginUser = entry.getUser();
                    }
                }
        
                String path = request.getPath();
                if (path == null) return;
        
                if (path.equals("/mypage") && loginUser == null) {
                    logger.debug("Unauthorized access to /mypage.");
                    response.sendRedirect("/login");
                    return;
                }
        
                // 경로에 맞는 핸들러 있는지 확인
                Handler handler = RouteGuide.findHandler(path);
        
                if (handler != null) {
                    // 핸들러 있으면 해당 로직 수행
                    handler.process(request, response);
                } else {
                    // 없으면 정적 파일 서빙
                    response.fileResponse(resolveStaticPath(path), loginUser);
                }
        
            } catch (IOException e) {
                logger.error(e.getMessage());
            }
        }
        ```
        

- `/webserver/engine/HttpResponse.java`
    - `fileResponse()`
        - 동적 상태 처리에 따라 치환값 삽입
        
        ```java
        public void fileResponse(String url, User loginUser) {
            File file = new File(Config.STATIC_RESOURCE_PATH + url);
            if (!file.exists() || file.isDirectory()) {
                sendError(HttpStatus.NOT_FOUND);
                return;
            }
        
            try {
                byte[] body = Files.readAllBytes(file.toPath());
        
                // 동적 HTML 처리
                if (url.endsWith(".html")) {
                    String content = new String(body, Config.UTF_8);
                    String headerHtml = PageRender.renderHeader(loginUser);
                    content = content.replace("{{header_items}}", headerHtml);
        
                    logger.debug("Rendering HTML for user: {}", loginUser != null ? loginUser.name() : "Guest");
                    body = content.getBytes(Config.UTF_8);
                }
        
                addHeader("Content-Type", MimeType.getContentType(HttpRequestUtils.getFileExtension(url)) + ";charset=" + Config.UTF_8);
                addHeader("Content-Length", String.valueOf(body.length));
        
                writeResponse(HttpStatus.OK, body);
            } catch (IOException e) {
                logger.error("Error while serving file {}: {}", url, e.getMessage());
                sendError(HttpStatus.INTERNAL_SERVER_ERROR);
            }
        }
        ```
        

**결과**

- 비로그인 상황
    
    <img width="1045" height="87" alt="스크린샷 2026-01-07 오후 9 41 51" src="https://github.com/user-attachments/assets/807f5177-eb75-405d-8e12-4e0de1e0e015" />

    
- 로그인 상황
    
    <img width="1052" height="92" alt="스크린샷 2026-01-07 오후 9 42 11" src="https://github.com/user-attachments/assets/0a55e652-c380-4228-afeb-6c5fb351584c" />

    

### 마이페이지 접근 권한 체크 & 비로그인 시 리다이렉션 처리

- **[3단계] 마이페이지 접근 제어 및 리다이렉션**
    
    
    현재 구조 상 HTML 태그가 중첩되어있음
    
    (현재 구조로는 마이페이지 링크 안에 글쓰기 버튼이 들어가 있음)
    
    → 수정
    
    `/webserver/PageRender.java`
    
    ```java
    package webserver.engine;
    
    import model.User;
    
    public class PageRender {
        public static String renderHeader(User loginUser) {
            StringBuilder sb = new StringBuilder();
    
            if (loginUser != null) {
                // 로그인 상태: 글쓰기 + 이름(마이페이지) + 로그아웃
                // [글쓰기] 버튼
                sb.append("<li class=\"header__menu__item\">")
                        .append("<a class=\"btn btn_contained btn_size_s\" href=\"/article\">글쓰기</a>")
                        .append("</li>");
    
                // [사용자 이름] 클릭 시 마이페이지 이동
                sb.append("<li class=\"header__menu__item\">")
                        .append("<a class=\"btn btn_ghost btn_size_s\" href=\"/mypage\">") // 여기서 링크 시작
                        .append("<strong>").append(loginUser.name()).append("님</strong>")
                        .append("</a>") // 링크 끝
                        .append("</li>");
    
                // [로그아웃] 버튼
                sb.append("<li class=\"header__menu__item\">")
                        .append("<a class=\"btn btn_ghost btn_size_s\" href=\"/user/logout\">로그아웃</a>")
                        .append("</li>");
            } else {
                // 비로그인 상태: 로그인 + 회원가입
                sb.append("<li class=\"header__menu__item\">")
                        .append("<a class=\"btn btn_contained btn_size_s\" href=\"/login\">로그인</a>")
                        .append("</li>")
                        .append("<li class=\"header__menu__item\">")
                        .append("<a class=\"btn btn_ghost btn_size_s\" href=\"/registration\">회원 가입</a>")
                        .append("</li>");
            }
            return sb.toString();
        }
    }
    ```
    
    1. **로그인 상태에서 사용자 이름을 클릭하는 경우 유저의 개인정보 수정 페이지('/mypage')로 연결**
        - `webserver/engine/RequestHandler.java` 요청에 따른 페이지 분기
            
            ```java
            private String resolveStaticPath(String path) {
                if (path.equals("/") || path.isEmpty()) {
                    return Config.DEFAULT_PAGE;
                }
                if (path.equals("/registration")) {
                    return Config.REGISTRATION_PAGE;
                }
                if (path.equals("/login")) {
                    return Config.LOGIN_PAGE;
                }
                if (path.equals("/mypage")) {
                    return Config.MY_PAGE;
                }
                return path;
            }
            ```
            
        - 리팩 후 스위치문으로 변경
            
            ```java
            private String resolveStaticPath(String path) {
                return switch (path) {
                    case "/", "" -> Config.DEFAULT_PAGE;
                    case "/registration" -> Config.REGISTRATION_PAGE;
                    case "/login" -> Config.LOGIN_PAGE;
                    case "/mypage" -> Config.MY_PAGE;
                    default -> path;
                };
            }
            ```
            
        <img width="1058" height="730" alt="스크린샷 2026-01-07 오후 9 42 37" src="https://github.com/user-attachments/assets/c4c0fa2d-4ed8-4389-b1f6-327cfe17f37b" />

        
        
    2. **로그인 상태가 아닐 경우 해당 페이지에는 접근할 수 없다(회원 가입 또는 로그인 페이지 등으로 Redirection)**
        
        
        - 주소창에 /mypage를 입력했는데, loginUser가 없는 상황이라면 로그인 페이지로 리다이렉션
        
        `/webserver/engine/RequestHandler.java`
        
        ```java
        if (path.equals("/mypage") && loginUser == null) {
            logger.debug("Unauthorized access to /mypage.");
            response.sendRedirect("/login");
            return;
        }
        ```
        <img width="1053" height="134" alt="스크린샷 2026-01-07 오후 9 43 03" src="https://github.com/user-attachments/assets/b8e40f33-dc90-406a-868b-0c18c8b66a7f" />

        
        
        <aside>
        
        **(?) 이걸 RequestHandler에 두는 게 맞는가?**
        
        특정 페이지의 비즈니스 로직을 넣는 게 맞는 것인가에 대한 고민
        
        **방법 1) 별도의 Handler로 분리**
        
        **방법 2) Filter/Interceptor 개념 도입**
        
        → 권한 체크만 전담하는 영역을 따로 두는 것
        
        </aside>
        

### 사용자 이름 동적 주입 (StringBuilder 활용)

- **[4단계] StringBuilder를 활용한 템플릿 처리**
    
    
    - **성능 최적화**: 불변 객체인 `String` 대신 가변 버퍼인 `StringBuilder`를 사용하여 대량의 HTML 조립 시 메모리 낭비를 방지
    - **유연성 확보**: `{{header_items}}`라는 치환자를 사용함으로써, 디자인(HTML)과 로직(Java)을 분리하여 관리
    - **개인화**: 모든 사용자가 같은 `index.html`을 보던 정적 방식에서, 로그인한 사용자의 이름을 실시간으로 주입하는 **동적 응답**으로 진화

### 템플릿 엔진 구조 설계 (추가)

**(?)**

현재 구조는 {{header_items}} 하나만 수동으로 치환함

**실제 템플릿 엔진처럼 데이터 맵을 넘기면 자동으로 모든 치환자를 찾아 바꿔주는 범용적인 구조로 개선하고자 함**

1. **템플릿 엔진 구조 설계**
    - 데이터 맵(Map) 기반의 템플릿 렌더링 구조 도입
    
    `webserver/engine/TemplateEngine.jave`
    
    ```java
    package webserver.engine;
    
    import java.util.Map;
    
    public class TemplateEngine {
        public static String render(String template, Map<String, String> data) {
            String result = template;
            for (Map.Entry<String, String> entry : data.entrySet()) {
                // {{ key }} 형태를 찾아 value로 모두 교체
                result = result.replace("{{" + entry.getKey() + "}}", entry.getValue());
            }
            return result;
        }
    }
    ```
    
2. **HttpResponse 개선 구조**
    
    `/webserver/engine/HttpResponse.java`
    
    ```java
    try {
        byte[] body = Files.readAllBytes(file.toPath());
    
        // 동적 HTML 처리
        if (url.endsWith(".html")) {
            String content = new String(body, Config.UTF_8);
    
            Map<String, String> model = new HashMap<>();
            model.put("header_items", PageRender.renderHeader(loginUser));
    
    				// 템플릿 엔진 실행
            content = TemplateEngine.render(content, model);
    
            body = content.getBytes(Config.UTF_8);
        }
    
        addHeader("Content-Type", MimeType.getContentType(HttpRequestUtils.getFileExtension(url)) + ";charset=" + Config.UTF_8);
        addHeader("Content-Length", String.valueOf(body.length));
    
        writeResponse(HttpStatus.OK, body);
    } catch (IOException e) {
        logger.error("Error while serving file {}: {}", url, e.getMessage());
        sendError(HttpStatus.INTERNAL_SERVER_ERROR);
    }
    ```