## Home controller
* ```/Home```만을 담당한다.    
* 메인 페이지를 만드는 역할.
* meeting service를 통해 모임 전체를 정보를 가져와서 출력함. 

## Meeting Controller
* Meeting 과 관련된 Create Read 요청을 담당한다.
    
* ```all```    
미팅 리스트를 출력한다. 
> 바로 위의 ```home```과 동일한 함수를 이용하여 모임 전체를 출력한다.

* ```build```    
미팅 개설 페이지 get요청을 받는다.

* ```store```   
미팅 생성 페이지에서 생성 버튼을 눌렀을 시 발생하는 POST 요청을 받는다.   
meeting을 먼저 저장하고, ajax요청으로 세션에 생성된 그룹 정보를 저장한다.

* ```detail```   
페이지에서 meeting 정보가 나와있는 부분을 클릭하면 이동하는,   
meeting 상세 정보 페이지 get요청을 받는다.
> 조회수를 +1 하는 역할도 맡는다.

* ```apply```   
user가 meeting에 신청한다.
신청한 group과, 로그인된 ID 를 이용하여, applications table에 저장한다.

## ManageMeetingController
* Meeting CRUD 중 U 를 담당한다. (update)

* ```fix```
meeting의 제목, 내용 수정 페이지를 담당한다.

* ```update```
meeting의 수정된 제목 내용을 저장한다.

* ```acceptUser```
meeting에 신청한 사용자의 승인 여부를 승인으로 변경한다.

* ```denyUser```
meeting에 신청한 사용자의 승인 여부를 거절으로 변경한다.

## AuthController
* 회원의 CRUD에서 CR(로그인, 회원가입 등)을 담당한다.

* ```getRegister```      
회원가입 페이지 get요청을 처리한다.

* ```postRegister```    
회원가입 POST요청을 처리한다. 유저 정보를 DB에 저장한다.

* ```login```    
로그인 페이지 get요청을 받는다.   
단독으로는 잘 쓰이지 않고, 회원정보가 필요한 페이지에 로그인하지 않고 접속하려고 할때, redirect 되는 용도로 사용했다.
 
* ```tryLogin```    
laravel 의 Auth 파사드를 이용하여 로그인 처리를 한다.   
세션에 로그인 정보를 생성한다.

* ```logout```
Auth 파사드를 이용해 세션의 로그인 정보를 삭제한다.

## ProfileController
* 유저의 개인정보 페이지 전반을 담당하고 있다.

* ```get```    
개인정보 페이지 get요청을 받는다.   
유저의 개인정보와, 유저가 개설한 모임 정보, 유저가 신청한 지원 정보를 조회한다.

* ```fix```    
개인정보 수정 페이지를 처리한다.

* ```update```    
수정한 개인 정보를 저장한다. 로그인 정보는 수정되지 않았기 때문에, logout처리를 한다.

## GroupController
* 그룹과 관련된 CRUD 중 CRU를 담당한다.
* 여기서는 그룹의 생성이 세션에서 일어난다. 
* 그룹을 실제로 DB에 생성하는 것은 ```MeetingController@apply``` 이다.

* ```build```
그룹정보를 세션에 생성한다. 실제로 DB에 생성하는 것은 아니기 때문에 이름이 Build이다.

* ```select```
모임 상세 정보에서 모임을 선택 후, 신청할 그룹을 선택하면 나오는 화면이다.   

* ``manage```
개인 정보에서 개설한 모임의 그룹 관리 페이지를 생성한다.                                                                                        
