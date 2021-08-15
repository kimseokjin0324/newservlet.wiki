# 2021/08/07
![](https://ifh.cc/g/Qp5Ggv.png)  
쿼리파라미터를 서블릿은 편하게 읽도록 지원해줌 ->request.getParameter("~")

## HttpServletRequest- 개요
### HttpServletRequest 역할
HTTP 요청 메세지를 개발자가 직접 파싱해서 사용해도 되지만, 매우불편  
서블릿은 개발자가 HTTP 요청 메세지를 편리하게 사용할 수 있도록 개발자 대신에 HTTP 요청 메세지를 파싱한다. 그리고 그 결과를 HttpServletRequest 객체에 담아서 제공함

HttpServletRequest를 사용하면 다음과 같은 HTTP요청 메세지를 편리하게 조회할 수 있다.  
![](https://ifh.cc/g/RDMJiD.png)  
* START LINE
   - HTTP 메소드
   - URL
   - 쿼리 스트링
   - 스키마,프로토콜
* 헤더
   - 헤더 조회
* 바디
   - form 파라미터 형식 조회
   - message body 데이터 직접 조회
HttpServeletRequest 객체는 추가로 여러가지 부가기능도 함께 제공함

![](https://ifh.cc/g/K5tKCA.png)   

## Http 요청 데이터- 개요
HTTP 요청 메세지를 통해 클라이언트에서 서버로 데이터를 전달하는 방법

주로 다음 3가지 방법을 사용
* GET-쿼리 파라미터
   - /url?username=hello&age=20
   - 메세지바디 없이,URL의 쿼리 파라미터에 데이터를 포함해서 전달
   - 예) 검색, 필터, 페이징등에서 많이 사용하는 방식
* POST-HTML Form
   - content-type:application/x-www-form-urlencoded
   - 메세지 바디에 쿼리 파라미터 형식으로 전달 username=hello&age=20
   - 예) 회원 가입, 상품 주문, HTML Form 사용
* HTTP message body에 데이터를 직접 담아서 사용
   - HTTP API(REST API)에서 주로 사용, JSON,XML,TEXT 그대로 담아서 사용
   - 데이터 형식은 주로 JSON 사용(요즘은)
   - POST,PUT,PATCH을 사용 가능!

![](https://ifh.cc/g/uktYIz.png)  

## HTTP 요청데이터 -GET 쿼리 파라미터
username=hello  
age=20  
을 전달해보자(메세지 바디없이 URL의 쿼리파라미터를 사용해서 데이터를 전달해보기)  

`쿼리파라미터는 URL에 ?를 시작으로 보낼수있다. 추가 파라미터는 &로 구분하면 됨`  
서버에서는 HttpservletRequest가 제공하는 다음 메서드를 통해 쿼리 파라미터를 편리하게 조회할 수 있다.  

### 복수 파라미터에서 단일 파라미터 조회
username=hello&username=kim과 같이 파라미터 이름은 하나인데 값이 중복이 되면?  
request.getParameter() 는 하나의 파라미터 이름에 대해서 단 하나의 값만 있을때 사용해야한다. 지금처럼 중복일 때는 request.getParameterValues()를 사용해야한다.  
참고로 이렇게 중복일때 request.getParameter()를 사용하면 request.getParameterValues()의 첫번째값을 반환  

![](https://ifh.cc/g/iESEaS.jpg)  

## HTTP 요청 데이터-POST HTML Form
HTML의 Form을 사용해서 클라이언트에서 서버로 데이터를 전송하는 방법
- 주로 회원가입, 상품 주문 등에서 사용하는 방식

특징  
* content-type:application/x-www-form-urlencoded
* 메세지 바디에 쿼리 파라미터 형식으로 데이터를 전달함. username=hello&age=20  
![](https://ifh.cc/g/1iJT0Q.png)  

## HTTP 요청 데이터-API 메세지 바디-단순 텍스트
* HTTP message body에 데이터를 직접 담아서 요청
  - HTTP,API에서 주로 사용, JSON,XML,TEXT 
  - 데이터 형식은 주로 JSON 사용(요즘에는)
  - POST,PUT,PATCH

* 먼저 가장 단순한 텍스트 메세지를 HTTP 메세지 바디에 담아서 전송하고,읽어봄
* HTTP 메세지 바디의 데이터를 InputStream을 사용해서 직접 읽을수 있다. 


## HTTP 요청 데이터- API 메세지 바디 -JSON
HTTP API에서 주로 사용하는 JSON 형식으로 데이터를 전달

### JSON 형식 전송
* POST http://localhost:8080/request-body-json
* content-type: application/json
* message body: {"username": "hello","age":20}
* 결과 messageBody={"username": "hello","age":20}  

> 참고  
> JSON 결과를 파싱해서 사용할 수 있는 자바 객체로 변환하려면 Jackson,Gson같은 JSON 변환라이브러리를 추가해서 사용해야한다.  
스프링 부트로 Spring MVC를 선택하면 기본으로 Jackson 라브라리 ObjectMapper를 함께 제공

## HttpServletResponse-기본 사용법
### HttpServletResponse 역할
HTTP 응답 메세지 생성
* HTTP 응답코드 지정
* 헤더 생성
* 바디 생성

> 편의기능 제공  
> * Context-Type,쿠키,Redirect
![](https://ifh.cc/g/inyVPu.png)  

***
## HTTP 응답 데이터- 단순 텍스트, HTML
HTTP 응답 메세지는 아래 내용을 담아서 전달함
* 단순 텍스트 응답
  - 앞에서 살펴봄(writer.println("ok");)
* HTML 응답
* HTTP API-MessageBody JSON 응답


## HTTP 응답 데이터- API JSON
HTTP 응답으로 JSON을 반환할 때는 cotent-type을 application/json으로 지정해야함  
Jackson 라이브러리가 제공하는 objectMapper.writeValueAsString()를 사용하면 객체를 JSON문자로 변경할 수 있다.

### 템플릿 엔진으로
* 서블릿과 자바코드만으로 HTML을 만들엇음-> 서블릿덕분에 동적으로 원하는 HTML을 마음껏 만들수 있음  but 정적인 HTML 문서라면 화면이 계속 달라지는 회원의 저장 결과라던가, 회원 목록 같은 동적인 HTML을 만드는 일은 불가능 할 것같음
* 코드에서 보듯이 매우 복잡하고 비효율적임, 자바 코드로 HTML을 만드는것 보다 HTML 문서에 동적으로 변경해야하는 부분만 자바 코드를 넣을 수 있다면 더 효율적임
-> 템플릿 엔진이 나온 이유

* 템플릿 엔진을 사용하면 HTML 문서에서 필요한 곳만 코드를 적용해서 동적으로 변경할수 있음
템플릿 엔진의 예) Thymeleaf,JSP,Freemarker,Velocity등 (최근에는 JSP보다 Thymeleafe를 많이 사용)

## JSP로 회원 관리 웹 애플리케이션 만들기
### 회원등록폼 JSP 추가
회원 등록폼 JSP를 보면 첫줄을 제외하고는 완전히 HTML과 똑같음, JSP는 서버 내부에서 서블릿으로 변환되는데 이전에 만들었던, MemberFormServlet과 거의 비슷한 모습으로 변환 

### 회원 저장 JSP
JSP는 자바 코드를 그대로 다 사용할 수 있다.
* <%@ page import="hello.servlet.domain.member.MemberRepository" %>
   - 자바의 import 문과 같다.
* <% ~~ %>
   - 이 부분에는 자바 코드를 입력할 수 있다.
* <%= ~~ %>
   - 이 부분에는 자바 코드를 출력할 수 있다.
회원 저장 JSP를 보면, 회원 저장 서블릿 코드와 같다. 다른 점이 있다면, HTML을 중심으로 하고, 자바 코드를 부분부분 입력해주었다.  
<% ~ %> 를 사용해서 HTML 중간에 자바 코드를 출력하고 있다.

### 회원 목록 JSP
회원 리포지토리를 먼저 조회하고, 결과 List를 사용해서 중간에 <tr><td> HTML 태그를 반복해서
출력하고 있다  

### 서블릿과 JSP의 한계
서블릿으로 개발할때는 뷰(View)화면을 위한 HTML을 만드는 작업이 자바코드에 섞여서 지저분하고 복잡함  
JSP를 사용한 덕분에 뷰를 생성하는 HTML 작업을 깔끔하게 가져가고, 중간중간 동적으로 변경이 필요한 부분에만 자바 코드를 적용, 그런데 회원 저장 JSP를 보면 코드의 상위 절반은 회원을 저장하기 위한 비지니스 로직이고, 나머지 하위 절반만 결과를 HTML로 보여주기 위한 뷰 영역이다. JAVA코드 데이터를 조회하는 리포지토리 등등 다양한 코드가 모두 JSP에 노출되어있음  


### MVC 패턴의 등장
비즈니스 로직은 서블릿 처럼 다른곳에서 처리하고, JSP는 목적에 맞게 HTML로 화면(View)을 그리는
일에 집중하도록 하자. 과거 개발자들도 모두 비슷한 고민이 있었고, 그래서 MVC 패턴이 등장했다. 우리도
직접 MVC 패턴을 적용해서 프로젝트를 리팩터링 해보자

## MVC 패턴 -개요 
### 너무많은 역할
하나의 서블릿이나 JSP 만으로 비지니스 로직과 뷰 렌더링 까지 모두 처리하면, 너무많은 역할을 하게됨, 결과적으로 유지보수가 어려워짐  
비지니스 로직을 호출하는 부분에 변경이 발생하면 해당 코드를 손대야하고, UI를 변경할 일이 있어도 비지니스 로직이 함께 있는 해당 파일을 수정해야함  

### 변경의 라이프 사이클
이게 가장 중요함, 진짜 문제는 둘 사이에 변경의 라이프 사이클이 다르다는 점(중요)  
예) UI를 일부 수정하는 일과 비지니스 로직을 수정하는 일은 각각 다르게 발생할 가능성이 매우 높고 대부분 서로에게 영향을 주지 않음. 이렇게 변경의 라이프 사이클이 다른 부분을 하나의 코드로 관리하는것은 유지보수하기 좋지않다.

### 기능 특화 
특히 JSP 같은 뷰 템플릿은 화면을 렌더링 하는데 최적화-> 이부분의 업무만 담당하는 것이 가장 효과적

## Model View Contoller(MVC)
MVC 패턴은 지금까지 학습한 것처럼 하나의 서블릿이나,JSP로 처리하던 것을 컨트롤러(Controller), 뷰(View)라는 영역으로 서로 역할을 나눈 것을 말함. 웹 애플리케이션은 보통 이 MVC 패턴을 사용

* 컨트롤러: HTTP 요청을 받아서 파라미터를 검증하고, 비지니스 로직을 실행함. 그리고 뷰에 전달할 결과 데이터를 조회해서 모델에 담는다.
* 모델: 뷰에 출력할 데이터를 담아둔다. 뷰가 필요한 데이터를 모두 모델에 담아서 전달해주는 덕분에 뷰는 비지니스 로직이나 데이터 접근을 몰라도 되고, 화면을 렌더링 하는 일에 집중할 수 있다.
* 뷰: 모델에 담겨있는 데이터를 사용해서 화면을 그리는 일에 집중. 여기서는 HTML을 생성하는 부분을 말함

![](https://ifh.cc/g/0PI7Xj.png)  


![](https://ifh.cc/g/nbQDVC.png)  
![](https://ifh.cc/g/vAOHhX.png)  
![](https://ifh.cc/g/K6PCae.png)  

## MVC 패턴 -적용
서블릿을 컨트롤러로 사용, JSP를 뷰로 사용해서 MVC 패턴적용  
Model은 HttpServletRequest 객체를 사용함. request는 내부에 데이터 저장소를 가지고잇는데  
request.setAttribute(),request.getAttribute()를 사용하면 데이털르 보관하고,저장할 수 있다.

dispatcher.forward(): 다른 서블릿이나 JSP로 이동할 수 있는 기능. 서버 내부에서 다시 호출이 발생(중요)->redirect가 아닌거임 
> /WEB-INF  
>  이 경로안에 JSP가 있으면 외부에서 직접 JSP를 호출할 수 없다. 우리가 기대하는 것은 항상 컨트롤러를 통해서 JSP를 호출하는 것이다.

> redirect vs forward  
> 리다이렉트는 실제 클라이언트(웹 브라우저)에 응답이 나갔다가, 클라이언트가 redirect 경로로 다시 요청한다. 따라서 클라이언트가 인지할 수 있고, URL 경로도 실제로 변경된다. 반면에 포워드는 서버 내부에서 일어나는 호출이기 때문에 클라이언트가 전혀 인지하지 못한다

<%= request.getAttribute("member")%> 로 모델에 저장한 member 객체를 꺼낼 수 있지만, 너무
복잡해진다.
JSP는 ${} 문법을 제공하는데, 이 문법을 사용하면 request의 attribute에 담긴 데이터를 편리하게
조회할 수 있다.

모델에 담아둔 members를 JSP가 제공하는 taglib기능을 사용해서 반복하면서 출력했다.
members 리스트에서 member 를 순서대로 꺼내서 item 변수에 담고, 출력하는 과정을 반복한다.
<c:forEach> 이 기능을 사용하려면 다음과 같이 선언해야 한다.
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
JSP와 같은 뷰 템플릿은 이렇게 화면을 렌더링 하는데 특화된 다양한 기능을 제공한다

## MVC 패턴 -한계
MVC패턴을 적용한 덕분에 컨트롤러의 역할과 뷰를 렌더링 하는 역할을 명확하게 구분할 수 있다.  
특히 뷰는 화면을 그리는 역할에 충실한 덕분에, 코드가 깔끔하고 직관적이다. 단순하게 모델에서 필요한 데이터를 꺼내고, 화면을 만들면 된다.  
컨트롤러는 중복이 많고 필요하지 않는 코드들도 많이 보인다.

### MVC 컨트롤러의 단점
View로 이동하는 코드가 항상 중복 호출되어야 한다. 물론 메소드로 공통화해도 되지만, 해당 메세드도 항상 직접 호출해야한다. 

### ViewPath에 중복 
> String viewPath = "/WEB-INF/views/new-form.jsp";  
* prefix: /WEB-INF/views/  
* suffix: .jsp  
그리고 만약 jsp가 아닌 thymeleaf 같은 다른 뷰로 변경한다면 전체 코드를 다 변경해야 한다.

### 사용하지 않는 코드
다음 코드를 사용할 때도 있고, 사용하지 않을 때도 있다. 특히 response는 현재 코드에서 사용되지 않는다.

> HttpServletRequest request, HttpServletResponse response

그리고 이런 HttpServletRequest , HttpServletResponse 를 사용하는 코드는 테스트 케이스를 작성하기도 어렵다.

### 공통 처리가 어렵다(중요)
기능이 복잡해질 수 록 컨트롤러에서 공통으로 처리해야 하는 부분이 점점 더 많이 증가할 것이다. 단순히
공통 기능을 메서드로 뽑으면 될 것 같지만, 결과적으로 해당 메서드를 항상 호출해야 하고, 실수로 호출하지
않으면 문제가 될 것이다. 그리고 호출하는 것 자체도 중복이다.

### 정리하면 공통 처리가 어렵다는 문제가 있다.
 문제를 해결하려면 컨트롤러 호출 전에 먼저 공통 기능을 처리해야 한다. 소위 수문장 역할을 하는 기능이
필요하다. 프론트 컨트롤러(Front Controller) 패턴을 도입하면 이런 문제를 깔끔하게 해결할 수 있다.
(입구를 하나로!)
스프링 MVC의 핵심도 바로 이 프론트 컨트롤러에 있다