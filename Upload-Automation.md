# 1. Google OAuth2.0

## 1-1. Youtube 채널 권한 부여받기


💓 동영상 댓글 등의 정보를 얻는 것과 달리, API로 동영상을 업로드하거나 특정 채널의 통계 정보를 얻고 싶을 때는 **채널 권한**이 필요합니다.

https://console.cloud.google.com/apis/credentials?hl=ko
1. 위 google cloud 들어가서 프로젝트 만들기 및 API 서비스 선택
2. OAuth 클라이언트 생성하고 json 파일 생성
3. 발급받은 id와 secret 잘 넣어주기

```java
//client_secrets.json

{
  "web": {
    "client_id": "[[INSERT CLIENT ID HERE]]",
    "client_secret": "[[INSERT CLIENT SECRET HERE]]",
    "redirect_uris": [],
    "auth_uri": "https://accounts.google.com/o/oauth2/auth",
    "token_uri": "https://accounts.google.com/o/oauth2/token"
  }
}

```

## 1-2. 갱신 토큰 획득하기
✅ **보안상의 이유**로 인해 최초 1회는 수동 인증이 필요합니다. OAuth 2.0 인증 프로세스는 사용자의 명시적인 승인을 요구하며, 이는 사용자 동의 없이 자동으로 수행할 수 없습니다. 따라서 대부분의 경우에는 **최초 1회 수동 인증**을 수행한 후, **갱신 토큰**을 획득하고, 이를 사용하여 자동으로 인증을 갱신하는 방법을 사용하는 것이 일반적입니다.

갱신토큰이 없다면, 최초 1회 수동 인증진행하고 갱신 토큰 발급받는 코드 (람다함수에 포함되어 있지만, 완전한 자동화를 위해서는 미리 코드를 돌리고 갱신 토큰을 획득해서 secret manager에 올려놓아야함)

```python

def get_credentials():
    creds = None
    
    # 이전에 저장된 자격 증명 파일이 있으면 로드합니다.
    if os.path.exists('token.json'):
        creds = Credentials.from_authorized_user_file('token.json', SCOPES)
    
    # 자격 증명이 없거나 유효하지 않으면 새로 인증을 요청합니다.
    if not creds or not creds.valid:
        if creds and creds.expired and creds.refresh_token:
            # 갱신 토큰이 있으면 이를 사용하여 새로 액세스 토큰을 요청합니다.
            creds.refresh(Request())
        else:
            # 새로 인증을 요청하여 사용자의 동의를 얻습니다.
            flow = InstalledAppFlow.from_client_secrets_file(CLIENT_SECRETS_FILE, SCOPES)
            creds = flow.run_local_server(port=0)
        
        # 발급받은 자격 증명을 파일에 저장합니다.
        with open('token.json', 'w') as token:
            token.write(creds.to_json())

    return creds

```

json 파일형식

```json
{
  "token": "ya29.a0ARrdaM-...",
  "refresh_token": "1//0gE8hNf...",
  "token_uri": "https://oauth2.googleapis.com/token",
  "client_id": "YOUR_CLIENT_ID.apps.googleusercontent.com",
  "client_secret": "YOUR_CLIENT_SECRET",
  "scopes": ["https://www.googleapis.com/auth/youtube.upload"],
  "expiry": "2023-08-21T08:23:56Z"
  ....
}
```
## 1-3. Youtube API 사용설정
- [YouTube Data API v3](https://console.cloud.google.com/apis/library/youtube.googleapis.com?project=de-highlight-upload&pli=1) 
- 해당 링크에서 업로드를 위한 API 사용설정 해주어야한다.


# 2. AWS Secret Manager
- 인증 자동화를 위해 1단계에서 발급받은 **client_secret.json** 파일과 **갱신토큰 json 파일** 2가지를 secret manager으로 관리
- lambda함수에서 호출됨
<img src="https://github.com/user-attachments/assets/175bf0d9-a2f0-4a3a-bb0c-d0698acab9f4" width="500"/>


# 3. S3 버킷 생성
- MP4 저장할 스토리지 생성
- 람다 함수의 트리거
<img src="https://github.com/user-attachments/assets/d3b8080a-9afb-49ee-8bff-acb3ab782771" width="500"/>


# 3. Lambda Function
### 1. **S3 이벤트 처리**

- Lambda 함수가 S3 버킷에 파일이 업로드될 때마다 자동으로 호출된다.
- 함수는 S3 이벤트 데이터에서 업로드된 파일의 버킷 이름과 파일 경로를 추출한다.

### 2. **파일 다운로드**

- 추출된 파일 경로를 사용하여 S3에서 해당 파일을 다운로드한다.
- 다운로드된 파일은 임시 파일로 저장된다.

### 3. **YouTube API 인증**

- Google OAuth 2.0을 사용하여 YouTube API에 접근할 수 있도록 인증한다.
- 인증 정보는 AWS Secrets Manager에서 가져와 사용된다.
- 인증 후, YouTube API를 호출할 수 있는 클라이언트를 생성한다.

### 4. **비디오 업로드 준비**

- 업로드된 파일의 이름과 S3 이벤트 데이터를 기반으로 비디오의 제목, 설명, 카테고리, 키워드, 공개 상태 등의 메타데이터를 설정한다.

### 5. **비디오 업로드**

- 설정된 메타데이터와 함께 YouTube API를 사용하여 비디오를 업로드한다.
- 업로드 과정에서 네트워크 문제 등으로 인해 실패할 경우, 최대 10회까지 재시도하는 로직이 포함되어 있다.

### 6. **정리 및 응답 반환**

- 업로드가 완료된 후, 임시 파일을 삭제하여 디스크 공간을 정리한다.
- Lambda 함수는 성공적으로 완료되었음을 나타내는 응답을 반환한다.


## 참고자료
[동영상 업로드  |  YouTube Data API  |  Google for Developers](https://developers.google.com/youtube/v3/guides/uploading_a_video?hl=ko)
