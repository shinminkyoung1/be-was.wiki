
### 프로젝트 분석

사용자가 브라우저를 통해 서버에 접속했을 때, 서버가 그 요청을 받아 ‘Hello World’라는 응답을 돌려주는 과정

**[네트워크 연결 → 요청 처리 → 데이터 응답 3단계로 구성]**

1. 서버 준비 및 대기 (WebServer)
    - **포트 개방**: WebServer가 실행되면서 8080번 포트 열고 기다림
        
        ```java
        Socket connection;
        ```
        
    - **무한 대기(accept)**: 클라이언트가 접속하기 전까지 listenSocket.accept()로 대기
    - **연결 생성**: 연결되면 (사용자가 브라우저 주소창에 [localhost:8080](http://localhost:8080) 입력하면), 서버와 클라이언트 사이에 Socket 연결
2. 멀티스레드 분기 (RequestHandler 생성)
    - **스레드 생성**: 연결이 확인되면 WebServer는 새 Thread 만듦
    - **업무 위임**: 이 스레드는 RequestHandler에게 방금 연결된 소켓을 넘겨주며 명령
    - **독립 실행**: 메인 서버(WebServer)는 다시 accept()로 돌아가 다음을 기다리고, 실제 대화는 RequestHandler가 담당
    
    ```java
    Thread thread = new Thread(new RequestHandler(connection));
    thread.start;
    ```
    
3. HTTP 응답 생성 및 전송 (RequestHandler 실행)
    - **스트림 준비**: 소켓을 통해 데이터를 주고받을 통로인 InputStream(읽기)과 OutputStream(쓰기) 엶
    - **응답 헤더 작성**: response200Header를 통해 브라우저에게 규격에 맞는 정보 먼저 보냄
        - “HTTP/1.1 200 OK / Connect-Type ~ / Content-Length ~”
    - **데이터 전송**: responseBody에서 실제 화면에 출력될 바이트 데이터(Hello World) 전송
        - write()로 데이터 싣고, flush()로 밀어냄
    - 작업 종료 시 소켓 닫음
    

---

### 기능 요구사항 반영 - 1. 정적인 html 파일 응답(1)

- **[1단계]** `RequestHandler`에서 `InputStream`을 읽어 HTTP 요청 전체를 로그로 찍어보기
    
    
    1. 브라우저에서 클라이언트가 요청하는 값을 `InputStream`으로 가져옴
    
    [InputStream → InputStreamReader → BufferReader]로 바꾸라고 힌트 주어짐.
    
    1. `InputStream` → `InputStreamReader`
        
        : 바이트를 문자로 바꾸기 위함
        
        - `InputStream`은 0과 1같은 바이트 단위로 가져오지만, HTTP 요청은 “GET”, “Host”같은 텍스트로 구성
        - `InputStreamReader`가 중간에서 바이트를 문자로 바꿔줌
    2. `InputStreamReader` → `BufferedReader`
        
        : 한 바구니에 담아 효율적으로 읽기 위해
        
        - 문자 하나하나 넘겨줄 때마다 처리하면 속도가 매우 느려짐
        - “버퍼”를 가져 데이터를 창고에 미리 쟁여두었다가 한꺼번에 읽게 해주어 성능을 획기적으로 높임
    3. `BufferedReader.readLine()` 
        
        : HTTP 규격이 줄 단위로 되어 있기에
        
        - HTTP 요청 메시지는 줄마다 고유 의미를 가짐
            - 첫 번째 줄: 어떤 페이지를 원하는가? (Request Line)
            - 두 번째 줄: 브라우저는 무엇인가? 쿠키는 있는가? (Headers)
    
    <aside>
    
    - 기존 로그
        
        ```java
        /Users/minkyoungshin/Library/Java/JavaVirtualMachines/corretto-17.0.16/Contents/Home/bin/java -javaagent:/Applications/IntelliJ IDEA CE.app/Contents/lib/idea_rt.jar=59122:/Applications/IntelliJ IDEA CE.app/Contents/bin -Dfile.encoding=UTF-8 -classpath /Users/minkyoungshin/Desktop/be-was/out/production/classes:/Users/minkyoungshin/Desktop/be-was/out/production/resources:/Users/minkyoungshin/.gradle/caches/modules-2/files-2.1/ch.qos.logback/logback-classic/1.2.3/7c4f3c474fb2c041d8028740440937705ebb473a/logback-classic-1.2.3.jar:/Users/minkyoungshin/.gradle/caches/modules-2/files-2.1/ch.qos.logback/logback-core/1.2.3/864344400c3d4d92dfeb0a305dc87d953677c03c/logback-core-1.2.3.jar:/Users/minkyoungshin/.gradle/caches/modules-2/files-2.1/org.slf4j/slf4j-api/1.7.25/da76ca59f6a57ee3102f8f9bd9cee742973efa8a/slf4j-api-1.7.25.jar webserver.WebServer
        00:25:31,971 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback-test.xml]
        00:25:31,971 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback.groovy]
        00:25:31,971 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Found resource [logback.xml] at [file:/Users/minkyoungshin/Desktop/be-was/out/production/resources/logback.xml]
        00:25:32,022 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - debug attribute not set
        00:25:32,022 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - About to instantiate appender of type [ch.qos.logback.core.ConsoleAppender]
        00:25:32,026 |-INFO in ch.qos.logback.core.joran.action.AppenderAction - Naming appender as [STDOUT]
        00:25:32,075 |-WARN in ch.qos.logback.core.ConsoleAppender[STDOUT] - This appender no longer admits a layout as a sub-component, set an encoder instead.
        00:25:32,075 |-WARN in ch.qos.logback.core.ConsoleAppender[STDOUT] - To ensure compatibility, wrapping your layout in LayoutWrappingEncoder.
        00:25:32,075 |-WARN in ch.qos.logback.core.ConsoleAppender[STDOUT] - See also http://logback.qos.ch/codes.html#layoutInsteadOfEncoder for details
        00:25:32,075 |-INFO in ch.qos.logback.classic.joran.action.RootLoggerAction - Setting level of ROOT logger to DEBUG
        00:25:32,075 |-INFO in ch.qos.logback.core.joran.action.AppenderRefAction - Attaching appender named [STDOUT] to Logger[ROOT]
        00:25:32,076 |-INFO in ch.qos.logback.classic.joran.action.ConfigurationAction - End of configuration.
        00:25:32,077 |-INFO in ch.qos.logback.classic.joran.JoranConfigurator@5bcab519 - Registering current configuration as safe fallback point
        
        00:25:32.081 [INFO ] [main] [webserver.WebServer] - Web Application Server started 8080 port.
        00:25:45.455 [DEBUG] [Thread-1] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 59139
        00:25:45.454 [DEBUG] [Thread-0] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 59138
        00:26:03.816 [DEBUG] [Thread-2] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 59148
        00:26:03.818 [DEBUG] [Thread-3] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 59149
        
        ```
        
    
    [localhost:8080/index.html로](http://localhost:8080/index.html로) 요청했을 때 해당 html 파일이 뜨지 않는 상황
    
    </aside>
    
    <aside>
    
    - BufferReader로 바꾼 후 로그
        
        ```jsx
        
        10:21:15.159 [DEBUG] [Thread-3] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 50224
        10:21:15.174 [DEBUG] [Thread-3] [webserver.RequestHandler] - Request Line: GET /index.html HTTP/1.1
        10:21:15.174 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Host: localhost:8080
        10:21:15.174 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Sec-Fetch-Dest: document
        10:21:15.174 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/18.6 Safari/605.1.15
        10:21:15.174 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Upgrade-Insecure-Requests: 1
        10:21:15.174 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
        10:21:15.175 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Sec-Fetch-Site: none
        10:21:15.175 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Sec-Fetch-Mode: navigate
        10:21:15.175 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Accept-Language: ko-KR,ko;q=0.9
        10:21:15.175 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Priority: u=0, i
        10:21:15.175 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Accept-Encoding: gzip, deflate
        10:21:15.175 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Connection: keep-alive
        10:21:15.175 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: 
        
        ```
        
    </aside>
    

### 기능 요구사항 반영 - 2. HTTP Request 내용 출력

- **[2단계]** 요청 첫 줄에서 URL만 뽑아내는 유틸리티 메서드 만들고 **단위 테스트** 돌리기
    
    목표: 현재 요청에 대해서 그 정적 파일을 띄우지 못 하는 상황이기에, 이를 파싱해서 정적 파일을 띄워야 함
    
    1. **“GET /index.html HTTP/1.1"이라는 문자열에서 /index.html만 정확히 분리해내는 독립적인 로직을 만듦**
        
        → **유틸리티 클래스**로 분리 for 유지보수를 감안한 구조 (src/main/java/util/HttpRequestUtils.java)
        
        BufferReader로 바꾼 후 만들어 낸 로그에서 확인했을 때 
        
        `String[] tokens = requestLine.split(" ");` 추출하면,
        
        token[0]: GET / token[1]: /index.html / token[2]: HTTP/1.1임을 알 수 있었음
        
        → token[1]을 출력해내야함
        
        - 파싱 로직 구현한 클래스 코드
            
            ```jsx
            package utils;
            
            import org.slf4j.Logger;
            import org.slf4j.LoggerFactory;
            
            public class HttpRequestUtils {
                private static final Logger logger = LoggerFactory.getLogger(HttpRequestUtils.class);
            
                // 요청하는 정적 파일을 분리하는 로직
                public static String parseUrl(String requestLine) {
                    if (requestLine == null || requestLine.isEmpty()) {
                        return null;
                    }

                    String[] tokens = requestLine.split(" ");
            
                    if (tokens.length < 2) {
                        return null;
                    }
                    
                    return tokens[1];
                }
            }
            ```
            
        
1. **Junit으로 검증하며 단위테스트 실행**
    
    (src/test/java/util/HttpRequestUtilsTest.java)
    
    - 테스트 코드
        
        ```jsx
        package utils;
        
        import org.junit.jupiter.api.Test;
        
        import static org.assertj.core.api.AssertionsForClassTypes.assertThat;
        
        class HttpRequestUtilsTest {
        
            @Test
            void parseUrl() {
                String requestLine = "GET /index.html HTTP/1.1";
                String url = HttpRequestUtils.parseUrl(requestLine);
                assertThat(url).isEqualTo("/index.html");
            }
        }
        ```
        
    
    <img width="1649" height="702" alt="스크린샷 2025-12-30 오후 4 16 11" src="https://github.com/user-attachments/assets/0829f1a8-3584-4f1a-917c-d9530dab8524" />
    (테스트 통과)
    

### 기능 요구사항 반영 - 1. 정적인 html 파일 응답(2)

- **[3단계]** 뽑아낸 URL에 해당하는 파일을 읽어 브라우저에 띄우기 (성공 시 `200 OK` 헤더 필수)

현재 코드는 정적 파일을 불러오는 것 없이, 그저 “Hello World”를 출력하고 있음

- 정적 파일 응답 로직 구성
    
    ```jsx
    public void run() {
            logger.debug("New Client Connect! Connected IP : {}, Port : {}", connection.getInetAddress(),
                    connection.getPort());
    
            try (InputStream in = connection.getInputStream(); OutputStream out = connection.getOutputStream()) {
                // OutputStream을 문자열로 읽기 위한 보조 스트림 연결
                BufferedReader br = new BufferedReader(new InputStreamReader(in, StandardCharsets.UTF_8));
    
                // HTTP 요청의 첫 번째 줄 읽음
                String line = br.readLine();
                if (line == null) {return;}
                logger.debug("Request Line: {}", line);
    
                String url = utils.HttpRequestUtils.parseUrl(line); // 추가한 라인
    
                // 나머지 헤더 정보 읽음
                while (!line.equals("")) {
                    line = br.readLine();
                    if (line == null) break;
                    logger.debug("Header: {}", line);
                }
    
                // 기본 값 설정
                if (url.equals("/")) {
                    url = "/index.html";
                }
    
                byte[] body = java.nio.file.Files.readAllBytes(new File("./src/main/resources/static" + url).toPath());
                DataOutputStream dos = new DataOutputStream(out);
                response200Header(dos, body.length);
                responseBody(dos, body);
            } catch (IOException e) {
                logger.error(e.getMessage());
            }
        }
    ```
    

힌트에서의 경로로는 인식되지 않아 아래와 같이 경로 지정 변경

```jsx
byte[] body = java.nio.file.Files.readAllBytes(new File("./src/main/resources/static" + url).toPath());
```

- 200헤더까지 확인 가능
    
    !<img width="949" height="958" alt="스크린샷 2025-12-30 오후 4 17 17" src="https://github.com/user-attachments/assets/3f767c7d-e66a-43ae-acc4-2bf4d9f4b247" />


- 화면이 깨져서 나타나는 문제 발생
    
    그 이유? 모든 요청에 대해 html으로 타입을 지정하고 있기 때문
    
    → step 2에서 구현
    

---

### 지금까지 구현을 스레드 측면에서 정리

현재는 새로운 요청이 올 때마다 새로운 스레드를 만드는 구현 (Thread-per-Request)

- 웹 서버 코드
    
    ```jsx
    while ((connection = listenSocket.accept()) != null) {
                    Thread thread = new Thread(new RequestHandler(connection));
                    thread.start();
                }
    ```
    

**현재 단계별 스레드의 활동**

| **단계** | **스레드의 역할 (Thread Side)** | **데이터 처리 (Data Side)** |
| --- | --- | --- |
| **1단계** | 클라이언트 소켓 연결을 스레드에 할당 | `InputStream`을 텍스트로 읽어 로그 출력 |
| **2단계** | 할당된 스레드 내에서 파싱 로직 수행 | URL(`index.html`) 추출 |
| **3단계** | 스레드가 로컬 파일 시스템(Disk I/O) 접근 | 파일 바이트를 읽어 `OutputStream`으로 전송 |
- 현재 스레드 로그
    
    ```jsx
    11:39:11.027 [INFO ] [main] [webserver.WebServer] - Web Application Server started 8080 port.
    11:39:19.159 [DEBUG] [Thread-0] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 53974
    11:39:19.159 [DEBUG] [Thread-1] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 53975
    11:39:19.161 [DEBUG] [Thread-0] [webserver.RequestHandler] - Request Line: GET /index.html HTTP/1.1
    11:39:19.162 [DEBUG] [Thread-0] [webserver.RequestHandler] - Header: Host: localhost:8080
    11:39:19.162 [DEBUG] [Thread-0] [webserver.RequestHandler] - Header: Connection: keep-alive
    11:39:19.162 [DEBUG] [Thread-0] [webserver.RequestHandler] - Header: Cache-Control: max-age=0
    11:39:19.162 [DEBUG] [Thread-0] [webserver.RequestHandler] - Header: sec-ch-ua: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24"
    11:39:19.162 [DEBUG] [Thread-0] [webserver.RequestHandler] - Header: sec-ch-ua-mobile: ?0
    11:39:19.162 [DEBUG] [Thread-0] [webserver.RequestHandler] - Header: sec-ch-ua-platform: "macOS"
    11:39:19.162 [DEBUG] [Thread-0] [webserver.RequestHandler] - Header: Upgrade-Insecure-Requests: 1
    11:39:19.162 [DEBUG] [Thread-0] [webserver.RequestHandler] - Header: User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36
    11:39:19.162 [DEBUG] [Thread-0] [webserver.RequestHandler] - Header: Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
    11:39:19.162 [DEBUG] [Thread-0] [webserver.RequestHandler] - Header: Sec-Fetch-Site: none
    11:39:19.162 [DEBUG] [Thread-0] [webserver.RequestHandler] - Header: Sec-Fetch-Mode: navigate
    11:39:19.162 [DEBUG] [Thread-0] [webserver.RequestHandler] - Header: Sec-Fetch-User: ?1
    11:39:19.162 [DEBUG] [Thread-0] [webserver.RequestHandler] - Header: Sec-Fetch-Dest: document
    11:39:19.162 [DEBUG] [Thread-0] [webserver.RequestHandler] - Header: Accept-Encoding: gzip, deflate, br, zstd
    11:39:19.162 [DEBUG] [Thread-0] [webserver.RequestHandler] - Header: Accept-Language: ko-KR,ko;q=0.9,en-US;q=0.8,en;q=0.7
    11:39:19.163 [DEBUG] [Thread-0] [webserver.RequestHandler] - Header: 
    11:39:19.175 [DEBUG] [Thread-1] [webserver.RequestHandler] - Request Line: GET /reset.css HTTP/1.1
    11:39:19.175 [DEBUG] [Thread-1] [webserver.RequestHandler] - Header: Host: localhost:8080
    11:39:19.175 [DEBUG] [Thread-1] [webserver.RequestHandler] - Header: Connection: keep-alive
    11:39:19.175 [DEBUG] [Thread-1] [webserver.RequestHandler] - Header: sec-ch-ua-platform: "macOS"
    11:39:19.176 [DEBUG] [Thread-1] [webserver.RequestHandler] - Header: User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36
    11:39:19.176 [DEBUG] [Thread-1] [webserver.RequestHandler] - Header: sec-ch-ua: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24"
    11:39:19.176 [DEBUG] [Thread-1] [webserver.RequestHandler] - Header: sec-ch-ua-mobile: ?0
    11:39:19.176 [DEBUG] [Thread-1] [webserver.RequestHandler] - Header: Accept: text/css,*/*;q=0.1
    11:39:19.176 [DEBUG] [Thread-1] [webserver.RequestHandler] - Header: Sec-Fetch-Site: same-origin
    11:39:19.176 [DEBUG] [Thread-1] [webserver.RequestHandler] - Header: Sec-Fetch-Mode: no-cors
    11:39:19.176 [DEBUG] [Thread-1] [webserver.RequestHandler] - Header: Sec-Fetch-Dest: style
    11:39:19.176 [DEBUG] [Thread-1] [webserver.RequestHandler] - Header: Referer: http://localhost:8080/index.html
    11:39:19.176 [DEBUG] [Thread-2] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 53976
    11:39:19.176 [DEBUG] [Thread-1] [webserver.RequestHandler] - Header: Accept-Encoding: gzip, deflate, br, zstd
    11:39:19.176 [DEBUG] [Thread-1] [webserver.RequestHandler] - Header: Accept-Language: ko-KR,ko;q=0.9,en-US;q=0.8,en;q=0.7
    11:39:19.176 [DEBUG] [Thread-1] [webserver.RequestHandler] - Header: 
    11:39:19.176 [DEBUG] [Thread-2] [webserver.RequestHandler] - Request Line: GET /global.css HTTP/1.1
    11:39:19.176 [DEBUG] [Thread-2] [webserver.RequestHandler] - Header: Host: localhost:8080
    11:39:19.176 [DEBUG] [Thread-2] [webserver.RequestHandler] - Header: Connection: keep-alive
    11:39:19.176 [DEBUG] [Thread-2] [webserver.RequestHandler] - Header: sec-ch-ua-platform: "macOS"
    11:39:19.176 [DEBUG] [Thread-2] [webserver.RequestHandler] - Header: User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36
    11:39:19.176 [DEBUG] [Thread-2] [webserver.RequestHandler] - Header: sec-ch-ua: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24"
    11:39:19.176 [DEBUG] [Thread-2] [webserver.RequestHandler] - Header: sec-ch-ua-mobile: ?0
    11:39:19.176 [DEBUG] [Thread-2] [webserver.RequestHandler] - Header: Accept: text/css,*/*;q=0.1
    11:39:19.176 [DEBUG] [Thread-2] [webserver.RequestHandler] - Header: Sec-Fetch-Site: same-origin
    11:39:19.176 [DEBUG] [Thread-2] [webserver.RequestHandler] - Header: Sec-Fetch-Mode: no-cors
    11:39:19.176 [DEBUG] [Thread-3] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 53977
    11:39:19.176 [DEBUG] [Thread-2] [webserver.RequestHandler] - Header: Sec-Fetch-Dest: style
    11:39:19.176 [DEBUG] [Thread-2] [webserver.RequestHandler] - Header: Referer: http://localhost:8080/index.html
    11:39:19.176 [DEBUG] [Thread-2] [webserver.RequestHandler] - Header: Accept-Encoding: gzip, deflate, br, zstd
    11:39:19.176 [DEBUG] [Thread-4] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 53978
    11:39:19.176 [DEBUG] [Thread-2] [webserver.RequestHandler] - Header: Accept-Language: ko-KR,ko;q=0.9,en-US;q=0.8,en;q=0.7
    11:39:19.176 [DEBUG] [Thread-2] [webserver.RequestHandler] - Header: 
    11:39:19.177 [DEBUG] [Thread-3] [webserver.RequestHandler] - Request Line: GET /main.css HTTP/1.1
    11:39:19.177 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Host: localhost:8080
    11:39:19.177 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Connection: keep-alive
    11:39:19.177 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: sec-ch-ua-platform: "macOS"
    11:39:19.177 [DEBUG] [Thread-4] [webserver.RequestHandler] - Request Line: GET /img/signiture.svg HTTP/1.1
    11:39:19.177 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36
    11:39:19.177 [DEBUG] [Thread-4] [webserver.RequestHandler] - Header: Host: localhost:8080
    11:39:19.177 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: sec-ch-ua: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24"
    11:39:19.177 [DEBUG] [Thread-4] [webserver.RequestHandler] - Header: Connection: keep-alive
    11:39:19.177 [DEBUG] [Thread-4] [webserver.RequestHandler] - Header: sec-ch-ua-platform: "macOS"
    11:39:19.177 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: sec-ch-ua-mobile: ?0
    11:39:19.177 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Accept: text/css,*/*;q=0.1
    11:39:19.177 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Sec-Fetch-Site: same-origin
    11:39:19.177 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Sec-Fetch-Mode: no-cors
    11:39:19.177 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Sec-Fetch-Dest: style
    11:39:19.177 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Referer: http://localhost:8080/index.html
    11:39:19.177 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Accept-Encoding: gzip, deflate, br, zstd
    11:39:19.177 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: Accept-Language: ko-KR,ko;q=0.9,en-US;q=0.8,en;q=0.7
    11:39:19.177 [DEBUG] [Thread-3] [webserver.RequestHandler] - Header: 
    11:39:19.177 [DEBUG] [Thread-4] [webserver.RequestHandler] - Header: User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36
    11:39:19.177 [DEBUG] [Thread-4] [webserver.RequestHandler] - Header: sec-ch-ua: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24"
    11:39:19.177 [DEBUG] [Thread-4] [webserver.RequestHandler] - Header: sec-ch-ua-mobile: ?0
    11:39:19.177 [DEBUG] [Thread-4] [webserver.RequestHandler] - Header: Accept: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8
    11:39:19.177 [DEBUG] [Thread-4] [webserver.RequestHandler] - Header: Sec-Fetch-Site: same-origin
    11:39:19.177 [DEBUG] [Thread-4] [webserver.RequestHandler] - Header: Sec-Fetch-Mode: no-cors
    11:39:19.177 [DEBUG] [Thread-4] [webserver.RequestHandler] - Header: Sec-Fetch-Dest: image
    11:39:19.177 [DEBUG] [Thread-4] [webserver.RequestHandler] - Header: Referer: http://localhost:8080/index.html
    11:39:19.177 [DEBUG] [Thread-4] [webserver.RequestHandler] - Header: Accept-Encoding: gzip, deflate, br, zstd
    11:39:19.177 [DEBUG] [Thread-4] [webserver.RequestHandler] - Header: Accept-Language: ko-KR,ko;q=0.9,en-US;q=0.8,en;q=0.7
    11:39:19.177 [DEBUG] [Thread-4] [webserver.RequestHandler] - Header: 
    11:39:19.178 [DEBUG] [Thread-5] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 53979
    11:39:19.178 [DEBUG] [Thread-5] [webserver.RequestHandler] - Request Line: GET /img/like.svg HTTP/1.1
    11:39:19.178 [DEBUG] [Thread-5] [webserver.RequestHandler] - Header: Host: localhost:8080
    11:39:19.178 [DEBUG] [Thread-5] [webserver.RequestHandler] - Header: Connection: keep-alive
    11:39:19.178 [DEBUG] [Thread-5] [webserver.RequestHandler] - Header: sec-ch-ua-platform: "macOS"
    11:39:19.178 [DEBUG] [Thread-5] [webserver.RequestHandler] - Header: User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36
    11:39:19.178 [DEBUG] [Thread-5] [webserver.RequestHandler] - Header: sec-ch-ua: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24"
    11:39:19.178 [DEBUG] [Thread-5] [webserver.RequestHandler] - Header: sec-ch-ua-mobile: ?0
    11:39:19.178 [DEBUG] [Thread-5] [webserver.RequestHandler] - Header: Accept: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8
    11:39:19.178 [DEBUG] [Thread-5] [webserver.RequestHandler] - Header: Sec-Fetch-Site: same-origin
    11:39:19.178 [DEBUG] [Thread-5] [webserver.RequestHandler] - Header: Sec-Fetch-Mode: no-cors
    11:39:19.179 [DEBUG] [Thread-5] [webserver.RequestHandler] - Header: Sec-Fetch-Dest: image
    11:39:19.179 [DEBUG] [Thread-5] [webserver.RequestHandler] - Header: Referer: http://localhost:8080/index.html
    11:39:19.179 [DEBUG] [Thread-5] [webserver.RequestHandler] - Header: Accept-Encoding: gzip, deflate, br, zstd
    11:39:19.179 [DEBUG] [Thread-5] [webserver.RequestHandler] - Header: Accept-Language: ko-KR,ko;q=0.9,en-US;q=0.8,en;q=0.7
    11:39:19.179 [DEBUG] [Thread-5] [webserver.RequestHandler] - Header: 
    11:39:19.179 [DEBUG] [Thread-6] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 53980
    11:39:19.179 [DEBUG] [Thread-7] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 53981
    11:39:19.179 [DEBUG] [Thread-6] [webserver.RequestHandler] - Request Line: GET /img/comment.svg HTTP/1.1
    11:39:19.179 [DEBUG] [Thread-8] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 53982
    11:39:19.179 [DEBUG] [Thread-6] [webserver.RequestHandler] - Header: Host: localhost:8080
    11:39:19.179 [DEBUG] [Thread-7] [webserver.RequestHandler] - Request Line: GET /img/bookMark.svg HTTP/1.1
    11:39:19.180 [DEBUG] [Thread-6] [webserver.RequestHandler] - Header: Connection: keep-alive
    11:39:19.180 [DEBUG] [Thread-8] [webserver.RequestHandler] - Request Line: GET /img/ci_chevron-left.svg HTTP/1.1
    11:39:19.180 [DEBUG] [Thread-6] [webserver.RequestHandler] - Header: sec-ch-ua-platform: "macOS"
    11:39:19.180 [DEBUG] [Thread-6] [webserver.RequestHandler] - Header: User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36
    11:39:19.180 [DEBUG] [Thread-8] [webserver.RequestHandler] - Header: Host: localhost:8080
    11:39:19.180 [DEBUG] [Thread-7] [webserver.RequestHandler] - Header: Host: localhost:8080
    11:39:19.180 [DEBUG] [Thread-8] [webserver.RequestHandler] - Header: Connection: keep-alive
    11:39:19.180 [DEBUG] [Thread-8] [webserver.RequestHandler] - Header: sec-ch-ua-platform: "macOS"
    11:39:19.180 [DEBUG] [Thread-7] [webserver.RequestHandler] - Header: Connection: keep-alive
    11:39:19.180 [DEBUG] [Thread-8] [webserver.RequestHandler] - Header: User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36
    11:39:19.180 [DEBUG] [Thread-8] [webserver.RequestHandler] - Header: sec-ch-ua: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24"
    11:39:19.180 [DEBUG] [Thread-7] [webserver.RequestHandler] - Header: sec-ch-ua-platform: "macOS"
    11:39:19.180 [DEBUG] [Thread-7] [webserver.RequestHandler] - Header: User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36
    11:39:19.180 [DEBUG] [Thread-6] [webserver.RequestHandler] - Header: sec-ch-ua: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24"
    11:39:19.180 [DEBUG] [Thread-7] [webserver.RequestHandler] - Header: sec-ch-ua: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24"
    11:39:19.180 [DEBUG] [Thread-6] [webserver.RequestHandler] - Header: sec-ch-ua-mobile: ?0
    11:39:19.180 [DEBUG] [Thread-6] [webserver.RequestHandler] - Header: Accept: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8
    11:39:19.180 [DEBUG] [Thread-7] [webserver.RequestHandler] - Header: sec-ch-ua-mobile: ?0
    11:39:19.180 [DEBUG] [Thread-7] [webserver.RequestHandler] - Header: Accept: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8
    11:39:19.180 [DEBUG] [Thread-6] [webserver.RequestHandler] - Header: Sec-Fetch-Site: same-origin
    11:39:19.180 [DEBUG] [Thread-7] [webserver.RequestHandler] - Header: Sec-Fetch-Site: same-origin
    11:39:19.180 [DEBUG] [Thread-6] [webserver.RequestHandler] - Header: Sec-Fetch-Mode: no-cors
    11:39:19.180 [DEBUG] [Thread-7] [webserver.RequestHandler] - Header: Sec-Fetch-Mode: no-cors
    11:39:19.180 [DEBUG] [Thread-7] [webserver.RequestHandler] - Header: Sec-Fetch-Dest: image
    11:39:19.180 [DEBUG] [Thread-7] [webserver.RequestHandler] - Header: Referer: http://localhost:8080/index.html
    11:39:19.180 [DEBUG] [Thread-7] [webserver.RequestHandler] - Header: Accept-Encoding: gzip, deflate, br, zstd
    11:39:19.180 [DEBUG] [Thread-6] [webserver.RequestHandler] - Header: Sec-Fetch-Dest: image
    11:39:19.180 [DEBUG] [Thread-9] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 53983
    11:39:19.180 [DEBUG] [Thread-6] [webserver.RequestHandler] - Header: Referer: http://localhost:8080/index.html
    11:39:19.180 [DEBUG] [Thread-7] [webserver.RequestHandler] - Header: Accept-Language: ko-KR,ko;q=0.9,en-US;q=0.8,en;q=0.7
    11:39:19.180 [DEBUG] [Thread-8] [webserver.RequestHandler] - Header: sec-ch-ua-mobile: ?0
    11:39:19.180 [DEBUG] [Thread-8] [webserver.RequestHandler] - Header: Accept: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8
    11:39:19.180 [DEBUG] [Thread-7] [webserver.RequestHandler] - Header: 
    11:39:19.180 [DEBUG] [Thread-8] [webserver.RequestHandler] - Header: Sec-Fetch-Site: same-origin
    11:39:19.180 [DEBUG] [Thread-9] [webserver.RequestHandler] - Request Line: GET /img/ci_chevron-right.svg HTTP/1.1
    11:39:19.180 [DEBUG] [Thread-8] [webserver.RequestHandler] - Header: Sec-Fetch-Mode: no-cors
    11:39:19.180 [DEBUG] [Thread-8] [webserver.RequestHandler] - Header: Sec-Fetch-Dest: image
    11:39:19.180 [DEBUG] [Thread-9] [webserver.RequestHandler] - Header: Host: localhost:8080
    11:39:19.180 [DEBUG] [Thread-8] [webserver.RequestHandler] - Header: Referer: http://localhost:8080/index.html
    11:39:19.180 [DEBUG] [Thread-9] [webserver.RequestHandler] - Header: Connection: keep-alive
    11:39:19.180 [DEBUG] [Thread-8] [webserver.RequestHandler] - 
    ```
    

스레드가 왜이렇게 많이 생기는가? (한 번 요청에 스레드 9개 발생)

→ html 파일에 있는 파일, 이미지 등을 불러오기 위한 스레드가 생성되고 있는 것 (추가 요청이 여러 번 있음)

⇒ 리소스 낭비 / 스레드 생성 비용 문제

+) 코드에서는 연결이 됐을 때만 스레드를 새로 생성하는 것으로 보이는데?

: HTML ‘의존성’의 문제

브라우저는 화면을 빨리 띄우기 위해 CSS와 이미지 파일들을 **동시에(Parallel)** 서버에 요청함 (뼝렬 처리)

→ 이를 독립적인 요청으로 간주하고 새로운 스레드를 만들어 해결함

이를 해결하기 위해 “스레드 풀”을 도입해야함

---

### 기존 코드의 구조 변경

- **[4단계]** `WebServer`의 스레드 생성 로직을 `ExecutorService` 스레드 풀로 교체하기

1. 한 번 요청에 스레드가 10개 발생했기에, 이를 참고해 스레드 개수를 10개로 제한 
    
    → 브라우저 동시성에 대응하고, 대기 시간을 최소화 하기 위함
    
    ```jsx
     private static final ExecutorService executorService = Executors.newFixedThreadPool(10);
    ```
    

1. 스레드 생성 방식 변경
    
    ```jsx
    // 서버소켓을 생성한다. 웹서버는 기본적으로 8080번 포트를 사용한다.
    try (ServerSocket listenSocket = new ServerSocket(port)) {
        logger.info("Web Application Server started {} port.", port);
    
        // 클라이언트가 연결될때까지 대기한다.
        Socket connection;
        while ((connection = listenSocket.accept()) != null) {
            executorService.execute(new RequestHandler(connection)); // 변경한 로직
        }
    } finally {
        // 서버 종료 시 스레드 풀 종료
        executorService.shutdown();
    }
    ```
    

- 기대 효과: 스레드 재사용 / 리소스 한계 설정 / 성능 향상

*동작하는지 테스트를 위해 스레드 개수 제한 5개로 변경

(아래 부하테스트를 통해 최종적으로 스레드 개수 2개로 설정)

- 최대 5개의 스레드만 생성되는 로그
    
    ```jsx
    12:08:31.161 [INFO ] [main] [webserver.WebServer] - Web Application Server started 8080 port.
    12:08:49.569 [DEBUG] [pool-1-thread-2] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 61191
    12:08:49.569 [DEBUG] [pool-1-thread-1] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 61190
    12:08:49.571 [DEBUG] [pool-1-thread-1] [webserver.RequestHandler] - Request Line: GET /index.html HTTP/1.1
    12:08:49.572 [DEBUG] [pool-1-thread-1] [webserver.RequestHandler] - Header: Host: localhost:8080
    12:08:49.572 [DEBUG] [pool-1-thread-1] [webserver.RequestHandler] - Header: Connection: keep-alive
    12:08:49.572 [DEBUG] [pool-1-thread-1] [webserver.RequestHandler] - Header: Cache-Control: max-age=0
    12:08:49.572 [DEBUG] [pool-1-thread-1] [webserver.RequestHandler] - Header: sec-ch-ua: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24"
    12:08:49.572 [DEBUG] [pool-1-thread-1] [webserver.RequestHandler] - Header: sec-ch-ua-mobile: ?0
    12:08:49.572 [DEBUG] [pool-1-thread-1] [webserver.RequestHandler] - Header: sec-ch-ua-platform: "macOS"
    12:08:49.572 [DEBUG] [pool-1-thread-1] [webserver.RequestHandler] - Header: Upgrade-Insecure-Requests: 1
    12:08:49.572 [DEBUG] [pool-1-thread-1] [webserver.RequestHandler] - Header: User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36
    12:08:49.572 [DEBUG] [pool-1-thread-1] [webserver.RequestHandler] - Header: Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
    12:08:49.572 [DEBUG] [pool-1-thread-1] [webserver.RequestHandler] - Header: Sec-Fetch-Site: none
    12:08:49.572 [DEBUG] [pool-1-thread-1] [webserver.RequestHandler] - Header: Sec-Fetch-Mode: navigate
    12:08:49.573 [DEBUG] [pool-1-thread-1] [webserver.RequestHandler] - Header: Sec-Fetch-User: ?1
    12:08:49.573 [DEBUG] [pool-1-thread-1] [webserver.RequestHandler] - Header: Sec-Fetch-Dest: document
    12:08:49.573 [DEBUG] [pool-1-thread-1] [webserver.RequestHandler] - Header: Accept-Encoding: gzip, deflate, br, zstd
    12:08:49.573 [DEBUG] [pool-1-thread-1] [webserver.RequestHandler] - Header: Accept-Language: ko-KR,ko;q=0.9,en-US;q=0.8,en;q=0.7
    12:08:49.573 [DEBUG] [pool-1-thread-1] [webserver.RequestHandler] - Header: 
    12:08:49.584 [DEBUG] [pool-1-thread-2] [webserver.RequestHandler] - Request Line: GET /reset.css HTTP/1.1
    12:08:49.585 [DEBUG] [pool-1-thread-2] [webserver.RequestHandler] - Header: Host: localhost:8080
    12:08:49.585 [DEBUG] [pool-1-thread-2] [webserver.RequestHandler] - Header: Connection: keep-alive
    12:08:49.585 [DEBUG] [pool-1-thread-2] [webserver.RequestHandler] - Header: sec-ch-ua-platform: "macOS"
    12:08:49.585 [DEBUG] [pool-1-thread-2] [webserver.RequestHandler] - Header: User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36
    12:08:49.585 [DEBUG] [pool-1-thread-2] [webserver.RequestHandler] - Header: sec-ch-ua: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24"
    12:08:49.585 [DEBUG] [pool-1-thread-2] [webserver.RequestHandler] - Header: sec-ch-ua-mobile: ?0
    12:08:49.585 [DEBUG] [pool-1-thread-2] [webserver.RequestHandler] - Header: Accept: text/css,*/*;q=0.1
    12:08:49.585 [DEBUG] [pool-1-thread-2] [webserver.RequestHandler] - Header: Sec-Fetch-Site: same-origin
    12:08:49.585 [DEBUG] [pool-1-thread-2] [webserver.RequestHandler] - Header: Sec-Fetch-Mode: no-cors
    12:08:49.585 [DEBUG] [pool-1-thread-2] [webserver.RequestHandler] - Header: Sec-Fetch-Dest: style
    12:08:49.585 [DEBUG] [pool-1-thread-2] [webserver.RequestHandler] - Header: Referer: http://localhost:8080/index.html
    12:08:49.585 [DEBUG] [pool-1-thread-2] [webserver.RequestHandler] - Header: Accept-Encoding: gzip, deflate, br, zstd
    12:08:49.585 [DEBUG] [pool-1-thread-2] [webserver.RequestHandler] - Header: Accept-Language: ko-KR,ko;q=0.9,en-US;q=0.8,en;q=0.7
    12:08:49.585 [DEBUG] [pool-1-thread-2] [webserver.RequestHandler] - Header: 
    12:08:49.586 [DEBUG] [pool-1-thread-3] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 61192
    12:08:49.586 [DEBUG] [pool-1-thread-4] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 61193
    12:08:49.586 [DEBUG] [pool-1-thread-3] [webserver.RequestHandler] - Request Line: GET /global.css HTTP/1.1
    12:08:49.587 [DEBUG] [pool-1-thread-4] [webserver.RequestHandler] - Request Line: GET /main.css HTTP/1.1
    12:08:49.587 [DEBUG] [pool-1-thread-4] [webserver.RequestHandler] - Header: Host: localhost:8080
    12:08:49.587 [DEBUG] [pool-1-thread-4] [webserver.RequestHandler] - Header: Connection: keep-alive
    12:08:49.587 [DEBUG] [pool-1-thread-3] [webserver.RequestHandler] - Header: Host: localhost:8080
    12:08:49.587 [DEBUG] [pool-1-thread-4] [webserver.RequestHandler] - Header: sec-ch-ua-platform: "macOS"
    12:08:49.587 [DEBUG] [pool-1-thread-4] [webserver.RequestHandler] - Header: User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36
    12:08:49.587 [DEBUG] [pool-1-thread-4] [webserver.RequestHandler] - Header: sec-ch-ua: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24"
    12:08:49.587 [DEBUG] [pool-1-thread-4] [webserver.RequestHandler] - Header: sec-ch-ua-mobile: ?0
    12:08:49.587 [DEBUG] [pool-1-thread-4] [webserver.RequestHandler] - Header: Accept: text/css,*/*;q=0.1
    12:08:49.587 [DEBUG] [pool-1-thread-4] [webserver.RequestHandler] - Header: Sec-Fetch-Site: same-origin
    12:08:49.587 [DEBUG] [pool-1-thread-4] [webserver.RequestHandler] - Header: Sec-Fetch-Mode: no-cors
    12:08:49.587 [DEBUG] [pool-1-thread-4] [webserver.RequestHandler] - Header: Sec-Fetch-Dest: style
    12:08:49.587 [DEBUG] [pool-1-thread-4] [webserver.RequestHandler] - Header: Referer: http://localhost:8080/index.html
    12:08:49.587 [DEBUG] [pool-1-thread-4] [webserver.RequestHandler] - Header: Accept-Encoding: gzip, deflate, br, zstd
    12:08:49.587 [DEBUG] [pool-1-thread-3] [webserver.RequestHandler] - Header: Connection: keep-alive
    12:08:49.587 [DEBUG] [pool-1-thread-5] [webserver.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 61194
    ```
    

<img width="1649" height="731" alt="스크린샷 2025-12-30 오후 4 18 47" src="https://github.com/user-attachments/assets/83dcc903-43a7-4433-a6d2-6217988cce48" />


**+) 스레드 개수 제한에 대한 기준은 무엇으로 잡는 게 좋은가?**

**경우 1) CPU 집약적 작업**

