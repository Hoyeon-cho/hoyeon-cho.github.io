---
title: "[역학] 라그랑주 운동 방정식: 가상일의 원리에서 출발하기"
date: 2026-11-28 15:10:00 +0900
categories: ["역학"]
tags: ["해석역학", "라그랑주 역학", "가상일의 원리", "달랑베르 원리", "로봇 동역학"]
description: "최소 작용의 원리 대신 가상일의 원리와 달랑베르 원리에서 출발해 라그랑주 운동 방정식을 유도한다."
---
👉 사전 지식: [가상일의 원리: 모터 토크 구하기](/posts/virtual-work-principle/)

라그랑주 운동 방정식은 보통 최소 작용의 원리에서 유도하는데, 적분식 하나를 던져놓고 "이게 최소가 된다"고 하니 잘 와닿지 않는다. 그래서 가상일의 원리에서 출발해 달랑베르 원리를 거쳐 라그랑주 방정식까지 가고, 평면 3자유도 로봇팔에 적용해 본다.

( 라그랑주가 처음 이 방정식을 얻은 것도 이쪽 길이었고, 작용을 적분하는 형태는 뒤에 해밀턴이 정리했다. 그 적분식은 다음 글에서 다룬다. )

---

## 0. 최종 형태

라그랑지안 $L$을 운동에너지 $T$와 퍼텐셜 에너지 $V$의 차로 정의한다.

$$
L = T - V
$$

라그랑주 운동 방정식은 다음과 같다.

$$
\frac{d}{dt}\left(\frac{\partial L}{\partial \dot q_j}\right) - \frac{\partial L}{\partial q_j} = Q_j^{(nc)}, \qquad j = 1, \dots, n
$$

$q_j$는 일반화 좌표다. 중력, 스프링 힘처럼 퍼텐셜로 쓸 수 있는 힘은 $V$에 들어간다. 외력, 모터 토크, 마찰처럼 에너지가 계 밖에서 들어오거나 밖으로 나가는 힘(역학적 에너지 $T + V$를 바꾸는 힘)은 일반화 힘 $Q_j^{(nc)}$로 오른쪽에 남는다.

---

## 1. 가상일의 원리 다시 보기

입자 $N$개에서 $i$번째 입자의 위치를 $\mathbf r_i$라 하고, 그 입자에 걸린 알짜힘 $\mathbf F_i$를 작용력의 합 $\mathbf F_i^{(a)}$와 구속력의 합 $\mathbf f_i$로 나눈다.

$$
\mathbf F_i = \mathbf F_i^{(a)} + \mathbf f_i
$$

시간을 멈춘 채 구속을 지키며 상상으로 아주 조금 움직여 본 변위가 가상 변위 $\delta\mathbf r_i$다($\delta t = 0$). 마찰 없는 면, 강체, 마찰 없는 핀 같은 이상적인 구속에서는 구속력이 하는 가상일의 합이 0이고, 평형이면 작용력만 남는다.

$$
\sum_i \mathbf f_i\cdot\delta\mathbf r_i = 0, \qquad \sum_i \mathbf F_i^{(a)}\cdot\delta\mathbf r_i = 0
$$

### 스프링은 작용력이다

입자끼리 스프링으로 이어져 있어도 구속은 아니다. 링크는 두 질점 사이의 거리를 강제하지만, 스프링은 위치를 강제하지 않고 거리에 따라 힘이 변할 뿐이다. 그래서 스프링 힘은 내력이지만 구속력이 아니라 작용력이다.

두 질점 $i$, $j$를 스프링 상수 $k$, 자연 길이 $\ell$인 스프링으로 잇고, 현재 길이를 $d$, $i$에서 $j$를 향하는 단위벡터를 $\hat{\mathbf u}$라 하자. 두 힘은 크기가 같고 방향이 반대다.

$$
\mathbf F_i = k(d - \ell)\,\hat{\mathbf u}, \qquad \mathbf F_j = -k(d - \ell)\,\hat{\mathbf u}
$$

거리를 강제하지 않으니 두 가상 변위의 $\hat{\mathbf u}$ 방향 성분이 달라도 되고, 그만큼 길이가 $\delta d$ 변한다. 그래서 가상일의 합이 0이 되지 않아 식에서 지울 수 없다.

