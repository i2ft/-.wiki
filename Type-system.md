#overview
-------------
씨언어 타입시스템 사용함

펑션 실행에 파라미터가 요구되는데

그 타입이 어규먼트 타입과 다르다면

컴파일러는 오류를냄

iEEE 규칙을 따른 32비트 컴파일러라면 microprocessor operations 이 규칙을 따를것 임.

프로그래밍 언어가 타입을 대하는 기준,  값을 처리하는 방식은

타입이론이나 타입 포퓰리즘 , 알고리즘의 기초구조에 영향의 미쳐.




#Fundamentals
-------------------------------
정식적으로 타입으론은 타입시스템을 연구하는 거야 프로그래밍언어는 반드시 타입을 체크해야해 , 어떤방식으로든 (컴파일타임 , 주석,자동 etc)

이분의 말을 짧게 인용할꺠 / Mark Manasse

근본적으로 타입이론은 그것들이 무엇을 의미하는지 재대로 파악하는거야 

이 이슈 떄문에 많은 타입들이 생겨난거야

데이터 타입을 할당하는건 연속된 비트조합을 만드는것과 같은말이야 이건 메모리에 로드될수도있고 오브젝트 변수로도 쓰일수있어

헌데 하드웨어는 기복적으로 이 연속된비트조합에서 차이를 구별할수없어 (문자,상수,부동소수점,메모리주소 etc)

그래서 필요한게 타입이야

프로그램은 데이터를 선언된 타입으로 인식하고 처리해 / 이건 한 데이터가 여러종류의 타입으로 처리될수 있다는걸 의미해

타입 시스템에 필요한건 연속된 타입의 조합을 확인하는거야 / 그걸 데이터 타입이라고 부름 like class , kind etc

이건 추상적인것들이야 또한 사용자지정 타입으로도 만들수 있어

자동으로 컴파일러가 지정하든 / 프로그래머 지정 타입이든 파일시스템 밖에선 파일시스템을 어긴거밖에안됨 

#Type checking
---------------
컴파일타임이나 런타임에 체크하게됨

#Static type checking

#Dynamic type checking and runtime type information[edit]

#Combining static and dynamic type checking

#Static and dynamic type checking in practice

#"Strong" and "weak" type systems

#Type safety and memory safety

#Variable levels of type checking

#Optional type systems

#Polymorphism and types
---------------------

#Duck typing

#Specialized type systems
------------------

#Dependent types

#Linear types

#Intersection types

#Union types

#Existential types

#Gradual typing

#Explicit or implicit declaration and inference
--------------------

#Unified type system
--------------------

#Compatibility: equivalence and subtyping
------------------




