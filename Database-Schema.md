# 데이터베이스 EER diagram
![schema diagram](https://user-images.githubusercontent.com/51183347/88245496-63ee9500-ccd2-11ea-986b-296995a57d09.png)

> NN : not null, UQ : unique    
> PK : primary key, AI : auto increment   
> FK : foreign key, UN : unsigned   
## users 테이블 👨👩 
> 사용자의 정보를 저장하는 테이블
* id ( PK, AI ) 
* username ( UQ, NN ) : 보통 사이트에서 ID라고 말하는 그것.
* name ( NN ) : 회원의 진짜 "이름".
* email ( UQ, NN ) : 회원의 이메일. 
* password ( NN ) :  Hash 처리된 회원의 비밀번호.
* created_at, updated_at
## meetings 테이블 🎉
> 모임의 정보를 저장하는 테이블
* id ( PK, AI ) 
* name ( NN ) : 모임의 이름.
* founder_id ( FK(users.id), NN, UN ): 개설자의 id
* views ( NN, UN, ) : 모임을 본 횟수 (조회수), 기본값 0
* content ( NN ) : 모임의 정보, 내용 (HTML)
* created_at, updated_at
## groups 테이블 🧑‍🤝‍🧑 
> 모임 그룹의 정보를 저장하는 테이블
* id ( PK, AI )
* meeting_id ( FK(meetings.id), UN ) : 그룹이 속한 모임의 ID
* apply_start_date, apply_end_date ( NN ) : 신청 시작 시간, 신청 끝나는 시간.
* act_start_date, act_end_date ( NN ) : 행사 시작 시간, 행사 끝나는 시간.
* capacity ( NN, UN ) : 행사 정원
* approval_opt ( NN ) : 승인 방식 ( 선착순 or 승인 )
* name : 그룹의 이름
* created_at, updated_at
## applications 테이블 💌 
> 모임 그룹에 지원한 정보 ( 지원서, 참가서 )
* user_id ( FK(users.id), PK, UN ) : 지원한 유저의 id
* group_id ( FK(groups.id), PK, UN ) : 지원한 그룹의 id
* reason : 지원 사유, 참가 사유
* approval : 승인 여부 
* created_at, updated_at
---
