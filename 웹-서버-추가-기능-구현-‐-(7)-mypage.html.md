- **요구 리스트**
    
    <aside>
    
    로그인이 된 사용자에 한정해서 사용할 수 있는 마이페이지 화면 ✅
    
    사용자 정보를 수정할 수 있음 ✅
    
    닉네임 인풋에는 회원가입시 등록했던 정보가 보이도록 하며, 수정 후 저장하는 경우 변경사항이 적용되도록 함 ✅
    
    비밀번호 인풋은 비워져있음(마스킹된 비밀번호도 노출X) ✅
    
    비밀번호는 변경을 원할 경우 입력하되, 회원가입 때와 달리 비밀번호 확인 과정을 거치도록 함 ✅
    
    프로필 항목 수정 후 [변경사항 저장] 버튼을 누르면, 변경사항 저장 후 메인 화면으로 이동함 ✅
    
    회원가입 직후에는 기본 프로필 이미지가 등록되도록 하며, 수정 및 삭제할 수 있음 ✅
    
    프로필 사진을 삭제하면 다시 기본 프로필 이미지가 적용되도록 함 ✅
    
    수정할 경우 저장 버튼을 누르기 전에 수정된 프로필 이미지를 보여줌 ✅
    
    프로필 이미지를 수정하더라도 최종적으로 [변경사항 저장] 버튼을 누르지 않으면 프로필 사진 변경이 반영되지 않음. ✅
    
    </aside>
    
- **상세 구현**
    1. **사용자 정보 수정**
        - ProfileUpdateHandler 메서드 수정  (아래 내용 포함 메서드)
            
            ```java
            @Override
            public void process(HttpRequest request, HttpResponse response) {
                String sessionId = request.getCookie("sid");
                User loginUser = SessionManager.getLoginUser(sessionId, userDao);
            
                String newName = request.getParameter("name");
                String newEmail = request.getParameter("email");
                String newPwd = request.getParameter("password");
                String newPwdConfirm = request.getParameter("password_confirm");
                String deleteImageFlag = request.getParameter("delete_image");
            
                String finalPassword = loginUser.password();
            
                // 비밀번호 변경
                if (newPwd != null && !newPwd.trim().isEmpty()) {
            
                    if (!newPwd.equals(newPwdConfirm)) {
                        logger.warn("Profile update failed: Password confirmation mismatch for user '{}'", loginUser.userId());
            
                        response.addHeader("Set-Cookie", "update_error=pwd_mismatch; Path=/; Max-Age=5");
                        response.sendRedirect("/mypage");
                        return;
                    }
            
                    finalPassword = newPwd;
                    logger.debug("Password change requested and validated for user '{}'", loginUser.userId());
                }
            
                // 프로필 이미지 처리
                String profileImagePath = loginUser.profileImage();
            
                // 프로필 이미지 삭제
                if ("true".equals(deleteImageFlag)) {
                    profileImagePath = "/img/basic_profileImage.svg";
                }
            
                // 이미지 업로드
                for (MultipartPart part : request.getMultipartParts()) {
                    if (part.isFile() && "profileImage".equals(part.name()) && part.data().length > 0) {
                        profileImagePath = saveUploadedFile(part);
                    }
                }
            
                User updatedUser = new User(loginUser.userId(), newPwd, newName, newEmail, profileImagePath);
                userDao.update(updatedUser);
            
                logger.debug("Profile updated for user: {}", loginUser.userId());
                response.sendRedirect(Config.DEFAULT_PAGE);
            }
            ```
            
    
    1. **비밀번호 변경 + 비밀번호 확인 과정 포함**
        1. **userDao 정보 갱신 메서드 수정**
            
            ```java
            // 정보 갱신
            public void update(User user) {
                String sql = "UPDATE USERS SET name = ?, email = ?, profileImage = ?, password = ? WHERE userId = ?";
            
                try (Connection connection = ConnectionManager.getConnection();
                     PreparedStatement pstmt = connection.prepareStatement(sql)) {
            
                    pstmt.setString(1, user.name());
                    pstmt.setString(2, user.email());
                    pstmt.setString(3, user.profileImage());
                    pstmt.setString(4, user.password());
                    pstmt.setString(5, user.userId());
            
                    pstmt.executeUpdate();
                    logger.debug("User updated in DB: {}", user.userId());
            
                } catch (SQLException e) {
                    logger.error("DB Update Error (User): {}", e.getMessage());
                }
            }
            ```
            
        2. **profileUpdateHandler 메서드 수정**
            
            ```java
            // 비밀번호 변경
            if (newPwd != null && !newPwd.trim().isEmpty()) {
            
                if (!newPwd.equals(newPwdConfirm)) {
                    logger.warn("Profile update failed: Password confirmation mismatch for user '{}'", loginUser.userId());
            
                    response.addHeader("Set-Cookie", "update_error=pwd_mismatch; Path=/; Max-Age=5");
                    response.sendRedirect("/mypage");
                    return;
                }
            
                finalPassword = newPwd;
                logger.debug("Password change requested and validated for user '{}'", loginUser.userId());
            }
            ```
            
        3. **비밀번호/ 비밀번호 불일치 시 알람 스크립트**
            
            ```java
            <script>
              function getCookie(name) {
                const value = `; ${document.cookie}`;
                const parts = value.split(`; ${name}=`);
                if (parts.length === 2) return parts.pop().split(';').shift();
              }
            
              const errorStatus = getCookie('update_error');
              if (errorStatus === 'pwd_mismatch') {
                alert("비밀번호와 비밀번호 확인이 일치하지 않습니다. 다시 입력해 주세요.");
                document.cookie = "update_error=; Path=/; Max-Age=0";
              }
            </script>
            ```
            
        
        **불일치 시 결과**
        
        <img width="949" height="340" alt="스크린샷 2026-01-16 오전 8 49 16" src="https://github.com/user-attachments/assets/7e60e202-f180-4856-bf06-137a35c85514" />

        
    2. **변경사항 저장 후 메인 화면 이동**
        - **ProfileUpdateHandler 메서드 수정**
            
            ```java
            // 비밀번호 변경
            if (newPwd != null && !newPwd.trim().isEmpty()) {
            
                if (!newPwd.equals(newPwdConfirm)) {
                    logger.warn("Profile update failed: Password confirmation mismatch for user '{}'", loginUser.userId());
            
                    response.addHeader("Set-Cookie", "update_error=pwd_mismatch; Path=/; Max-Age=5");
                    response.sendRedirect("/mypage");
                    return;
                }
            
                finalPassword = newPwd;
                logger.debug("Password change requested and validated for user '{}'", loginUser.userId());
            }
            
            ```
            
        
        **(?) 비밀번호 불일치 시 알람 이후 마이페이지 리다이렉트 될 때 사용자 정보가 리렌더링 되지 않는 문제 발생**
        
        기존에는 리다이렉트를 `response.sendRedirect(Config.MYPAGE);`로 치환자를 사용했음
        
        **→ 정확한 리다이렉트 페이지 경로로 수정해 myPageHandler을 호출할 수 있게 수정하여 해결**