: 스레드가 많아도 소용없음. 오히려 context switching 비용만 늘어나게 됨

- 권장 개수: CPU 코어 수 + 1 (코어마다 스레드 하나 붙음)

**경우 2) I/O 집약적 작업**

: 스레드가 파일을 읽거나, 네트워크 응답을 기다리는 동안 CPU는 쉬고 있음

→ 스레드를 늘려 CPU가 쉬지 않게 해야함

- 권장 개수: CPU 코어수 X (1 + 대기시간 / 작업시간)

→ 부하테스트를 통해 결정하는 게 베스트

Throughput과 Latency를 확인하며 성능의 임계점을 찾아 그 직전 값을 설정

[적정 스레드 크기 산정을 위한 부하 테스트](https://github.com/shinminkyoung1/be-was/wiki/웹-서버-1단계-%E2%80%90-적정-스레드-풀-크기-산정을-위한-부하-테스트) 

---

### OOP와 클린 코딩

- **[5단계]** 중복 코드를 제거하고 클래스 역할을 나누어 리팩토링하기

- 유지보수에 좋은 구조에 대해 고민하고 코드를 개선
    1. **url을 분리하는 로직을 유틸리티 클래스로 분리함**
        - 윗 내용 참고
    2. **책임 분리**
        - 현재 RequestHandler 코드
            
            ```jsx
            package webserver;
            
            import java.io.*;
            import java.net.Socket;
            import java.nio.charset.StandardCharsets;
            
            import org.slf4j.Logger;
            import org.slf4j.LoggerFactory;
            
            public class RequestHandler implements Runnable {
                private static final Logger logger = LoggerFactory.getLogger(RequestHandler.class);
            
                private Socket connection;
            
                public RequestHandler(Socket connectionSocket) {
                    this.connection = connectionSocket;
                }
            
                public void run() {
                    logger.debug("New Client Connect! Connected IP : {}, Port : {}", connection.getInetAddress(),
                            connection.getPort());
            
                    try (InputStream in = connection.getInputStream(); OutputStream out = connection.getOutputStream()) {
                        // OutputStream을 문자열로 읽기 위한 보조 스트림 연결
                        BufferedReader br = new BufferedReader(new InputStreamReader(in, StandardCharsets.UTF_8));
            
                        // HTTP 요청의 첫 번째 줄 읽음
                        String line = br.readLine();
                        if (line == null) {return;}
                        logger.debug("Request Line: {}", line);
            
                        String url = utils.HttpRequestUtils.parseUrl(line);
            
                        // 나머지 헤더 정보 읽음
                        while (!line.equals("")) {
                            line = br.readLine();
                            if (line == null) break;
                            logger.debug("Header: {}", line);
                        }
            
                        // 기본 값 설정
                        if (url.equals("/")) {
                            url = "/index.html";
                        }
            
                        byte[] body = java.nio.file.Files.readAllBytes(new File("./src/main/resources/static" + url).toPath());
                        DataOutputStream dos = new DataOutputStream(out);
                        response200Header(dos, body.length);
                        responseBody(dos, body);
                    } catch (IOException e) {
                        logger.error(e.getMessage());
                    }
                }
            
                private void response200Header(DataOutputStream dos, int lengthOfBodyContent) {
                    try {
                        dos.writeBytes("HTTP/1.1 200 OK \r\n");
                        dos.writeBytes("Content-Type: text/html;charset=utf-8\r\n");
                        dos.writeBytes("Content-Length: " + lengthOfBodyContent + "\r\n");
                        dos.writeBytes("\r\n");
                    } catch (IOException e) {
                        logger.error(e.getMessage());
                    }
                }
            
                private void responseBody(DataOutputStream dos, byte[] body) {
                    try {
                        dos.write(body, 0, body.length);
                        dos.flush();
                    } catch (IOException e) {
                        logger.error(e.getMessage());
                    }
                }
            }
            ```
            
        
        run() 클래스 안에 1. HTTP 메시지 파싱 2. 파일 읽기 3. 네트워크 전송의 책임을 가지고 있음
        
        → **관심사의 분리(Separation of Concerns)** 원칙에 따라 리팩토링
        
        1. 역할 분담 설계
        
        | **클래스** | **역할**  | **핵심 로직** |
        | --- | --- | --- |
        | **`HttpRequest`** | 요청 데이터의 추상화 | `InputStream`을 읽어 URL, 헤더 등을 필드로 저장 |
        | **`HttpResponse`** | 응답 데이터의 구조화 | 헤더 설정, 바디 작성, `OutputStream`으로 최종 전송 |
        | **`RequestHandler`** | 로직 흐름 제어 (Controller) | 요청을 받고, 파일을 읽어 응답에 담는 흐름만 관리 |
        
        b. 구현
        
        - 클래스 별로 파일을 분리 for 가독성 / 컴파일 단위 / 재사용성 → 유지보수
            
            ```jsx
            src/main/java/
            └── webserver/
                ├── RequestHandler.java   (기존 파일)
                ├── HttpRequest.java      (신규 파일 - 요청 파싱 담당)
                └── HttpResponse.java     (신규 파일 - 응답 생성 담당)
            ```
            
        - 수정한 RequestHandler.java
            
            ```jsx
            package webserver;
            
            import java.io.*;
            import java.net.Socket;
            import java.nio.charset.StandardCharsets;
            
            import org.slf4j.Logger;
            import org.slf4j.LoggerFactory;
            
            public class RequestHandler implements Runnable {
                private static final Logger logger = LoggerFactory.getLogger(RequestHandler.class);
            
                private Socket connection;
            
                public RequestHandler(Socket connectionSocket) {
                    this.connection = connectionSocket;
                }
            
                public void run() {
                    logger.debug("New Client Connect! Connected IP : {}, Port : {}", connection.getInetAddress(),
                            connection.getPort());
            
                    try (InputStream in = connection.getInputStream(); OutputStream out = connection.getOutputStream()) {
                        // 요청 객체 생성
                        HttpRequest request = new HttpRequest(in);
            
                        // 응답 객체 생성
                        HttpResponse response = new HttpResponse(out);
            
                        String url = request.getUrl();
                        if (url == null) return;
            
                        // 기본 값 설정
                        if (url.equals("/")) {
                            url = "/index.html";
                        }
            
                        response.fileResponse(url);
            
                    } catch (IOException e) {
                        logger.error(e.getMessage());
                    }
                }
            }
            ```
            
        - HttpRequest.java
            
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
                    while (line.equals("")) {
                        line = br.readLine();
                        if (line == null) break;
                        logger.debug("Header: {}", line);
                    }
                }
                
                public String getUrl() {
                    return url;
                }
            }
            ```
            
        - HttpResponse.java
            
            ```jsx
            package webserver;
            
            import org.slf4j.Logger;
            import org.slf4j.LoggerFactory;
            
            import java.io.DataOutputStream;
            import java.io.File;
            import java.io.IOException;
            import java.io.OutputStream;
            
            public class HttpResponse {
                public static final Logger logger = LoggerFactory.getLogger(HttpResponse.class);
                private DataOutputStream dos;
            
                public HttpResponse(OutputStream out) {
                    this.dos = new DataOutputStream(out);
                }
            
                public void fileResponse(String url) {
                    try {
                        // URL 기반 파일 읽기
                        byte[] body = java.nio.file.Files.readAllBytes(new File("./src/main/resources/static" + url).toPath());
            
                        // response200Header 내용
                        dos.writeBytes("HTTP/1.1 200 OK \r\n");
                        dos.writeBytes("Content-Type: text/html;charset=utf-8\r\n");
                        dos.writeBytes("Content-Length: " + body.length + "\r\n");
                        dos.writeBytes("\r\n");
            
                        // responseBody 내용
                        dos.write(body, 0, body.length);
                        dos.flush();
                    } catch (IOException e) {
                        logger.error(e.getMessage());
                    }
                }
            }
            
            ```
            
        
        *현재 코드에서는 Content-Type을 모두 `text/html;charset=utf-8` 로 반환하고 있음
        
    
    동일하게 동작 가능
    
    <img width="3316" height="800" alt="image" src="https://github.com/user-attachments/assets/554bfd6d-e9fb-4d00-b7cb-b1b5c7007bf4" />

    
    1. **모델 형식 Record로 변경**
        - 기존 코드 (User.java)
            
            ```jsx
            package model;
            
            public class User {
                private String userId;
                private String password;
                private String name;
                private String email;
            
                public User(String userId, String password, String name, String email) {
                    this.userId = userId;
                    this.password = password;
                    this.name = name;
                    this.email = email;
                }
            
                public String getUserId() {
                    return userId;
                }
            
                public String getPassword() {
                    return password;
                }
            
                public String getName() {
                    return name;
                }
            
                public String getEmail() {
                    return email;
                }
            
                @Override
                public String toString() {
                    return "User [userId=" + userId + ", password=" + password + ", name=" + name + ", email=" + email + "]";
                }
            }
            ```
            
        
        변경 코드
        
        ```jsx
        package model;
        
        public record User(String userId, String password, String name, String email) {
        }
        ```
        
        생성자, Getter, toString, equals, hashCode가 자동 생성
        
        - 장점: 코드 양 감소 / 불변성 / 표준 메서드 자동 구현
        
        +) database.java에서 기존에는 getUserId()로 호출하던 것을 그냥 userId()로 호출하는 것으로 변경
        
    
    1. **데이터베이스 유지보수 (객체지향 설계와 멀티스레드 환경 반영)**
        - 기존 [database.java](http://database.java) 코드
            
            ```jsx
            package db;
            
            import model.User;
            
            import java.util.Collection;
            import java.util.HashMap;
            import java.util.Map;
            
            public class Database {
                private static Map<String, User> users = new HashMap<>();
            
                public static void addUser(User user) {
                    users.put(user.userId(), user);
                }
            
                public static User findUserById(String userId) {
                    return users.get(userId);
                }
            
                public static Collection<User> findAll() {
                    return users.values();
                }
            }
            ```
            
        1. **스레드 안정성 확보 (CurrentHashMap)**
            
            ```jsx
            // 변경 전
            private static Map<String, User> users = new HashMap<>();
            
            // 변경 후
            private static Map<String, User> users = new java.util.concurrent.ConcurrentHashMap<>(); 
            ```
            
            - HashMap을 사용하면 데이터 유실, 무한 루프 문제가 발생할 수 있음 (동시성 문제)
            - ConcurrentHashMap → “분할잠금” → 병렬 작업을 가능하게 해 높은 성능 보장
            
            `ConcurrentHashMap`을 사용하면 여러 스레드가 동시에 회원가입을 하더라도 데이터 안전성 보장
            
            - 읽는 것에는 잠금을 하지 않고, 유저를 추가하는 등의 작업에서 잠궈놓고 작업을 수행함
            
    
    ---
    
    ### 주요 개념 정리
    
    - **스레드 풀 도입 이유**: 매 요청마다 스레드를 생성할 때 발생하는 오버헤드와 자원 고갈 위험을 방지하기 위함
    - **클래스 분리 이유**: HTTP 요청의 파싱과 응답 생성을 독립된 객체로 분리하여 코드의 가독성과 유지보수성을 높임
    - **ConcurrentHashMap 사용 이유**: 멀티스레드 환경에서 사용자 데이터의 무결성을 보장하기 위함
    - **Record 사용 이유**: 불변 DTO를 가장 간결하고 안전하게 표현하기 위함