$$
\mathbf F_i\cdot\delta\mathbf r_i + \mathbf F_j\cdot\delta\mathbf r_j = -k(d - \ell)\,\delta d
$$

![스프링으로 묶인 두 질점의 가상 변위](/assets/img/posts/lagrange-equation-virtual-work/image_03.png)
_Fig.1 스프링으로 묶인 두 질점의 가상 변위. 스프링 방향 성분의 크기가 달라도 되고, 그만큼 길이가 변한다_

( 스프링을 점점 단단하게 하면 늘어나는 길이는 0으로 가는데 힘은 유한하게 남아, 작용력이 구속력으로 바뀐다. 강체를 아주 단단한 탄성체의 극한으로 볼 수 있는 이유다. )

### 왜 시간을 멈추는가

가상 변위는 어떤 특정 순간의 배치에서 따져 보는 변위라 시간의 변위가 없다($\delta t = 0$). 구속이 고정되어 있으면 실제 변위도 가상 변위 중 하나라 둘을 구분할 필요가 없지만, 구속이 시간에 따라 움직이면 차이가 생긴다. 구속 조건을 $g(\mathbf r, t) = 0$이라 하면 구속력은 그 순간의 구속면에 수직($\nabla g$ 방향)이고, 가상 변위와 실제 변위는 각각 다음을 만족한다.

$$
\nabla g \cdot \delta\mathbf r = 0, \qquad \nabla g \cdot d\mathbf r + \frac{\partial g}{\partial t}\,dt = 0
$$

구속면이 움직이면 실제 변위에는 구속력 방향 성분이 생겨 구속력이 일을 한다. 움직이는 바닥이 그 위의 물체를 밀어 올리는 경우가 그렇다. 시간을 멈춘 가상 변위를 써야 구속면이 움직이든 말든 구속력의 가상일이 항상 0이다.

![가상 변위와 실제 변위](/assets/img/posts/lagrange-equation-virtual-work/image_04.png)
_Fig.2 구속력 f, 가상 변위 δr, 실제 변위 dr. 구속면이 움직이면 실제 변위에 구속력 방향 성분이 생긴다_

---

## 2. 달랑베르 원리

평형이 아니면 뉴턴 법칙 $\mathbf F_i^{(a)} + \mathbf f_i = m_i\ddot{\mathbf r}_i$가 성립한다. 우변을 넘겨 $-m_i\ddot{\mathbf r}_i$를 하나의 힘(관성력)처럼 보면 평형 문제와 모양이 같아지니, 똑같이 가상 변위를 내적해 더한다. 이상적인 구속이면 구속력 몫은 다시 사라진다.

$$
\sum_i \left(\mathbf F_i^{(a)} - m_i\ddot{\mathbf r}_i\right)\cdot\delta\mathbf r_i = 0
$$

이것이 달랑베르 원리다. 작용력이 가상 변위에 대해 하는 일이, 그 방향으로 질량을 가속시키는 데 드는 몫과 같다는 뜻이다. 다만 $\delta\mathbf r_i$들은 구속으로 서로 묶여 있어 괄호를 하나씩 0으로 놓을 수 없으니, 다음 장에서 서로 독립인 좌표로 바꾼다.

---

## 3. 일반화 좌표와 일반화 힘

### 일반화 좌표

입자 $N$개는 3차원에서 좌표 $3N$개를 가진다. 구속 조건 $g_a(\mathbf r_1, \dots, \mathbf r_N, t) = 0$이 $k$개 있으면 마음대로 정할 수 있는 좌표는 $n = 3N - k$개이고, 이를 일반화 좌표 $q_1, \dots, q_n$이라 한다.

$$
\mathbf r_i = \mathbf r_i(q_1, \dots, q_n, t)
$$

구속 조건은 이 식 안에 이미 들어가 있어서, $q_j$를 아무렇게나 골라도 저절로 지켜진다. ( 구속면이 움직이면 $\mathbf r_i$가 $t$에도 직접 의존한다. 여기서는 이처럼 위치와 시간의 등식으로 쓰이는 홀로노믹 구속만 다룬다. )

가상 변위는 시간을 멈춘 변위라 연쇄 법칙에서 $t$ 항이 빠진다.

