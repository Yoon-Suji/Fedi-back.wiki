# API 명세서
### 1. 카메라로 입력 받은 얼굴 사진 반환
**GET**


### 2. 유사도 분석 결과 반환
* 유사한 사진의 원본 사진, 눈 부분 좌표, 유사도, 원본 트윗 링크 반환
* 유사도가 임의값 이상인 사진을 유사도 높은 순서대로 보여주기

**GET**
/results
```json
"data":
[
    {
        "imageUrl": "https://aaa",
        "eyes" : "1 1 2 2",
        "similarity" : 98.5421,
        "tweetUrl" : "https://twitter.com/aaa/1"
    },
    {
        "imageUrl": "https://bbb",
        "eyes" : "3 3 4 4",
        "similarity" : 95.1234,
        "tweetUrl" : "https://twitter.com/bbb/1"
    }
]
```

### 3. 네트워크 맵 반환
* 좋아요/리트윗 rpa에게 받은 걸 json으로 저장 후 반환

**GET**
/networks
```json
"data" :
    {
        "likes" : [
            {"id" : "@aaa", "name" : "ㅏㅏ", "url" : "https://twitter.com/aaa"},
            {"id" : "@bbb", "name" : "ㅜㅜ", "url" : "https://twitter.com/bbb"}
        ],
        "retweets" : [
            {"id" : "@abc", "name" : "ㅁㅁ", "url" : "https://twitter.com/abc"},
            {"id" : "@def", "name" : "ㅇㅇ", "url" : "https://twitter.com/def"}
        ]
    }
```