## 구현 할 기능

1. **소셜 로그인**
2. **할 일 추가**
3. **할 일 완료 (완료 여부 수정)**
4. **할 일 삭제**
5. **담당자 지정**
6. **수행한 일 통계 정보 전송**
7. 
8. **초대 링크 전송 (공유) - 카카오톡으로 전송**
9. **초대 승인 (멤버 추가)**
10. **알림 설정**
11. **할 일 푸시 알림**



## Host

### 192.168.0.131:8000



## API List

|                 이름                 | Method |           URI           |
| :----------------------------------: | :----: | :---------------------: |
|                로그인                |  POST  |      /api/signin/       |
|             할 일 리스트             |  POST   |        /api/tasklist        |
| 할 일 추가 (추가 시 담당자까지 지정) |  POST  |        /api/task        |
|              할 일 완료              |  POST  | /api/task/{houseworkId} |
|              할 일 삭제              | DELETE | /api/task/{houseworkId} |
|              할 일 수정              |  PUT   | /api/task/{houseworkId} |
|                 공유                 |  POST  |   /api/share/{userId}   |
|            통계 정보 전송            |  POST  |                         |



## 1. 로그인

- 카카오톡 로그인 진행



#### URI

`POST /api/signin`



### request

|    Params    | Type   | 설명   |
| :----------: | :----- | ------ |
| access_token | String | 카카오 |

### response

| status                    | 설명 |
| ------------------------- | ---- |
| 200 OK                    |      |
| 400 BAD REQUEST           |      |
| 500 INTERNAL SERVER ERROR |      |



### Request Example

```json
{
	"access_token" : "assdfcxvwerfdcx"
}
```



### Response Example (Success)

```json
{
    "msg": "SignIn Success",
    "result": {
        "user_uid": {사용자 uid},
        "nickname": {nickname},
        "profile_url": {image url}
    }
}
```

### Response Example (Failed)

```json
{
    "msg": "SignIn Failed"
}
```



## 2. 할 일 리스트

- 할 일 리스트를 불러옴



#### URI

`POST /api/tasklist`



### request

| Params | Type | 설명         |
| :----: | :--- | ------------ |
|        |      | GET이라 없음 |

### response

| status                    | 설명 |
| ------------------------- | ---- |
| 200 OK                    |      |
| 400 BAD REQUEST           |      |
| 500 INTERNAL SERVER ERROR |      |



### Request Example

### // TODO request body 써주세용
```json

```



### Response Example (Success)

```json
{
	"msg" : "Get Housework List"
	"result" : {
  			"family_id": 0
  			"uesr" : [
						[user1 : [user1의 일],user2 ...]
				]
	}
}
```



## 3. 할 일 추가 (추가 시 담당자까지 지정)

- 할 일 추가



#### URI

`POST /api/task`



### request

|    Params     | Type   | 설명       |
| :-----------: | :----- | ---------- |
| homework_name | String | 할 일 이름 |
|  assignee_id  | INT    | 담당자 id  |

### response

| status                    | 설명 |
| ------------------------- | ---- |
| 200 OK                    |      |
| 400 BAD REQUEST           |      |
| 500 INTERNAL SERVER ERROR |      |



### Request Example

```json
{
  "housework_name" : "청소기 돌리기",
  "assignee_id" : {담당자 uid}
}
```



### Response Example (Success)

```json
{
	"msg" : "Create Housework Success"
	"result" : {
  			"housework_id": 0,
  			"housework_name" : {할 일 이름},
				"assignee_id" : {담당자 id},
				"created_time" : {생성 시각}
	}
}
```



## 4. 할 일 완료

- 할 일 완료 체크



#### URI

`POST /api/task/{houseworkId}`



### request

|   Params    | Type | 설명      |
| :---------: | :--- | --------- |
| assignee_id | INT  | 담당자 id |

### response

| status                    | 설명 |
| ------------------------- | ---- |
| 200 OK                    |      |
| 400 BAD REQUEST           |      |
| 500 INTERNAL SERVER ERROR |      |



### Request Example

```json
{
	  "assignee_id" : {담당자 uid}
}
```



### Response Example (Success)

```json
{
	"msg" : "Update Housework Success"
	"result" : {
  			"housework_id": 0,
  			"housework_name" : {할 일 이름},
				"assignee_id" : {담당자 id},
				"created_time" : {완료 시각}
	}
}
```



## 5. 할 일 삭제

- 할 일을 삭제할 수 있다



#### URI

`DELETE /api/task/{houseworkId}`



### request

|   Params    | Type | 설명      |
| :---------: | :--- | --------- |
| assignee_id | INT  | 담당자 id |

### response

| status                    | 설명 |
| ------------------------- | ---- |
| 200 OK                    |      |
| 400 BAD REQUEST           |      |
| 500 INTERNAL SERVER ERROR |      |



### Request Example

```json
{
	  "assignee_id" : {담당자 uid}
}
```



### Response Example (Success)

```json
{
	"msg" : "Update Housework Success"
	"result" : {
  			"housework_id": 0,
  			"housework_name" : {할 일 이름},
				"assignee_id" : {담당자 id},
				"created_time" : {완료 시각}
	}
}
```



## 6. 할 일 수정

- 할 일 수정



#### URI

`PUT /api/task/{houseworkId}`



### request

|   Params    | Type | 설명      |
| :---------: | :--- | --------- |
| assignee_id | INT  | 담당자 id |

### response

| status                    | 설명 |
| ------------------------- | ---- |
| 200 OK                    |      |
| 400 BAD REQUEST           |      |
| 500 INTERNAL SERVER ERROR |      |



### Request Example

```json
{
	  "assignee_id" : {담당자 uid}
}
```



### Response Example (Success)

```json
{
	"msg" : "Create Housework Success"
	"result" : {
  			"housework_id": 0,
  			"housework_name" : {할 일 이름},
				"assignee_id" : {담당자 id},
				"created_time" : {생성 시각}
	}
}
```





## 7. 공유

- 가족 간 공유



#### URI

`POST /api/share/{userId}`



### request

|     Params      | Type   | 설명             |
| :-------------: | :----- | ---------------- |
| sharing_user_id | STRING | 공유할 사용자 id |

### response

| status                    | 설명 |
| ------------------------- | ---- |
| 200 OK                    |      |
| 400 BAD REQUEST           |      |
| 500 INTERNAL SERVER ERROR |      |



### Request Example

```json
{
  "sharing_user_id" : {공유할 사용자 id}
}
```



### Response Example (Success)

```json
{
	"msg" : "Sharing with Family Success"
	"result" : {
  			"family_id": 0,
  			"sharing_user_id" : {추가된 사용자 id}
	}
}
```