$$
\delta\mathbf r_i = \sum_{j=1}^{n} \frac{\partial\mathbf r_i}{\partial q_j}\,\delta q_j
$$

$\delta\mathbf r_i$들은 서로 묶여 있었지만, $\delta q_j$들은 서로 독립이다.

### 그림으로 보면

모든 입자의 위치를 모으면 $3N$차원 공간의 점 하나가 되고, 구속 조건은 이 점이 갈 수 있는 곳을 $n$차원 면으로 좁힌다. 일반화 좌표는 이 면 위의 격자다. $q_j$ 하나만 바꾸면 점은 격자선을 따라 $\partial\mathbf r_i/\partial q_j$ 방향, 즉 구속면의 접선 방향으로 움직인다.

![구속면 위의 일반화 좌표](/assets/img/posts/lagrange-equation-virtual-work/image_05.png)
_Fig.3 구속면 위의 일반화 좌표 격자. 격자선 방향이 접선 벡터이고, 구속력은 면에 수직이다_

독립인 건 입자가 아니라 손잡이들이다. $q_j$ 하나를 돌리면 여러 입자가 함께 움직일 수 있지만, 어느 손잡이를 얼마나 돌리든 점은 구속면을 벗어나지 않는다. 자유도와 일반화 좌표의 수가 같은 것도 이 때문이다. 좌표를 $n$개보다 많이 잡으면 남는 것들이 구속식으로 묶이고, 적게 잡으면 배치를 다 정하지 못한다.

구속력은 면에 수직이라, 작용력을 격자선 방향으로 사영하면 구속력 몫은 0이 된다. ( [라그랑주 승수법](/posts/lagrange-multiplier/)에서 그라디언트를 구속면 방향 성분과 수직 성분으로 쪼갰던 것과 같은 그림이다. )

### 달랑베르 원리에 대입

작용력 항을 $\delta q_j$로 쓰면 괄호 안이 일반화 힘 $Q_j$다. $q_j$가 길이면 $Q_j$는 힘, 각도면 토크다.

$$
\sum_i \mathbf F_i^{(a)}\cdot\delta\mathbf r_i
= \sum_j \left(\sum_i \mathbf F_i^{(a)}\cdot\frac{\partial\mathbf r_i}{\partial q_j}\right)\delta q_j
= \sum_j Q_j\,\delta q_j
$$

관성 항도 같은 방법으로 바꾸면 달랑베르 원리는 다음과 같다.

$$
\sum_j \left(Q_j - \sum_i m_i\ddot{\mathbf r}_i\cdot\frac{\partial\mathbf r_i}{\partial q_j}\right)\delta q_j = 0
$$

$\delta q_j$들은 독립이니, 하나만 0이 아니고 나머지는 0인 가상 변위를 차례로 넣으면 괄호 하나하나가 0이다.

$$
\sum_i m_i\ddot{\mathbf r}_i\cdot\frac{\partial\mathbf r_i}{\partial q_j} = Q_j, \qquad j = 1, \dots, n
$$

구속력이 없는 운동 방정식 $n$개가 나왔다. 남은 일은 좌변을 일반화 좌표로 정리하는 것이다.

---

## 4. 관성 항을 운동에너지로

좌변을 운동에너지 $T = \sum_i \frac{1}{2}m_i\,\dot{\mathbf r}_i\cdot\dot{\mathbf r}_i$로 바꾼다. 속도는 다음과 같다.

$$
\dot{\mathbf r}_i = \sum_k \frac{\partial\mathbf r_i}{\partial q_k}\,\dot q_k + \frac{\partial\mathbf r_i}{\partial t}
$$

$\dot{\mathbf r}_i$는 $q$, $\dot q$, $t$의 함수이고, 여기서 $q$와 $\dot q$는 서로 다른 변수로 본다. 한 순간만 보면 위치와 속도는 서로 독립적으로 정하고 다룰 수 있기 때문이다(초기 조건으로 둘 다 주는 것과 같다). 그래서 $\partial/\partial\dot q_j$는 위치는 그대로 두고 속도만 바꿨을 때의 변화율이다.

### 항등식 두 개

속도 식에서 $\dot q_j$의 계수가 $\partial\mathbf r_i/\partial q_j$이고, 시간 미분과 $q_j$ 편미분은 순서를 바꿀 수 있다.

