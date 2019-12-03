## 구글 드라이브로 파일 업로드

웹에 대해 무지하다보니, 제대로된 example을 사용하더라도 발생원인을 추측하지 못하고, 

오롯이 내 코드의 문제 일것이라고만 생각하고 문제를 해결하려고 했으니 ㅠ

[.Net 업로드 정식링크](https://developers.google.com/drive/api/v3/manage-uploads) 에 코드를 동작하려 했으나,

동작을 안한다. 

이유는 이전에 인증된 토큰의 권한이 검색밖에 안되었기 때문이다.

참된 예제를 찾다. [.Net + GoogleDriveApi](https://github.com/googlesamples/oauth-apps-for-windows)

1. 위 예제 코드를 참고하여 권한변경 후 정식링크 코드를 실행하니 모든 문제가 해결되었다.

쉽게 되는건 없다.

2. 구글 드라이브 Api는 **중복된 폴더 생성**도 허용한다. 모든 **폴더는 id**로 구분되기 때문에 중복된 폴더도 전혀 상관 없다.

단 **파일의 경우, 중복된 파일 이름이 있으면 업로드를 하지 않는다**. 

3. mimetype 의 중요성. 모든 파일에 대해서 업로드시 mimetype을 잘못 설정하면 업로드를 하지 못한다.
   그래서 system.web.mimetype package를 사용해보려고 했으나, 기본적인 package라고 생각했는데 그렇지 않았다.
   할 수 없이, 해당 클래스를 구현함([링크](https://github.com/samuelneff/MimeTypeMap/blob/master/src/MimeTypes/MimeTypeMap.cs))


명심하자!