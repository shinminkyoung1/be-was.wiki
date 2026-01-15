### 2. register.html

- **요구 리스트**
    
    회원가입 화면
    
    아이디, 닉네임, 비밀번호를 입력하는 폼이 있음(모두 최소 4글자 이상으로 제한됨) ✅
    
    생성 시, 아이디와 닉네임에 중복이 있을 경우 회원 가입이 불가능해야함 ✅
    
    [회원가입] 버튼을 누르면 로그인 화면으로 이동함 ✅
    


    

1. **아이디, 닉네임, 비밀번호 입력 최소 4글자 이상으로 제한**
    1. **UserRequestHandler 내 유효성 검증 로직 추가**
        
        ```java
        private void register(HttpRequest request, HttpResponse response) {
                String userId = request.getParameter("userId");
                String password = request.getParameter("password");
                String name = request.getParameter("name");
                String email = request.getParameter("email");
        
                logger.debug("Parsing Check - ID: {}, PW: {}, Name: {}, Email: {}", userId, password, name, email);
        
                // 유효성 검사
                if (isAnyEmpty(userId, password, name)) {
                    logger.warn("Registration failed: Missing required parameters.");
                    response.sendError(HttpStatus.BAD_REQUEST);
                    return;
                }
                
                // 최소 4글자 이상 검증
                if (!isValidInput(userId) || !isValidInput(name) || !isValidInput(password)) {
                    response.sendError(HttpStatus.BAD_REQUEST);
                    return;
                }
        
                User user = new User(userId, password, name, email, null);
                userDao.insert(user);
                logger.debug("Saved User: {}", user);
                response.sendRedirect(Config.DEFAULT_PAGE);
            }
            
            private boolean isValidInput(String input) {
                return input != null && input.trim().length() >= 4;
            }
        ```
        
    2. **사용자 알림을 위해 alert 띄움**
        - **UserRequestHandler 내 쿠키 설정 추가**
            
            ```java
            // 최소 4글자 이상 검증
            if (!isValidInput(userId) || !isValidInput(name) || !isValidInput(password)) {
                response.addHeader("Set-Cookie", "reg_error=invalid_length; Path=/");
                response.sendRedirect(Config.REGISTRATION_PAGE);
                return;
            }
            ```
            
        - html 페이지 내 스크립트 추가
            
            ```java
            <script>
                  function getCookie(name) {
                    const value = `; ${document.cookie}`;
                    const parts = value.split(`; ${name}=`);
                    if (parts.length === 2) return parts.pop().split(';').shift();
                  }
              
                  // 회원가입 에러 쿠키 확인
                  if (getCookie('reg_error') === 'invalid_length') {
                    alert("아이디, 닉네임, 비밀번호는 최소 4글자 이상이어야 합니다.");
                    // 확인 후 쿠키 즉시 만료
                    document.cookie = "reg_error=; Path=/; Max-Age=0";
                  }
                </script>
            ```
            
        
    
    **결과**
    
    <img width="960" height="169" alt="스크린샷 2026-01-15 오후 4 47 22" src="https://github.com/user-attachments/assets/2680c586-d3d3-43de-a19e-24f6ccb93355" />

    

