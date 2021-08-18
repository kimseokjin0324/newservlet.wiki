## 프론트 컨트롤러 패턴 소개
![](https://ifh.cc/g/ip2rRc.png)  
프론트 컨트롤러 도입 전: 클라이너트가 호출을하기위해서 공통로직을 깔고 컨트롤러를 각각 다 만들어야했음
프론트 컨트롤러 도입 후: 공통로직을 하나만 만들고 각각 필요한 로직을 처리를하면됨

### FontController 패턴 특징
* 프론트 컨트롤러 서블릿 하나로 클라이언트의 요청을 받음
* 프론트 컨트롤러가 요청에 맞는 컨트롤러를 찾아서 호출
* 입구를 하나로 공통 처리 가능
* 프론트 컨트롤러를 제외한 나머지 컨트롤러는 서블릿을 사용하지 않아도 됨

### 스프링 웹 MVC와 프론트 컨트롤러
스프링 웹 MVC의 핵심도 FrontController 스프링 웹 MVC의 DispatcherServlet이 FrontController 패턴으로 구현되어 있음

## 프론트 컨트롤러 도입 -v1
프론트 컨트롤러를 단계적으로 도입
이번 목표는 기존 코드를 최대한 유지하면서, 프론트 컨트롤러를 도입하는 것
구조를 맞춰두고 점진적으로 리펙토링 할것임
![](https://ifh.cc/g/zvIfxw.png)  
이번에는 컨트롤러를 interface로 만들거임
서블릿과 비슷한 모양의 컨트롤러 인터페이스를 도입한다. 각 컨트롤러들은 이 인터페이스를 구현하면
된다. 프론트 컨트롤러는 이 인터페이스를 호출해서 구현과 관계없이 로직의 일관성을 가져갈 수 있다.
이제 이 인터페이스를 구현한 컨트롤러를 만들어보자. 지금 단계에서는 기존 로직을 최대한 유지하는게
핵심이다

### 프론트 컨트롤러 분석
* urlPatterns

urlPatterns = "/front-controller/v1/*" : /front-controller/v1 를 포함한 하위 모든 요청은 이 서블릿에서 받아들인다.  

예) /front-controller/v1 , /front-controller/v1/a , /front-controller/v1/a/b  
* controllerMap

key: 매핑 URL  
value: 호출될 컨트롤러  

* service()  
먼저 requestURI 를 조회해서 실제 호출할 컨트롤러를 controllerMap 에서 찾는다. 만약 없다면 404(SC_NOT_FOUND) 상태 코드를 반환한다.    
컨트롤러를 찾고 controller.process(request, response); 을 호출해서 해당 컨트롤러를 실행한다.  
* JSP
JSP는 이전 MVC에서 사용했던 것을 그대로 사용한다

## View 분리 -V2
모든 컨트롤러에서 뷰로 이동하는 부분에 중복이 있고 깔끔하지 않다.  
![](https://ifh.cc/g/F8Y7sf.png)  

## Model 추가 -v3
* 서블릿 종속성 제거  
컨트롤러 입장에서 HttpServletRequest, HttpServletResponse이 꼭 필요하지는 X  
요청 파라미터 정보는 자바의 Map으로 대신 넘기도록 하면 지금 구조에서는 컨트롤러가 서블릿 기술을 몰라도 동작할 수 있다.  
그리고 request 객체를 Model로 사용하는 대신에 별도의 Model 객체를 만들어서 반환하면 된다.  
구현하는 컨트롤러가 서블릿 기술을 전혀 사용하지 않도록 변경함.  
이렇게 하면 구현 코드도 매우 단순해지고, 테스트 코드 작성이 쉽다.  
* 뷰 이름 중복 제거  
컨트롤러에서 지정하는 뷰 이름에 중복이 있는 것을 확인할 수 있다.  
컨트롤러는 뷰의 논리 이름을 반환하고, 실제 물리 위치의 이름은 프론트 컨트롤러에서 처리하도록 단순화 할것임  
이렇게 해두면 향후 뷰의 폴더 위치가 함께 이동해도 프론트 컨트롤러만 고치면 된다.   
* /WEB-INF/views/new-form.jsp -> new-form
* /WEB-INF/views/save-result.jsp -> save-result
* /WEB-INF/views/members.jsp -> members
## V3 구조
![](https://ifh.cc/g/jyEVXP.png)  
### ModelView
지금까지 컨트롤러에서 서블릿에 종속적인 HttpServletRequest를 사용, 그리고 Model도 request.setAttribute()를 통해 데이터를 저장하고 뷰에 전달했다. 서블릿의 종속성을 제거하기 위해 Model을 직접 만들고, 추가로 View이름까지 전달하는 객체를 만들것임.  
(이번 버전에는 컨트롤러에서 HttpServletRequest를 사용할 수 없다. 따라서 직접 request.setAttribute()를 호출할 수 도 없다. 따러 Model이 별도로 필요함)  
## ControllerV3
이 컨트롤러는 서블릿 기술을 전혀 사용하지 않는다. 따라서 구현이 매우 단순해지고, 테스트 코드 작성시
테스트 하기 쉽다.
HttpServletRequest가 제공하는 파라미터는 프론트 컨트롤러가 paramMap에 담아서 호출해주면 된다.
응답 결과로 뷰 이름과 뷰에 전달할 Model 데이터를 포함하는 ModelView 객체를 반환하면 된다.

## 뷰 리졸버
MyView view= viewResolver(viewName)  
컨트롤러가 반환한 논리 뷰 이름을 실제 물리 뷰 경로로 변경한다. 그리고 실제 물리 경로가 있는 MyView 객체를 반환한다.  
* 논리 뷰 이름: members
* 물리 뷰 경로: /WEB-INF/views/members.jsp

view.render(mv.getModel(),request,response)  
* 뷰 객체를 통해서 HTML 화면을 렌더링 한다.
* 뷰 객체의 render()는 모델 정보도 함께 받는다.
* JSP는 request.getAttribute()로 데이터를 조회하기 때문에, 모델의 데이터를 꺼내서 request.setAttribute()로 담아둔다.
* JSP로 포워드 해서 JSP를 렌더링 한다.

## 단순하고 실용적인 컨트롤러 -V4
V3 컨트롤러는 서블릿 종속성을 제거하고 뷰 경로의 중복을 제거하는 등, 잘 설계된 컨트롤러임, but 컨트롤러 인터페이스를 구현하는 개발자 입장에서 항상 ModelView 객체를 생성하고 반환해야하는 부분이 조금은 번거로움, 좋은 프레임워크는 아키텍처도 중요하지만, 그와 더불어 실제 개발하는 개발자가 단순하고 편리하게 사용할 수 있어야 한다(실용성이 있어야함)  

![](https://ifh.cc/g/a53s46.png)  

이번 버전에는 인터페이스에 ModelView가 없다. model객체는 파라미터로 전달되기 때문에 그냥 사용하면됨, 결과로 뷰의 이름만 반환해주면된다.

FrontControllerServletV4는 사실 이전 버전과 거의 동일  

모델 객체 전달  
Map<String, Object> model = new HashMap<>(); //추가  
모델 객체를 프론트 컨트롤러에서 생성해서 넘겨준다. 컨트롤러에서 모델 객체에 값을 담으면 여기에  
그대로 담겨있게 된다.  

뷰의 논리 이름을 직접 반환  
String viewName = controller.process(paramMap, model);  
MyView view = viewResolver(viewName);  
컨트롤로가 직접 뷰의 논리 이름을 반환하므로 이 값을 사용해서 실제 물리 뷰를 찾을 수 있다  

## 유연한 컨트롤러1-v5
만약 ControllerV3, 어던개발자는 V4를 개발하고싶으면? 어떻게 해야할까->어댑터 패턴을 사용

### 어댑터 패턴
지금까지 개발한 컨트롤러는 한가지 방식의 컨트롤러 인터페이스만 사용할수 있다.  
ControllerV3,ControllerV4는 완전히 다른 인터페이스이다. 어댑터 패턴을 사용해서 컨트롤러가 다양한 방식의 컨트롤러를 처리할 수 있도록 변경해야한다.  

![](https://ifh.cc/g/i9A5Er.png)  
* 핸들러 어댑터: 중간에 어댑터 역할을 하는 어댑터가 추가됨(이름이 핸들러 어댑터). 여기서 어댑터 역할을 해주는 덕분에 다양한 종류의 컨트롤러를 호출할 수 있다.
* 핸들러: 컨트롤러의 이름을 더 넓은 범위인 핸들러로 변경, 이제 어댑터가 있기 때문에 꼭 컨트롤러의 개념 뿐만 아니라 어떠한 것이든 해당하는 종류의 어댑터만 있으면 다 처리할 수 있기 때문이다.

### MyHandlerAdapter
* boolean supports(Object handler)
   - handler는 컨트롤러를 말함
   - 어댑터가 해당 컨트롤러를 처리할 수 있는지 판단하는 메서드이다.
* ModelView handle(HttpServletRequest request, HttpServletResponse response, Object handler)
   - 어댑터는 실제 컨트롤러를 호출하고, 그 결과로 ModelView를 반환해야 한다.
   - 실제 컨트롤러가 ModelView를 반환하지 못하면, 어댑터가 ModelView를 직접 생성해서라도 반환 해야한다.
   - 이전에는 프론트 컨트롤러가 실제 컨트롤러를 호출했지만 이제 이 어댑터를 통해 실제 컨트롤러가 호출됨

### 컨트롤러(Controller)-> 핸들러(Handler)
이전에는 컨트롤러를 직접 매핑해서 사용했다. 그런데 이제는 어댑터를 사용하기 때문에, 컨트롤러 뿐만 아니라 어댑터가 지원하기만 하면, 어떤 것이라도 URL에 매핑해서 사용할 수 있다. 그래서 이름을 컨트롤러에서 더 넒은 범위의 핸들러로 변경했다

## 유연한 컨트롤러2-V5
FrontControllerServletV5에 ControllerV4기능도 추가  
핸들러 매핑( handlerMappingMap )에 ControllerV4 를 사용하는 컨트롤러를 추가하고, 해당 컨트롤러를 처리할 수 있는 어댑터인 ControllerV4HandlerAdapter 도 추가  
![](https://ifh.cc/g/NCphDI.png)  

## 어댑터 변환
> ModelView mv= new ModelView(viewName);  
> mv.setModel(model);  
> return mv;

어댑터에서 이부분은 단순하지만 중요한부분임-> 어댑터가 호출하는 ControllerV4는 뷰의 이름을 반환 그런데 어댑터는 뷰의 이름이 아니라 ModelView를 만들어서 반환해야 함  
여기서 어댑터가 꼭 필요한 이유가 나옴 ControllerV4는 뷰의 이름을 반환했지만 어댑터는 이것을 ModelView로 만들어서 형식을 맞추어 반환한다.

## 정리
지금까지 V1~V5까지 점진적으로 프레임워클르 발전시킴
* V1: 프론트 컨트롤러를 도입
   - 기존 구조를 최대한 유지하면서 프론트 컨트롤러를 도입
* V2: View 분류
   - 단순 반복되는 뷰 로직 분리
* V3: Model 추가
   - 서블릿 종속성 제거
   - 뷰 이름 중복 제거
* V4: 단순하고 실용적인 컨트롤러
   - V3와 거의 비슷
   - 구현 입장에서 ModelView를 직접 생성해서 반환하지 않도록 편리한 인터페이스 제공
* V5: 유연한 컨트롤러
   - 어댑터 도입
   - 어댑터를 추가해서 프레임 워크를 유연하고 확장성 있게 설계

## 스프링 MVC
여기서 더 발전시키면 좋지만 스프링 MVC 핵심구조를 파악하는데 필요한 부분은 모두 만들었음  
지금까지 작성한 코드는 스프링 MVC 프레임 워크의 핵심코드의 축약버전, 구조도 거의 같음
