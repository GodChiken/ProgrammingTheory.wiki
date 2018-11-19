# 함수형 프로그래밍이란 무엇이고? 어디에? 어떻게 쓸까?
> 각 관련 개념의 예제는 다음의 경로에서 확인이 가능하다   
> [관련 예제 패키지](https://github.com/GodChiken/JavaTheory/tree/master/src/main/java/com/kbh/desk/theory/advanced/functionalProgramming)
> 
> OOP 와 다르게 이해한다에 초점을 두지 않고, OOP 에 대해서 확실히 알고 있어야 이해속도도 빠르다. 본 강의는 코틀린 중심으로 설명되기 때문에 많이 얻어가긴 어렵지만 최대한 정리한다.   
    
* 일반적으로 크게 3가지의 키워드가 가장 많이 존재한다.
	   * Immutable DataStructure 
	   * Pure Function 
	   * Lazy evaluation
* 함수형 프로그래밍은 우리가 프로그래밍을 할 때 가변객체 보다 불변객체를 활용하여 프로그래밍 하는 것을 추구하는 것이다.  

* Immutable DataStructure (불변 데이터구조)
	* 원본을 가공하지 않고, 가변적으로 변해야 하는경우 새로 할당하여 사용하는 것이 핵심이다.
	* 언제 어디서든 사용해도 원본은 변하지 않기 때문에 예기치 않는 사이드 이펙트를 방지함을 추구한다.
* Pure Function 
	* 언제 어디서든 같은 인풋에 대하여 같은 아웃풋을 제공해야하는 개념이다.
	* 비순수함수는 외부의 요소(ex) 순수한 코드가 아닌 외부의 코드를 참조하여 사용)를 활용하는 경우 외부 코드가 업데이트 되거나 유지가 되어 아웃풋이 달라질 경우 동일한 아웃풋을 제공할 수 없다.
	```{.java} 
	public class AboutPureFunction {
	    public static StringBuilder stringBuilder = new StringBuilder().append("Hello");

	    public static void main(String[] args) {
	        System.out.println(pureFunction("Hello"));
	        System.out.println(pureFunction("Hello"));
	        System.out.println(nonPureFunction(" Java"));
	        System.out.println(nonPureFunction(" Java"));
	    }

	    public static String pureFunction(String text) {
	        return text + " Java";
	    }

	    public static String nonPureFunction(String text) {
	        return stringBuilder.append(text).toString();
	    }
	}


	output :
	Hello Java
	Hello Java -> 불변하며 언제나 동일하다.
	Hello Java
	Hello Java Java -> 가변적이게 되버린다.
	```
* Lazy evaluation (게으른 평가)
	* **"필요한 시점에 평가한다."** 를 전제로 하는 함수형 프로그래밍의 개념 중 하나.
	* 즉, 해당 코드가 선언되는 시점이 아니라 사용하는 시점에 코드가 평가되어 사용됨.
	* 아래 비교코드를 살펴보면 다음과 같다.
	```{.java} 
	public class LazyEvaluation {
	    public static void main(String[] args) {
	        // 메모리에는 이미 올라가 있음
	        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

	        // 계산 결과값은 이미 Optional에 담겨있어서, 꺼내서 출력만 함 (메모리 오버헤드가 적음) 
	        imperativeStyle(numbers).ifPresent(System.out::println);

	        // 출력시점에 메모리에 access해서 코드조각을 모두 수행 (메모리 오버헤드가 큼)
	        functionalStyle(numbers).ifPresent(System.out::println);
	    }

	    // numbers에 access하여 메모리 사용
	    private static Optional<Integer> imperativeStyle(List<Integer> numbers) {
	        for (final Integer number : numbers) {  
	            if (number > 3) {
	                final Integer newNumber = number * 2;
	                if (newNumber > 10) {
	                    return Optional.of(newNumber);
	                }
	            }
	        }
	        return Optional.empty();
	    }

	    // 코드 조각만 들고있고, 다른 메모리 사용은 없음 (promise 상태라고도 함)
	    private static Optional<Integer> functionalStyle(List<Integer> numbers) {        
	        return numbers.stream()
	                .filter(number -> number > 3)
	                .map(number -> number * 2)
	                .filter(number -> number > 10)
	                .findFirst();
	    }
	}	
	```
	* 두 함수의 기능은 동일하다. 그러나 imperativeStyle은 for 루프의 시작 시점부터 이미 메모리를 사용한다. 그리고 함수가 수행되는 내내 메모리에 주기적으로 access하고 값을 가져오고 할당한다. functionalStyle은 코드 조각만 존재하고 메모리를 전혀 사용하지 않는다.
	* 그렇다고 함수형 스타일이 더 좋은것은 아니고 대용량의 데이터를 함수형 스타일로 처리하는 경우 순간적으로 메모리의 오버헤드가 일어날 수 있다고들 한다.
* Functional Structure (함수형 자료구조)
	* Control with pure functions(**순수 함수로 자료구조를 다루며**) -> Immutable Data Structure (**불변의 자료구조를 가지며**) -> Data Share(**데이터를 공유한다.**)
	* 그래서 Kevin이 주구장창 final을 붙이며 스트림을 설명하던 이유가 좀 알것 같다.
*  Recursion (재귀)
	* 같은 문제를 동일한 함수를 통해 처리하는 방식을 의미.
	* Tail Recursion(꼬리재귀)를 통해 가독성과 for-each 형식의 퍼포먼스, StackOverFlow를 예방하자.
