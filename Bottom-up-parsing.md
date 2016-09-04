##Bottom-up parsing
------------------
컴퓨터 과학에서 입력된 한문장을 parsing 하는방법중 하나, Bottom-up parsing 방법은 최소레벨의 프로세스 디테일부터 확인하고 다음에 중간단위, 그후 남겨진 가장높은 레벨의 프로세스를 처리하는 방법이다

Bottom-up 과 Top-down 의 차이점
--------------------------------

parse tree 에서 이름 컨셉을 따왔으며, 많은 디테일된 파트들은 트리의 바닥에 존재한다, 그리고 좀더큰 중간구조는 순차적으로 높은레이어로 조합한다
입련된 전체의 스트림을 분포하는 싱글유닛인 트리의 top or root 위치 일떄 까지,
 A bottom-up parse 는 왼쪾끝 바닥으로부터 시작된 트리를 발견하고 처리한다

그리고 이방법은 점진적으로 위로 향하며 작동한다


parser는 실제 데이터 트리를 생성하지않고 low,mid,highest 계층구를 따른다 


 parser's actions 에서 완성되지 않은 상태의 트리는


어떤 구조가 조합된지 committing 될때까지 bottom-up parsing 은 늘어지게 기다리게 된다. 그리고 그것들이 모두 스캔 되면 모든 파트를 parsed 한다.

Typical parse tree for A = B + C*2;  D = 1

![a](https://upload.wikimedia.org/wikipedia/en/thumb/f/fc/Parse_Tree_Example.svg/394px-Parse_Tree_Example.svg.png)

Bottom-up parse steps

![b](https://upload.wikimedia.org/wikipedia/en/thumb/9/9b/Bottom-up_Parse_Tree_Order.svg/375px-Bottom-up_Parse_Tree_Order.svg.png)

Top-down parse steps

![c](https://upload.wikimedia.org/wikipedia/en/thumb/e/e2/Top-down_Parse_Tree_Order.svg/372px-Top-down_Parse_Tree_Order.svg.png)


이와 반대인 top-down parsing 방법은 ,미드레벨 파트를 처리하기전에 입력된 전체의 문장을 정의하는것부터 시작한다.  가장낮은 레벨의 디테일은 가장 마지막으로 남겨둔다


top-down parser 는 탑으로부터 시작된 계층구조의 트리를 발견하고 처리한다 . 그리고 점직적으로 작동한다 downwards와 rightwards 방법으로 


top-down parsing 는 가장 왼쪽의 심볼구조가 스캔될때까지 그리고 아직 어떤 파트로도 parserd되지 않은 구조가 스캔될떄까지


열심히 결정한다 어떤 구조가 보다 먼저 있는지 


left cornet parsing 은 하이브리드 방법으로 작동한다 , 왼쪽 가장자리의 tree들을 bottom-up 방식으로 , 그리고 남겨진 parser tree는top-down 방식이 행해진다 


만약 언어 문법이 여러가지 규칙을 가지고 있다면 / 동일한 시작점(가장 왼편의 심볼)로 시작했다 하더라도 서로 다른 결과가 도출 될 수 있다 . 



이문법은 결정론적인 bottom-up parser 일수있다 그러나 backtracking 된 top-dwon parsers 라고도 볼수있다


그러니 bottom-up parsers는 결정론적인 top-down parsers를 수행하는 좀더 큰범위의 컴퓨터 언어로 볼수있다



bottom-up parseing 은 종종 backtracking 으로 처리된다 . 그러나 보다 일반적으로 , bottom-up parsing 은 shift-reduce parser 로 처리된다 LALR parser와 같이


이전의 한 문서에선  "A Syntax-Oriented Translator" 로 표현되기도했다





