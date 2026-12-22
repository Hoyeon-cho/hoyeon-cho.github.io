---
title: "벨만 방정식의 역행렬과 부등호 보존"
date: 2026-12-21 20:00:00 +0900
categories: ["수학 및 알고리즘"]
tags: ["강화학습", "벨만 방정식", "노이만 급수"]
description: "벨만 방정식을 행렬로 풀 때 나오는 역행렬을 급수로 전개하고, 이 역행렬이 부등호를 보존함을 보인다."
---
👉 쓰이는 곳: [CQL](/posts/cql/) 글의 Theorem 3.1, 3.2, 3.6 증명

## 1. 정의

상태가 $|\mathcal{S}|$개, 행동이 $|\mathcal{A}|$개인 표 형태를 생각하고, 칸 $(s, a)$의 수를 $n = |\mathcal{S}||\mathcal{A}|$라 한다. Q는 $|\mathcal{S}| \times |\mathcal{A}|$ 표로 볼 수도 있지만, 행렬 곱을 하려고 같은 숫자를 칸 순서 $(s_1, a_1), (s_1, a_2), \dots, (s_2, a_1), \dots$대로 한 줄로 펼친 $n \times 1$ 벡터로 쓴다. 부등호 $x \le y$는 모든 칸에서 성립한다는 뜻이다.

기호와 크기는 다음과 같다.

- $Q,\ r,\ x,\ y$: $n \times 1$. 칸 $(s, a)$마다 값 하나($r$은 보상).
- $V$: $|\mathcal{S}| \times 1$. 상태마다 값 하나.
- $T$: $n \times |\mathcal{S}|$. 행 $(s, a)$, 열 $s'$, 성분 $T(s'|s,a)$. 행 하나 $T(\cdot|s,a)$는 다음 상태의 확률분포다.
- $\Pi$: $|\mathcal{S}| \times n$. 상태마다 정책 열벡터 $\pi_{s} = \pi(\cdot|s)$($|\mathcal{A}| \times 1$)의 전치를 블록 대각으로 놓은 행렬이다: $\Pi = \operatorname{blockdiag}(\pi_{s_1}^\top, \dots, \pi_{s_{|\mathcal{S}|}}^\top)$ ( $\top$는 전치, $\operatorname{blockdiag}$는 괄호 안의 블록을 대각선에 차례로 놓고 나머지를 0으로 채운 행렬이다. )
- $\mathbf{1}_m$: 성분이 모두 1인 $m \times 1$ 벡터.

**1단계: 행동 평균.** $\Pi$를 곱하면 상태마다 정책으로 평균한 값이 나온다. $x = Q$면 상태 가치 $V = \Pi Q$다.

$$
\underbrace{\Pi}_{|\mathcal{S}| \times n}\, \underbrace{x}_{n \times 1} = \underbrace{\Pi x}_{|\mathcal{S}| \times 1}, \qquad (\Pi x)(s') = \sum_{a'} \pi(a'|s')\, x(s', a')
$$

**2단계: 다음 상태 평균.** 여기에 $T$를 곱하면 칸 $(s, a)$에서 다음 상태로 가는 확률로 평균한 값이 나온다.

