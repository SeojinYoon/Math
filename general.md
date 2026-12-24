
# Brain

우리 뇌는 직선적 인과관계(선형적 관계)는 쉽게 느끼지만, 곡선적 인과관계는 더 어렵게 느낀다.

# Complexity and Interpretation

When interpreting complex systems, the most crucial task is to determine what is unrelated and what is highly related between variables. In mathematics, these two concepts are represented as orthogonality and the norm.

- What is unrelated (Independent): Orthogonality
- What is related (Magnitude/Impact): Norm

# Product
 
 무언가를 곱한다는 것은 직사각형을 만드는 행위이고, 적분한다는 것은 직사각형을 쌓아올리는 일

 # Mathematics

To me, mathematics is about quantifying phenomena into models and exploring them through abstract perspectives by selectively defining which parameters function as variables.

# 방정식

- 방정식을 세울 때, 각 항의 unit을 맞추는 것은 필수
    - 방정식의 등호(=)나 더하기(+), 빼기(-) 기호는 양옆의 물리적 성질이 같을 때만 성립함
- 곱셈은 성질을 결합해 새로운 차원(dimension)을 만들어내는 과정임
- 나눗셈은 성질의 분리임

$$
\begin{bmatrix} \mathbf{x}' \\ 1 \end{bmatrix} = \begin{bmatrix} R & T \\ 0 & 1 \end{bmatrix} \begin{bmatrix} \mathbf{x} \\ 1 \end{bmatrix}
$$

# Why do we need to understand a function under the hood?

행동주의적 관점(Behaviorist view)에서 바라본 함수는 단순히 입력을 받아 출력을 산출하는 블랙박스다. 우리는 대개 이런 단순한 관점으로 함수를 이해하고 현실에서 사용한다. 하지만 입출력의 결과만 믿고 함수를 쓰다 보면 종종 스스로에게 의문을 품게 된다. ‘정말 이렇게만 사용해도 괜찮을까?’ 그 작은 의심은 우리를 더 깊은 이해의 세계로 이끈다.

무언가를 깊이 이해하는 것은 멋진 일이다. 이해의 폭을 넓힌다는 것은 내가 알지 못했던 새로운 세계를 받아들인다는 뜻이기 때문이다. 하지만 그 과정에는 막대한 에너지가 소모된다. 사고의 깊이가 더해져 머리가 지끈거릴 때면, 나는 어김없이 이런 질문을 던진다. ‘이렇게까지 에너지를 쓰며 이 함수의 내부를 이해할 필요가 있을까?’

이 질문에는 수많은 답이 있을 것이다. 그중에서도 나를 납득시킨 세 가지 관점이 있다.

- Task view

    우리가 일상을 살아가는 데 보행의 원리까지 알 필요는 없다. 그저 걷고 싶다고 생각하면 걸을 수 있기 때문이다. 그러나 보행이 자연스럽지 않은 사람들에게는 이야기가 다르다. 보행을 깊이 이해한다는 것은 ‘어떻게 하면 정상 상태로 되돌릴 수 있을까?’라는 질문에 답할 수 있음을 의미한다. 보행을 구성하는 수많은 요소와 그 상호작용을 파악한다면, 특정 환자에게 어떤 요소가 결핍되어 있고 무엇을 조율해야 정상 궤도로 돌아올지 처방하고 치료할 수 있다.
- Generative view

    인간은 자신을 닮은 기계를 만들어 고된 일을 대신하게 하고 싶어 한다. 하지만 단순히 겉모습과 출력값만 흉내 내서는 새로운 환경에서도 스스로 작동하는 기계를 만들 수 없다. 인간이라는 시스템을 재현하고 창조하기 위해서는, 먼저 그 내부가 작동하는 원리에 대한 이해가 선행되어야 한다.
