
### Nginx

* 이벤트 중심 접근 방식으로 하나의 스레드 내에서 여러 요청을 처리하는 구조
* 비동기 Event-Driven 구조 : Event Handler에서 비동기 방식으로 먼저 처리되는 요청을 진행 
* 코어 모듈이 Apache보다 적은 리소스로도 많은 트래픽을 효율적으로 처리 가능


![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbAbGyw%2FbtrcGUADagZ%2FEvavl3JpiSZbPq9T3Hzm01%2Fimg.png)


### Apache
* 프로세스 기반 접근 방식으로 하나의 스레드가 하나의 요청을 처리하는 구조
* 매 요청마다 스레드를 생성 및 할당해야 하기 때문에 리소스를 많이 잡아먹음


![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcFcSPQ%2FbtrcB4KXbHM%2Fg4FqyuDKYEHLIxozKYHDn0%2Fimg.png)



정적 컨텐츠   
서버 PC의 디스크에 저장하는 파일 기반 방법으로 정적 컨텐츠 제공    
설계 아키텍처 구조상 Nginx가 적은 비용으로 효율적으로 제공    
 

동적 컨텐츠   
두 웹 서버 모두 서버 자체에서 동적 컨텐츠 처리 가능    
Nginx는 SCGI 핸들러와 FastCGI 모듈을 사용해서 동적 컨텐츠 제공할 수 있음    
동적 컨텐츠는 두 웹서버 성능이 비슷함    


Nginx

요청을 해석하기 위해 URI를 전달    
URI로 전달함으로써 웹 서버뿐만 아니라 프록시 서버, 로드 밸런서 및 HTTP 캐시로 쉽게 동작 가능   
서버에서 클라이언트로 데이터가 전송되는 속도가 Apache보다 더 빠름     
 

Apache

요청을 해석하기 위해 파일 시스템 위치 전달    
URI 위치를 사용하지만 일반적으로 더 추상적인 디렉토리 구조를 사용    

즉, 대용량 트래픽 처리는 Nginx, 다양한 기능을 원하면 Apache