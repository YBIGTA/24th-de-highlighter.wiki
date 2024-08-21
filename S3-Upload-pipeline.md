### 목표

- youtube 업로드에 사용되는 S3버킷에  parsing된 video를 저장하는 파이프라인 제작
- 원본 .ts를 .mp4 확장자로 변환하는 함수 성생하기

### 사용한 라이브러리

- Boto3 AWS S3 upload example document를 참고하였다.
    - https://boto3.amazonaws.com/v1/documentation/api/latest/guide/s3-uploading-files.html

### IAM 사용자 생성 및 액세스 키 발급

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/0256c4b4-dd6b-484e-b9d4-25cd4c382807/8f6d2e3b-bbeb-4626-a8ff-f56bdecbbba8/image.png)

자유롭게 사용자 이름을 지정한다.

권한 설정 단계로 넘어온 후 ‘권한 옵션’에서 직접 정책 연결을 클릭한 후 AmaznoS3FullAccess 선택한다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/0256c4b4-dd6b-484e-b9d4-25cd4c382807/0ed08557-6ebf-49b3-80fe-1235b8dddfe1/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/0256c4b4-dd6b-484e-b9d4-25cd4c382807/cd2bb73d-1166-4fa9-995d-83e5ef83efb4/image.png)

생성한 IAM사용자 대시보드에 들어가서, 보안 자격 증명을 클릭하여 엑세스 키를 발급한다. 

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/0256c4b4-dd6b-484e-b9d4-25cd4c382807/99d1a66a-7d2f-4deb-b75c-28dff5b5dc59/image.png)

AWS 컴퓨팅 서비스에서 실행되는 애플리케이션을 선택한 후 발급한다.