$$
\underbrace{T}_{n \times |\mathcal{S}|}\, \underbrace{\Pi x}_{|\mathcal{S}| \times 1} = \underbrace{P^\pi x}_{n \times 1}, \qquad (P^\pi x)(s, a) = \sum_{s'} T(s'|s,a) \sum_{a'} \pi(a'|s')\, x(s', a')
$$

따라서 한 스텝 뒤의 값을 정책대로 평균하는 행렬은 다음과 같다.

$$
\underbrace{P^\pi}_{n \times n} = \underbrace{T}_{n \times |\mathcal{S}|}\, \underbrace{\Pi}_{|\mathcal{S}| \times n}, \qquad P^\pi_{(s,a),\,(s',a')} = T(s'|s,a)\,\pi(a'|s')
$$

**3단계: 행 합.** $\pi_{s'}$의 합이 1이라 $\Pi \mathbf{1}_n = \mathbf{1}_{|\mathcal{S}|}$이고, $T(\cdot|s,a)$의 합이 1이라 $T \mathbf{1}_{|\mathcal{S}|} = \mathbf{1}_n$이다.

$$
\underbrace{P^\pi}_{n \times n}\, \underbrace{\mathbf{1}_n}_{n \times 1} = T\, \underbrace{(\Pi \mathbf{1}_n)}_{\mathbf{1}_{|\mathcal{S}|}} = \underbrace{\mathbf{1}_n}_{n \times 1}
$$

이 식이 말하는 바는 다음과 같다: $P^\pi$는 성분이 모두 0 이상이고 각 행의 합이 1이다. 즉 행 $(s, a)$ 하나는 지금 칸에서 출발해 다음에 어느 칸 $(s', a')$에 있을지의 확률분포다.

할인율이 $0 \le \gamma < 1$이면 다음이 성립한다. $I$는 $n \times n$ 단위행렬, $(\cdot)^{-1}$은 역행렬이다.

$$
(I - \gamma P^\pi)^{-1} = \sum_{t=0}^{\infty} (\gamma P^\pi)^t, \qquad x \le y \;\Rightarrow\; (I - \gamma P^\pi)^{-1} x \le (I - \gamma P^\pi)^{-1} y
$$

## 2. 벨만 방정식과의 관계

참 Q값은 벨만 방정식을 만족한다.

$$
\begin{aligned}
Q^\pi &= r + \gamma P^\pi Q^\pi \\
(I - \gamma P^\pi)\, Q^\pi &= r \\
Q^\pi &= (I - \gamma P^\pi)^{-1} r
\end{aligned}
$$

즉 $(I - \gamma P^\pi)^{-1}$는 보상을 Q값으로 바꾸는 행렬이다.

## 3. 증명

### 3.1 급수 전개

<details markdown="1">
<summary>급수 전개의 증명</summary>

급수에 $(I - \gamma P^\pi)$를 곱하면 첫 항만 남는다.

$$
(I - \gamma P^\pi) \sum_{t=0}^{\infty} (\gamma P^\pi)^t = \sum_{t=0}^{\infty} (\gamma P^\pi)^t - \sum_{t=1}^{\infty} (\gamma P^\pi)^t = I
$$

( $(P^\pi)^t$도 행 합이 1이라 $(\gamma P^\pi)^t$의 성분은 $\gamma^t$ 이하다. 그래서 $\gamma < 1$이면 급수가 수렴한다. )

</details>

$(P^\pi)^t x$는 $t$스텝 뒤의 $x$를 정책대로 평균한 값이다. 따라서 역행렬은 매 스텝 받는 양을 정책을 따라가며 할인해 누적한다. 아래 식에서 세로줄 뒤는 조건으로, 시작 칸이 $(s, a)$이고 그 뒤의 행동은 $\pi$를 따른다는 뜻이다.

$$
\left[(I - \gamma P^\pi)^{-1} x\right](s, a) = \mathbb{E}_\pi\left[\sum_{t=0}^{\infty} \gamma^t x(s_t, a_t) \,\middle|\, s_0 = s,\ a_0 = a\right]
$$

### 3.2 부등호 보존

<details markdown="1">
<summary>부등호 보존의 증명</summary>

급수의 각 항은 성분이 0 이상인 행렬의 곱이니, $(I - \gamma P^\pi)^{-1}$의 성분도 모두 0 이상이다. 이런 행렬에 0 이상인 벡터 $y - x$를 곱하면 결과도 0 이상이다.

$$
(I - \gamma P^\pi)^{-1} y - (I - \gamma P^\pi)^{-1} x = (I - \gamma P^\pi)^{-1}(y - x) \ge 0
$$

</details>

이 말인 즉슨, 매 스텝 받는 양이 모든 칸에서 작으면 할인 누적한 값도 모든 칸에서 작다.

## 4. 어디에 쓰이는가

벨만 방정식의 보상 자리에서 벌점을 빼거나 오차를 더한 부등식이 있을 때, 양변에 $(I - \gamma P^\pi)^{-1}$를 곱하면 Q값의 상한이나 하한이 된다. CQL에서는 $(I - \gamma P^\pi)\hat{Q}^\pi \le r - \alpha\mu/\hat{\pi}_\beta + \varepsilon$에 곱해, 학습된 Q가 참값 아래에 있음을 보인다.

상태 가치 $V = \Pi Q$로 옮길 때는 $\Pi(I - \gamma T\Pi) = (I - \gamma \Pi T)\Pi$에서 나오는 다음 식을 쓴다.

$$
\underbrace{\Pi}_{|\mathcal{S}| \times n}\, \underbrace{(I_n - \gamma P^\pi)^{-1}}_{n \times n} = \underbrace{(I_{|\mathcal{S}|} - \gamma \Pi T)^{-1}}_{|\mathcal{S}| \times |\mathcal{S}|}\, \underbrace{\Pi}_{|\mathcal{S}| \times n}
$$

( $I_n$, $I_{|\mathcal{S}|}$는 각각 $n \times n$, $|\mathcal{S}| \times |\mathcal{S}|$ 단위행렬이다. ) $\Pi T$는 상태에서 다음 상태로 가는 $|\mathcal{S}| \times |\mathcal{S}|$ 전이 행렬이고, 성분은 $\sum_a \pi(a|s)\,T(s'|s,a)$다. CQL의 Theorem 3.2가 상태 가치의 식을 이 행렬로 쓰는 이유다. ( CQL 글에서는 $P^\pi_S$로 쓴다. )
