## 6. CloudBread 서버 호출하기

1. Http Request 를 쉽게 할 수 있도록 다음과 같은 파일 추가하기
```
AuthData.cs
AzureAuthentication.cs
AzureMobileAppRequestHelper.cs
CloudBread.cs
MemberData.cs
MemberGameInfo.cs
WWWHelper.cs
```
이 링크에서 다운받은 CloudBread 폴더를 프로젝트를 추가하기

2. Facebook에서 발급한 UserToken 을 사용하여, 애저 모바일 앱 토큰 발급받기(https://www.github.com/cloudbreadproject/CloudBread-Client-Unity 참조)

애저에서 Token과 UserID를 json 형식 제공
```json
{
  "authenticationToken" : "<발급받은 Token>",
  "user" : {
    "userId" : "sid:<발급받은 sid>"
  }
}
```
* authenticationToken 을 호출 할 때마다 헤더에 `X-ZUMO-AUTH` 값으로 넣어야만 서버로부터 응답을 받을 수 있다.
* userId의 sid 를 게임에서 유일한 값 (`memberID`)로 사용

## 7. CloudBread 에 회원가입하기

1. Facebook에서 UserID와 이름을 가져와서 CloudBread 서버에 등록하기 CBInsRegMember API 호출 (PostMan 참고)

2. 유효한 사용자이면, 게임 화면으로 넘어가기

* CBInsRegMember API호출 시, 새로 가입 된 사용자 응답
```json
{
  "result": "2"
}
```

* CBInsRegMember API호출 시, 중복된 사용자(이미 가입된 사용자)
```
status : 500 Internal Server Error
```

CloudBread.cs 파일에 CloudBread 서버에 회원 등록을 하기 위해 CBInsRegMember API 를 호출하도록 구현
```c#
        public void CBInsRegMember(Action<string, WWW> callback)
        {
            var ServerEndPoint = ServerAddress + "api/CBInsRegMember";

            WWWHelper helper = WWWHelper.Instance;
            helper.OnHttpRequest += OnHttpRequest;

            MemberData memberData = new MemberData
            {
                MemberID_Members = (string)PlayerPrefs.GetString("userId"),
                EmailAddress_Members = (string)PlayerPrefs.GetString("userId"),
                Name1_Members = (string)PlayerPrefs.GetString("nickName")
            };

            JsonWriter jsonWriter = new JsonWriter();
            string jsonBody = jsonWriter.Write(memberData);

            helper.POST("CBInsRegMember", ServerEndPoint, jsonBody);

            Callback = callback;
        }
```

## 8. CloudBread에 게임 기록 저장하기
1. ScoreManagerScript.cs 파일 열기
2. 게임 끝났을 때, CBComUdtMmberGameInfoes 호출을 위해, GameState가 Dead 일 때 추가하기


3. CBComUdtMmberGameInfoes API 호출을 위해
MemberGameInfo 클래스 생성 (PostMan 참조)

4. CloudBread 클래스에 CBComUDTMemberGameInofes 호출 구현

```c#
        public void CBComUdtMemberGameInfoes(Action<string, WWW> callback)
        {
            var ServerEndPoint = ServerAddress + "api/CBComUdtMemberGameInfoes";

            WWWHelper helper = WWWHelper.Instance;
            helper.OnHttpRequest += OnHttpRequest;

            MemberGameInfo gameinfoData = new MemberGameInfo
            {
                MemberID = (string)PlayerPrefs.GetString("userId"),
                Level = 2,
                Points = PlayerPrefs.GetInt("bestScore")
            };

            JsonWriter jsonWriter = new JsonWriter();
            string jsonBody = jsonWriter.Write(gameinfoData);

            helper.POST("CBComUdtMemberGameInfoes", ServerEndPoint, jsonBody);

            Callback = callback;
        }
```

5. ScoreManagerScript 에서 CBComDUTMemberGameInfoes 호출했을