# Home
* draft.js를 사용한 에디터 구현
* 텍스트 꾸미기 가능 (Bold,Italic,Underline,Monospace)
* 목차 기능 추가
* 검색기능과 사이드메뉴는 추후 추가 예정
* mongoDB와 연동시켜 저장만 가능
* 저장할 때는 작성한 메모를 함수를 이용해서 객체파일로 내보내고, 그 파일을 json형태로 변환시켜 db에 저장한다 
* 상단바를 통해 다른 메뉴로 이동 가능
* 단축기를 통해 텍스트 편집 가능

# Account
* 파일 백업기능 추가 예정...

# View
* 지금까지 작성한 모든 노트 파일 볼 수 있고 누르면 draft.js로 작성한 그대로 볼 수 있는 기능
* 수정 버튼 누르면 home화면으로 이동해 수정 가능한 기능
* 시간 혹은 이름순 정렬 가능한 기능
* 을 추가할 예정

# Setting
* 전체적인 노트 색깔을 변경 가능하게 할 기능
* 을 추가할 것입니다.

# Server
* Node.js - express.js사용
* 리액트 라우터 사용
* Header파일을 다시 불러오지 않고 다른 부분만 렌더링
* mongoose를 사용하여 db사용
* schema로 메모가 무엇을 저장할지 정해줌

# Local
* 폴더로 component와 container를 구분
