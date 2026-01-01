### 정적 파일 연결 로직 추가

`/resources/static/registration/index.html` 내 href로 연결 추가

```jsx
<a class="btn btn_ghost btn_size_s" href="/registration/index.html">
```

- /registration → /registration/index.html로 수정

### Query String 파싱

- **[1단계] Request Line 분리**: `InputStream`의 첫 줄에서 메서드(GET), 경로(/user/create), 프로토콜 버전 분리
    
    
    1. **HttpRequest 생성자 및 필드를 구현**
        - 기존 [[HttpRequest.java](http://httprequest.java/)](http://HttpRequest.java) 코드
            
            ```jsx
            package webserver;
            
            import org.slf4j.Logger;
            import org.slf4j.LoggerFactory;
            import utils.HttpRequestUtils;
            
            import java.io.BufferedReader;
            import java.io.IOException;
            import java.io.InputStream;
            import java.io.InputStreamReader;
            import java.nio.charset.StandardCharsets;
            import java.util.HashMap;
            import java.util.Map;
            
            public class HttpRequest {
                private static final Logger logger = LoggerFactory.getLogger(HttpRequest.class);
            
                private String method;
                private String url;
                private Map<String, String> headers = new HashMap<>();
            
                public HttpRequest(InputStream in) throws IOException {
                    // OutputStream을 문자열로 읽기 위한 보조 스트림 연결
                    BufferedReader br = new BufferedReader(new InputStreamReader(in, StandardCharsets.UTF_8));
            
                    // HTTP 요청의 첫 번째 줄 읽음
                    String line = br.readLine();
                    if (line == null) return;
                    logger.debug("Request Line: {}", line);
            
                    // URL 파싱
                    this.url = HttpRequestUtils.parseUrl(line);
            
                    // 나머지 헤더 정보 읽음
                    while ((line = br.readLine()) != null && !line.isEmpty()) {
                        logger.debug("Header: {}", line);
                    }
                }
            
                public String getUrl() {
                    return url;
                }
            }
            ```
            
        - [[HttpRequest.java](http://httprequest.java/)](http://HttpRequest.java) 로직 수정
            - 메서드 / 경로 / 프로토콜을 분리하는 로직 추가
            
            ```jsx
            package webserver;
            
            import org.slf4j.Logger;
            import org.slf4j.LoggerFactory;
            import utils.HttpRequestUtils;
            
            import java.io.BufferedReader;
            import java.io.IOException;
            import java.io.InputStream;
            import java.io.InputStreamReader;
            import java.nio.charset.StandardCharsets;
            import java.util.HashMap;
            import java.util.Map;
            
            public class HttpRequest {
                private static final Logger logger = LoggerFactory.getLogger(HttpRequest.class);
            
                private String method;
                private String url;
                private String protocol; // 새로 추가
                private Map<String, String> headers = new HashMap<>();
            
                public HttpRequest(InputStream in) throws IOException {
                    // OutputStream을 문자열로 읽기 위한 보조 스트림 연결
                    BufferedReader br = new BufferedReader(new InputStreamReader(in, StandardCharsets.UTF_8));
            
                    // HTTP 요청의 첫 번째 줄 읽음
                    String line = br.readLine();
                    if (line == null) return;
                    logger.debug("Request Line: {}", line);
            
                    // 공백을 기준으로 헤더에서 첫 줄 분리한 후 필드에 할당 (새롭게 구현)
                    String[] tokens = line.split(" ");
                    if (tokens.length >= 3) {
                        this.method = tokens[0];
                        this.url = tokens[1];
                        this.protocol = tokens[2];
                    }
            
                    // 나머지 헤더 정보 읽음
                    while ((line = br.readLine()) != null && !line.isEmpty()) {
                        logger.debug("Header: {}", line);
                    }
                }
            
                public String getMethod() { // 새로 추가
                    return method;
                }
                public String getUrl() {
                    return url;
                }
            }
            ```
            
            - 공백 기준으로 분리하여 각각의 필드에 할당함
                - 기존에 있던 HttpReuqestUtils.java는 더이상 필요 없게 됨 (중복되는 로직)

- **[2단계] URL과 파라미터 분리**: 추출된 경로에서 `?`를 기준으로 순수 경로와 쿼리 스트링을 분리하는 유틸리티 메서드 구현

1단계에서 추출한 전체 URL에서 순수한 실행 경로인 Path와 Query String을 ? 문자를 기점으로 나누어야 함

1. **HttpRequestUtils.java에 분리 로직 추가**
    
    ```jsx
        // URL에서 Path 분리 (? 문자 기점으로 분리)
        public static String parsePath(String url) {
            if (url == null) {
                return null;
    
            }
            return url.split("\\?")[0];
        }
    
        // URL에서 Query String 분리 (? 문자 기점으로 분리)
        public static String parseQueryString(String url) {
            if (url == null || !url.contains("?")) {
                return null;
            }
            String[] parts = url.split("\\?");
            return (parts.length > 1) ? parts[1] : null;
        }
    ```
    
2. [[**HttpRequest.java](http://httprequest.java/)](http://HttpRequest.java)에 반영**
    
    ```jsx
    			// 공백을 기준으로 헤더에서 첫 줄 분리한 후 필드에 할당
          String[] tokens = line.split(" ");
          if (tokens.length >= 3) {
              this.method = tokens[0];
              this.url = tokens[1];
              this.protocol = tokens[2];
    
              // path와 queryString 분리 저장
              this.path = HttpRequestUtils.parsePath(this.url);
              this.queryString = HttpRequestUtils.parseQueryString(this.url);
          }
    ```
    
    - 전체 코드
        
        ```jsx
        package webserver;
        
        import org.slf4j.Logger;
        import org.slf4j.LoggerFactory;
        import utils.HttpRequestUtils;
        
        import java.io.BufferedReader;
        import java.io.IOException;
        import java.io.InputStream;
        import java.io.InputStreamReader;
        import java.nio.charset.StandardCharsets;
        import java.util.HashMap;
        import java.util.Map;
        
        public class HttpRequest {
            private static final Logger logger = LoggerFactory.getLogger(HttpRequest.class);
        
            private String method;
            private String path;
            private String queryString;
            private String protocol;
            private Map<String, String> headers = new HashMap<>();
        
            public HttpRequest(InputStream in) throws IOException {
                // OutputStream을 문자열로 읽기 위한 보조 스트림 연결
                BufferedReader br = new BufferedReader(new InputStreamReader(in, StandardCharsets.UTF_8));
        
                // HTTP 요청의 첫 번째 줄 읽음
                String line = br.readLine();
                if (line == null) return;
                logger.debug("Request Line: {}", line);
        
                // 공백을 기준으로 헤더에서 첫 줄 분리한 후 필드에 할당
                String[] tokens = line.split(" ");
                if (tokens.length >= 3) {
                    this.method = tokens[0];
                    String fullUrl = tokens[1];
                    this.protocol = tokens[2];
        
                    // path와 queryString 분리 저장
                    this.path = HttpRequestUtils.parsePath(fullUrl);
                    this.queryString = HttpRequestUtils.parseQueryString(fullUrl);
                }
        
                // 나머지 헤더 정보 읽음
                while ((line = br.readLine()) != null && !line.isEmpty()) {
                    logger.debug("Header: {}", line);
                }
            }
        
            public String getMethod() {
                return method;
            }
            public String getPath() {
                return path;
            }
            public String getQueryString() {
               return queryString;
            }
        }
        ```
        

1. **파싱 단위 테스트**
    
    `/test/webserver/HttpRequestUtilsTest.java`
    
    1. url에서 path와 queryString 분리 테스트
        
        ```jsx
        @Test
            void parseUrlParts() {
                String url = "/user/create?userId=javajava&name=shin";
        
                assertThat(HttpRequestUtils.parsePath(url)).isEqualTo("/user/create");
                assertThat(HttpRequestUtils.parseQueryString(url)).isEqualTo("userId=javajava&name=shin");
            }
        ```
        
        <img width="820" height="306" alt="스크린샷 2026-01-01 오후 10 36 33" src="https://github.com/user-attachments/assets/3c20e9ee-4699-4ef6-a27d-22fa5833c358" />

        
    2. queryString이 없는 경우 path는 그대로, queryString은 null 반환
        
        ```jsx
        @Test
            void parseUrlWithoutQueryString() {
                String url = "/index.html";
        
                assertThat(HttpRequestUtils.parsePath(url)).isEqualTo("/index.html");
                assertThat(HttpRequestUtils.parseQueryString(url)).isNull();
            }
        ```
        <img width="816" height="263" alt="스크린샷 2026-01-01 오후 10 36 54" src="https://github.com/user-attachments/assets/14498c88-72f1-49f5-9f09-cdfb1f28b7ab" />
        
        

### 문자열 조작 및 분리

- **[3단계] Key-Value 맵 생성**: 쿼리 스트링을 `&`와 `=`를 기준으로 쪼개어 `Map<String, String>` 구조에 저장

분리한 queryString에서 다시 한 번 파싱하여 Map 구조로 변환해야함

하나의 문자열을 두 번 쪼개야 함

1. &를 기준으로 분리
2. =를 기준으로 분리 → 각 쌍을 다시 Key와 Value로 나눔

1. **HttpRequestUtils.java에 파싱 로직 구현**
    
    ```jsx
    // Query String을 분해 후 Map으로 변환
        public static Map<String, String> parseParameters(String queryString) {
            if (queryString == null || queryString.isEmpty()) {
                return new HashMap<>();
            }
    
            Map<String, String> params = new HashMap<>();
            // &을 기준으로 각 파라미터 쌍 분리
            String[] pairs = queryString.split("&");
    
            for (String pair : pairs) {
                // =를 기준으로 key와 value를 분리
                String[] tokens = pair.split("=");
                if (tokens.length == 2) {
                    params.put(tokens[0], tokens[1]);
                }
            }
            return params;
        }
    ```
    
2. [[**HttpRequest.java](http://httprequest.java/)](http://HttpRequest.java)에 반영**
    
    ```jsx
    public HttpRequest(InputStream in) throws IOException {
            // OutputStream을 문자열로 읽기 위한 보조 스트림 연결
            BufferedReader br = new BufferedReader(new InputStreamReader(in, StandardCharsets.UTF_8));
    
            // HTTP 요청의 첫 번째 줄 읽음
            String line = br.readLine();
            if (line == null) return;
            logger.debug("Request Line: {}", line);
    
            // 공백을 기준으로 헤더에서 첫 줄 분리한 후 필드에 할당
            String[] tokens = line.split(" ");
            if (tokens.length >= 3) {
                this.method = tokens[0];
                this.url = tokens[1];
                this.protocol = tokens[2];
    
                // path와 queryString 분리 저장
                this.path = HttpRequestUtils.parsePath(this.url);
                this.queryString = HttpRequestUtils.parseQueryString(this.url);
                
                // queryString을 파싱하여 Map으로 변환 (이 부분 추가)
                this.params = HttpRequestUtils.parseParameters(this.queryString);
            }
    ```
    
3. **파싱 단위 테스트** 
    - 쿼리스트링 Map 구조 변홚
        
        ```jsx
         @Test
            void parseQueryString() {
                String queryString = "userId=javajava&password=password&name=shin";
                Map<String, String> params = HttpRequestUtils.parseParameters(queryString);
        
                assertThat(params.get("userId")).isEqualTo("javajava");
                assertThat(params.get("password")).isEqualTo("password");
                assertThat(params.get("name")).isEqualTo("shin");
            }
        ```
        
       
        <img width="818" height="283" alt="스크린샷 2026-01-01 오후 10 37 34" src="https://github.com/user-attachments/assets/4b2992ee-93e5-4c4c-9a40-48cbd55d47da" />


### 도메인 모델 활용

- **[4단계] 객체 생성 및 저장**: 생성된 Map의 값을 `User` 클래스의 생성자에 전달하여 인스턴스화

1. **User 객체 생성 및 저장 로직 (RequestHandler에 반영)**
    
    ```jsx
    String path = request.getPath();
                if (path == null) {
                    return;
                }
    
                // 회원가입
                if (path.equals("/user/create") || path.equals("/create")) {
                    // request에 파싱되어 있는 params에서 데이터 추출
                    User user = new User(
                            request.getParameter("userId"),
                            request.getParameter("password"),
                            request.getParameter("name"),
                            request.getParameter("email")
                    );
                    
                    // db에 저장
                    db.Database.addUser(user);
                    logger.debug("Saved User: {}", user);
                    
                    // 가입 후 이동할 곳 
                    path = "/index.html"; // 기본 설정
                    
                    if (path.equals("/")) {
                        path = "/index.html";
                    }
                    
                    response.fileResponse(path);
                }
    ```
    
2. **URL 디코딩 적용 (현재 인코딩 상태)**
    
    HttpRequestUtils/parseParameters에서 수정
    
    ```jsx
    public static Map<String, String> parseParameters(String queryString) {
            if (queryString == null || queryString.isEmpty()) {
                return new HashMap<>();
            }
    
            Map<String, String> params = new HashMap<>();
            // &을 기준으로 각 파라미터 쌍 분리
            String[] pairs = queryString.split("&");
    
            for (String pair : pairs) {
                // =를 기준으로 key와 value를 분리
                String[] tokens = pair.split("=");
                if (tokens.length == 2) {
                    try {
                        // URL 디코딩 처리
                        String key = tokens[0];
                        String value = java.net.URLDecoder.decode(tokens[1], "UTF-8");
                        params.put(key, value);
                    } catch (java.io.UnsupportedEncodingException e) {
                        logger.error("'Decoding error: {}", e.getMessage());
                    }
                }
            }
            return params;
        }
    ```
    
3. **디코딩 단위테스트**
    - 인코딩 된 쿼리스트링 디코딩하여 파싱
        
        ```jsx
        @Test
            void parseEncodeQueryString() {
                String queryString = "userId=javajigi&name=%EB%B0%95%EC%9E%AC%EC%84%B1";
        
                Map<String, String> params = HttpRequestUtils.parseParameters(queryString);
        
                assertThat(params.get("userId")).isEqualTo("javajigi");
                assertThat(params.get("name")).isEqualTo("박재성");
            }
        ```
        <img width="816" height="288" alt="스크린샷 2026-01-01 오후 10 37 57" src="https://github.com/user-attachments/assets/e8b48b70-a61e-4625-a030-44336621e750" />

        
4. **User 저장 단위테스트**
    
    ```jsx
    @Test
        void saveDeccoderUser() {
            String queryString = "userId=javajigi&name=%EB%B0%95%EC%9E%AC%EC%84%B1";
            Map<String, String> params = HttpRequestUtils.parseParameters(queryString);
    
            // User 객체 생성 및 저장
            User user = new User(
                    params.get("userId"),
                    params.get("password"),
                    params.get("name"),
                    params.get("email")
            );
            db.Database.addUser(user);
    
            User savedUser = db.Database.findUserById("javajigi");
            assertThat(savedUser.userId()).isEqualTo("javajigi");
            assertThat(savedUser.name()).isEqualTo("박재성");
        }
    ```
    
    <img width="820" height="278" alt="스크린샷 2026-01-01 오후 10 38 15" src="https://github.com/user-attachments/assets/cfc4bc41-0203-4a66-a2ef-59b7c5ce4208" />

    

### 회원가입 로직 구현 (정적 파일과 연결)

- `registration/index.html`에서 버튼 타입 변경
    
    ```jsx
    <button
                id="registration-btn"
                class="btn btn_contained btn_size_m"
                style="margin-top: 24px"
                type="submit"
              >
                회원가입
              </button>
    ```
    
    - button → submit으로 변경
- 각 필드에 name으로 이름 붙임
    
    ```jsx
    <div class="textfield textfield_size_s">
                <p class="title_textfield">아이디</p>
                <input
                  name="userId"
                  class="input_textfield"
                  placeholder="아이디를 입력해주세요"
                  autocomplete="username"
                />
              </div>
    ```
    

**회원가입 동작 확인 완료**

<img width="817" height="107" alt="스크린샷 2026-01-01 오후 10 38 35" src="https://github.com/user-attachments/assets/b30cdfaa-d0cc-4ea2-ad06-387d8278b0d7" />
