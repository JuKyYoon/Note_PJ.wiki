# Home
* draft.js를 사용한 에디터 구현
* 텍스트 꾸미기 가능 (Bold,Italic,Underline,Monospace)
* 목차 기능 추가
* mongoDB와 연동시켜 저장 가능
* 저장할 때는 작성한 메모를 함수를 이용해서 객체파일로 내보내고, 그 파일을 json형태로 변환시켜 db에 저장한다 
* 상단바를 통해 다른 메뉴로 이동 가능 이때 상단바는 다시 render하지 않는다
* 단축기를 통해 텍스트 편집 가능 ex)ctrl+b, ctrl+u .....

# Search
* 텍스트로 노트를 검색할 수 있다

# View
* 지금까지 작성한 모든 노트 파일을 시간 순으로 볼 수 있다.
* 삭제 버튼 누르면 페이지가 리로딩되면서 삭제가 반영된다

# Calender
* 달력기능

# Server
* Node.js - express.js사용
* 리액트 라우터 사용
* Header파일을 다시 불러오지 않고 다른 부분만 렌더링
* mongoose를 사용하여 db사용
* schema로 메모가 무엇을 저장할지 정해줌 : body와 date

# Setting
* 색깔에 해당하는 단어를 치면 그 단어에 해당하는 색으로 배경색을 바꾸려고 했으나 배경색을 바꾸지 못하고 div색만 바꾸었다

# Local
* 폴더로 component와 container를 구분
* container에 담겨있는 각각의 자바스크립트 파일은 하나의 화면을 담당한다
* component에 담겨있는 각각의 자바스크립트 파일은 여러곳에서 사용된다.