- Trust view

    속내를 잘 알지 못하는 대상은 온전히 신뢰할 수 없다. 당장 눈앞에서 뛰어난 성과를 내더라도, 그 기저에 깔린 작동 원리를 모른다면 다음에도 동일하게 재현될지 확신할 수 없기 때문이다. 나아가 내부 메커니즘을 알지 못하면, 그 함수를 전혀 다른 문제 영역으로 확장해 응용하는 일 역시 불가능하다.

결국 머리가 아플 정도의 에너지를 쏟아가며 상자 안을 들여다보는 이유는 분명하다. 단순한 사용자를 넘어, 고장 난 것을 고치고(Task), 새로운 것을 만들어내며(Generative), 불확실한 상황 속에서도 흔들리지 않는 확신(Trust)을 얻기 위함이다.

# Substitution and Transformation

Substitution is an algebraic action-replacing a variable or expression with an equivalent one to simplify an equation or integral. Transformation is a geometryic mapping-a function $T$ that takes points, curves, or entire regions from one coordinate space and moves them to another.

In calculus, they are two sides of the same coin: a transformation is the underlying geometric map, and substitution is the algebraic step you perform when you plug that map into an integral.

Example:

Suppose the original expression is: $$ y = (2x + 1)^3 $$

We don't want to handle it because the expression within parentheses is too complex

# Equation

When we set an equation, we usually set new variable on the left side and concrete expression on the right side. 

Mostly we put an expression related to input variable to right side and output to the left side. 

# Comparison

In general terms, comparison is putting two things side by side and checking how similar or different they are. More formally, comparison is defined as setting a common domain that applies to both, and checking how similar or different their outputs are in the corresponding codomain. Therefore, comparison requires defining what the domain and codomain are.

For time-series data, the domain is time ($t$), and for spatial data, it is space.

The codomain is the space in which the observed values reside for each element in the domain. 

# 함수와 시선

수학자와 프로그래머는 같은 $ y = f(x) $를 보고도 다르게 생각한다. 
- 프로그래머의 시선($x$와 $y$, 즉 데이터와 상태의 흐름):

    프로그래머에게 핵심은 '메모리에 어떤 값($x$)이 들어와서, 어떤 타입과 형태의 값($y$)으로 변환되어 나가는가이다. 함수 $f$는 그 목적을 달성하기 위한 black box(구현체)이거나, 데이터를 원하는 상태로 바꾸는 파이프라인의 한 단계로 취급되는 경우가 많다. 결국 프로그램이 다루는 실체는 흐르는 데이터($x \to y)$이기 때문이다.

- 수학자의 시선 ($f$, 즉 관계와 구조 자체)

    수학자에게 개별 숫자 $x$나 $y$는 그저 집합 안의 원소일 뿐이다. 이들이 진짜 궁금해하는 것은 "두 집합을 연결하는 규칙($f$)이 어떤 성질(연속성, 미분 가능성, 선형성, 일대일 대응등)을 가지는가"이다. 그래서 현대 수학에서는 $x$를 아예 생략하고 $f: X \to Y$처럼 함수 자체를 하나의 독립된 객체로 다룬다.

흥미로운 지점은, 함수형 프로그래밍이라는 패러다임에 이르면 프로그래머도 수학자처럼 $f$ 자체를 데이터처럼(일급 객체로) 다루며 $f$에 집중하기 시작한다는 것이다.

## First-class function

프로그래밍에서 first-class(일급)는 비행기의 '일등석'이 아니라, 사회에서 ‘모든 권리를 온전히 누리는 1급 시민(First-class citizen)’이라는 비유에서 나온 말이다.

1960년대 컴퓨터 과학자 크리스토퍼 스트래치(Christopher Strachey)가 처음 사용한 표현으로, 어떤 요소가 프로그래밍 언어 안에서 숫자나 문자열 같은 기본 데이터와 똑같은 대우(권한)를 받는다는 뜻이다.

