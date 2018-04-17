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

진행중인 파일 전송은 CMStub 클래스의 cancelPushFIle이나 cancelRequestFile method에 의해 취소될 수 있다. 

`boolean cancelPushFile(String strReceiver)`

`boolean cancelRequestFile(String strSender)`

cancelPushFile method는 받는사람에게 파일 보내는 것을 취소한다. 이 method를 통해 보내는 사람이 받는사람에게 보내는 작업을 전부 취소할 수 있다. 파일 보내는 작업은 서버 CM configuration 파일의 FILE_TRANSFER_SCHEME 의 결정에 상관없이 취소 될 수 있다. 취소가 성공하면 true를 반환한다. 취소는 리시버에게 알림을 준다. 리시버의 취소 결과는 sender에게 CANCEL_FILE_SEND_ACK 이나 CANCEL_FILE_SEND_CHAN_ACK 이벤트가 보내진다. 첫번째 이벤트는 파일 전송 서비스가 디폴트 채널을 사용할 때 보내지고, 두번째 이벤트는 파일 전송 서비스가 분리된 채널을 사용할 때 보내진다. 

cancelRequestFile method는 보내는 사람으로부터 파일 받는것을 취소하는 것이다. 받는 사람은 이 method를 통해 보내는 사람으로부터 받는 작업을 모두 취소할 수 있다. 파일 보내는 작업 취소와는 다르게, 파일 받는 작업은 파일 전송 scheme이 분리된 채널을 사용할때만 취소가 가능하다. 
<br><br><br>
11.4 네트워크 처리량 측정

CM 애플리케이션은 직접적으로 연결된 다른 CM 애플리케이션으로부터 들어오고 나가는 네트워크 처리량을 측정할 수 있다. CMStub 클래스에 있는 measureInputTroughput 이나 measureOutputThroughput method를 통해 들어오고 나가는 네트워크 처리량을 측정할 수 있다. 

`float measureInputThoughput(String strTarget)`

`float measureOutputThroughput(String strTarget)`

두 method는 한개의 strTarget이라는 parameter를 요구한다. 네트워크 처리량이 성공적으로 측정되면, 이 method는 MBps의 단위로 측정값을 반환한다. 만약 오류가 나면 -1이 나온다. 
<br><br><br>

12. 유저 관리

CM 은 또한 유저 관리 기능을 제공한다. 유저 관리는 등록, 등록 취소, 유저 검색을 포함한다. 유저 프로필 정보가 DB안에 저장되기 때문에, 개발자는 서버 configuration 파일을 통해 CM DB를 설정해야 한다. 유저 관리 API는 CM 클라이언트 stub 모듈에 의해 제공된다. 디폴트 서버는 CM 이벤트로써 요청의 결과를 보내준다. 

12.1 유저 등록

유저가 CM 클라이언트 stub의 registerUser method를 통해 등록할 수 있다. 클라이언트가 디폴트 서버에 연결되어있으면, 이 method를 호출한다. 

`void registerUser(String strName, String strPasswd)`

두개의 parameter를 요구한다. 유저 이름과 패스워드이다. CM BD에 똑같은 사용자 이름이 존재하면, 등록은 실패한다. 유저 이름은 유니크해야 등록에 성공한다. 

등록 요청은 REGISTER_USER_ACK 이벤트를 return code로 준다. 성공하면 1, 실패하면 0을 리턴한다. 

12.2 유저 등록 취소

CM 클라이언트 stub의 deregisterUser method를 통해 등록 취소를 할 수 있다. 클라이언트가 디폴트 서버에 연결되어 있으면, 이 method를 호출한다. 요청이 있으면, CM DB에서 등록된 유저 정보를 지운다. 

`void registerUser(String strName, String strPasswd)`

registerUser method처럼 유저 이름과 패스워드가 필요하다. 주어진 유저 이름과 정확한 패스워드가 CM DB에 있으면 등록 취소가 성공한다. 등록 취소 요청은 DEREGISTER_USER_ACK 이벤트를 return code로 반환한다. 

CMSessionEvent의 DEREGISTER_USER_ACK 이벤트를 요청한 클라이언트가 받을 때, 이 이벤트는 요청의 결과를 보여줄 수 있다. 

