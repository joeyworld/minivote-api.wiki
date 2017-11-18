## Index
API 페이지의 맨 처음입니다.

### GET -  127.0.0.1:8000/poll/

현재 개설되어 있는 모든 투표의 이름들을 JSON 형식으로 반환합니다.  
응답 예시
```json
[
    {
        "title": "가장 좋아하는 운동은?"
    },
    {
        "title": "오늘 뭐 먹지?"
    }
]
```

### Command Line 에서 확인하기
`cURL` 이 설치되어 있다고 가정합니다!
```
$ curl --user USER:PASSWD -i 127.0.0.1:8000/poll/
```
또는, `httpie` 를 통하여 http 요청을 보낼 수도 있습니다. (설치는 [여기](https://github.com/jakubroztocil/httpie#installation) 를 참고하세요!) 이런 경우에는, 
```
$ http -a USER:PASSWD http://127.0.0.1:8000/poll/
```
로 확인하시면 되겠습니다.

## Creating a poll
### POST - 127.0.0.1:8000/poll/create/
투표 생성 요청을 해당 URL 로 보내시면 됩니다. 반드시 POST 로 보내셔야 합니다!  
Request 의 body 는 반드시 해당 형식을 따라서, JSON 으로 말아서 넣어 주세요.
```json
{
    "poll": "가장 좋아하는 운동은?",
    "choices": [
        "축구",
        "농구",
        "야구"
    ]
}
```

## Updating a poll
### POST - 127.0.0.1:8000/poll/update/
투표 현황의 반영 요청을 해당 URL 로 보내시면 됩니다. 반드시 POST 로 보내주세요!  
Request 의 body 는 밑의 형식대로, JSON 으로 말아서 넣어 주세요.
```json
{
    "poll": "가장 좋아하는 운동은?",
    "choices": [
      {
        "name": "축구",
        "selected": false
      },
      {
        "name": "야구",
        "selected": true
      }
    ]
}
```