## 1. Flappy Bird 게임 만들기

Flappy Bird 라는 게임은 매우 단순한 Running 게임 입니다.
![](http://www.windowscentral.com/sites/wpcentral.com/files/styles/larger/public/field/image/2014/02/Flappy_Bird_Screen.jpg?itok=wrfghn6M)


원본 게임은 현재 앱 스토어에는 제공되지 않고 있지만 지속적으로 패러디 게임들이 개발되고 있습니다. 뿐만 아니라 개발 하기 매우 쉽기 때문에 처음 게임을 개발을 해보시는 분들에게 부담 없이 만들어 볼 수 있을 최적의 게임이라고 생각합니다.

실제 유니티를 사용하여 게임을 만드는 과정은 이 [블로그](https://dgkanatsios.com/2014/07/02/a-flappy-bird-clone-in-unity-source-code-included-3/)를 참고하시면, Unity 3D를 사용하여 개발을 진행할 수 있습니다. 실제 데모는 [이 곳](http://unitysamples.azurewebsites.net/flappybirdclone.html)에서 해 볼 수 있습니다.

아래 주소에서 제공해주는 필요한 소스코드를 다운받으면, 바로 게임에 CloudBread 를 붙여 볼 수 있습니다.
https://github.com/dgkanatsios/FlappyBirdClone 

아래 링크에서는 개발 하는 과정의 영상을 볼 수 있습니다.
https://youtu.be/umWGSm0h8kE

## 2. Unity 에서 Flappy Bird 실행하기
![Unity Play Scene](https://github.com/CloudBreadProject/3rd-Offline-Camp/blob/master/Camp%20Docs/Flappy.fld/image003.png)
**Asset - Scenes - mainGame** 을 열면 위와 같이 게임을 실행 할 수 있습니다.


## 3. Unity 에 로그인 씬 만들기
**마우스 오른쪽 버튼 클릭 - Create - Scene** 을 클릭하여 loginGame 씬 생성

![Unity Play Scene](https://github.com/CloudBreadProject/3rd-Offline-Camp/blob/master/Camp%20Docs/Flappy.fld/image009.png)

**Assets – Scrips** 에 **FacebookLoginScript.cs** (C# Script) 생성하기

![Unity Play Scene](https://github.com/CloudBreadProject/3rd-Offline-Camp/blob/master/Camp%20Docs/Flappy.fld/image011.png)

loginGame 씬에서 **마우스 오른쪽 – UI – Button** 클릭 해서 버튼 만들기

![Unity ui button add](https://github.com/CloudBreadProject/3rd-Offline-Camp/blob/master/Camp%20Docs/Flappy.fld/image013.png)

**마우스 오른쪽 – Create Empty** 클릭해서 FacebookLoginManager라는 Gameobject 만들기

![Unity create empty](https://github.com/CloudBreadProject/3rd-Offline-Camp/blob/master/Camp%20Docs/Flappy.fld/image015.png)

아까 만든 FacebookLoginScript를 드래그 해서 FacebookLoginManager에 추가하기

![Unity inspector](https://github.com/CloudBreadProject/3rd-Offline-Camp/blob/master/Camp%20Docs/Flappy.fld/image019.png)

아래 순서대로 **새로 만든 버튼 클릭 – Inspector - On Click () - + 버튼** 클릭
None (Object)에 FacebookLoginManager 드래그해서 놓기
![Unity add button1](https://github.com/CloudBreadProject/3rd-Offline-Camp/blob/master/Camp%20Docs/Flappy.fld/image021.png) ![Unity add button2](https://github.com/CloudBreadProject/3rd-Offline-Camp/blob/master/Camp%20Docs/Flappy.fld/image025.png)


FacebookLoginScipt.cs 에 아래와 같이 FacebookLoginBtnClick() 메소드 추가
```c#
using UnityEngine;
using System.Collections;

public class FacebookLoginScript : MonoBehaviour {

	// Use this for initialization
	void Start () {
	
	}
	
	// Update is called once per frame
	void Update () {
	
	}

    public void FacebookLoginBtnClick()
    {

    }
}
```

**No Function – FacebookLoginScript – FacebookLoginBtnClicked()** 클릭
![register button event](https://github.com/CloudBreadProject/3rd-Offline-Camp/blob/master/Camp%20Docs/Flappy.fld/image029.png)


## 4. Facebook 앱 추가 및 Azure Mobile App 에 Facebook 등록하기
1. Facebook에 앱 추가하기
2. Azure Mobile App 에 페이스북 앱 추가하기

아래 사이트에서 자세하게 볼 수 있습니다.
https://azure.microsoft.com/ko-kr/documentation/articles/mobile-services-how-to-register-facebook-authentication/

	중요
	Advanced 탭을 클릭하고, Valid OAuth redirect URIs에 아래URL 형식 입력한 다음 Save Changes를 클릭합니다.
	https://<mobile_service>.azure-mobile.net/login/facebook

## 5. Facebook SDK 를 이용한 로그인 구현
3. SDK 다운로드 하기 (https://developers.facebook.com/docs/unity)
4. Unity 프로젝트에 SDK 추가하기 (위 사이트의 Getting Started 참고)
5. loginGame 에서 버튼 클릭했을 때, Facebook Permission 받아오도록 구현 (위 사이트의 Example 참고해서 FacebookLoginScript 구현)

```c#
using UnityEngine;
using System.Collections;
using System.Collections.Generic;
using Facebook.Unity;
using Assets.Scripts.CloudBread;
using JsonFx.Json;
using UnityEngine.SceneManagement;

public class FacebookLoginScript : MonoBehaviour {

	// Use this for initialization
	void Start () {
	
	}
	
	// Update is called once per frame
	void Update () {
	
	}

    // Awake function from Unity's MonoBehavior
    void Awake()
    {
        if (!FB.IsInitialized)
        {
            // Initialize the Facebook SDK
            FB.Init(InitCallback, OnHideUnity);
        }
        else {
            // Already initialized, signal an app activation App Event
            FB.ActivateApp();
        }
    }

    private void InitCallback()
    {
        if (FB.IsInitialized)
        {
            // Signal an app activation App Event
            FB.ActivateApp();
            // Continue with Facebook SDK
            // ...
        }
        else {
            Debug.Log("Failed to Initialize the Facebook SDK");
        }
    }

    private void LoginwithPermissions()
    {
        var perms = new List<string>() { "public_profile", "email", "user_friends" };
        FB.LogInWithReadPermissions(perms, AuthCallback);
    }

    private void AuthCallback(ILoginResult result)
    {
        if (FB.IsLoggedIn)
        {
            // AccessToken class will have session details
            var aToken = Facebook.Unity.AccessToken.CurrentAccessToken;
            // Print current access token's User ID
            Debug.Log(aToken.UserId);
            // Print current access token's granted permissions
            foreach (string perm in aToken.Permissions)
            {
                Debug.Log(perm);
            }

            // 유저 이름(닉네임) 불러오기
            FB.API("me?fields=name", HttpMethod.GET, NameCallBack);


            // 인증 토큰 가져오기
            CloudBread cb = new CloudBread();
            cb.Login(AzureAuthentication.AuthenticationProvider.Facebook, aToken.TokenString, Callback_login);
        }
        else {
            Debug.Log("User cancelled login");
        }
    }

    private void Callback_login(string id, WWW www)
    {
        print(www.text);
        string resultJson = www.text;

        JsonReader jsonReader = new JsonReader();
        AuthData resultData = jsonReader.Read<AuthData>(resultJson);

        AzureMobileAppRequestHelper.AuthToken = resultData.authenticationToken;



        PlayerPrefs.SetString("userId", resultData.user.userId);

        CloudBread cb = new CloudBread();
        cb.CBInsRegMember(Callback_CBInsRegMember);

    }

    public void Callback_CBInsRegMember(string id, WWW www)
    {
        if (www.error != null) //새로 회원 가입
        {
            print("이미 가입된 회원");
            StartGame();


        }
        else //이미 가입된 회원
        {
            print("새로 가입한 회원");
            StartGame();
        }
    }

    public void StartGame()
    {
        SceneManager.LoadScene("mainGame");
    }

    private void NameCallBack(IGraphResult result)
    {
        string userName = (string)result.ResultDictionary["name"];
        print(userName + "님 안녕하세요^^");
        PlayerPrefs.SetString("nickName", userName);
    }

    private void OnHideUnity(bool isGameShown)
    {
        if (!isGameShown)
        {
            // Pause the game - we will need to hide
            Time.timeScale = 0;
        }
        else {
            // Resume the game - we're getting focus again
            Time.timeScale = 1;
        }
    }

    public void FacebookLoginBtnClick()
    {
        if (!FB.IsLoggedIn)
            LoginwithPermissions();
    }
}
```

페이스북 SDK 를 사용하여 로그인 성공했을 때
![Facebook Login Success](https://github.com/CloudBreadProject/3rd-Offline-Camp/blob/master/Camp%20Docs/Flappy.fld/image041.png)

## 6. CloudBread 서버 호출하기

1. Http Request 를 쉽게 할 수 있도록 다음과 같은 파일 추가하기
```
[AuthData.cs](https://github.com/CloudBreadProject/3rd-Offline-Camp/blob/master/CloudBread%20Scripts/CloudBread/AuthData.cs)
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