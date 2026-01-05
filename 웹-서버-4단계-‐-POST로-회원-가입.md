<br>

### 기존 프로젝트 분석

(?) 기존에는 어떻게 GET 방식으로 데이터를 넣을 수 있었는가?

→ URL의 쿼리 스트링을 활용했음

1. 데이터 전달: URL 쿼리 스트링 활용 (데이터 노출 위험성 존재)
2. 서버 측 파싱: HttpRequest 객체를 생성할 때, HttpRequest Utils를 사용하여 URL을 쪼개서 데이터 추출
3. 로직 실행: 분리된 파라미터는 Handler에게 전달되어 실제 회원가입 로직 실행
4. 응답 전송: 가입이 완료된 후 서버가 HTML 파일을 직접 읽어 브라우저에 뿌림

**GET → POST 방식으로 바꾼다면**

1. 데이터는 주소창에서 사라져 HTTP Body에 담기고
2. 화면을 그냥 보여주는 대신 주소창 자체를 옮기는 Redirection을 적용

---

### POST 방식 지원 회원가입 로직 구현

- **[1단계] HttpRequest 기능 확장:** 헤더 파싱 중 Content-Length를 찾아 정수형 필드에 저장

POST 요청으로 바꾸면서 URL이 아닌 Body에 담아 데이터를 전송함

서버는 바디의 데이터를 얼머나 읽어야 할지 알아야 하기에 헤더의 Content-Length를 기준으로 삼음

1. **현재는 Request Line과 헤더를 분리해 로그로 찍는 과정만 있고, 저장하는 로직은 부재**
    
    ```java
    // HTTP 요청의 첫 번째 줄 읽음
    String line = br.readLine();
    if (line == null) return;
    logger.debug("Request Line: {}", line);
           
            
     // 나머지 헤더 정보 읽음
    while ((line = br.readLine()) != null && !line.isEmpty()) {
        logger.debug("Header: {}", line);
    } 
    ```
    
    <img width="965" height="419" alt="스크린샷 2026-01-05 오후 10 56 02" src="https://github.com/user-attachments/assets/b290c7df-50c6-45da-9624-7b4a22e5bee3" />

    
2. **헤더에서 Content-Length 추출**
    
    헤더를 파싱하여 맵에 담고, 그 중 Content-Length를 찾아 정수형 필드에 저장하도록 수정
    
    1. **파싱 로직을 parseRequestLine과 parseHeader 메서드로 분리 (리팩터링)**
        - `webserver/HttpRequest.java`
            
            ```java
               private void parseRequestLine(String line) {
                    String[] tokens = line.split(" ");
                    if (tokens.length >= 3) {
                        this.method = tokens[0];
                        this.url = tokens[1];
                        this.protocol = tokens[2];
                        this.path = HttpRequestUtils.parsePath(this.url);
                        this.queryString = HttpRequestUtils.parseQueryString(this.url);
                        this.params = HttpRequestUtils.parseParameters(this.queryString);
                    }
                }
                
                private void parseHeader(String line) {
                    String[] headerTokens = line.split(": ");
                    if (headerTokens.length == 2) {
                        String key = headerTokens[0].trim();
                        String value = headerTokens[1].trim();
                        headers.put(key, value);
                    }
                }
            ```
            
    
    b. Content-Length 파싱 로직 구현
    
    - `webserver/HttpRequest.java`
        
        ```java
        private void parseHeader(String line) {
                String[] headerTokens = line.split(": ");
                if (headerTokens.length == 2) {
                    String key = headerTokens[0].trim();
                    String value = headerTokens[1].trim();
                    headers.put(key, value);
        
                    // Content-Length 파싱 후 변수 저장
                    if ("Content-Length".equalsIgnoreCase(key)) {
                        this.contentLength = Integer.parseInt(value);
                    }
                }
            }
        ```
        
        - 현재 GET 요청을 했기에 Content-Length found: 0
        
        <img width="960" height="161" alt="스크린샷 2026-01-05 오후 10 56 52" src="https://github.com/user-attachments/assets/37adc871-c4ba-47d9-b55f-e7e31d3cc67d" />

        

c. Content-Length 파싱 결과 확인을 위한 로그 추가