언어 안에서 ‘1급 시민’ 자격을 얻으려면 다음 세 가지 권리를 모두 가져야 합니다.

변수에 담을 수 있는 권리 (`f = my_func`)

다른 함수의 입력(인자)으로 넘길 수 있는 권리 (`map(f, data)`)

함수의 결과값으로 반환될 수 있는 권리 (`return f`)

수학자가 함수를 개별 입력값 $x$에 종속된 계산 과정이 아니라 독립적인 하나의 객체(규칙 그 자체)로 다루는 관점은, 함수형 프로그래밍의 일급 함수(First-class function) 개념과 본질적으로 맞닿아 있다.

일반적인 명령형 프로그래밍에서는 숫자나 문자열 같은 ‘데이터($x, y$)’가 주인공이고 함수($f$)는 그 데이터를 처리하는 ‘도구’에 머무른다. 하지만 일급 함수가 지원되는 환경에서는 함수 $f$ 자체가 $x$나 $y$와 동등한 지위를 가진 하나의 ‘값(데이터)’가 된다.

이 연결 고리는 크게 세 가지 특성으로 구체화됩니다.
1. 함수를 변수에 담고 다른 함수의 입력($x$)으로 전달 (고차 함수)
    - 수학자의 관점: 미분 연산자 $\frac{d}{dx}$나 라플라스 변환 $\mathcal{L}$을 떠올려 보라. 이들은 숫자 $x$를 입력받는 것이 아니라, 함수 $f$ 자체를 통째로 입력받아 새로운 함수 $g$를 출력한다. ($\mathcal{L}\{f\} = F$)
    - 일급 함수의 관점: 함수형 프로그래밍에서도 함수 $f$를 변수에 할당할 수 있고, 다른 함수의 인자(argument)로 넘길 수 있습니다. 예를 들어 리스트의 모든 원소에 규칙 $f$를 적용하는 map(f, list)는 수학에서 집합의 모든 원소에 함수 $f$를 사상(mapping)하는 것과 구조가 같습니다.

2. 함수를 반환값($y$)으로 생성 (클로저와 커링)
    - 수학자의 관점: 매개변수가 고정된 함수족(family of functions)을 정의할 때, 특정 값을 고정하면 ‘새로운 함수’가 결과물로 튀어나옵니다. 예를 들어 $f(a, x) = ax$에서 $a=2$를 대입하면 ‘2배를 하는 함수’ $g(x) = 2x$가 만들어집니다.
    - 일급 함수의 관점: 함수가 실행 결과로 또 다른 함수를 반환할 수 있다. 이를 통해 실행 시점에 동적으로 맞춤형 변환 규칙($f$)을 조립해 내는 패턴이 가능해진다.

3. 함수를 조합해 새로운 구조를 만듦 (함수 합성)

    - 수학자의 관점: 두 함수 $f$와 $g$가 있을 때, 굳이 입력값 $x$를 일일이 대입하지 않고도 두 규칙을 결합한 새로운 함수 $(f \circ g)$ 자체의 성질(예: 결합법칙 성립 여부)을 연구한다.
    - 일급 함수의 관점: 작은 단위의 순수 함수들을 레고 블록처럼 연결(Composition / Pipeline)하여 복잡한 데이터 변환 흐름을 구축합니다. 이때 개발자의 시선은 개별 변수의 상태 변화가 아니라 ‘규칙과 규칙의 연결 구조’에 머물게 된다.

결국 일급 함수란 수학적 추상화의 핵심인 “연산(규칙)을 대상(객체)으로 승격시키는 사고방식”을 프로그래밍 언어 차원에서 그대로 구현한 장치라고 볼 수 있다.

# Transform and Operator

- Transform (e.g., Laplace / Fourier): Converts a function $f(t)$ into a new function $F(s)$ in a different domain (variable space)
- Operator (e.g., Differential / Shift): Maps a function $f(t)$ to another function $g(t)$ within the same domain (variable space)