1. **생성 시, 아이디와 닉네임 중복 여부 판단 (중복 시 가입 불가)**
    1. **중복 체크 메서드 추가 (UserDao)**
        
        ```java
        // 아이디 중복 체크
        public boolean existsByUserId(String userId) {
            String sql = "SELECT COUNT(*) FROM USERS WHERE userId = ?";
            try (Connection connection = ConnectionManager.getConnection();
                PreparedStatement pstmt = connection.prepareStatement(sql)) {
        
                pstmt.setString(1, userId);
                try (ResultSet rs = pstmt.executeQuery()) {
                    if (rs.next()) {
                        return rs.getInt(1) > 0;
                    }
                }
            } catch (SQLException e) {
                logger.error("Error checking userId existence", e);
            }
            return false;
        }
        
        // 닉네임 중복 체크
        public boolean existsByName(String name) {
            String sql = "SELECT COUNT(*) FROM USERS WHERE name = ?";
            try (Connection connection = ConnectionManager.getConnection();
                 PreparedStatement pstmt = connection.prepareStatement(sql)) {
                pstmt.setString(1, name);
                try (ResultSet rs = pstmt.executeQuery()) {
                    if (rs.next()) {
                        return rs.getInt(1) > 0;
                    }
                }
            } catch (SQLException e) {
                logger.error("Error checking name existence", e);
            }
            return false;
        ```
        
    
    b. **UserRequestHandler 내 중복 검증 절차 추가**
    
    ```java
    private void register(HttpRequest request, HttpResponse response) {
            String userId = request.getParameter("userId");
            String password = request.getParameter("password");
            String name = request.getParameter("name");
            String email = request.getParameter("email");
    
            logger.debug("Parsing Check - ID: {}, PW: {}, Name: {}, Email: {}", userId, password, name, email);
    
            // 유효성 검사
            if (isAnyEmpty(userId, password, name)) {
                logger.warn("Registration failed: Missing required parameters.");
                response.addHeader("Set-Cookie", "reg_error=empty_field; Path=/");
                response.sendRedirect("/registration");
                return;
            }
    
            // 최소 4글자 이상 검증
            if (!isValidInput(userId) || !isValidInput(name) || !isValidInput(password)) {
                response.addHeader("Set-Cookie", "reg_error=invalid_length; Path=/");
                response.sendRedirect(Config.REGISTRATION_PAGE);
                return;
            }
            
            // 아이디 중복 검증
            if (userDao.existsByUserId(userId)) {
                response.addHeader("Set-Cookie", "reg_error=duplicate_id; Path=/");
                response.sendRedirect(Config.REGISTRATION_PAGE);
                return;
            }
            
            // 닉네임 중복 검증
            if (userDao.existsByName(name)) {
                response.addHeader("Set-Cookie", "reg_error=duplicate_name; Path=/");
                response.sendRedirect(Config.REGISTRATION_PAGE);
                return;
            }
    ```
    
    c. **쿠키 실행 스크립트 추가**
    
    ```java
    <script>
          function getCookie(name) {
            const value = `; ${document.cookie}`;
            const parts = value.split(`; ${name}=`);
            if (parts.length === 2) return parts.pop().split(';').shift();
          }
    
          const regError = getCookie('reg_error');
    
          if (regError) {
            if (regError === 'empty_field') {
              alert("모든 필수 항목을 입력해 주세요.");
            } else if (regError === 'invalid_length') {
              alert("아이디, 닉네임, 비밀번호는 최소 4글자 이상이어야 합니다.");
            } else if (regError === 'duplicate_id') {
              alert("이미 사용 중인 아이디입니다.");
            } else if (regError === 'duplicate_name') {
              alert("이미 사용 중인 닉네임입니다.");
            }
    
            // 확인 후 쿠키 즉시 만료 (공통 처리)
            document.cookie = "reg_error=; Path=/; Max-Age=0";
          }
        </script>
    ```
    

**결과**

- 아이디 중복

<img width="963" height="215" alt="스크린샷 2026-01-15 오후 4 47 50" src="https://github.com/user-attachments/assets/448453f9-5608-4016-94cd-8096f73d08e8" />


- 닉네임 중복

<img width="962" height="191" alt="스크린샷 2026-01-15 오후 4 48 07" src="https://github.com/user-attachments/assets/40962553-56db-47d8-887b-2745c544f032" />


1. **회원가입 버튼 클릭 시 로그인 화면으로 리다이렉트**
    - **회원 가입 후 로그인 화면으로 리다이렉트 되도록 수정 (UserRequestHandler)**
        
        ```java
        private void register(HttpRequest request, HttpResponse response) {
                String userId = request.getParameter("userId");
                String password = request.getParameter("password");
                String name = request.getParameter("name");
                String email = request.getParameter("email");
        
                logger.debug("Parsing Check - ID: {}, PW: {}, Name: {}, Email: {}", userId, password, name, email);
        
                // 유효성 검사
                if (isAnyEmpty(userId, password, name)) {
                    logger.warn("Registration failed: Missing required parameters.");
                    response.sendError(HttpStatus.BAD_REQUEST);
                    return;
                }
        
                // 최소 4글자 이상 검증
                if (!isValidInput(userId) || !isValidInput(name) || !isValidInput(password)) {
                    response.addHeader("Set-Cookie", "reg_error=invalid_length; Path=/");
                    response.sendRedirect(Config.REGISTRATION_PAGE);
                    return;
                }
        
                User user = new User(userId, password, name, email, null);
                userDao.insert(user);
                logger.debug("Saved User: {}", user);
                response.sendRedirect(Config.LOGIN_PAGE);
            }
        ```