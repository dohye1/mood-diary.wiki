# User

## user 생성

```
POST /api/user
```

- Request
```
{
  email: "123@gmail.com",
  password : "123",
  name : "홍길동" 
}
```

- Response
```
SUCCESS
status 201
json { "message" : '' }

FAILURE
status 409
json { message: 'register fail, try again' }
```

## user 조회
```
GET /api/user
```

- Request
```
{}
```

- Response
```
SUCCESS
status 200
json { message: '', user : user정보 }

FAILURE
status 404
json {  message: '사용자 정보를 얻는데에 실패했습니다', user: {} }
```

## user 정보 수정
```
patch /api/user
```

- Request
```
{ 
  name : "내별명",
  selfPromise : "행복하게 살자"
}
```

- Response
```
SUCCESS
status 200
json { message: '', user: { ...user정보, name, selfPromise } }

FAILURE
status 400
json { message: 'update fail, try again', user: {} }
```

## user 삭제(logout)
```
delete /api/user
```

- Request
```
{}
```

- Response
```
SUCCESS
status 200
json { message: '로그아웃이 성공적으로 완료되었습니다.'  }

FAILURE
status 400
json { message: '로그아웃에 실패했습니다'}
```

## user 로그인
```
post /api/user/login
```

- Request
```
{ 
   email : "123@gmail.com",
   password : "123"
}
```

- Response
```
SUCCESS
status 200
cookie {x_auth : token}
json { message: '', user: user정보 }

FAILURE
1. 해당 이메일이 등록된 메일이 아닐경우
status 400
json { message: '해당 이메일의 사용자가 없습니다. \n회원가입을 먼저 해주세요.'}

2. 비밀번호가 틀린경우
status 400
json { message: '비밀번호가 틀렸습니다. \n다시 시도해주세요.'}

2. 그외 에러
status 400
json { message: 'login fail. try again'}
```

# Diary

## diary 생성

```
POST /api/diary
```

- Request
```
{
   date : "2020-12-25",
   mood : '1',
   content : '너무 행복한 하루였다!'
}
```

- Response
```
SUCCESS
status 201
json { message: '', diary: 생성된_다이어리_정보 }

FAILURE
status 409
json { message: '다이어리 작성에 실패했습니다\n다시 시도해주세요', diary: {} }
```

## diary 조회
```
GET /api/diary
```

- Request
```
{}
```

- Response
```
SUCCESS
status 200
json {diaries: 모든_다이어리_정보, message: ''  }

FAILURE
status 404
json {  diaries: [], message: '데이터를 찾을수 없습니다.\n다시 시도해주세요.' }
```

## diary 정보 수정
```
patch /api/diary
```

- Request
```
{ 
  diaryId : 다이어리_id,
  mood : '1',
  content : '이건 변경된 다이어리'
}
```

- Response
```
SUCCESS
status 200
json { diary: { ...변경된_다이어리_정보, mood, content }, message: '수정이 완료되었습니다' }

FAILURE
status 400
json { diary: { ...edittedDiary._doc, mood, content },
        message: '수정하지 못했습니다\n다시 시도해주세요' }
```
