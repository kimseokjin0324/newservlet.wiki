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