- `webserver/HttpRequest.java`
    
    ```java
    public HttpRequest(InputStream in) throws IOException {
            BufferedReader br = new BufferedReader(new InputStreamReader(in, StandardCharsets.UTF_8));
    
            String line = br.readLine();
            if (line == null) return;
    
            // Request Line 파싱
            parseRequestLine(line);
    
            // 나머지 헤더 정보 읽음
            while ((line = br.readLine()) != null && !line.isEmpty()) {
                logger.debug("Header: {}", line);
                parseHeader(line);
            }
    
            // POST 요청인 경우 Content-Length 값 확인
            if (this.method.equals("POST")) {
                logger.debug("POST Request Body Length: {}", this.contentLength);
            }
        }
    ```
    

- **[2단계] Body 데이터 읽기 및 파라미터 변환**
    
    
    POST 요청은 헤더와 본문(Body) 사이에 빈 줄이 존재하며, Body 네부에는 줄바꿈이 없을 수 있으므로 `readLine()`보다는 `read()` 메서드를 사용해 `contentLength` 바이트만큼 정확히 읽어야 함
    
    (줄바꿈이 나올 때까지 읽는 게 아니라, Content-Length만큼만 바이트 단위로 읽는 것)
    
    1. **Body 읽는 메서드 추가**
        - utils/IOUtils.java
            
            ```java
            package utils;
            
            import java.io.BufferedReader;
            import java.io.IOException;
            
            public class IOUtils {
                public static String readData(BufferedReader br, int contentLength) throws IOException
                {
                    char[] body = new char[contentLength];
                    br.read(body, 0, contentLength);
                    return String.copyValueOf(body);
                }
            }
            ```
            
    2. **Body 읽기 로직 통합**
        
        생성자에서 헤더 파싱 루프가 끝난 후, contentLength가 0보다 크다면 body를 읽어 파라미터 맵(params)에 합침
        
        - `webserver/HttpRequest.java`
            
            ```java
            public HttpRequest(InputStream in) throws IOException {
                    BufferedReader br = new BufferedReader(new InputStreamReader(in, StandardCharsets.UTF_8));
            
                    String line = br.readLine();
                    if (line == null) return;
            
                    // Request Line 파싱
                    parseRequestLine(line);
            
                    // 나머지 헤더 정보 읽음
                    while ((line = br.readLine()) != null && !line.isEmpty()) {
                        logger.debug("Header: {}", line);
                        parseHeader(line);
                    }
            
                    if (this.method.equals("POST") && contentLength > 0) {
                        String body = utils.IOUtils.readData(br, contentLength);
                        logger.debug("POST Body: {}", body);
            
                        Map<String, String> bodyParams = HttpRequestUtils.parseParameters(body);
                        this.params.putAll(bodyParams);
                    }
                }
            ```
            

1. **회원가입 테스트를 위한 HTML 수정**
    - `resources/static/registration/index.html`
        
        ```java
        // 기존
        <div class="page">
        <h2 class="page-title">회원가입</h2>
        <form class="form" action="/user/create" method="GET">
          <div class="textfield textfield_size_s">
            <p class="title_textfield">아이디</p>
            <input
              name="userId"
              class="input_textfield"
              placeholder="아이디를 입력해주세요"
              autocomplete="username"
            />
          </div>
          
        
        // 변경
        <form class="form" action="/user/create" method="POST">
        ```
        
    <img width="963" height="319" alt="스크린샷 2026-01-05 오후 10 57 25" src="https://github.com/user-attachments/assets/f818f15b-690f-4416-ac7b-eea3cc7d4629" />

    

### GET으로 회원가입 시 실패

