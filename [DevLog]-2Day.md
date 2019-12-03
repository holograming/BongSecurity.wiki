## .Net + GoogleApi 사용법 숙지

먼저 구글 API 사용을 위한 인증을 진행해야 한다.

토큰 생성을 위한 OAuth 인증을 진행을 필수적으로 해야한다. 

그러긴 위해선 **EnableDriveApi** 과정을 진행해야 한다. 

[Quick Start](https://developers.google.com/drive/api/v3/quickstart/dotnet)

위 페이지에서 해당 과정을 진행한다. (별도로 설정도 가능하나, 자세한 내용은 검색으로 처리한다.)

모든 과정을 마치고 나면 인증 토큰 생성을 위한 *id.json 파일을 다운로드 한다. 

[파일검색예제](https://developers.google.com/drive/api/v3/quickstart/dotnet)

를 실행하면, 권한 설정에 창이 띄어지고 확인을 클릭 해주면 빌드 및 결과가 확인된다.

빌드 후 프로젝트 폴더에 보면 'credentials.json'파일이 생성이 된다.

이것은 토큰 파일로서 인증에 대한 정보를 가지고 있다. 

해당 파일이 없으면 매번 실행마다 인증 권한 설정을 해줘야 한다.

**중요한점은 코드 내의 'Scopes' 라는 변수가 권한을 말해주는것이므로, 현재의 예제는 검색만 허용되므로 r/w에 대한 권한은 별도로 설정해야 한다. **

몇시간을 삽질했냐 ㅠㅠ