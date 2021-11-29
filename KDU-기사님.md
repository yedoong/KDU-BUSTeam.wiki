

## LOGIN * 3
* 로그인 메인 페이지
* 로그인 일치 페이지
* 로그인 불일치 페이지
> HTML
* 메소드 전송 방식 POST
* ID 값: 폼 전송 전, 자바스크립으로 입력 값 확인 후 전송하는 전처리 과정때문에 폼 제어를 위한 값 (로그인 일치/불일치 ID 값이랑 상관없음)
* disabled: 아이디, 패스워드 입력 안하고 막 로그인 누를 거 방지하는 건디 이거 하려면 자바스크립 필요

```html
 <nav> <!-- s: nav -->
            <!-- 바로 밑줄 없으면 submit 버튼 눌러도 로그인 정보가 안 넘어가는 거 같움
                 전체 링크 변경 필요 
            -->
            <form method="post" id="authForm" action="https://www.tistory.com/auth/login">
                <!-- 로그인 후 되돌아가는 페이지 값을 담는 히든 필드 -->
                <input type="hidden" name="redirectUrl" value="https://blogpack.tistory.com/manage"> 
                    <fieldset>
                        <div class="box_login">
                            <div class="inp_text">
                                <label for="loginId" class="screen_out">ID</label>
                                <input type="text" id="loginId" name="loginId" placeholder="아이디 입력" >
                            </div>
                        </div>
                        <div class="inp_text">
                            <label for="loginPw" class="screen_out">PW</label>
                            <input type="password" id="loginPw" name="password" placeholder="비밀번호 입력" >
                        </div>
                        <div class="login_btn">
                            <!-- <button type="submit" class="btn_login"  disabled>로그인</button>  disabled 자바스크립트 필요 -->
                            <button type="submit" class="btn_login">로그인</button>
                        </div>
                        <div class="keep_login">
                            <input type="checkbox" id="keepLogin" name="keepLogin">
                            <label for="keepLogin"><span>로그인 상태 유지</span></label>
                        </div>
                    </fieldset>
        </nav> <!-- e: nav -->
```



## 시간 선택 * 1


## 호차 선택 * 1
* 팝업창 필요


## BTN * 4
* 승차시작 / 승차마감
* 출발 / 도착