- **[3단계] Handler 로직 수정:** UserRequestHandler에서 request.getMethod()를 확인하여 POST가 아닐 경우 예외 처리
    
    
    1. **`request.getMethod()`를 호출하여 “POST”가 아닐 경우 에러**
        - `webserver/UserRequestHandler.java`
            
            ```java
            @Override
                public void process(HttpRequest request, HttpResponse response) {
                    // POST 메서드 검증 로직
                    if (!"POST".equalsIgnoreCase(request.getMethod())) {
                        logger.warn("Invalid request method: {}. Only POST is allowed for registration.", request.getMethod());
                        response.send404Response();
                        return;
                    }
                    User user = new User(
                            request.getParameter("userId"),
                            request.getParameter("password"),
                            request.getParameter("name"),
                            request.getParameter("email")
                    );
                    Database.addUser(user);
                    logger.debug("User saved: {}", user);
            
                    // 작업 완료 후 메인 페이지로 리다이렉트
                    response.sendRedirect(Config.DEFAULT_PAGE);
                }
            ```
            
        
        **GET으로 테스트**


        <img width="938" height="256" alt="스크린샷 2026-01-05 오후 10 57 54" src="https://github.com/user-attachments/assets/4b9ddca5-d41d-4f85-aa5d-544d9b32758b" />

        <img width="962" height="65" alt="스크린샷 2026-01-05 오후 10 58 16" src="https://github.com/user-attachments/assets/3e2bf203-71e3-4b79-bba9-29720d94e9bd" />

        
    
    1. **404 에러 → 문맥 상 403 에러로 변경**
        - `webserver/HttpResponse.java`
            
            ```java
            // 403 Forbidden 응답 처리
            public void send403Response() {
                byte[] body = "403 Forbidden: Access Denied".getBytes(StandardCharsets.UTF_8);
                addHeader("Content-Type", "text/plain;charset=" + Config.UTF_8);
                addHeader("Content-Length", String.valueOf(body.length));
                writeResponse(HttpStatus.FORBIDDEN, body);
            }
            ```
            
    
    **+) HttpRequest 코드 정리 방안에 대한 고민**
    
    1. **전략 패턴 적용**
        
        상태 코드에 따라 응답 바디 생성
        
        - 장점: 새로운 에러 응답이 추가될 때 기존 코드를 건드리지 않고 클래스만 추가 (OCP 준수)
        - 단점: 단순한 텍스트 응답만 보낼 때는 오히려 클래스 개수가 많아져 오버엔지니어링
    2. **응답 템플릿 방식**
        
        응답의 전체적인 구조(Status → Header → Body)는 고정하고, 내용물만 하위 클래스에서 결정
        
        - 장점: 응답의 형식이 다양해질 때 유용
    3. **HttpStatus의 책임 확장 ✅**
        
        에러 메시지 생성의 책임을 HttpStatus Enum에게 주는 것 (HttpResponse 메서드 통합)
        
        - 장점: 응집도 향상 / 중복 제거 / 가독성 향상

1. **HttpStatus에 책임 부여 및 HttpResponse 메서드 통합**
    - `webserver/HttpStatus.java`
        
        ```java
          public byte[] getErrorMessageBytes() {
              String bodyText = this.code + " " + this.message + ": Access Denied or Resource Not Found.";
              return bodyText.getBytes(StandardCharsets.UTF_8);
          }
        ```
        
    - `webserver/HttpResponse.java`
        
        ```java
          public void sendError(HttpStatus status) {
              byte[] body = status.getErrorMessageBytes();
              addHeader("Content-Type", "text/plain;charset=" + Config.UTF_8);
              addHeader("Content-Length", String.valueOf(body.length));
              writeResponse(status, body);
          }
        
          public void sendRedirect(String redirectUrl) {
              addHeader("Location", redirectUrl);
              writeResponse(HttpStatus.FOUND, new byte[0]); // 바디 없음
          }
        
          public void fileResponse(String url) {
              File file = new File(Config.STATIC_RESOURCE_PATH);
              if (!file.exists() || file.isDirectory()) {
                  sendError(HttpStatus.NOT_FOUND);
                  return;
              }
        
              try {
                  byte[] body = Files.readAllBytes(file.toPath());
                  addHeader("Content-Type", MimeType.getContentType(HttpRequestUtils.getFileExtension(url)) + ";charset=" + Config.UTF_8);
                  addHeader("Content-Length", String.valueOf(body.length));
        
                  writeResponse(HttpStatus.OK, body);
              } catch (IOException e) {
                  logger.error("Error while serving file {}: {}", url, e.getMessage());
                  sendError(HttpStatus.INTERNAL_SERVER_ERROR);
              }
          }
        ```
        
    
    **적용 결과 테스트**

    <img width="966" height="224" alt="스크린샷 2026-01-05 오후 10 58 44" src="https://github.com/user-attachments/assets/f989f393-1ac3-4113-bc16-8dff44f3201f" />
    
    

### 응답 시스템 및 리다이렉트 고도화

- **[4단계]** **HttpResponse 리다이렉트 보강**: writeResponse가 HttpStatus.FOUND일 때 바디 없이 헤더만 전송하도록 동작 확인

