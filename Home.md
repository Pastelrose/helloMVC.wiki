index페이지는 Login페이지와 Register페이지가 링크되어있습니다.
index에 대한 java 코드는 src.controller.Home.java에 있으며, login페이지와 register페이지로 연결합니다.
먼저 Register페이지로 넘어가게되면 /view/registerform.jsp로 이동하게됩니다.
table과 form 태그를 통한 register 입력 형식이 나오고 submit을 통하여
src.controller.Doregister.java로 내용를 전달합니다.
Doregister에서는 doPost방식으로 사용자가 입력한 값을 받아 service라고 생성된 Map에 저장합니다.
저장 후에 /view/registerSuccess.jsp로 페이지를 이동하면서 저장했던 Bean객체도 함께 전달합니다.
/view/registerSuccess.jsp에서는 사용자가 입력한 값을 출력하여줍니다.

다시 index에서 Login으로 이동할 경우
/view/loginform.jsp로 이동하게됩니다.
loginform.jsp에서 id와 pw값을 입력받아 src.controller.DogLogin.java로 값을 넘깁니다.
DoLogin에서는 doPost방식으로 id와 pw값을 받아서 service.login()을 호출합니다.

src.service.CustomerService.java에서는 Map을 싱글톤으로 생성하여 getInstance로 공유합니다.
또한 addCutomer()은 register에서 받아온 값을 Map에 저장시킵니다.
findCustomer()은 받아온 id값을 통하여 맞는 id가 Map에 존재할 경우 그 value를 return합니다.
Login()은 받아온 findCustomre()에서 return된 value를 받아온 pw값과 저장된 pw값이 일치하는지 확인하여 일치할 경우 value를 return합니다.

/view/loginfail.jsp는 login에 실패 했을 경우 입력했던 id와 함께 로그인에 실패 했다는 내용을 보여줍니다.