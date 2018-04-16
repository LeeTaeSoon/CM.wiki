## 이태순


## 전석규






## 오민탁 (11~13)

11. 파일 전송 매니지먼트

CM 애플리케이션은 직접적인 연결을 통해 파일을 교환한다. 각각은 CMClientStub와 CMSeverStub 클래스의 부모가 되는 CMStub 클래스이다. 클라이언트 - 서버 구조에서 클라이언트는 서버와 파일을 주고 받을 수 있다. 애플리케이션에 의해 CM이 초기화되었을 때, 디폴트 디렉토리가 configuration 파일 안에 있는 path 정보로 설정이 된다. 디폴트 디렉토리가 없으면, CM이 만들어준다. 만약 FILE_PATH가 설정이 안되있으면, 디폴트 path는 현재 작업 디렉토리로 설정된다.

만약 파일 전송이 요청되면, sender는 디폴트 파일 path에서 요청된 파일을 검색한다. 만약 클라이언트가 이 파일을 받으면, CM은 이 파일 path안에 있는 파일을 저장한다. 만약 서버가 파일을 받으면, CM은 디폴트 path의 하위 디렉토리에 파일을 저장한다. 하위 디렉토리 이름은 클라이언트(sender) 이름이다. 

CM 애플리케이션은 CMStub에 있는 setFilePath로 디폴트 파일 path를 변경할 수 있다. 이 method의 개요는 아래와 같다.

`void setFilePath(String strFilePath)`

parameter는 새로운 디폴트 디렉토리 정보이다. 

CM 파일 전송 매니저는 push와 pull모드 두가지 전송 모드를 지원한다.
<br><br><br>
11.1 파일 요청(pulling) 받기

pull모드에서 CM 애플리케이션은 파일을 다른 원격지 CM 애릎리케이션에 요청한다. 예를 들어, CM 서버가 보낸 파일을 한 CM 클라이언트가 요청할 수 있다. CMStub 클래스의 requestFile method에 의해 파일이 요청되고, 개요는 아래와 같다.

`boolean requestFile(String strFileName, String strFileOwner)` 

`boolean requestFile(String strFileName, String strFileOwner, byte byteFileAppend)`

첫번째 requestFile method는 두개의 parameter를 요구한다. 첫번째는 요구하는 파일의 이름이다. 두번째는 파일 소유주의 이름이다.
두번째 requestFile method는 세개의 parameter를 요구한다. 첫번째와 두번째는 위와 동일하고, 마지막 parameter인 byteFileAppend는 요청된 파일의 전체나 일부가 이미 있는 경우 수신자의 행동을 지정하는 파일 수신 모드이다. CM은 default(-1), overwrite(0), append(1) 모드 세가지 수신 모드를 제공한다. byteFileAppend parameter는 이들 세 모드중 하나가 될 수 있다. 만약 byteFileAppend가 default 모드이면, 파일 수신 모드가 CM configuration 파일의 FILE_APPEND_SCHEME에 의해 결정된다. 만약 byteFileAppend가 default가 아닌 두개중 하나이면, 요청된 파일의 파일 수신 모드는 CM configuration 파일을 따르지 않고 이 parameter 값을 따른다. overwrite 모드는 이미 동일한 파일이 있어도 수신자가 항상 전체 파일을 overwrite한다. append 모드는 수신자가 파일 블록을 건너 뛰고 나머지 블록만 수신한다. 

만약 클라이언트가 파일을 요청하면, 파일 소유자는 서버가 될 수 있다. 만약 서버가 파일을 요청하면, 파일 소유자는 클라이언트가 될 수 있다. 

만약 클라이언트가 파일을 디폴트 서버에 요청하고 그 서버가 파일 path안에 파일을 가지고 있으면, 클라이언트는 성공적으로 그 파일을 받고 파일 path에서 찾을 수 있다. 만약 요청받은 파일이 서버에 없으면, 서버는 요청의 응답으로 사전에 정의된 파일 이벤트를 보내고 파일 전송 프로토콜을 끝낸다. REPLY_FILE_TRANSFER라는 응답 파일 이벤트가 오면, 클라이언트는 요청된 파일이 서버에 있는지 없는지를 알아낼 수 있다. REPLY_FILE_TRANSFER 이벤트에서 요청된 파일이 있으면 return code가 1이되고 없으면 0이 된다. 

요청된 파일이 완전히 전송이 되었을 때, sender CM은 END_FILE_TRANSFER 이벤트를 요청자에게 보낸다. 전체 파일이 전송될 때 요청한 사람이 이벤트를 수신해야 하는 경우 이벤트 핸들러에서 캐치할 수 있다. END_FILE_TRANSFER 이벤트는 전송이 성공하면 return code로 1을 주고 실패하면 0을 준다.
<br><br><br>
11.2 파일 보내기(pushing)

pull 모드와 달리 push 모드에서 CM 애플리케이션은 다른 원격지 CM 애플리케이션에 파일을 보낼 수 있다. 보낸사람 애플리케이션에서 선택한 파일이 있는 경우 그 파일을 CMStub 클래스의 pushFile method에 의해 push할 수 있다. 이 method는 파일 push가 성공적으로 받는사람에게 알려졌을 때 true를 반환한다. 

`void pushFile(String strFilePath, String strReceiver)`

requestFile method처럼, pushFile method는 두개의 parameter를 요구한다. 첫번째는 보낼 파일의 경로이다. 두번째는 받는 사람의 이름이다. 

파일이 받는 사람에게 완전히 전송되었을 때, 받는 CM은 END_FILE_TRANSFER_ACK 이벤트를 전송한 사람에게 보낸다. 이 이벤트는 전체 파일이 성공적으로 받아지면 1을 return하고 수신 오류가 발생하면 0을 return 한다.
<br><br><br>
11.3 파일 전송 취소



## 유승현