$$
\frac{\partial\dot{\mathbf r}_i}{\partial\dot q_j} = \frac{\partial\mathbf r_i}{\partial q_j}, \qquad
\frac{d}{dt}\left(\frac{\partial\mathbf r_i}{\partial q_j}\right) = \frac{\partial\dot{\mathbf r}_i}{\partial q_j}
$$

<details markdown="1">
<summary>둘째 식의 확인</summary>

둘째 식은 양변을 풀어 쓰면 편미분 순서만 다른 같은 식이다.

$$
\begin{aligned}
\frac{d}{dt}\left(\frac{\partial\mathbf r_i}{\partial q_j}\right) &= \sum_k \frac{\partial^2\mathbf r_i}{\partial q_k\,\partial q_j}\,\dot q_k + \frac{\partial^2\mathbf r_i}{\partial t\,\partial q_j} \\
\frac{\partial\dot{\mathbf r}_i}{\partial q_j} &= \sum_k \frac{\partial^2\mathbf r_i}{\partial q_j\,\partial q_k}\,\dot q_k + \frac{\partial^2\mathbf r_i}{\partial q_j\,\partial t}
\end{aligned}
$$

</details>

### 좌변 정리

가속도 항을 곱의 미분으로 뒤집어 속도만 남기고, 항등식 두 개를 넣는다.

$$
\begin{aligned}
m_i\ddot{\mathbf r}_i\cdot\frac{\partial\mathbf r_i}{\partial q_j}
&= \frac{d}{dt}\left(m_i\dot{\mathbf r}_i\cdot\frac{\partial\mathbf r_i}{\partial q_j}\right) - m_i\dot{\mathbf r}_i\cdot\frac{d}{dt}\left(\frac{\partial\mathbf r_i}{\partial q_j}\right) \\
&= \frac{d}{dt}\left(m_i\dot{\mathbf r}_i\cdot\frac{\partial\dot{\mathbf r}_i}{\partial\dot q_j}\right) - m_i\dot{\mathbf r}_i\cdot\frac{\partial\dot{\mathbf r}_i}{\partial q_j}
\end{aligned}
$$

두 항은 각각 $\frac{1}{2}m_i\dot{\mathbf r}_i\cdot\dot{\mathbf r}_i$를 $\dot q_j$, $q_j$로 편미분한 모양이니, 모든 입자에 대해 더하면 $T$가 나온다.

$$
\sum_i m_i\ddot{\mathbf r}_i\cdot\frac{\partial\mathbf r_i}{\partial q_j} = \frac{d}{dt}\left(\frac{\partial T}{\partial\dot q_j}\right) - \frac{\partial T}{\partial q_j}
$$

3장의 결과에 넣으면 라그랑주 방정식의 일반형이 된다.

$$
\frac{d}{dt}\left(\frac{\partial T}{\partial\dot q_j}\right) - \frac{\partial T}{\partial q_j} = Q_j
$$

입자마다 가속도를 구할 필요 없이 운동에너지 하나만 일반화 좌표로 써 두면 된다. 직교좌표 $x$ 하나면 $T = \frac{1}{2}m\dot x^2$이라 뉴턴 법칙 $\frac{d}{dt}(m\dot x) = Q_x$가 그대로 나온다.

$\partial T/\partial q_j$ 항은 좌표가 휘어 있을 때 생긴다. 평면 위 질점을 극좌표 $(r, \theta)$로 쓰면 다음과 같다.

$$
T = \frac{1}{2}m\left(\dot r^2 + r^2\dot\theta^2\right), \qquad \frac{\partial T}{\partial r} = m r\dot\theta^2
$$

$r$ 방향 식은 $m\ddot r - m r\dot\theta^2 = Q_r$이고, $m r\dot\theta^2$이 원심력 항이다. 좌표를 바꾸는 것만으로 이 항이 저절로 나온다.

---

## 5. 보존력과 $L = T - V$

작용력 $\mathbf F_i^{(a)}$는 중력, 스프링처럼 퍼텐셜 에너지 $V(\mathbf r_1, \dots, \mathbf r_N)$와 상호작용하는 보존력과, 모터나 마찰처럼 그렇지 않은 비보존력 $\mathbf F_i^{(nc)}$로 나눈다. $\nabla_i$는 $i$번째 입자의 좌표로 편미분한 그라디언트다.

