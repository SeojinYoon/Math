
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