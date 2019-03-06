
# 스프링 프레임워크 입문 - DI, IoC, Bean
> 각 관련 개념의 예제는 특별히 작성하지 않고, Spring PetClinic 프로젝트를 활용했다.
> 해당 프로젝트는 JPA, Spring Boot 외에도 다양한 것들이 적용되어 있다.
> 또한, 브랜치 프로젝트로 Micro Service, React, Angular 등 다양한 아키텍쳐 및 프론트 엔드 기술을 적용한 것이 존재한다.
>
> [관련 예제 git hub](https://github.com/spring-petclinic)
>
> [관련 예제 project site](http://projects.spring.io/spring-petclinic/)

* DI
	* Dependency Injection

* IoC
	* Inversion of Control

* Bean
	* 스프링 IoC Container가 관리하는 객체를 총칭한다.

* Etc
	* 스프링에 관한 내용이 아니지만 Annotation은 그 자체에 기능이 있는 것이 아니라 단순한 마킹 용도일 뿐이며, 해당 어노테이션의 마킹을 확인하여 기능 처리하는 프로세서가 존재한다. 
	* 스프링은 기본적으로 @Component 이 붙은 클래스를 패키지에서 스캔한 뒤 빈으로 등록한다.
	* @Controller, @Service, @Repository 는 내부적으로 @Component 을 포함하고 있기 때문에 빈으로 등록 된다.
	* Annotation을 한번쯤은 까봐서 내부적으로 어떤 Annotation 이 마킹되어있는지 확인할 필요가 있다. 
	* 처음알았지만 Reference Type을 	@Bean 으로 등록이 가능한 것을 알게됬는데, 이것을 보통 코드에 상수로 위치시키는 것 보다 활용하면 좋을 듯 하여 활용해봐야겠다.