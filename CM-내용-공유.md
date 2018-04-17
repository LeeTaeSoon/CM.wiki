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

CM을 사용하면서, 개발자는 친구관리나 SNS 콘텐츠를 업로드와 다운로드 같은 SNS 관련된 기능을 쉽게 수행할 수 있다. CM의 SNS 관리를 가능하게 하기 위해서, 개발자는 서버 configuration 파일의 CM DB를 사용해서 설정해야 한다. 이 기능들은 CM 클라이언트 stub의 API 로 제공되며, 클라이언트는 디폴트 서버에 요청해서 methods를 호출할 수 있다. 모든 SNS API를 사용하기 위해서, 클라이언트는 디폴트 서버에 로그인해야 한다. 디폴트 서버가 클라이언트로부터 SNS 관리 요청받을 때, CM SNS 이벤트같은 요청 결과를 클라이언트에게 보내주고, 클라이언트는 받은 이벤트를 캐치한 결과를 보여줄 수 있다.

13.1 친구 관리

SNS 애플리케이션에서, 유저의 친구 관리를 도와주는건 일반적이다. CM 은 클라이언트가 친구 정보를 얻고, 추가하고, 삭제하는 것을 쉽게 도와준다. 

`void addNewFriend(String strFriendName)`

`void removeFriend(String strFriendName)`

`void requestFriendsList()`

`void requestFriendRequestersList()`

`void requestBiFriendsList()`

클라이언트는 addNewFriend method를 통해 CM에 등록되어있는 유저 이름이 있으면 친구로 추가할 수 있다. 디폴트 서버가 새로운 친구를 추가하는 요청을 받으면, 먼저 그 친구가 등록된 유저인지 아닌지 검사한다. 만약 등록된 유저라면, 서버는 CM DB의 친구 테이블에서 요청한 유저의 친구로 추가한다. 등록된 유저가 아니라면 요청은 실패한다. 서버는 요청 결과로 클라이언트에게 ADD_NEW_FRIEND_ACK 이벤트를 보낸다.

클라이언트는 removeFriend method를 통해 친구를 삭제할 수 있다. 디폴트 서버가 친구를 삭제하는 요청을 받았을 때, 요청한 유저의 친구를 찾는다. 만약 친구가 발견되면, 서버는 친구 테이블로부터 대응되는 엔트리를 삭제한다. 요청의 결과로 클라이언트에게 REMOVE_FRIEND_ACK 이벤트를 보낸다. 

CM은 다른 유저 리스트를 요청하는 methods로 친구 관리의 다양한 policy를 지원한다. requestFriendsList method 는 요청하는 유저가 다른 사람의 동의없이 추가한 유저 목록을 요청한다. requestFriendRequestersList method는 요청하는 사람을 친구로 추가했지만, 그 사람은 아직 친구로 추가하지 않은 목록을 요청한다. requestBiFriendsList method는 요청한 유저를 친구로 추가하고 요청한 친구 역시 친구로 추가한 유저들의 목록을 요청한다. 

디폴트 서버가 클라이언트로부터 친구, 요청한사람, 서로 친구인 사람에 대한 요청을 받으면, 대응하는 유저 목록을 RESPONSE_FRIEND_LIST, RESPONSE_FRIEND_REQUESTER_LIST, RESPONSE_BI_FRIEND_LIST 이벤트로서 클라이언트에게 보낸다. 친구 목록은 최대 50명의 유저 이름이 나타난다. 50명이 초과가 되면, 서버는 이벤트를 한번 이상 보낸다. 

13.2 SNS 콘텐츠 관리

CM 의 SNS 콘텐츠 관리 기능을 사용하면서, 클라이언트 애플리케이션은 CM 디폴트 서버에 의해 관리되는 SNS 콘텐츠를 업로드하고 다운로드하는 요청을 할 수 있다. 콘텐츠를 업로드하고 다운로드하는 동안, 클라이언트는 CM 클라이언트 stub 에 있는 requestSNSContentUpload 와 requestSNSContent method를 호출할 수 있다. CM DB가 지속적으로 사용된다면, CM 디폴트 서버는 CM DB의 SNS 콘텐츠 테이블에 업로드된 콘텐츠를 저장한다. 디폴트 서버가 CM DB를 사용하지 않으면, 서버가 동작하는 동안 업로드 된 콘텐츠를 메모리에 저장한다. 그러므로 SNS 콘텐츠를 지속적으로 지원하려면 CM DB를 사용하는 것이 추천된다. 

