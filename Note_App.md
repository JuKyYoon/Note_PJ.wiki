### Node.js + React + MongoDB

## Electron
* Electron을 통해 앱 패키징을 하였다.

## Header
* React Router로 구현한 메뉴 이동.
* 메뉴이동할때, Header는 다시 렌더링 하지 않고 아래 보이는 부분만 렌더링 한다.
* 시간 보기 가능
* 시간은 따로 컴포넌트로 구성하였다.

## Home
* draft.js를 사용한 에디터 구현
* H1,H2 ... H6을 이용한 글자 크기 조정 기능
* Blockquote 기능
* UL 과 OL 로 구현한 리스트 기능
* Code Block 기능
* 텍스트 꾸미기 가능 (Bold,Italic,Underline,Monospace)
* mongoDB와 연동시켜 저장 가능
* 상단바를 통해 다른 메뉴로 이동 가능
* 단축키 기능 (CTRL+B, CTRL+U ......)
* 저장 버튼을 누르면 노트 내용을 JSON형태로 갖고 온 뒤 stringfy로 string으로 변환시킨다. 그런다음 $.post를 이용해 body가 노트내용이라고 하면서 서버로 보낸다

## Search
* 입력한 텍스트가 포함되어 있는 노트를 보여줌
* View에서 처럼 삭제가 가능하고 시간순으로 정렬되어 있다

## View
* 지금까지 작성한 모든 노트 파일 볼 수 있고 draft.js로 작성한 그대로 볼 수 있는 기능
* 삭제 기능 : 삭제 버튼 누르면 페이지가 리로딩 되면서 삭제 가능
* 시간순 정렬
* View화면이 렌더링 하기 전에 우선 $.ajax를 이용해 post방식으로 노트들을 비동기 방식으로 불러온다. 그 불러온 노트들은 map함수를 통해 하나씩 화면에 렌더링 된다. 이때 렌더링 할 때 Viewmemo 컴포넌트를 이용한다. 그 컴포넌트는 id,date,body를 받는다. 받은 date는 바로 화면에 보여주고 body는 draft.js의 함수를 이용해서 에디터에서 볼 수 있는 형식으로 변환 후 그 내용을 보여준다. id는 삭제할 때 이용한다.
*삭제 버튼을 누르면 $.ajax를 이용해 post방식으로 삭제 요청을 id가 포함된 url로 보낸다. 그리고 화면을 reload해서 삭제가 반영되게 한다.

## Timer
* 60초 타이머 기능
* 타이머 숫자 클릭시 타이머 재시작

## Calender
* 달력 기능
* 날짜 클릭시 왼쪽에 뜨는 날짜 바뀜
* 오늘 날짜가 아닌 곳에 있으면 상단에 오늘날짜로 가는 링크 생김

## Server
* node.js의 express이용
* mongoose를 이용해서 db와 연결한다,
* schema를 이용해서 메모 형식을 정해주고 날짜 형식을 정해준다
* 삭제,추가,보기 는 모두 app.post를 이용하였다.
* static경로를 예외로 처리하고 index.html을 보여줌으로써 주소창에서 입력하여 접속할 수 있게 한다.

## Local
* components, containers, assets로 폴더를 구분하여 정리하였다

## 삭제된 부분
* Setting : 하나의 파일에서 다른 파일에서 보이는 것 까지 바꾼다는 것 자체가 너무 어려웠다
* Account : 로그인 기능을 추가하려고 했으나 시간 문제로 추가하지 못하였다. 백업기능은 어려워서 구현하지 못하였다.

## 구현 안 된 부분
* Update : 파일은 만들어 놓았는데, url이동시 object를 보내는 것을 하지 못해서 구현하지 못했다.

## 도움 주신 분
* [양준혁](https://github.com/JoonHyukYang)