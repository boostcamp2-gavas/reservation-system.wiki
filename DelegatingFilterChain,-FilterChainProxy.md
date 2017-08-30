## DelegatingFilterChain, FilterChainProxy

![DelegatingFilterChain, FilterChainProxy](https://github.com/boostcamp2-gavas/reservation-system/blob/B_gavas/img/delegatingfilter.png)

스프링 시큐리티는 필터체인을 기반으로 모든 작업이 이루어 집니다. 실질적으로 필터 체이닝 처리를 하는 역할은 filterChainProxy가 위임 받으며 DelegatingFilterChainProxy에서 그 작업을 위임시킵니다. DelegatingFilterChainProxy는 빈으로 등록된 SpringSecurityFilterChain을 로딩하여 필터체인프록시에서 필터체이닝을 위임합니다. 그림처럼 체이닝 역할을 위임 받은 filterChainProxy는 내부적으로 필터 체이닝을 형성합니다.
```java
public class SecurityWebApplicationInitializer extends AbstractSecurityWebApplicationInitializer {
    @Override
    protected void afterSpringSecurityFilterChain(ServletContext servletContext) {
        servletContext.addListener(new RequestContextListener());
    }
}
``` 
DelegatingFilterChainProxy 등록을 하기 위해서는 위와 같이 AbstractSecurityWebApplicationInitializer 클래스를 상속하는 클래스를 등록해주어야 한다. 
```java
private void insertSpringSecurityFilterChain(ServletContext servletContext) {
        String filterName = "springSecurityFilterChain";
        DelegatingFilterProxy springSecurityFilterChain = new DelegatingFilterProxy(filterName);
        String contextAttribute = this.getWebApplicationContextAttribute();
        if (contextAttribute != null) {
            springSecurityFilterChain.setContextAttribute(contextAttribute);
        }

        this.registerFilter(servletContext, true, filterName, springSecurityFilterChain);
    }
``` 
AbstractSecurityWebApplicationInitializer 클래스를 보면 위의 코드와 같이 DelegatingFilterProxy 객체를 생성하는 부분이 존재하고 해당 인스턴스는 빈으로 등록된 SpringSecurityFilterChain을 로딩하여 FilterChainProxy에게 필터 체이닝 역할을 위임시킨다.