302 응답과 Location 헤더와 핸들러를 통해 index.html로 이동하는 것은 이미 구현되어 있음

리다이렉트 보강을 위해 응답의 **효율성과 규격**을 다듬으려 함

*이미 구현되어 있음

1. **바디 전송 차단**
    
    리다이렉트 응답은 브라우저가 URL만 바꾸면 되기에 메시지 Body가 필요 없음
    
    현재 writeResponse는 body.length > 0 일 때만 바디를 쓰도록 설계되어 있지만,
    
    sendRedirect 시 명확하게 new byte[0]을 넘겨줌으로써 헤더만 전송되는 구조임을 확정지음
    
    - `webserver/HttpResponse.java`
        
        ```java
        public void sendRedirect(String redirectUrl) {
            addHeader("Location", redirectUrl);
            writeResponse(HttpStatus.FOUND, new byte[0]); // 바디 없음
        }
        ```
        
    
2. **PRG 패턴 적용**
    
    POST 요청(가입) → 302 응답(리다이렉트) → GET 요청(메인 페이지 조회)으로 이어지는 흐름을 통해, 사용자가 가입 완료 후 ‘새로고침’을 눌러도 다시 가입 요청이 가지 않도록 만드는 구조 설계
    
    - `webserver/UserRequestHandler.java`
        
        ```java
        package webserver;
        
        import db.Database;
        import model.User;
        import org.slf4j.Logger;
        import org.slf4j.LoggerFactory;
        
        public class UserRequestHandler implements Handler{
            public static final Logger logger = LoggerFactory.getLogger(HttpResponse.class);
        
            @Override
            public void process(HttpRequest request, HttpResponse response) {
                // POST 메서드 검증 로직
                if (!"POST".equalsIgnoreCase(request.getMethod())) {
                    logger.warn("Invalid request method: {}. Only POST is allowed for registration.", request.getMethod());
                    response.sendError(HttpStatus.FORBIDDEN);
                    return;
                }
                User user = new User(
                        request.getParameter("userId"),
                        request.getParameter("password"),
                        request.getParameter("name"),
                        request.getParameter("email")
                );
                Database.addUser(user);
                logger.debug("User saved: {}", user);
        
                // 작업 완료 후 메인 페이지로 리다이렉트
                response.sendRedirect(Config.DEFAULT_PAGE);
            }
        }
        ```
        

### 안정성 및 예외 처리 - 바디 파싱 에러 처리

**가정 상황**: Content-Length는 100인데 실제 바디 데이터가 50만 오거나, 숫자가 아닌 값이 들어올 경우 서버가 죽지 않도록 예외 처리

**구현**

HttpRequest 생성자에서 파싱 실패 시 `WebserverException`을 던지고, `RequestHandler`가 이를 잡아 `400 Bad Request`를 응답하도록 함

- `webserver/HttpRequest.java`
    
    ```java
    if (this.method.equals("POST") && contentLength > 0) {
        try {
            String body = utils.IOUtils.readData(br, contentLength);
            logger.debug("POST Body: {}", body);
    
            Map<String, String> bodyParams = HttpRequestUtils.parseParameters(body);
            this.params.putAll(bodyParams);
        } catch (IOException e) {
            logger.error("Failed to read POST body: {}", e.getMessage());
            throw new IOException("Incomplete POST body data", e);
        }
    }
    ```
    

+) 헤더 분리 로직을 split 대신 indexOf로 변경하여 값 내 콜론 포함 케이스 대응

- `webserver/HttpRequest.java`
    
    ```java
    private void parseHeader(String line) {
        int index = line.indexOf(":");
        if (index != -1) {
            String key = line.substring(0, index).trim();
            String value = line.substring(index + 1).trim();
            headers.put(key, value);
    
            if ("Content-Length".equalsIgnoreCase(key)) {
                try {
                    this.contentLength = Integer.parseInt(value);
                } catch (NumberFormatException e) {
                    this.contentLength = 0;
                    logger.warn("Invalid Content-Length value: {}", value);
                }
            }
        }
    }
    ```
    

### +) 도메인 주도 설계를 반영한 패키지 구조 리팩터링
<img width="443" height="885" alt="스크린샷 2026-01-05 오후 10 59 17" src="https://github.com/user-attachments/assets/ba619e0d-9bd7-49d6-9627-3719c1d6a5a2" />