$$
\mathbf F_i^{(a)} = -\nabla_i V + \mathbf F_i^{(nc)}
$$

### 보존력은 왜 $-\nabla V$인가

보존력은 두 지점 사이를 옮길 때 하는 일이 경로와 상관없는 힘이라, 위치마다 $V$를 정할 수 있다. 기울기 벡터가 나오는 이유는 $V$의 변화량 $dV = \nabla V\cdot d\mathbf r$을 보면 알 수 있다. 등퍼텐셜면을 따라 움직이면 $V$가 변하지 않으니, 그 방향으로 힘이 일을 하면 에너지가 맞지 않는다. 그러니 보존력은 등퍼텐셜면에 수직이고, 크기와 부호까지 맞추면 $-\nabla V$다.

![등퍼텐셜선과 보존력](/assets/img/posts/lagrange-equation-virtual-work/image_06.png)
_Fig.4 등퍼텐셜선과 보존력. 등퍼텐셜선을 따라 움직이면 V가 변하지 않고, 보존력은 등퍼텐셜선에 수직이다_

( 구속력과 같은 기하다. 구속력은 구속면에, 보존력은 등퍼텐셜면에 수직이다. )

외력인지 내력인지는 상관없다. 중력($V = \sum_i m_i g z_i$)은 외력, 스프링($V = \tfrac{1}{2}k(d - \ell)^2$)은 내력이지만 둘 다 보존력이고, 스프링의 $-\nabla_i V$, $-\nabla_j V$를 구하면 1장의 두 힘이 그대로 나온다.

### $L$로 묶기

나눈 작용력을 일반화 힘에 넣는다. 보존력 몫은 연쇄 법칙 그 자체다.

$$
Q_j = -\sum_i \nabla_i V\cdot\frac{\partial\mathbf r_i}{\partial q_j} + \sum_i \mathbf F_i^{(nc)}\cdot\frac{\partial\mathbf r_i}{\partial q_j} = -\frac{\partial V}{\partial q_j} + Q_j^{(nc)}
$$

4장의 결과에 넣는다.

$$
\frac{d}{dt}\left(\frac{\partial T}{\partial\dot q_j}\right) - \frac{\partial T}{\partial q_j} = -\frac{\partial V}{\partial q_j} + Q_j^{(nc)}
$$

$-\partial V/\partial q_j$를 왼쪽으로 넘기면 둘째 항과 합쳐진다.

$$
\frac{d}{dt}\left(\frac{\partial T}{\partial\dot q_j}\right) - \frac{\partial (T - V)}{\partial q_j} = Q_j^{(nc)}
$$

첫째 항은 아직 $T$만 들어 있다. 그런데 $V$는 입자의 위치 $\mathbf r_i(q, t)$로만 정해지니 $q$와 $t$의 함수이고, $\dot q$는 들어 있지 않다.

$$
\frac{\partial V}{\partial\dot q_j} = 0
\quad\Rightarrow\quad
\frac{\partial T}{\partial\dot q_j} = \frac{\partial T}{\partial\dot q_j} - \frac{\partial V}{\partial\dot q_j} = \frac{\partial (T - V)}{\partial\dot q_j}
$$

이것을 첫째 항에 넣으면 두 항이 같은 함수 $T - V$로 맞춰진다.

$$
\frac{d}{dt}\left(\frac{\partial (T - V)}{\partial\dot q_j}\right) - \frac{\partial (T - V)}{\partial q_j} = Q_j^{(nc)}
$$

$T - V$를 $L$로 쓰면 다음과 같다.

$$
L \equiv T - V, \qquad \frac{d}{dt}\left(\frac{\partial L}{\partial\dot q_j}\right) - \frac{\partial L}{\partial q_j} = Q_j^{(nc)}
$$

라그랑주 운동 방정식이다. 보존력은 $L$ 안으로 들어가고 비보존력만 오른쪽에 남는다. 비보존력이 없으면 우변은 0이다. $L$의 빼기 부호는 $-\nabla V$에서 따라 들어온 것이고, $L$은 에너지가 아니다(전체 에너지는 $T + V$).

---

## 6. 예제: 평면 3자유도 로봇팔