12.3 유저 검색

CM 클라이언트 stub의 findRegisteredUser method를 통해 다른 유저를 검색할 수 있다. 요청이 있을 때, CM은 검색하는 타겟 유저의 이름과 등록 시기같은 기본 프로필을 제공해준다. 

`void findRegisteredUser(String strName)`

주어진 유저 이름이 CM DB에 있으면, 검색 요청은 성공적으로 끝난다. 유저 검색이 요청되면 FIND_REGISTERED_USER_ACK 이벤트를 return code로 반환한다.
<br><br><br>

13. SNS 관리 

## 유승현


14. MySQL Server 구축 및 CM DB 관리.

 14.1 MySQL Server & Workbench 구축

 1. workbench는 새로운 스키마를 만들거나 CM DB table data를 import 할 때 사용. 

 2. 다운로드 URL ( https://dev.mysql.com/downloads/mysql/ )

 3. version ( server 5.7   /   workbench 6.3)<br><br>



 14.2 실행 방법(pdf의 이미지를 보면서 하면 쉬울듯)

 - 먼저 설치된 MySQL server 실행.

 1. Workbench 실행

 2. default local connection 클릭 후 MySQL의 root passwd 입력

 3. 스키마 생성

     3_1) create a new schema 아이콘 클릭

     3_2) 스키마 이름을 "cmdb"로 할것.(CM서버의 구성파일인 cm-server.conf에 cmdb로 set 된다.)

     3_3) Apply 클릭

     3_4) "cmdb"스키마가 Workbench의 왼쪽 SCHEMAS 카테고리에 생성된 것을 확인.


 4. CM DB에 연결할 때 사용할 새로운 유저 추가 

     4_1) Workbench 왼쪽의 MANAGEMENT 카테고리의 "User and Privileges" 클릭, 후 root passwd 입력

     4_2) "Add Account" 버튼 클릭 후 아래의 내용(새 유저의 정보) 입력

       - Login name : 유저이름(ex. ccslab)

       - Limits to Hosts Matching : % (DB에 어떤 host든 접근가능하게 하기 위해 입력한다고 한다.)

       - Password : (ex.ccslab)

       cf. 위의 유저이름, 비밀번호 정보는 cm-server.conf 파일에 저장됨.

     4_3) "Administrative Roles" 탭 클릭(여기서 role을 체크해야 하는데 사진에는 다 체크되어있음)


 5. 다른 유저들을 같은 이름으로 추가한다.

     5_1) 4의 과정을 반복 하지만, "Limits to Hosts Matching" 값을 "localhost"로 할것!!

     5_2) 같은 이름의 유저가 생성되었지만 다른 호스트(%, localhost)로 생성된 것 확인.


 6. Import CM DB table data

     6_1) MANAGEMENT 카테고리의 "Data Import/Restore" 클릭

     6_2) "Import from Self-Contained File" 옵션에 체크한 후,
      
          파일 선택 창에서 CMTest 프로젝트의 "SQL-dump" 디렉토리의 "Dump20160222.sql" 선택

     6_3) "Default Target Schema" 옵션에 이전에 만든 "cmdb" 선택 후 Start Import 클릭.

     6_4) 메인화면 왼쪽의 SCHEMAS 카테고리의 cmdb아래에 CM DB tables data가 잘 import되었는지 확인.



 7. DB connection 정보를 set up 한다.

     7_1) CM 폴더(git에서 받은 폴더)안의 cm-server.conf를 보면

         DB_USE 1
         DB_HOST localhost
         DB_USER ccslab
         DB_PASS ccslab
         DB_PORT 3306
         DB_NAME cmdb

       가 있음.   
       DB_USE 가 1이면 DB를 사용한다는 것. 0이면 사용 안함.
       DB_HOST는 한 컴퓨터에 server와 client를 만들 시 localhost로 두면 되고 server를 따로 두면
       server의 ip 주소를 적으면 된다.
       유저 이름 / 유저 패스워드 / 포트번호(default가 3306) / Scheme 이름 순서이다.


 <14.3> CM DB Management

 



 * CMInfo 객체는 stub객체(CMServerStub cmStub = server.getServerStub() 로 생성)의 
   getCMInfo()함수를 통해 가져올 수 있다.


