## DelegatingFilterChain, FilterChainProxy

![DelegatingFilterChain, FilterChainProxy](https://github.com/boostcamp2-gavas/reservation-system/blob/B_gavas/img/delegatingfilter.png)

스프링 시큐리티는 필터체인을 기반으로 모든 작업이 이루어 집니다. 실질적으로 필터 체이닝 처리를 하는 역할은 filterChainProxy가 위임 받으며 DelegatingFilterChainProxy에서 그 작업을 위임시킵니다. DelegatingFilterChainProxy는 빈으로 등록된 스프링시큐리티필터체인을 로딩하여 필터체인프록시에서 필터체이닝을 위임합니다. 그림처럼 체이닝 역할을 위임 받은 filterChainProxy는 내부적으로 필터 체이닝을 형성합니다.