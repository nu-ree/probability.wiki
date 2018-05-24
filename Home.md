# Probability
## 2. Discrete Random Variable

### 2.1. Basic Concepts
* 확률 변수(Random Variable): 일정한 확률을 가지고 발생하는 사건(event)에 수치를 부여한 것
- e.g., "주사위 두 번 던졌을 때 나온 수의 합", "두 번 던졌을 때 6이 나온 횟수","주사위를 5번 던져서 앞이 나온 횟수"

* 이산확률변수(Discrete Random Variable): 취할 수 있는 값의 수가 유한한(finite & countably infinite) 확률 변수
* 연속확률변수(Continuous Random Variable):  취할 수 있는 값의 수가 무한한(infinite) 확률 변수

### 2.2. Probability Mass Function
**PMF 계산 방법**
- 1) 사건으로 인해 발생할 수 있는 모든 결과(outcomes)를 적는다. {X=x}
- 2) 각 결과(outcomes)에 확률을 부여한다 px(x)=

**The Bernoulli Random Variable(베르누이확률변수)**
- 1) 한 번의 시행에서 오직 두 종류의 상호배타적 결과만 가능
- 2) 각 확률 변수가 취할 확률은 시행횟수에 관계없이 일정하다
- e.g., "정치인 A를 지지한다 or 지지하지 않는다", "구매한다 or 안한다", "기계가 작동한다 or 안한다"

**The Binomial Random Variable(이항확룰변수)**
- 1회 시행에서의 확률 과정이 베르누이 과정일 때, n회 시행 중 특정 사건 발생 횟수로 정의하는 확률변수. 여러 베르누이 확률변수의 결합과 같은 것. 
> PMF = px(k) = P(X=k) nCk*p^k*(1-p)*(1-k) = (n!/(n-k)!k!)*p^k*(1-p)^(n-k)

**The Geometric Random Variable(기하확률변수)**
- 어떤 사건이 일어날 때까지의 횟수로 정의하는 확률변수
> PMF = px(k)= (1-p)^k

**The Possion Random Variable(포아송확률변수)**
- p는 매우 작고, n은 매우 큰 확률변수에 주로 사용
- e.g.,  확률변수 X = 책a에 나온 오타의 수, n= 책a의 전체 글자 수, p = 책a에서 오타가 나올 확률
- e.g., 확률변수 X = 하루동안 a지점에서 사고난 차량의 수, n = 하루동안 a지점을 지나간 차량의 수, p = 하루동안 a지점에서 사고가 날 확률

### 2.3. Function of Random Variables
- X가 PMF px라면, Y 또한 이산형일 것이고, PMF py는 X의 PMF로 계산할 수 있다
> Y = g(X) = aX+b
- to obtain py(y) for any y, we add the probability of all values of x such that g(x) = y 

### 2.4. Expectation, Mean, and Variance
- 확률변수 X의 PMF로 확률분포 구할 수 있음 --> 확률분포의 성격을 간단하게 보여줄 숫자 필요 = 기대값(평균), 분산 
- 기대값(expectation): Expected value of a random variable X, with PMF px. Center of gravity of the PMF
> E[X] = sum(x*px(x))
- 분산(variance): expected value of the random variable (X-E[X])^2
> var(X) = E[(X-E[X])^2] =sum(x-E[X])^2*px(x)