베이스가 고정된 평면 로봇팔에 링크가 세 개 있다. 링크 $k$의 길이는 $l_k$, 질량은 $m_k$, 무게중심은 관절에서 $l_{ck}$만큼 떨어져 있고, 무게중심에 대한 회전관성은 $I_k$다. 관절 $j$에는 모터 토크 $\tau_j$가, 끝단에는 외력 $\mathbf F = (F_x, F_y)$가 걸리고, 중력은 $-y$ 방향이다.

![평면 3자유도 로봇팔](/assets/img/posts/lagrange-equation-virtual-work/image_07.png)
_Fig.5 평면 3자유도 로봇팔. 관절 각은 앞 링크에 대한 상대각이다_

### 6.1 일반화 좌표

링크 하나는 평면 강체라 자유도가 3이고, 관절 세 개가 구속을 2개씩 만들어 자유도는 $9 - 6 = 3$이다. 일반화 좌표로는 모터가 달린 관절의 각도 $\theta_1, \theta_2, \theta_3$을 쓴다. $\theta_1$은 $x$축에서, 나머지는 앞 링크에 대해 잰다. 관절이 마찰 없는 핀이면 관절 반력은 구속력이라 식에 나오지 않는다.

$\theta_{12} = \theta_1 + \theta_2$, $\theta_{123} = \theta_1 + \theta_2 + \theta_3$로 줄여 쓰고, $c_1 = \cos\theta_1$, $s_{12} = \sin\theta_{12}$처럼 적는다. 무게중심과 끝단의 위치는 다음과 같다.

$$
\begin{aligned}
\mathbf p_{c1} &= l_{c1}(c_1,\ s_1) \\
\mathbf p_{c2} &= l_1(c_1,\ s_1) + l_{c2}(c_{12},\ s_{12}) \\
\mathbf p_{c3} &= l_1(c_1,\ s_1) + l_2(c_{12},\ s_{12}) + l_{c3}(c_{123},\ s_{123}) \\
\mathbf p_E &= l_1(c_1,\ s_1) + l_2(c_{12},\ s_{12}) + l_3(c_{123},\ s_{123})
\end{aligned}
$$

### 6.2 운동에너지 $T$

강체 링크의 운동에너지는 무게중심의 병진 에너지와 무게중심에 대한 회전 에너지의 합이다. 링크 $k$의 각속도는 $\omega_k = \dot\theta_1 + \dots + \dot\theta_k$다.

$$
T = \sum_k \left(\frac{1}{2}m_k\,\dot{\mathbf p}_{ck}\cdot\dot{\mathbf p}_{ck} + \frac{1}{2}I_k\,\omega_k^2\right)
$$

$\dot{\mathbf p}_{ck} = J_{ck}\dot{\boldsymbol\theta}$($J_{ck} = \partial\mathbf p_{ck}/\partial\boldsymbol\theta$), $\omega_k = J_{\omega k}\dot{\boldsymbol\theta}$이고 $J_{\omega 1} = [1\ 0\ 0]$, $J_{\omega 2} = [1\ 1\ 0]$, $J_{\omega 3} = [1\ 1\ 1]$이다. 넣으면 $T$는 관절 속도의 이차형식이 된다.

$$
T = \frac{1}{2}\,\dot{\boldsymbol\theta}^{\mathsf T} M(\boldsymbol\theta)\,\dot{\boldsymbol\theta}, \qquad M = \sum_k \left(m_k J_{ck}^{\mathsf T} J_{ck} + I_k J_{\omega k}^{\mathsf T} J_{\omega k}\right)
$$

$M$은 대칭이고 성분은 다음과 같다. ($c_{23} = \cos(\theta_2 + \theta_3)$)

