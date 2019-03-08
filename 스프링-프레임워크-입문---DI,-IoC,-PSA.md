

# 스프링 프레임워크 입문 - DI, IoC, PSA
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

* AOP
	* Aspected Oriented Programming 
	* 비슷한 기술로 BCI 와 같은 바이트 코드 조작기술과 프록시 패턴을 쓸 수 있지만, 스프링 AOP 는 일종의 프록시 패턴을 사용하여 적용한다.
	* @Aspect는 프록시패턴 @AspectJ 는 BCI 과 같은 기술을 활용한다.
	* 특정 요소에 공통적인 요소를 적용해야 할 부분과 그 시점을 지정하여 일괄적인 코드를 적용 가능하다.
	* 본 강좌에서는 custom annotation 활용하여 설명을 했다.
		* @interface 로 선언하여 custom annotation을 활용 할 수 있다. 	
	 	* @Target 은 특정 타겟의 종류을 지정할 수 있다. 가령 클래스, 메서드 등의 종류를 지원한다.
		* @Retention 은 해당 프로세서를 언제까지 유지할 것인가 대하여 지정 할 수있다. 보통은 Runtime 위주로 지정한다. 
* PSA
	* 개요
		* Portable Sevice Abstraction
		* 일종의 코드를 추상화 하기위한 기법으로 특정 기술에 특화된 코드나 확장성이 좋지 못한 코드를 해결하기 위해 나온 방법이라고 이해하려한다.
		* 스프링에서 제공하는 대부분의 레퍼런스가 이에 해당된다. 
	* Spring Trasaction
		* AOP, PSA 에 해당된다.
		* 트랜잭션 처리를 기술에 독립적으로 처리하기 위하여 추상화된 기법.
		* Aspect 를 통해 처리를 하는데 Aspect 에서는 기술에 독립적으로 트랜잭션을 처리하기 귀하여 PlatformTractionManager 인터페이스를 활용한다. 구현체 중 일부는 빈으로 등록이 된다. 스프링 부트 에서 JPA를 활용하고 있는경우 JPA 해당되는 트랜잭션 매니저가 부트의 자동설정에 의해서 등록이 된다. 
	* Cache
		* @EnableCaching 을 통하여 @Cacheable ,@CacheEvict 등을 적용하기도 한다.
		* CacheManager도 마찬가지로 PSA 가 적용이 잘 되어있다.

* Etc
	* 스프링에 관한 내용이 아니지만 Annotation은 그 자체에 기능이 있는 것이 아니라 단순한 마킹 용도일 뿐이며, 해당 어노테이션의 마킹을 확인하여 기능 처리하는 프로세서가 존재한다. 
	* 스프링은 기본적으로 @Component 이 붙은 클래스를 패키지에서 스캔한 뒤 빈으로 등록한다.
	* @Controller, @Service, @Repository 는 내부적으로 @Component 을 포함하고 있기 때문에 빈으로 등록 된다.
	* Annotation을 한번쯤은 까봐서 내부적으로 어떤 Annotation 이 마킹되어있는지 확인할 필요가 있다. 
	* 처음알았지만 Reference Type을 	@Bean 으로 등록이 가능한 것을 알게됬는데, 이것을 보통 코드에 상수로 위치시키는 것 보다 활용하면 좋을 듯 하여 활용해봐야겠다.
	* JPA 의 repository 클래스는 별도의 어노테이션을 달지 않아도 빈으로 처리된다. 해당 이유는 spring-data-jpa 에서 repository를 빈으로 처리하기 위한 일종의 프로세서가 있기 때문이다. 또한 기본적으로 @Transactional 어노테이션이 적용되어있다.
