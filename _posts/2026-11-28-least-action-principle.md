---
title: "[역학] 최소 작용의 원리: 달랑베르 원리를 시간으로 적분하기"
date: 2026-11-28 15:20:00 +0900
categories: ["역학"]
tags: ["해석역학", "라그랑주 역학", "최소 작용의 원리", "해밀턴의 원리", "달랑베르 원리"]
description: "달랑베르 원리를 시간에 대해 적분하면 최소 작용의 원리가 되고, 거꾸로 작용의 정류 조건에서 라그랑주 운동 방정식이 나온다는 것을 보인다."
---
👉 사전 지식: [라그랑주 운동 방정식: 가상일의 원리에서 출발하기](/posts/lagrange-equation-virtual-work/)

라그랑주 운동 방정식은 보통 최소 작용의 원리에서 유도한다. 작용이라는 적분값이 실제 경로에서 정류값을 갖는다는 원리인데, 처음 보면 왜 그런지 와닿지 않는다.

앞 글에서는 이 원리 없이 달랑베르 원리에서 라그랑주 운동 방정식을 유도했다. 같은 달랑베르 원리를 시간에 대해 적분하면 최소 작용의 원리가 그대로 나온다.

---

## 0. 최종 형태

$$
S = \int_{t_1}^{t_2} L(q, \dot q, t)\,dt, \qquad \delta S = 0
$$

$L = T - V$는 라그랑지안이고, $S$를 작용이라 한다. 양 끝을 고정한 경로들 가운데 실제 경로는 작용이 최소가 되는 경로다. 정확히는 최소가 아니어도 정류값($\delta S = 0$)이면 되는데, 시간 간격이 충분히 짧으면 정류값이 곧 최솟값이라 "최소 작용"이라 부른다. 이 조건은 라그랑주 운동 방정식과 같은 내용이다.

---

## 1. 작용과 비교 경로

$S$는 경로 $q(t)$ 전체에 대해 정해지는 값이다. 실제 경로 $q(t)$와, 양 끝을 고정한 채 그 옆을 지나는 경로 $q(t) + \delta q(t)$를 비교한다.

$$
\delta q(t_1) = \delta q(t_2) = 0
$$

각 시각의 $\delta q(t)$는 그 순간 시간을 멈추고 잡은 변위, 즉 앞 글의 가상 변위다. 비교 경로는 매 순간 가상 변위만큼 비켜 간 경로다.

![실제 경로와 비교 경로](/assets/img/posts/least-action-principle/image_01.png)
_Fig.1 실제 경로와 비교 경로. 같은 시각끼리 비교하므로 δq는 시간 방향으로 기울지 않고, 양 끝에서는 0이다_

---

## 2. 달랑베르 원리를 시간으로 적분하면

앞 글의 달랑베르 원리는 매 순간 성립한다. 보존력만 있다고 하고 $t_1$부터 $t_2$까지 적분한다.

$$
\int_{t_1}^{t_2} \sum_i \left(\mathbf F_i - m_i\ddot{\mathbf r}_i\right)\cdot\delta\mathbf r_i\,dt = 0
$$

### 힘 항

앞 글 5장처럼 퍼텐셜의 변화가 된다.

$$
\sum_i \mathbf F_i\cdot\delta\mathbf r_i = -\sum_i \nabla_i V\cdot\delta\mathbf r_i = -\delta V
$$

### 관성 항

앞 글 4장처럼 곱의 미분을 뒤집는다. $\delta\mathbf r_i(t)$는 같은 시각에서 두 경로의 차이라서, 시간으로 미분하면 속도의 차이 $\delta\dot{\mathbf r}_i$가 된다.

$$
m_i\ddot{\mathbf r}_i\cdot\delta\mathbf r_i = \frac{d}{dt}\left(m_i\dot{\mathbf r}_i\cdot\delta\mathbf r_i\right) - \delta\left(\frac{1}{2}m_i\dot{\mathbf r}_i\cdot\dot{\mathbf r}_i\right)
$$

적분하면 첫째 항은 양 끝 값만 남는데, 양 끝에서 $\delta\mathbf r_i = 0$이니 사라진다.

$$
\int_{t_1}^{t_2} \sum_i m_i\ddot{\mathbf r}_i\cdot\delta\mathbf r_i\,dt = \Big[\sum_i m_i\dot{\mathbf r}_i\cdot\delta\mathbf r_i\Big]_{t_1}^{t_2} - \int_{t_1}^{t_2} \delta T\,dt = -\int_{t_1}^{t_2} \delta T\,dt
$$

### 합치기

$$
\int_{t_1}^{t_2} \left(\delta T - \delta V\right) dt = \delta\int_{t_1}^{t_2} L\,dt = \delta S = 0
$$

달랑베르 원리를 시간에 대해 적분한 것이 곧 최소 작용의 원리다.

---

## 3. 거꾸로: $\delta S = 0$에서 라그랑주 방정식

$L$을 일반화 좌표로 쓰고 $S$의 변화를 계산한 뒤, 둘째 항을 부분적분한다. 양 끝 항은 $\delta q_j = 0$이라 사라진다.

$$
\delta S = \int_{t_1}^{t_2} \sum_j \left(\frac{\partial L}{\partial q_j}\,\delta q_j + \frac{\partial L}{\partial\dot q_j}\,\delta\dot q_j\right) dt
= \int_{t_1}^{t_2} \sum_j \left(\frac{\partial L}{\partial q_j} - \frac{d}{dt}\frac{\partial L}{\partial\dot q_j}\right)\delta q_j\,dt
$$

$\delta q_j(t)$는 서로 독립이고 시간에 따라서도 아무 모양이나 될 수 있다. 어떤 순간 근처에서만 0이 아닌 $\delta q_j$를 넣으면 그 순간의 괄호가 0이어야 하니, 모든 순간에 괄호가 0이다.

$$
\frac{d}{dt}\left(\frac{\partial L}{\partial\dot q_j}\right) - \frac{\partial L}{\partial q_j} = 0
$$

---

## 4. 정리

$$
\text{달랑베르 원리} \;\Longleftrightarrow\; \text{라그랑주 방정식} \;\Longleftrightarrow\; \delta S = 0
$$

달랑베르 원리는 매 순간의 가상일에 대한 식이고, 최소 작용의 원리는 그걸 시간 전체에 걸쳐 한 번에 쓴 식이다.

( 최솟값이 아닌 예도 있다. 용수철에 달린 질점을 반주기보다 긴 시간 동안 보면, 실제 경로의 작용은 최솟값이 아니라 안장점이 된다. 그래도 $\delta S = 0$은 그대로 성립한다. )

( 퍼텐셜이 없는 힘이 섞이면 $\delta S + \int \sum_j Q_j^{(nc)}\,\delta q_j\,dt = 0$으로 쓴다. $S$ 하나로 깔끔하게 묶이지 않아서, 로봇 동역학 같은 실전에서는 미분 형태인 라그랑주 방정식을 더 많이 쓴다. )
