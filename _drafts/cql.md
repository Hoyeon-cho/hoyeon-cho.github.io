---
title: "CQL: Conservative Q-Learning (오프라인 강화학습)"
date: 2026-11-12 12:00:00 +0900
categories: ["강화학습"]
tags: ["강화학습", "오프라인RL", "CQL", "머신러닝"]
description: "오프라인 강화학습에서 Q값 과대평가를 막는 CQL(Conservative Q-Learning)을 정리한다."
math: true
---
## 0. 알고리즘 전체 진행 순서

CQL(Conservative Q-Learning)을 SAC 위에 얹은 형태(CQL-SAC)의 학습 과정은 다음과 같다. 각 식이 왜 이런 모양인지는 1장부터 다룬다.

1. 초기 설정
   - Critic Q-신경망 두 개 $Q_{\theta_1}, Q_{\theta_2}$와 타깃 신경망 $\bar{\theta}_1 \leftarrow \theta_1, \; \bar{\theta}_2 \leftarrow \theta_2$
   - Actor 정책 신경망 $\pi_\phi$
   - 이미 수집해 둔 고정 데이터셋 $\mathcal{D}$ (환경과 추가로 상호작용하지 않는다)
   - 보수성 가중치 $\alpha > 0$

2. 학습 루프 (매 스텝)

   - 1단계, 미니배치 샘플링: $\mathcal{D}$에서 전이 $(s, a, r, s')$를 $B$개 뽑는다.

   - 2단계, Critic 손실 계산: 벨만 오차에 보수 항을 더한다. 보수 항은 모든 행동의 Q값(log-sum-exp)은 낮추고, 데이터셋에 있는 행동의 Q값은 높인다.
     $$
\begin{aligned}
J_Q(\theta_i) = {}&\frac{1}{2}\mathbb{E}_{(s,a,r,s') \sim \mathcal{D}}\left[\left(Q_{\theta_i}(s, a) - y\right)^2\right] \\
&+ \alpha \mathbb{E}_{s \sim \mathcal{D}}\left[\log \sum_a \exp(Q_{\theta_i}(s, a)) - \mathbb{E}_{a \sim \mathcal{D}}[Q_{\theta_i}(s, a)]\right]
\end{aligned}
$$
     타깃은 $y = r + \gamma \min_{j=1,2} Q_{\bar{\theta}_j}(s', a') - \alpha_{\text{sac}} \log \pi_\phi(a' \mid s')$이고, $a' \sim \pi_\phi(\cdot \mid s')$다.

   - 3단계, Critic 업데이트: Adam으로 $\theta_1, \theta_2$를 각각 갱신한다.

   - 4단계, Actor 업데이트: 보수적으로 학습된 Q값을 최대화하도록 $\phi$를 갱신한다.
     $$
J_\pi(\phi) = \mathbb{E}_{s \sim \mathcal{D}, a \sim \pi_\phi}\left[\alpha_{\text{sac}} \log \pi_\phi(a \mid s) - \min_{i=1,2} Q_{\theta_i}(s, a)\right]
$$

   - 5단계, 타깃 신경망 소프트 업데이트: 지수이동평균으로 천천히 따라가게 한다.
     $$
\bar{\theta}_i \leftarrow \tau \theta_i + (1 - \tau) \bar{\theta}_i \quad (i = 1, 2)
$$

---

## 1. 왜 오프라인 강화학습인가

PPO나 SAC은 에이전트가 환경과 직접 상호작용하며 시행착오를 겪을 수 있다는 전제 위에 있다. 현실에서는 이런 시행착오가 어려운 경우가 많다.

- 자율주행차가 보상을 찾으려고 신호를 위반해 볼 수는 없다.
- 치료 정책을 찾으려고 환자에게 임의의 약물을 투여해 볼 수는 없다.
- 비싼 산업용 로봇 팔을 파라미터 탐색 중에 바닥에 부딪히게 할 수는 없다.

그래서 사람이 조작했거나 기존 제어기로 미리 모아 둔 고정 데이터셋 $\mathcal{D}$만으로 정책을 학습하는 오프라인 강화학습(offline RL)이 필요하다.

---

## 2. 기존 Q-러닝의 문제: 분포 변화와 외삽 오차

SAC이나 DQN 같은 off-policy 알고리즘은 리플레이 버퍼를 쓰니, 고정 데이터셋을 버퍼에 넣고 학습하면 될 것처럼 보인다. 하지만 실제로 돌려 보면 성능이 크게 무너진다. 데이터가 편향된 것만이 원인이 아니라, 편향된 데이터와 $\max$ 연산, 그리고 현실의 피드백이 없다는 점이 함께 작용한 결과다.

### 2.1 지도학습과의 차이: 외삽 오차

사람의 행동을 그대로 따라 하는 행동 복제(behavioral cloning)라면 데이터가 편향되어 있어도 문제가 크지 않다. 데이터에 있는 행동만 따라 하면 되기 때문이다.

강화학습은 데이터셋보다 나은 정책을 찾으려 하므로, 데이터셋에 없는 행동(OOD 행동, out-of-distribution)의 가치도 평가하게 된다. 신경망은 본 적 없는 입력에서도 어떤 값이든 출력하고, 그 값이 실제 가치보다 크게 나올 수 있다. 이를 외삽 오차(extrapolation error)라 한다.

### 2.2 오차의 비대칭성

외삽 오차는 방향에 따라 결과가 다르다.

- OOD 행동을 과소평가하면 $\max$ 연산이 그 행동을 고르지 않는다. 에이전트는 데이터셋에 있는 행동을 고르므로 큰 문제가 생기지 않는다.
- OOD 행동을 과대평가하면 $\max$ 연산이 그 행동을 골라 벨만 타깃에 쓴다. 후보가 많을수록 하나쯤은 우연히 크게 나오기 쉽다.

### 2.3 과대평가를 피하기 어려운 이유

$\max$는 볼록 함수라, 잡음이 섞인 추정치에 $\max$를 취하면 옌센 부등식에 의해 평균적으로 위로 치우친다.

$$
\mathbb{E}\left[\max_a \hat{Q}(s, a)\right] \ge \max_a \mathbb{E}\left[\hat{Q}(s, a)\right]
$$

추정 오차의 평균이 0이어도, 여러 행동 가운데 최댓값을 고르는 순간 양의 방향으로 크게 튄 오차가 선택된다. 후보 행동이 많을수록, 특히 연속 행동 공간에서는 이 경향이 더 커진다.

온라인 RL에서는 과대평가된 행동을 실제로 해 보고 낮은 보상을 받으며 바로잡을 수 있다. 오프라인 RL에는 이런 피드백이 없어서, 과대평가가 벨만 업데이트를 따라 누적되며 정책을 잘못된 방향으로 끌고 간다.

( BCQ, BEAR 같은 이전 연구는 정책이 데이터 분포를 벗어나지 못하게 정책 자체를 제약했다. 하지만 행동 분포를 추정할 생성 모델(VAE 등)이 따로 필요했고, 데이터셋보다 크게 나은 정책을 찾기는 어려웠다. )

---

## 3. CQL의 발상: Q-함수를 보수적으로 학습하기

CQL은 정책을 제약하는 대신 Q-함수를 보수적으로 학습한다. 학습한 $\hat{Q}$가 실제 가치 $Q^\pi$를 넘지 않게 만드는 것이다.

$$
\hat{Q}(s, a) \le Q^\pi(s, a)
$$

이렇게 되면 실제 성능은 적어도 $\hat{Q}$ 이상이다. 그래서 $\hat{Q}$를 실제 가치의 하한(lower bound)이라 부른다. 과대평가가 처음부터 막히니 2장의 문제가 생기지 않는다.

### 3.1 단순한 보수적 평가: 점별 하한

가장 단순한 방법은 벨만 오차를 줄이면서, 어떤 행동 분포 $\mu(a|s)$에서 뽑은 행동의 Q값을 함께 낮추는 것이다.

$$
\begin{aligned}
\hat{Q}_{k+1} \leftarrow \arg\min_Q \Big( &\underbrace{\alpha \mathbb{E}_{s \sim \mathcal{D}, a \sim \mu(a|s)}[Q(s, a)]}_{\text{Q값을 낮추는 보수 항}} \\
&+ \underbrace{\frac{1}{2}\mathbb{E}_{s, a, s' \sim \mathcal{D}}\left[\left(Q(s, a) - \hat{\mathcal{B}}^\pi \hat{Q}_k(s, a)\right)^2\right]}_{\text{벨만 오차}} \Big)
\end{aligned}
$$

$\hat{\mathcal{B}}^\pi \hat{Q}_k(s, a) = r(s, a) + \gamma \mathbb{E}_{a' \sim \pi}[\hat{Q}_k(s', a')]$는 데이터셋 표본으로 계산한 벨만 연산자다. $\alpha > 0$은 보수 항의 세기이고, $\mu$는 OOD 행동이나 현재 정책 $\pi$의 행동 분포다.

두 항은 반대 방향으로 작용한다. 벨만 오차 항은 Q를 타깃에 맞추려 하고, 보수 항은 $\arg\min$이라 Q값을 낮춘다.

최적해를 보려면 $Q(s, a)$로 미분해 0으로 둔다. 데이터셋을 만든 행동 분포를 $\hat{\pi}_\beta(a|s)$라 하면 다음과 같다.

$$
Q(s, a) \approx \hat{\mathcal{B}}^\pi \hat{Q}_k(s, a) - \alpha \frac{\mu(a|s)}{\hat{\pi}_\beta(a|s)}
$$

벨만 업데이트마다 양수 $\alpha\,\mu/\hat{\pi}_\beta$가 빠진다. 업데이트가 수렴하면 $\alpha$가 충분히 클 때 모든 점에서 참값보다 아래에 놓인다(Theorem 3.1).

$$
\forall s \in \mathcal{D}, a, \quad \hat{Q}^\pi(s, a) \le Q^\pi(s, a)
$$

대신 모든 행동의 Q값을 낮추므로 좋은 행동까지 지나치게 낮게 평가되고, 정책이 지나치게 소극적이 된다(over-conservatism).

### 3.2 개선된 보수적 평가: 기댓값 하한

실제로 필요한 건 모든 $(s, a)$에서의 하한이 아니라, 현재 정책의 기대 가치 $V^\pi(s) = \mathbb{E}_{a \sim \pi}[Q(s, a)]$가 과대평가되지 않는 것이다. 그래서 CQL은 $\mu$의 행동은 낮추되, 데이터셋에 있는 행동($a \sim \hat{\pi}_\beta$)의 Q값은 높이는 항을 더한다.

$$
\begin{aligned}
\hat{Q}_{k+1} \leftarrow \arg\min_Q \; &\alpha \left( \mathbb{E}_{s \sim \mathcal{D}, a \sim \mu(a|s)}[Q(s, a)] - \mathbb{E}_{s \sim \mathcal{D}, a \sim \hat{\pi}_\beta(a|s)}[Q(s, a)] \right) \\
&+ \frac{1}{2}\mathbb{E}_{s, a, s' \sim \mathcal{D}}\left[\left(Q(s, a) - \hat{\mathcal{B}}^\pi \hat{Q}_k(s, a)\right)^2\right]
\end{aligned}
$$

- 첫째 항 $\mathbb{E}_\mu[Q]$는 $\mu$에서 뽑은 행동의 Q값을 낮춘다.
- 둘째 항 $-\mathbb{E}_{\hat{\pi}_\beta}[Q]$는 빼기 부호라, 데이터셋에 실제로 있는 행동의 Q값은 높인다.

$\mu = \pi$로 두면 점별 하한은 아니어도, 정책의 기댓값 기준으로는 하한이 된다($\alpha$가 충분히 클 때, Theorem 3.2).

$$
\mathbb{E}_{a \sim \pi(a|s)}\left[\hat{Q}^\pi(s, a)\right] \le V^\pi(s)
$$

데이터에 있는 행동의 가치는 인정하면서 데이터 밖의 행동에만 벌점을 주니, 3.1보다 덜 비관적이고 쓸모 있는 추정이 된다.

---

## 4. Log-Sum-Exp의 유도: CQL(H)

남은 문제는 어떤 $\mu$의 Q값을 낮출지다. 현재 Q-함수가 가장 높게 평가하는 행동을 낮추는 것이 맞으니, $\mu$를 Q값을 최대로 만드는 쪽으로 고른다. 이것이 min-max 문제 CQL(R)이다.

$$
\begin{aligned}
\min_Q \max_\mu \; &\alpha \left( \mathbb{E}_{s \sim \mathcal{D}, a \sim \mu(a|s)}[Q(s, a)] - \mathbb{E}_{s \sim \mathcal{D}, a \sim \hat{\pi}_\beta(a|s)}[Q(s, a)] \right) \\
&+ \frac{1}{2}\mathbb{E}\left[\left(Q - \hat{\mathcal{B}}^\pi \hat{Q}_k\right)^2\right] + R(\mu)
\end{aligned}
$$

정규화 항을 균등 분포와의 KL 발산으로 두면($R(\mu) = -D_{KL}(\mu \parallel \text{Unif})$), 안쪽 $\max_\mu$ 문제의 해는 볼츠만 분포가 된다.

$$
\mu^*(a|s) \propto \exp(Q(s, a))
$$

이를 목적함수에 다시 넣으면 log-sum-exp 꼴이 나온다.

$$
\begin{aligned}
\min_Q \; &\alpha \mathbb{E}_{s \sim \mathcal{D}}\left[ \log \sum_a \exp(Q(s, a)) - \mathbb{E}_{a \sim \hat{\pi}_\beta(a|s)}[Q(s, a)] \right] \\
&+ \frac{1}{2}\mathbb{E}_{(s,a,s') \sim \mathcal{D}}\left[\left(Q(s, a) - \hat{\mathcal{B}}^\pi \hat{Q}_k(s, a)\right)^2\right]
\end{aligned}
$$

이것이 논문에서 주로 쓰는 CQL(H) 목적함수다.

- $\log \sum_a \exp(Q(s, a))$는 부드러운 최댓값(soft maximum)이라, Q값이 큰 행동일수록 강하게 낮춘다.
- $\mathbb{E}_{a \sim \hat{\pi}_\beta}[Q(s, a)]$는 데이터셋에 있는 행동의 가치를 지킨다.

---

## 5. CQL의 이론적 성질

CQL이 오프라인 강화학습의 대표 베이스라인이 된 데에는 다음 세 가지 이론적 성질도 한몫했다. ( 이 정리들은 tabular나 선형 근사 같은 가정과, $\alpha$가 충분히 크다는 조건에서 증명된 것이다. 심층 신경망에서 그대로 보장되지는 않는다. )

### 5.1 가치 하한

표본 오차가 있어도 $\alpha$가 충분히 크면, 학습된 Q-함수는 실제 정책 가치의 하한이 된다. 과대평가가 누적되어 정책이 무너지는 경로가 막힌다.

### 5.2 간격 확장 (Theorem 3.4)

데이터셋에 있는 행동과 OOD 행동 사이의 Q값 차이를, 참값의 차이보다 더 크게 벌린다.

$$
\mathbb{E}_{\pi_\beta}[\hat{Q}(s, a)] - \mathbb{E}_\mu[\hat{Q}(s, a)] > \mathbb{E}_{\pi_\beta}[Q(s, a)] - \mathbb{E}_\mu[Q(s, a)]
$$

그래서 정책을 최적화할 때 데이터에 없는 행동보다 데이터에 있는 행동을 고르게 된다.

### 5.3 안전한 정책 개선 (Theorem 3.6)

CQL로 얻은 정책 $\pi^*$는 데이터셋을 만든 행동 정책 $\hat{\pi}_\beta$보다 실제 환경에서 크게 나빠지지 않는다. 성능 차이가 표본 수와 $\alpha$로 정해지는 작은 오차 이내라는 것이 높은 확률($\ge 1 - \delta$)로 보장된다.

---

## 6. 연속 행동 공간에서의 구현: CQL-SAC

연속 행동 공간($a \in \mathbb{R}^d$)에서는 $\sum_a \exp(Q(s, a))$가 적분이 되어 직접 계산할 수 없다. 그래서 중요도 샘플링으로 근사한다. 상태 $s$마다 다음 세 분포에서 행동을 모두 $N$개 뽑아 log-sum-exp를 계산한다.

1. 행동 공간 전체를 고르게 덮는 균등 분포
2. 현재 정책 $\pi_\phi(\cdot \mid s)$
3. 다음 상태의 정책 $\pi_\phi(\cdot \mid s')$

이렇게 구한 보수적 Q 손실을 Critic에 쓰고, Actor는 표준 SAC처럼 reparameterization trick으로 Q값을 최대화하도록 학습한다. 이것이 흔히 쓰는 CQL-SAC 구조다.

---

## 7. 맺음말

CQL을 한 줄로 요약하면, 데이터에 없는 행동은 일단 낮게 평가한다는 것이다. 정책을 직접 묶지 않고 Q-함수를 보수적으로 학습하는 것만으로 오프라인 학습을 안정화했다는 점이 이 논문의 핵심이라 생각한다.

<!-- 학습 메모 (발행 전 삭제)
- 점별 하한(Theorem 3.1)에서 기대 가치 하한(Theorem 3.2)으로 넘어갈 때, 데이터셋 행동의 Q값을 끌어올려도 하한이 유지되는 이유
- R(mu)에 KL 정규화를 넣었을 때 볼츠만 분포와 Log-Sum-Exp가 나오는 과정 (라그랑주 / 쌍대성 글과 연결 예정)
- 실제 로봇 데이터셋에서 alpha 조율 방법
-->
