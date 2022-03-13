## 트러블 슈팅

- Context Provider 활용한 전역 변수 관리

- API 호출 : Component와 server.js의 소통을 위해 React와 node.js 서버를 동시에 실행 후에 Component에서 fetch를 하고 server.js에서 app.post를 이용해서 받고 options, request를 이용해서 Open Api와 소통 방식으로 해결( Promise 방식 적용 )

- 사용자가 입력한 텍스트로 불러온 Image가 원하는 이미지가 아닐 경우 입력한 텍스트를 검색 Api를 통한 크롤링으로 값을 긁어온 후에 값들에서 명사를 추출하기 위해서 [Koalanlp 사용](https://koalanlp.github.io/koalanlp/)
