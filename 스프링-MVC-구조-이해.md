## 목차
- 스프링 MVC 전체구조
- 핸들러 매핑과 핸들러 어댑터
- 뷰 리졸버
- 스프링 MVC 시작하기
- 스프링 MVC 컨트롤러 통합
- 스프링 MVC 실용적인 방식

***

## 스프링 MVC 전체 구조 
![](https://ifh.cc/g/tTJMlX.png)  
직접 만든 프레임워크-> 스프링 MVC 비교
* FrontController-> DispatcherServlet
* handlerMappingMap->HandlerMapping
* MyHandlerAdapter->HandlerAdapter
* ModelView->ModelAndView
* viewResolver->ViewResolver
* MyView->View

### DispatcherServlet 구조 살피기
org.springframework.web.servlet.DispatcherServlet  
스프링 MVC도 프론트 컨트롤러 패턴으로 구현되어있음. 스프링 MVC의 프론트 컨트롤러가 바로 DispatcherServlet이다.  
그리고 이 DispatcherServlet이 스프링MVC의 핵심이다.

### DispatcherServlet 서블릿 등록
* DispacherServlet 도 부모 클래스에서 HttpServlet 을 상속 받아서 사용하고, 서블릿으로 동작한다
    - DispatcherServlet ->FrameworkServlet -> HttpServletBean -> HttpServlet

* 스프링 부트는 DispacherServlet 을 서블릿으로 자동으로 등록하면서 모든 경로( urlPatterns="/" )에 대해서 매핑한다

### 요청 흐름
* 서블릿이 호출되면 HttpServlet이 제공하는 service()가 호출
* 스프링 MVC는 DispatcherServlet의 부모인 FrameworkServlet에서 service()를 오버라이드 해둠
* FrameworkServlet.service()를 시작으로 여러 매서드가 호출되면서 DispatcherServlet.doDispatch()가 호출

![](https://ifh.cc/g/dJYgby.jpg)  

## 핸들러 매핑과 핸들러 어댑터
핸들러 매핑과 핸들러 어댑터가 어떤 것들이 어떻게 사용되는지 알아볼려고한다.
지금은 전혀 사용하지 않지만 과거에 주로 사용했던 스프링이 제공하는 간단한 컨트롤러로 핸들러 매핑과 어댑터를 이해해볼려고함

![](https://ifh.cc/g/jk2ujE.png)  

![](https://ifh.cc/g/IHcqap.png)  
* HandlerMapping(핸들러 매핑)
   - 핸들러 매핑에서 이 컨트롤러를 찾을 수 있어야 한다
   - 예) 스프링 빈의 이름으로 핸들러를 찾을 수 있는 핸들러 매핑이 필요함
* HandelerAdapter(핸들러 어댑터)
   - 핸들러 매핑을 통해 찾은 핸들러를 실행할 수 있는 핸들러 어댑터가 필요하다.
   - 예) Controller 인터페이스를 실행할 수 있는 핸들러 어댑터를 찾고 실행해야한다.

스프링은 이미 필요한 핸들러 매핑과 핸들러 어댑터를 대부분 구현을 해둠. 개발자가 직접 핸들러 매핑과 핸들러 어댑터를 만드는 일은 거의 없다.

![](https://ifh.cc/g/rnhLze.png)  

### 1. 핸들러 매핑으로 핸들러 조회
1. HandlerMapping을 순서대로 실행해서 핸들러를 찾는다.
2. 이 경우 빈 이름으로 핸들러를 찾아야 하기 대문에 이름 그대로 빈 이름으로 핸들러를 찾아주는 BeanNameUrlHandlerMapping가 실행에 성공하고 핸드러인 OldController를 반환한다.

### 2. 핸들러 어댑터 조회
1. HandlerAdapter의 supports()를 순서대로 호출한다.
2. SimpleControllerHandlerAdapter가 Controller 인터페이스를 지원하므로 대상이 된다.

### 3.핸들러 어댑터 실행
1. 디스패처 서블릿이 조회한 SimpleControllerHandlerAdapter를 실행하면서 핸들러 정보도 함께 넘겨준다.
2. SimpleControllerHandlerAdapter는 핸들러인 OldController를 내부에서 실행하고 그 결과를 반환함.

### 정리-OldController-핸들러매핑,어댑터
OldController를 실행하면서 사용된 객체는  
HandlerMapping은 BeanNameUrlHandlerMapping  
HandlerAdapter는 SimpleControllerHandlerAdapter이다.

## HttpRequestHandler
핸들러 매핑과, 어댑터를 더 잘 이해하기 위해 Controller 인터페이스가 아닌 다른 핸들러를 알아볼려고함  
HttpRequestHandler 핸들러(컨트롤러)는 서블릿과 가장 유사한 형태의 핸들러이다.

### 1. 핸들러 매핑으로 핸들러 조회
1. HandelrMapping을 순서대로 실행, 핸들러를 찾는다.
2. 이 경우 빈 이름으로 핸들러를 찾아야 하기 때문에 이름 그대로 빈 이름으로 핸들러를 찾아주는 BeanNameUrlHandlerMapping가 실행에 성공하고 핸들러인 MyHttpRequestHandler를 반환함

### 2. 핸들러 어댑터 조회
1. HandlerAdapter의 supports()를 순서대로 호출
2. HttpRequestHandlerAdapter가 HttpRequestHandler 인터페이스를 지원하므로 대상이 된다.

### 3. 핸들러 어댑터 실행
1. 디스패처 서블릿이 조회한 HttpRequestHandlerAdapter를 실행하면서 핸들러 정보도 함께 넘겨줌
2. HttpRequestHandlerAdapter는 핸들러인 MyHttpRequestHandler를 내부에서 실행하고 그 결과를 반환

### 정리-MyHttpRequestHandler 핸들러매핑,어댑터
MyHttpRequestHandler를 실행하면서 사용된 객체는  
HandlerMapping 은 BeanNameUrlHandlerMapping  
HandlerAdapter는 HttpRequestHandlerAdapter이다. 

## 뷰 리졸버
이번에는 뷰 리졸버에 대해서 자세히 알아봄

OldController-View 조회할 수 있도록 다음 코드를 추가  
return new ModelAndView("new-form");  

http://loclahost:8080/springmvc/old-controller를 실행하면 웹 브라우저에 Whitelabel Error Page가 나오고, 콘솔에 OldController.handleRequest가 출력됨  

* application.properties에 다음코드를 추가
   - spring.mvc.view.prefix=/WEB-INF/views/
   - spring.mvc.view.suffix=.jsp

### 뷰 리졸버-InternalResourceViewResolver
스프링 부트는 InternalResourceViewResolver라는 뷰 리졸버를 자동으로 등록, 이때 application.properties에 등록한 spring.mvc.view.prefix, spring.mvc.views.suffix 설정 정보를 사용해서 등록함  

실행을 하면 등록 폼이 정상적으로 출력됨을 확인할 수 있다.

### 뷰 리졸버 동작 방식( 스프링 부트가 자동 등록하는 뷰 리졸버)
> 1 = BeanNameViewResolver : 빈 이름으로 뷰를 찾아서 반환(예: 엑셀 파일 생성 기능에 사용)  
> 2 = InternalResourceViewResolver : JSP를 처리할 수 있는 뷰를 반환

* 1. 핸들러 어댑터 호출
핸들러 어댑터를 통해 new-form 이라는 논리 뷰 이름을 획득
* 2. ViewResolver 호출
  - new-form 이라는 뷰 이름으로 viewResolver를 순서대로 호출
  - BeannameViewResolver는 new-form이라는 이름의 스프링 빈으로 등록된 뷰를 찾아야 하는데 없음
  - InternalResourceViewResolver가 호출됨
* 3.InternalResourceViewResolver
이 뷰 리졸버는 InternalResourceView를 반환
* 4. 뷰-InternalResourceView
InternalResourceView는 JSP처럼 포워드(forward())를 호출해서 처리할 수 있는 경우에 사용
* 4. view.render()
view.render()가 호출되고 InternalResourceView는 forward()를 사용해서 JSP를 실행 
![](https://ifh.cc/g/dapNEA.png)  


## 스프링 MVC-시작하기
스프링이 제공하는 컨트롤러는 애노테이션 기반으로 동작해서, 매우 유연하고 실용적임  
과거에는 자바 언어에 애노테이션이 없었고, 스프링도 처음부터 이런 유연한 컨트롤러를 제공한 것은 아님  

### @RequestMapping
스프링은 애노테이션을 활용한 매우 유연하고, 실용적인 컨트롤러를 만듦-> @RequestMapping 애노테이션을 사용하는 컨트롤러임  

* @RequestMapping
   - RequestMappingHandlerMapping
   - RequestMappingHandlerAdapter

앞서 보았듯이 가장 우선순위가 높은 핸들러 매핑과 핸들러 어댑터는 RequestMappingHandlerMapping, ReqeustMappingHandlerAdapter 이다.  
@RequestMapping 의 앞글자를 따서 만든 이름인데, 이것이 바로 지금 스프링에서 주로 사용하는 애노테이션 기반의 컨트롤러를 지원하는 핸들러 매핑과 어댑터이다.  
실무에서는 99.9% 이 방식의 컨트롤러를 사용한다. 

* @Controller
  - 스프링이 자동으로 스프링 빈으로 등록함( 내부에 @Component 애노테이션이 있어서 컴포넌트 스캔의 대상이 됨)
  - 스프링 MVC에서 애노테이션 기반 컨트롤러로 인식함 

* @RequestMapping: 요청 정보를 매핑한다. 해당 URL이 호출되면 이 메서드가 호출된다. 애노테이션을 기반으로 동작하기 때문에, 메서드의 이름은 임의로 지으면 된다.

* ModelAndView: 모델과 뷰 정보를 담아서 반환하면 된다. 

RequestMappingHandlerMapping은 스프링 빈 중에서 @RequestMapping 또는 @Controller가 클래스 레벨에 붙어 있는 경우에 매핑 정보로 인식


## 스프링 MVC -실용적인 방식
스프링 MVC는 개발자가 편리하게 개발할 수 있도록 수 많은 편의 기능을 제공함  
실무에서는 다음과 같은 방식을 주로 사용함  

### Model 파라미터
save(), members()를 보면 Model을 파라미터로 받는 것을 확인할 수 있다. 스프링 MVC도 이런 편의 기능을 제공함 

### ViewName 직접 반환
뷰의 논리 이름을 반환할 수 있다.

### @RequestParam 사용
스프링은 HTTP 요청 파라미터를 @RequestParam 으로 받을 수 있다.  
@RequestParam("username")은 request.getParameter("username")와 거의 같은 코드라 생각하면됨.  
물론 GET 쿼리 파라미터, POST Form 방식을 모두 지원한다.

### @RequestMapping -> @GetMapping,@PostMapping
@RequestMapping 은 URL만 매칭하는 것이 아니라,HTTP Method도 함께 구분할 수 있다. 
예를 들어서 URL이 /new-form이고, HTTP Method가 GET인 경우를 모두 만족하는 매핑을 하려면 다음과 같이 처리하면 된다.  
@RequestMapping(value = "/new-form", method = RequestMethod.GET)  
이것을 @GetMapping, @PostMapping으로 더 편리하게 사용할 수 있음  
참고로 Get,Post,Put,Delete,Patch 모두 애노테이션이 준비되어 있다.  

