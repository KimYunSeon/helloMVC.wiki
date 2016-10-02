**helloMVC**


helloMVC는 간단한 쇼핑 웹프로그램으로 회원가입과 로그인 기능이 있습니다.


<구성코드>
controler - Dologin.java, DoRegister.java, Home.java
model - Customer.java
service - CustomerService.java
view - error.jsp , 
       loginForm.jsp, loginSuccess.jsp, loginFail.jsp
       registerForm.jsp, registerSuccess.jsp, registerFail.jsp
index.jsp
※controler, model, service는 패키지이고, view는 폴더명입니다.



<간단한 동작 설명>
index.jsp에서 로그인 화면과 회원가입 화면으로 갈 수 있는 url을 넣어줍니다.

Home.java에서 메소드 방식을 get으로 두어 action이 login이면 loginForm.jsp화면으로 가도록 하고
                                       action이 register이면 registerForm.jsp화면으로 가도록 합니다.

loginForm.jsp 과 registerForm.jsp에서는 사용자가 입력할 수 있는 input form 형식을 만들어 주었습니다.

DoRegister.java에서 Customer.java에서 구현된 Customer 클래스와 CutomerService.java에서 구현 된 CustomerService 클래스를 
사용합니다. Customer클래스는 간단히 사용자의 정보가 포함 되어 있으며, getter와 setter 메소드를 두어 사용자의 정보를 입력받고 
저장할 수 있도록 하였습니다. 이때, lombok이라는 라이브러리를 사용하여 getter와 setter 메소드를 직접 구현하지 않고 에노테이션만을 
사용하여 코드를 간결하게 나타냈었습니다.
만약, 사용자가 registerForm.jsp에서 아이디와 비밀번호를 입력하지 않았으면 registerFail.jsp 화면을 보여주어 회원가입을 실패한 것을 보여줍니다. 기본적으로 아이디와 비밀번호 등 다른 정보를 입력하였을 경우 registerSuccess.jsp 화면을 보여주어 회원가입에 성공했다는 것을 알려줍니다.

회원가입에 성공한 사용자는 login.jsp화면으로 가 회원가입한 정보와 일치하도록 입력하면 loginSuccess화면을 출력하고 그렇지 않으면
loginFail.jsp화면을 보여줍니다. Dologin.java에서 CustomerService클래스 안에 구현된 로그인 하면 이미 bean에 저장된 고객의 아이디와 비밀번호가 일치하는지 확인합니다. 


   



