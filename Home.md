# Probability
## 2. Discrete Random Variable

### 2.1. Basic Concepts
* 확률 변수(Random Variable): 일정한 확률을 가지고 발생하는 사건(event)에 수치를 부여한 것
- e.g., "주사위 두 번 던졌을 때 나온 수의 합", "두 번 던졌을 때 6이 나온 횟수","주사위를 5번 던져서 앞이 나온 횟수"

* 이산확률변수(Discrete Random Variable): 취할 수 있는 값의 수가 유한한(finite & countably infinite) 확률 변수
* 연속확률변수(Continuous Random Variable):  취할 수 있는 값의 수가 무한한(infinite) 확률 변수

### 2.2. Probability Mass Function
*** PMF 계산 방법 **
- 1) 사건으로 인해 발생할 수 있는 모든 결과(outcomes)를 적는다. {X=x}
- 2) 각 결과(outcomes)에 확률을 부여한다 px(x)=

*** The Bernoulli Random Variable**
- 1) 한 번의 시행에서 오직 두 종류의 상호배타적 결과만 가능
- 2) 각 확률 변수가 취할 확률은 시행횟수에 관계없이 일정하다
- e.g., "정치인 A를 지지한다 or 지지하지 않는다", "구매한다 or 안한다", "기계가 작동한다 or 안한다"

*** The Binomial Random Variable**
- 1회 시행에서의 확률 과정이 베르누이 과정일 때, n회 시행 중 특정 사건 발생 횟수로 정의하는 확률변수
- 여러 베르누이 확률변수의 결합과 같은 것. 
> PMF = px(k) = P(X=k) nCk*p^k*(1-p)*(1-k) = (n!/(n-k)!k!)*p^k*(1-p)^(n-k)

***The Geometric Random Variable (기하확률변수)**
- 어떤 사건이 일어날 때까지의 횟수로 정의하는 확률변수
> PMF = px(k)= (1-p)^k
