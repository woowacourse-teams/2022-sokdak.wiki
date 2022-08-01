## 문제 상황

브라우저 상에서 Network와 Postman에서는 header들이 정확히 보이지만 axios상에서 Header들을 찾을 수가 없었다.


## 해결
 Access-Control-Expose-Headers에 해당 Custom header가 존재하지 않기 때문에 클라이언트에서 접근을 할 수 없었다. exposeHeaders에 해당 header들을 추가하여 해결하였다.