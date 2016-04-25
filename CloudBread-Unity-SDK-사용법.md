### 1. 아래 레포지토리에서 프로젝트 소스코드 다운받기
[```https://github.com/CloudBreadProject/CloudBread-Unity-SDK```](https://github.com/CloudBreadProject/CloudBread-Unity-SDK)

### 2. Unity 프로젝트에 소스코드 추가하기
**CloudBread-Unity-SDK-master – Asset – CloudBread** 폴더 추가하기


CloudBread 메뉴가 생기는 것을 확인 할 수 있음


### 3. PostMan 파일 추가하기
•	CloudBread – CB-PostMan 클릭
•	다운받은 PostMan 파일 (.json.postman_collection )을 Import 시키기

### 4. 호출 하고 싶은 API 클래스 추가하기
위 화면에서 원하는 API 를 검색하고, **Generate Client Fi** 버튼 클릭

### 5. 자신의 CloudBread 서버 주소로 변경하기
**CloudBread – Resources – CB.Settings** 클릭

여기서 서버 주소와 암호화 키와 사용 여부를 설정 할 수 있음


### 6. 상황에 맞게 필요한 API 호출하기
```c#
var c = new CloudBread.CloudBread.PostCBSelGameEvents {
	memberID = "aaa"
};
CloudBread.CloudBread.RequestCBSelGameEvents (c, callback3);
```

```c#
public void callback3(CloudBread.CloudBread.ReceiveCBSelGameEvents[] callbackData){
	print (callbackData.ToString ());
}
```