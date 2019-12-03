## 우클릭 컨테스트 메뉴 등록하기

[링크](https://lifehacker.com/add-control-panel-or-any-program-to-your-right-click-1789643945)

1. 폴더로 클릭시 등록하기
* 컴퓨터\HKEY_CLASSES_ROOT\Directory\shell\**[Key]**\command 등록

2. 파일클릭시 등록하기
* 컴퓨터\HKEY_CLASSES_ROOT\*\shell\**[Key]**\command 등록 << 모든확장자
* 컴퓨터\HKEY_CLASSES_ROOT\.bmp\shell\**[Key]**\command 등록 << .bmp 확장자 등록
