# 유승현
 1) cm-server.conf

 2) LOGIN_SCHEME

 - 1이면 true 즉 로그인 시 인증과정을 거쳐야 한다.(cm에서 이 과정을 제공한다, 이때는 디비를 사용해야 한다.)

 - 0이면 인증없이 접근이 가능하다.


 3) CM은 메세지를 주고 받는 기능만 제공 (ex. chat 기능 예제가 있음)



 4) 7 챕터의 CMDummyEvent로 기본으로 제공하는 것에 넣어서 보낼 수 있고 8챕터의 CM User Event로 각 필드값을 정해서 보낼 수도 있다. (더미는 string값만 보낼 수 있고 User Event에서는 User Event를 new로 객체를 만들어 사용한다.)