13.2.1 콘텐츠 업로드 

`void requestSNSContentUpload(String user, String message, int nNumAttachedFiles, int nReplyOf, int nLevelOfDisclosure, ArrayList<String> filePathList)`

클라이언트는 디폴트 서버에 메시지를 업로드하기 위해서 이 method를 호출한다. 첫번째는 메시지를 업로드할 유저 이름이다. 두번째는 텍스트 메시지이다. 세번째는 이 메시지에 붙어있는 파일의 숫자이다. 마지막 parameter의 path 목록에 주어진 숫자와 동일해야 한다. 네번째는 이 메시지 응답하는 콘텐츠의 ID를 나타낸다. 만약 이 값이 0 이면, 업로드된 콘텐츠가 reply가 아니라 원래 내용이다. 다섯번째는 업로드된 콘텐츠의 공개 수준을 지정한다. CM은 콘텐츠의 공개수준을 0부터 3까지 4가지로 제공한다. 0은 업로드된 콘텐츠를 public 으로 공개한다. 1은 업로드된 콘텐츠를 업로드한 유저의 친구로 추가된 유저만 허용한다. 2는 업로드 된 콘텐츠에 업로드한 유저와 쌍방향 친구인 유저가 접근할 수 있다. 3은 private로 만들어 열수 없게 한다. 

콘텐츠 업로드 요청이 서버에 오면, 유저 이름, 콘텐츠 ID, 업로드 시간, 첨부파일 숫자, reply ID, 공개 수준을 보함해서 요청한 메시지를 저장한다. 콘텐츠에 첨부파일이 있으면, 클라이언트는 서버에 그들을 분리해서 전송한다. 업로드 작업이 끝난 후에, 서버는 CONTENT_UPLOAD_RESPONSE 이벤트를 클라이언트에게 보내고 그 클라이언트는 요청의 결과를 확인할 수 있다. 

13.2.2 콘텐츠 다운로드

클라이언트는 requestSNSContent method를 호출함으로써 콘텐츠를 다운로드 할 수 있다.

`void requestSNSContent(String strWriter, int nOffset)`

첫번째 parameter는 업로드된 콘텐츠의 유저이다. 클라이언트는 특정 작성자나 친구 그룹을 가리킬 수 있다. 'CM_MY_FRIEND'이면, 클라이언트는 요청자의 친구에 의해 업로드된 콘텐츠를 다운받는다. "CM_BI_FRIEND"이면, 클라이언트는 요청자의 쌍방향 친구에 의해 업로드된 콘텐츠를 다운받는다. strWriter가 빈 string이면, 클라이언트는 작성자의 이름을 지정하지 않고 접근 가능한 요청자의 모든 콘텐츠를 다운받는다. 마지막 parameter 'nOffset'은 요청된 콘텐츠 리스트의 시작으로부터 offset이다. 이는, 클라이언트가 최근 콘텐츠 중 nOffset-번째로부터 시작되는 SNS 메시지를 다운로드하고 싶을때 쓴다. 

서버가 다운로드 요청을 받았을 때, 먼저 얼마나 많은 SNS 메시지가 보내질지 정해진다. 메시지의 숫자는 서버 configuration 파일의 DOWNLOAD_SCHEME 에 의해 결정된다. 이 숫자가 0이면, 서버는 요청 당 메시지의 숫자를 최대로 고정한다. 그리고 configuration 파일의 DOWNLOAD_NUM 의 값을 결정한다. DOWNLOAD_SCHEME 이 1이면, 서버는 동적 다운로드를 사용한다. 서버와 클라이언트 사이의 왕복 딜레이에 의한 다운로드 메시지 숫자를 정한다. 

대부분의 경우에, 서버는 SNS 메시지 숫자에 대응되기 때문에 multiple CONTENT_DOWNLOAD 이벤트를 보낸다. 그리고 현재 다운로드의 끝 신호로서 CONTENT_DOWNLOAD_END 이벤트를 보낸다. 
<br><br><br>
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


