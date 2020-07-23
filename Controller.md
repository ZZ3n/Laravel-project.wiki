# Controller 

## Home controller
* ```/Home```만을 담당한다.    
* ```home``` 하나 뿐이다.
* 쿼리문은 서브 조인이 이중으로 들어가있다.
> 개선이 필요해 보임...

## Meeting Controller
* Meeting 과 관련된 CRUD 요청 전반을 담당한다.
    
* ```meetings```    
미팅 리스트를 출력한다. 
> 바로 위의 ```home```과 동일한 쿼리문이다.

* ```createMeeting```    
미팅 생성 페이지 요청을 받는다.

* ```tryCreateMeeting```   
미팅 생성 페이지에서 생성 버튼을 눌렀을 시 발생하는 POST 요청을 받는다.   
meeting을 먼저 저장하고, ajax요청으로 세션에 생성된 그룹 정보를 추가,저장한다.

* ```tryCreateGroup```   
미팅 생성 페이지에서 그룹 save 버튼을 누르면 호출되는 ajax POST요청을 받는다.   
meeting 생성 전에 group 정보를 임시로 세션에 저장한다.
> groups table에 외래키가 있어, meeting을 먼저 생성해야 하므로 이렇게 처리했다.

* ```detail```   
페이지에서 meeting 정보가 나와있는 부분을 클릭하면 이동하는,   
meeting 상세 정보 페이지 get요청을 받는다.
> 조회수를 +1 하는 역할도 맡는다.

* ```apply```   
meeting 지원 페이지 get요청을 받는다.   
지원하는 meeting 정보와, group 정보를 생성한다.

* ```tryApplication```   
meeting 지원 정보를 저장한다.   
지원한 group과, 세션의 uid를 이용하여, applications table에 저장한다.

## AuthController
* Repository pattern이 조금 적용되어있다.
* ```$userRepository```가 Database Access를 담당한다.   

* ```register```      
회원가입 페이지 get요청을 처리한다.

* ```tryRegister```    
회원가입 POST요청을 처리한다. 유저 정보를 DB에 저장한다.

* ```login```    
로그인 페이지 get요청을 받는다.   
단독으로는 잘 쓰이지 않고, 회원정보가 필요한 페이지에 로그인하지 않고 접속하려고 할때, redirect 되는 용도로 사용했다.
 
* ```tryLogin```    
DB에 있는 암호화된 password와, 들어온 password를 비교하여 로그인처리를 한다.   
password와 username이 일치하면, 세션에 로그인 정보를 생성한다.

* ```logout```
세션의 로그인 정보를 삭제한다.

## ProfileController
* 유저의 개인정보 페이지 전반을 담당하고 있다.

* ```getProfile```    
개인정보 페이지 get요청을 받는다.   
유저의 개인정보와, 유저가 개설한 모임 정보, 유저가 신청한 지원 정보를 조회한다.

* ```gotoModifyProfile```    
개인정보 수정 페이지로 가기 전의 확인 단계를 처리한다.

* ```modifyProfile```    
수정한 개인 정보를 저장한다. 로그인 정보는 수정되지 않았기 때문에, logout처리를 한다.

## ModifyMeetingController
* meeting을 수정하는 부분을 담당한다.'

* ```getMeeting```   
meeting을 수정 페이지를 만든다.

* ```postMeeting```   
수정된 meeting 정보를 저장한다.

* ```getGroups```    
참가자 관리 페이지를 생성한다.   
어느 meeting id에 관련된, group의 정보를 모두 보여준다.

* ```acceptUser, denyUser```
위의 ```getGroups```에서 승인이나 거절을 누르면, db 정보 변경을 한다.