$$
\begin{aligned}
M_{11} &= I_1 + I_2 + I_3 + m_1 l_{c1}^2 + m_2\left(l_1^2 + l_{c2}^2 + 2 l_1 l_{c2} c_2\right) \\
&\quad + m_3\left(l_1^2 + l_2^2 + l_{c3}^2 + 2 l_1 l_2 c_2 + 2 l_1 l_{c3} c_{23} + 2 l_2 l_{c3} c_3\right) \\
M_{12} &= I_2 + I_3 + m_2\left(l_{c2}^2 + l_1 l_{c2} c_2\right) + m_3\left(l_2^2 + l_{c3}^2 + l_1 l_2 c_2 + l_1 l_{c3} c_{23} + 2 l_2 l_{c3} c_3\right) \\
M_{13} &= I_3 + m_3\left(l_{c3}^2 + l_1 l_{c3} c_{23} + l_2 l_{c3} c_3\right) \\
M_{22} &= I_2 + I_3 + m_2 l_{c2}^2 + m_3\left(l_2^2 + l_{c3}^2 + 2 l_2 l_{c3} c_3\right) \\
M_{23} &= I_3 + m_3\left(l_{c3}^2 + l_2 l_{c3} c_3\right) \\
M_{33} &= I_3 + m_3 l_{c3}^2
\end{aligned}
$$

### 6.3 위치 에너지 $V$

중력은 보존력이니 전체 위치 에너지로 쓴다.

$$
V = g\left(m_1 y_{c1} + m_2 y_{c2} + m_3 y_{c3}\right) = g\left[m_1 l_{c1} s_1 + m_2\left(l_1 s_1 + l_{c2} s_{12}\right) + m_3\left(l_1 s_1 + l_2 s_{12} + l_{c3} s_{123}\right)\right]
$$

각 관절 각으로 미분한 것을 $G_j = \partial V/\partial\theta_j$라 하면 다음과 같다.

$$
\begin{aligned}
G_1 &= g\left[(m_1 l_{c1} + m_2 l_1 + m_3 l_1)\,c_1 + (m_2 l_{c2} + m_3 l_2)\,c_{12} + m_3 l_{c3}\,c_{123}\right] \\
G_2 &= g\left[(m_2 l_{c2} + m_3 l_2)\,c_{12} + m_3 l_{c3}\,c_{123}\right] \\
G_3 &= g\,m_3 l_{c3}\,c_{123}
\end{aligned}
$$

### 6.4 비보존력: 모터 토크와 끝단 외력

모터 토크는 관절 $j$에서 링크 $j$를 $\tau_j$로, 반작용으로 링크 $j-1$을 $-\tau_j$로 돌린다. 링크 $k$의 절대 회전각을 $\phi_k = \theta_1 + \dots + \theta_k$라 하면 가상일은 다음과 같다.

$$
\tau_j\,\delta\phi_j - \tau_j\,\delta\phi_{j-1} = \tau_j\,\delta\theta_j
$$

모터가 달린 관절의 각도를 좌표로 잡았으니 모터 토크가 곧 일반화 힘이다.

끝단 외력의 가상일은 $\mathbf F\cdot\delta\mathbf p_E = \mathbf F\cdot J_E\,\delta\boldsymbol\theta$이니, 일반화 힘은 $J_E^{\mathsf T}\mathbf F$다.

$$
J_E = \frac{\partial\mathbf p_E}{\partial\boldsymbol\theta} = \begin{bmatrix}
-l_1 s_1 - l_2 s_{12} - l_3 s_{123} & -l_2 s_{12} - l_3 s_{123} & -l_3 s_{123} \\
l_1 c_1 + l_2 c_{12} + l_3 c_{123} & l_2 c_{12} + l_3 c_{123} & l_3 c_{123}
\end{bmatrix}
$$

$J_E^{\mathsf T}\mathbf F$의 $j$번째 성분은 외력이 관절 $j$ 둘레에 만드는 모멘트다. 관절 3의 위치를 $\mathbf o_3$, 평면 외적을 $\mathbf a\times\mathbf b = a_x b_y - a_y b_x$로 쓰면 다음과 같다.

$$
\left(J_E^{\mathsf T}\mathbf F\right)_3 = -F_x\,l_3 s_{123} + F_y\,l_3 c_{123} = (\mathbf p_E - \mathbf o_3)\times\mathbf F
$$

두 비보존력을 합치면 우변이 된다.

$$
\mathbf Q^{(nc)} = \boldsymbol\tau + J_E^{\mathsf T}\mathbf F
$$

### 6.5 라그랑주 방정식에 넣기

$L = T - V$에서 $V$에는 $\dot{\boldsymbol\theta}$가 없으니, 속도로 미분하면 $T$만 남는다.

