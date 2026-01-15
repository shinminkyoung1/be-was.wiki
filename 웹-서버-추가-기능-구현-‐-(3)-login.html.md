### 3. login.html

- **요구 리스트**
    
    
    - 로그인 화면
        - 아이디, 비밀번호를 입력하는 폼이 있음 ✅
    - 로그인 실패
        - 아이디가 존재하지 않을 경우 → ‘존재하지 않는 아이디입니다. 회원 가입 하시겠습니까?’ 라고 안내하고 회원 가입 페이지로 갈 수 있는 버튼 제공 ✅
        - 비밀번호가 틀렸을 경우 → ‘비밀번호가 틀렸습니다’ 라고 안내하고 현재 페이지에 유지 ✅
    - 로그인 성공
        - 로그인 버튼을 누르면 메인 화면으로 이동함 ✅

    

1. **비밀번호가 틀렸을 경우 → ‘비밀번호가 틀렸습니다’ 라고 안내하고 현재 페이지에 유지**
    - **스크립트 변경**
        
        ```java
        <script>
            // 페이지가 로드될 때 쿠키를 확인
            function getCookie(name) {
              const value = `; ${document.cookie}`;
              const parts = value.split(`; ${name}=`);
              if (parts.length === 2) return parts.pop().split(';').shift();
            }
        
            if (getCookie('login_error') === 'true') {
              alert("비밀번호가 틀렸습니다");
              // 확인 후 쿠키를 즉시 만료시켜 새로고침 시 다시 뜨지 않게 함
              document.cookie = "login_error=; Path=/; Max-Age=0";
            }
        </script>
        ```
        
    
    **결과**
    
    <img width="966" height="186" alt="스크린샷 2026-01-15 오후 5 29 08" src="https://github.com/user-attachments/assets/0393d10b-dec2-4b14-9501-fc5fbc5961ea" />

    
2. **아이디가 존재하지 않을 경우 → ‘존재하지 않는 아이디입니다. 회원 가입 하시겠습니까?’ 라고 안내하고 회원 가입 페이지로 갈 수 있는 버튼 제공**
    
    
    1. **LoginRequestHandler 수정**
        
        ```java
        private void login(HttpRequest request, HttpResponse response) {
                String userId = request.getParameter("userId");
                String password = request.getParameter("password");
        
                User user = userDao.findUserById(userId);
        
                // 유저 없는 경우 회원가입으로 이동
                if (user == null) {
                    logger.debug("Login Failed: User ID '{}' not found in Database", userId);
                    // 알림을 위한 커스텀 헤더
                    response.addHeader("Set-Cookie", "login_error=not_found; Path=/; Max-Age=10"); // 5초만 유지
                    response.sendRedirect(Config.LOGIN_PAGE);
                    return;
                }
        ```
        
    
    **b. 스크립트 수정**
    
    ```java
    <script>
        function getCookie(name) {
          const value = `; ${document.cookie}`;
          const parts = value.split(`; ${name}=`);
          if (parts.length === 2) return parts.pop().split(';').shift();
        }
    
        const loginError = getCookie('login_error');
    
        if (loginError === 'not_found') {
          const wantToRegister = confirm("존재하지 않는 아이디입니다.\n회원 가입 하시겠습니까?");
    
          if (wantToRegister) {
              // 사용자가 확인을 누른 경우 가입 페이지로 이동
              window.location.href = "/registration";
          }
    
          // 처리 후 쿠키 삭제
          document.cookie = "login_error=; Path=/; Max-Age=0";
        }
        else if (loginError === 'true') {
          alert("비밀번호가 일치하지 않습니다.");
          document.cookie = "login_error=; Path=/; Max-Age=0";
        }
    </script>
    ```
    
    **결과**
    
    <img width="959" height="286" alt="스크린샷 2026-01-15 오후 5 29 34" src="https://github.com/user-attachments/assets/71717951-5360-4178-8a77-ecd1ba771aeb" />

    
    ([확인]버튼 선택 시 회원가입 페이지로 이동)