$$
\frac{\partial L}{\partial\dot{\boldsymbol\theta}} = M\dot{\boldsymbol\theta}
\quad\Rightarrow\quad
\frac{d}{dt}\left(\frac{\partial L}{\partial\dot{\boldsymbol\theta}}\right) = M\ddot{\boldsymbol\theta} + \dot M\dot{\boldsymbol\theta}
$$

각도로 미분하면 $M$이 각도에 따라 변하는 몫과 $V$의 몫이 나온다.

$$
\frac{\partial L}{\partial\theta_i} = \frac{1}{2}\,\dot{\boldsymbol\theta}^{\mathsf T}\frac{\partial M}{\partial\theta_i}\dot{\boldsymbol\theta} - G_i
$$

라그랑주 방정식에 넣는다. $\dot M_{ij} = \sum_k (\partial M_{ij}/\partial\theta_k)\,\dot\theta_k$이니, 속도의 이차 항을 $c_i$로 모으면 다음과 같다.

$$
\left(M\ddot{\boldsymbol\theta}\right)_i + \underbrace{\sum_{j,k}\left(\frac{\partial M_{ij}}{\partial\theta_k} - \frac{1}{2}\frac{\partial M_{jk}}{\partial\theta_i}\right)\dot\theta_j\,\dot\theta_k}_{c_i} + G_i = \tau_i + \left(J_E^{\mathsf T}\mathbf F\right)_i
$$

세 식을 모으면 로봇 동역학의 표준형이다. $\mathbf c$는 원심력과 코리올리 항, $\mathbf G$는 중력 항이다.

$$
M(\boldsymbol\theta)\,\ddot{\boldsymbol\theta} + \mathbf c(\boldsymbol\theta, \dot{\boldsymbol\theta}) + \mathbf G(\boldsymbol\theta) = \boldsymbol\tau + J_E^{\mathsf T}\mathbf F
$$

세 번째 관절의 식을 끝까지 쓰면 다음과 같다. 안쪽 관절이 돌 때 바깥 링크가 원심력으로 밀려나는 효과가 속도 항으로 들어온다.

$$
\begin{aligned}
&M_{13}\ddot\theta_1 + M_{23}\ddot\theta_2 + M_{33}\ddot\theta_3 + m_3 l_{c3}\left[l_1 s_{23}\,\dot\theta_1^2 + l_2 s_3\,(\dot\theta_1 + \dot\theta_2)^2\right] \\
&\quad + g\,m_3 l_{c3} c_{123} = \tau_3 + l_3\left(F_y c_{123} - F_x s_{123}\right)
\end{aligned}
$$

### 6.6 멈춰 있을 때

$\dot{\boldsymbol\theta} = \ddot{\boldsymbol\theta} = 0$이면 $M$과 $\mathbf c$의 항이 사라진다.

$$
\boldsymbol\tau = \mathbf G(\boldsymbol\theta) - J_E^{\mathsf T}\mathbf F = \frac{\partial V}{\partial\boldsymbol\theta} - J_E^{\mathsf T}\mathbf F
$$

외력이 없으면 $\tau_j = \partial V/\partial\theta_j$로, [이전 글](/posts/virtual-work-principle/)에서 모터마다 하나씩 돌려 위치 에너지 변화로 구한 토크와 같은 식이다. 회전관성 $I_k$는 빠지고 질량은 $V$로만 들어간다.

---

## 7. 정리

가상 변위는 시간을 멈추고 구속을 지키면서 상상으로 움직여 본 변위이고, 이상적인 구속에서는 구속력이 이 변위에 대해 일을 하지 않는다. 뉴턴 법칙의 $m\ddot{\mathbf r}$을 힘 쪽으로 넘기면 운동하는 계도 같은 방법으로 다룰 수 있다(달랑베르 원리).

서로 독립인 일반화 좌표로 바꾸면 계수를 하나씩 0으로 놓을 수 있고, 관성 항은 운동에너지의 미분이 된다. 힘이 퍼텐셜에서 나오면 $T$와 $V$가 $L = T - V$로 묶여 라그랑주 운동 방정식이 된다. 로봇팔 예제처럼 관절 반력은 한 번도 구하지 않는다.

최소 작용의 원리가 이 결과를 시간에 대해 적분한 것이라는 점은 다음 글에서 다룬다.

👉 다음 글: [최소 작용의 원리: 달랑베르 원리를 시간으로 적분하기](/posts/least-action-principle/)
