---
title: "RNN: Recurrent Neural Network (순환 신경망)"
date: 2026-12-21 21:00:00 +0900
categories: ["딥러닝"]
tags: ["RNN", "BPTT", "기울기 소실", "시퀀스 모델"]
description: "같은 셀을 시점마다 반복하는 순환 신경망의 구조, 시간 역전파(BPTT) 유도, 기울기 소실과 폭주가 생기는 이유를 정리한다."
---
## 0. 알고리즘 전체 진행 순서 (Overview)

길이 $T$인 시퀀스를 입력받아 시점마다 예측을 내는 RNN을, 시간 역전파(BPTT)로 학습하는 전체 과정은 다음과 같다. 각 식이 왜 이런 모양인지는 1장부터 다룬다.

1. 초기 설정 (Initialization)
   - 입력, 은닉 상태, 출력의 차원을 $d_x$, $d_h$, $d_y$라 하자. 가중치 $W_{xh}$($d_h \times d_x$), $W_{hh}$($d_h \times d_h$), $W_{hy}$($d_y \times d_h$)와 편향 $b_h$($d_h \times 1$), $b_y$($d_y \times 1$)를 초기화한다. 이들을 묶어 $\theta$라 쓴다.
   - 초기 은닉 상태 $h_0 = 0$($d_h \times 1$ 영벡터).
   - 학습률 $\lambda$와 기울기 자르기 문턱값 $c$.

2. 학습 루프 (매 스텝마다)
   데이터에서 시퀀스를 뽑아 다음 6단계를 반복한다:

   - 1단계: 미니배치 샘플링 (Minibatch Sampling)
     길이 $T$인 시퀀스 $B$개 $\big(x^{(b)}_{1:T}, y^{(b)}_{1:T}\big)$, $b = 1, \dots, B$를 뽑는다. $x_{1:T}$는 $x_1, \dots, x_T$를 줄여 쓴 것이고, $y_t$는 시점 $t$의 정답이다. 아래 2~4단계는 시퀀스마다 하므로 위첨자 $(b)$를 생략한다. ( 시퀀스마다 길이가 다르면 가장 긴 길이에 맞춰 채우고 채운 칸은 손실에서 뺀다. 5장의 패딩과 마스크 참고. )

   - 2단계: 순전파 (Forward Pass)
     $t = 1, \dots, T$ 순서로 은닉 상태와 예측을 계산한다. $a_t$는 활성화 전 값이고, $\tanh$는 성분마다 적용한다.
     $$
\begin{aligned}
a_t &= W_{hh} h_{t-1} + W_{xh} x_t + b_h \\
h_t &= \tanh(a_t) \\
\hat{y}_t &= W_{hy} h_t + b_y
\end{aligned}
$$

   - 3단계: 손실 계산 (Loss)
     시점마다의 손실 $\ell_t = \ell(\hat{y}_t, y_t)$(예: 제곱 오차나 교차 엔트로피)를 모두 더하고 미니배치로 평균한다.
     $$
\hat{J}(\theta) = \frac{1}{B}\sum_{b=1}^{B}\sum_{t=1}^{T} \ell\big(\hat{y}^{(b)}_t, y^{(b)}_t\big)
$$

   - 4단계: 시간 역전파 (Backpropagation Through Time)
     모든 파라미터($W_{xh}$, $W_{hh}$, $W_{hy}$, $b_h$, $b_y$)에 대한 손실의 기울기를 구하는 보통의 역전파다. 층 대신 시점을 거꾸로 거슬러 가고, 같은 가중치가 시점마다 쓰였으므로 기울기를 시점마다 더한다. 시퀀스 하나의 손실을 $L = \sum_t \ell_t$라 하고, $t = T, \dots, 1$ 거꾸로 $L$을 은닉 상태 $h_t$와 활성화 전 값 $a_t$로 편미분한 값(둘 다 $d_h \times 1$)을 계산한다. $\partial \ell_t / \partial \hat{y}_t$($d_y \times 1$)는 출력 쪽 기울기로, 제곱 오차라면 $\hat{y}_t - y_t$다. $(\cdot)^\top$는 전치, $\odot$는 성분끼리 곱이고, 다음 시점이 없는 $t = T$에서는 $\partial L / \partial a_{T+1} = 0$으로 둔다.
     $$
\begin{aligned}
\frac{\partial L}{\partial h_t} &= W_{hy}^\top \frac{\partial \ell_t}{\partial \hat{y}_t} + W_{hh}^\top \frac{\partial L}{\partial a_{t+1}} \\
\frac{\partial L}{\partial a_t} &= (1 - h_t \odot h_t) \odot \frac{\partial L}{\partial h_t}
\end{aligned}
$$
     가중치의 기울기는 시점마다의 기여를 더한 것이다. 행렬에 대한 편미분 $\partial L / \partial W$는 $W$와 같은 크기의 행렬로, 성분마다 편미분한 값을 모은 것이다.
     $$
\begin{aligned}
\frac{\partial L}{\partial W_{hh}} &= \sum_{t=1}^{T} \frac{\partial L}{\partial a_t} h_{t-1}^\top, & \frac{\partial L}{\partial W_{hy}} &= \sum_{t=1}^{T} \frac{\partial \ell_t}{\partial \hat{y}_t} h_t^\top \\
\frac{\partial L}{\partial W_{xh}} &= \sum_{t=1}^{T} \frac{\partial L}{\partial a_t} x_t^\top, & \frac{\partial L}{\partial b_y} &= \sum_{t=1}^{T} \frac{\partial \ell_t}{\partial \hat{y}_t} \\
\frac{\partial L}{\partial b_h} &= \sum_{t=1}^{T} \frac{\partial L}{\partial a_t}
\end{aligned}
$$
     시퀀스마다 구한 기울기를 $B$개 평균하면 미니배치 손실의 기울기 $\partial \hat{J} / \partial \theta$가 된다. 모든 파라미터의 기울기를 한 줄로 이은 벡터이고, 아래에서는 $g = \partial \hat{J} / \partial \theta$로 줄여 쓴다.

   - 5단계: 기울기 자르기 (Gradient Clipping)
     기울기 벡터의 길이 $\|g\|$가 문턱값 $c$ 이상이면, 방향은 두고 길이만 $c$로 줄인다.
     $$
g \leftarrow \frac{c}{\|g\|}\, g \quad (\|g\| \ge c \text{일 때})
$$

   - 6단계: 파라미터 업데이트
     학습률 $\lambda$만큼 경사하강한다($\leftarrow$는 오른쪽 값을 왼쪽에 넣는다는 뜻. 실제로는 Adam을 많이 쓴다).
     $$
\theta \leftarrow \theta - \lambda\, g
$$

---

## 1. 서론 (Motivation)

문장, 센서 신호, 로봇 관절의 궤적처럼 순서가 있는 데이터를 시퀀스라 한다. 보통의 다층 퍼셉트론(MLP)은 입력 크기가 정해져 있어 길이가 다른 시퀀스를 받기 어렵고, 같은 패턴이 다른 위치에 나와도 위치마다 따로 배워야 한다.

예를 들어 나는, 밥을, 먹었다 세 단어로 된 문장은 길이 $T = 3$인 시퀀스다. 신경망은 글자를 받지 못하므로 단어마다 길이 $d_x$인 숫자 벡터로 바꾼 것이 $x_1, x_2, x_3$이다. 가장 단순한 방법은 단어장 크기만큼 긴 벡터에서 그 단어 자리만 1로 두는 원-핫 벡터이고($d_x$ = 단어장 크기), 실제로는 학습되는 표(임베딩)에서 그 단어의 행을 꺼내 쓴다($d_x$는 보통 수백). 정답 $y_t$는 할 일에 따라 다르다. 다음 단어 맞히기라면 $y_1$은 밥을, $y_2$는 먹었다이다.

문장만 시퀀스인 것은 아니다. 7축 로봇 팔의 관절 각도를 100 Hz로 2초 기록하면 $T = 200$, $d_x = 7$인 시퀀스이고, 시점마다 관절 7개의 각도가 벡터 하나가 된다. 순서를 바꾸면 다른 움직임이 되므로 순서가 의미를 갖는다.

RNN은 같은 셀 하나를 시점마다 반복해서 쓴다. 셀은 지금 들어온 입력 $x_t$와 직전까지의 요약인 은닉 상태 $h_{t-1}$을 받아 새 요약 $h_t$를 만든다. 이런 구조를 흔히 엘만(Elman, 1990) 네트워크라 부른다.

비유하면, 메모장 한 장을 들고 문장을 한 단어씩 읽으며 메모를 고쳐 쓰는 사람이다. 메모장의 크기($d_h$)는 정해져 있어 문장이 길어져도 같은 크기로 들고 다니고, 메모를 고치는 규칙(가중치)은 어느 단어에서나 같다.

![접은 RNN과 셀 안의 계산](/assets/img/posts/rnn/image_01.png)
_Fig.1 왼쪽은 접은 RNN(은닉 상태가 자기 자신으로 돌아가는 고리), 오른쪽은 셀 하나 안의 계산과 각 값의 크기_

---

## 2. 구조 (Architecture)

### 2.1 한 시점의 계산

한 시점에서 하는 일은 0장 2단계의 세 줄이 전부다. 셀 하나를 입력, 파라미터, 출력으로 정리하면 다음과 같다.

- 입력: 지금 입력 $x_t$($d_x \times 1$), 지난 은닉 상태 $h_{t-1}$($d_h \times 1$)
- 파라미터: $W_{xh}$($d_h \times d_x$), $W_{hh}$($d_h \times d_h$), $W_{hy}$($d_y \times d_h$), $b_h$($d_h \times 1$), $b_y$($d_y \times 1$). 모든 시점이 같은 값을 쓴다.
- 출력: 새 은닉 상태 $h_t$($d_h \times 1$), 예측 $\hat{y}_t$($d_y \times 1$)

계산은 다음 세 줄이다.

$$
\begin{aligned}
a_t &= \underbrace{W_{hh} h_{t-1}}_{\text{지난 메모}} + \underbrace{W_{xh} x_t}_{\text{새 입력}} + b_h \\
h_t &= \tanh(a_t) \\
\hat{y}_t &= W_{hy} h_t + b_y
\end{aligned}
$$

크기를 확인하면 $W_{hh} h_{t-1}$은 $(d_h \times d_h)(d_h \times 1)$, $W_{xh} x_t$는 $(d_h \times d_x)(d_x \times 1)$이라 둘 다 $d_h \times 1$이고, 더할 수 있다. $\hat{y}_t$는 $(d_y \times d_h)(d_h \times 1) = d_y \times 1$이다.

이 식이 말하는 바는 다음과 같다: 지난 메모($h_{t-1}$)와 새 단어($x_t$)를 각각 가중치로 섞어 더하고, $\tanh$로 $-1$과 $1$ 사이에 눌러 새 메모를 만든다. 예측은 새 메모를 읽어서 낸다.

### 2.2 시간축으로 펼치기

고리를 시점마다 풀어 그리면 Fig.2처럼 층이 $T$개인 깊은 신경망이 된다. 다른 점은 모든 층이 같은 가중치 $W_{xh}$, $W_{hh}$, $W_{hy}$를 쓴다는 것이다(가중치 공유).

![시간축으로 펼친 RNN](/assets/img/posts/rnn/image_02.png)
_Fig.2 시간축으로 펼친 RNN. 가로 화살표는 모두 같은 가중치를 쓴다_

$h_t$는 $h_{t-1}$을 통해 $x_1, \dots, x_t$를 모두 거쳐 계산되므로, 지금까지 본 입력 전체의 요약이다. 예측을 매 시점 내면 다대다(단어마다 품사 붙이기, 프레임마다 분류), 마지막 시점에만 내면 다대일(문장 분류) 구조가 된다.

RNN은 시퀀스 길이 $T$에 묶여 있지 않다. 같은 셀을 $T$번 반복할 뿐이라 가중치의 크기는 $T$와 상관없고, 정해져 있는 것은 한 시점의 벡터 크기($d_x$, $d_h$, $d_y$)뿐이다. 그래서 길이가 다른 시퀀스를 같은 가중치로 처리할 수 있다.

이 글의 구조는 입력 하나에 출력 하나를 내므로, 출력 길이는 입력 길이와 같다.

---

## 3. 시간 역전파 (BPTT)

펼친 그림은 보통의 신경망이므로, 학습은 펼친 그림에서의 역전파다. 이를 시간 역전파(BPTT, Werbos 1990)라 부른다. 이 장은 역전파의 규칙과 패턴을 먼저 보고(3.1), 가장 작은 RNN으로 끝까지 계산한 뒤(3.2), 벡터로 넓힌다(3.3).

### 3.1 역전파의 규칙 하나와 패턴 셋

계산을 연산 하나하나의 노드와 화살표로 그린 것을 계산 그래프라 한다. 역전파는 이 그래프의 노드마다 같은 일을 한다. 노드 $z = f(u)$는 출력 쪽에서 $\partial L / \partial z$를 받아, 자기 연산의 미분 $\partial z / \partial u$(국소 기울기)를 곱해 입력 쪽으로 넘긴다. 여기서 $\partial L / \partial u$는 $u$를 조금 바꿀 때 $L$이 바뀌는 비율이다.

$$
\underbrace{\frac{\partial L}{\partial u}}_{\text{넘겨줄 기울기}} = \underbrace{\frac{\partial L}{\partial z}}_{\text{받은 기울기}}\; \underbrace{\frac{\partial z}{\partial u}}_{\text{국소 기울기}}
$$

RNN에 나오는 연산은 덧셈, 곱셈, $\tanh$, 그리고 한 값을 여러 곳에 쓰는 갈래뿐이다. $\tanh$는 국소 기울기 $1 - h^2$를 곱하면 되고, 나머지 셋은 늘 같은 모양이 된다.

- **덧셈은 그대로 나눠 준다**: $z = u + v$이면 $\partial z / \partial u = \partial z / \partial v = 1$이라, 받은 기울기가 두 입력에 그대로 간다.
- **곱셈은 상대 값을 곱한다**: $z = uv$이면 $\partial z / \partial u = v$라서 $u$ 쪽에는 $v\, \partial L / \partial z$가, 같은 이유로 $v$ 쪽에는 $u\, \partial L / \partial z$가 간다.
- **갈래는 더한다**: 한 값 $u$를 두 곳에 쓰면($z_1 = z_2 = u$) $u$가 $L$에 닿는 길이 둘이므로, $\partial L / \partial u = \partial L / \partial z_1 + \partial L / \partial z_2$이다.

![역전파의 규칙과 세 가지 패턴](/assets/img/posts/rnn/image_03.png)
_Fig.3 역전파의 규칙과 세 가지 패턴. 검은 화살표는 순전파, 빨간 화살표는 역전파에서 넘겨주는 기울기_

RNN에서는 갈래가 두 번 나온다. $h_t$는 예측 $\hat{y}_t$와 다음 시점의 $a_{t+1}$ 두 곳에 쓰이고, 공유된 가중치는 모든 시점에 쓰인다. 그래서 $h_t$의 기울기는 두 길의 합이 되고, 가중치의 기울기는 시점마다의 합이 된다. 보통의 다층 신경망과 다른 점은 이 두 번째 합이다.

### 3.2 예제: 입력 3개, 출력 3개인 스칼라 RNN

입력, 은닉 상태, 출력이 모두 숫자 하나($d_x = d_h = d_y = 1$)인 가장 단순한 RNN으로 끝까지 계산해 본다. 가중치도 숫자 $w_x$, $w_h$, $w_y$가 된다(각각 $W_{xh}$, $W_{hh}$, $W_{hy}$에 해당). 입력은 $x_1, x_2, x_3$, 정답은 $y_1, y_2, y_3$이고 $h_0 = 0$이다.

**순전파.** 2.1의 식을 시점마다 쓰면 다음과 같다.

$$
\begin{aligned}
h_1 &= \tanh(w_h h_0 + w_x x_1 + b_h), & \hat{y}_1 &= w_y h_1 + b_y \\
h_2 &= \tanh(w_h h_1 + w_x x_2 + b_h), & \hat{y}_2 &= w_y h_2 + b_y \\
h_3 &= \tanh(w_h h_2 + w_x x_3 + b_h), & \hat{y}_3 &= w_y h_3 + b_y
\end{aligned}
$$

손실은 제곱 오차 $\ell_t = \frac{1}{2}(\hat{y}_t - y_t)^2$로 두고, $L = \ell_1 + \ell_2 + \ell_3$이다. $\tanh$에 넣기 전 값은 $a_t = w_h h_{t-1} + w_x x_t + b_h$이다. 같은 $w_h$가 세 번($h_1$, $h_2$, $h_3$을 만들 때) 쓰인 것이 보통 신경망과 다른 점이다.

![입력 3개, 출력 3개인 스칼라 RNN의 순전파와 역전파](/assets/img/posts/rnn/image_04.png)
_Fig.4 입력 3개, 출력 3개인 스칼라 RNN. 파란 글자는 가중치, 빨간 화살표는 역전파에서 기울기가 흐르는 길_

**구하려는 것.** 다섯 파라미터의 기울기 $\partial L / \partial w_h$, $\partial L / \partial w_x$, $\partial L / \partial w_y$, $\partial L / \partial b_h$, $\partial L / \partial b_y$이다. 가중치는 $a_t$와 $\hat{y}_t$ 안에서 쓰이므로, 그 전에 시점마다 $\partial L / \partial h_t$와 $\partial L / \partial a_t$를 뒤에서부터 구한다.

**재료.** 쓰이는 국소 기울기는 넷이다. 첫째는 제곱 오차의 미분으로 예측이 정답보다 얼마나 큰지이고, 셋째는 $\tanh$의 미분이다. 둘째와 넷째는 곱셈의 상대 값이다.

$$
\frac{\partial \ell_t}{\partial \hat{y}_t} = \hat{y}_t - y_t, \qquad \frac{\partial \hat{y}_t}{\partial h_t} = w_y, \qquad \frac{\partial h_t}{\partial a_t} = 1 - h_t^2, \qquad \frac{\partial a_{t+1}}{\partial h_t} = w_h
$$

**어떤 손실이 어디까지 닿나.** 은닉 상태는 자기 시점의 손실과, 그 뒤 모든 시점의 손실에 영향을 준다.

| | $\ell_1$ | $\ell_2$ | $\ell_3$ |
|---|---|---|---|
| $h_1$ | 바로 | $h_2$를 거쳐 | $h_2$, $h_3$을 거쳐 |
| $h_2$ | | 바로 | $h_3$을 거쳐 |
| $h_3$ | | | 바로 |

그래서 $\partial L / \partial h_1$은 손실 세 개의 영향을 모두 모으고, $\partial L / \partial h_3$은 $\ell_3$ 하나만 모은다. 길을 하나씩 따로 계산하지 않아도, 뒤에서 넘겨받은 값에 지금 시점의 오차만 더하면 이 표가 그대로 채워진다. BPTT가 뒤에서부터 계산하는 이유다.

**역전파.** 모든 단계가 받은 기울기에 국소 기울기를 곱하는 같은 틀이다.

$t = 3$: $h_3$은 $\ell_3$에만 쓰인다.

$$
\begin{aligned}
\frac{\partial L}{\partial h_3} &= \frac{\partial \ell_3}{\partial \hat{y}_3} \frac{\partial \hat{y}_3}{\partial h_3} = (\hat{y}_3 - y_3)\, w_y \\
\frac{\partial L}{\partial a_3} &= \frac{\partial L}{\partial h_3} \frac{\partial h_3}{\partial a_3} = \frac{\partial L}{\partial h_3}\, (1 - h_3^2)
\end{aligned}
$$

$t = 2$: $h_2$는 갈래다. $\hat{y}_2$를 거쳐 $\ell_2$로 가는 길과 $a_3$을 거쳐 $\ell_3$으로 가는 길의 기울기를 더한다. 뒤의 길에서는 $a_3 = w_h h_2 + \cdots$의 곱셈이라 상대 값 $w_h$가 곱해지고, $\partial L / \partial a_3$은 방금 구한 값을 그대로 쓴다.

$$
\begin{aligned}
\frac{\partial L}{\partial h_2} &= \frac{\partial \ell_2}{\partial \hat{y}_2} \frac{\partial \hat{y}_2}{\partial h_2} + \frac{\partial L}{\partial a_3} \frac{\partial a_3}{\partial h_2} = \underbrace{(\hat{y}_2 - y_2)\, w_y}_{\ell_2\text{에서}} + \underbrace{\frac{\partial L}{\partial a_3}\, w_h}_{a_3\text{을 거쳐}} \\
\frac{\partial L}{\partial a_2} &= \frac{\partial L}{\partial h_2}\, (1 - h_2^2)
\end{aligned}
$$

$t = 1$: 같은 방법이다.

$$
\begin{aligned}
\frac{\partial L}{\partial h_1} &= (\hat{y}_1 - y_1)\, w_y + \frac{\partial L}{\partial a_2}\, w_h \\
\frac{\partial L}{\partial a_1} &= \frac{\partial L}{\partial h_1}\, (1 - h_1^2)
\end{aligned}
$$

**기울기.** $w_h$도 갈래다. $a_1$, $a_2$, $a_3$ 세 곳에 쓰이므로 세 기여를 더하고, 각 기여는 곱셈 $w_h h_{t-1}$에서 $w_h$ 쪽으로 상대 값 $h_{t-1}$을 곱한 것이다($\partial a_t / \partial w_h = h_{t-1}$).

$$
\frac{\partial L}{\partial w_h} = \sum_{t=1}^{3} \frac{\partial L}{\partial a_t} \frac{\partial a_t}{\partial w_h} = \frac{\partial L}{\partial a_1} h_0 + \frac{\partial L}{\partial a_2} h_1 + \frac{\partial L}{\partial a_3} h_2
$$

( $\partial a_t / \partial w_h$는 $h_{t-1}$을 고정하고 본 편미분이다. $h_{t-1}$도 $w_h$에 따라 바뀌는 효과는 $\partial L / \partial a_{t-1}$ 쪽 항에 이미 들어 있다. $h_0 = 0$이면 첫 항은 0이다. )

나머지도 같은 패턴이다. $w_x$와 $w_y$는 곱셈이라 상대 값 $x_t$, $h_t$가 곱해지고, $b_h$와 $b_y$는 덧셈이라 받은 기울기가 그대로 온다.

$$
\begin{aligned}
\frac{\partial L}{\partial w_x} &= \sum_{t=1}^{3} \frac{\partial L}{\partial a_t}\, x_t, & \frac{\partial L}{\partial b_h} &= \sum_{t=1}^{3} \frac{\partial L}{\partial a_t} \\
\frac{\partial L}{\partial w_y} &= \sum_{t=1}^{3} (\hat{y}_t - y_t)\, h_t, & \frac{\partial L}{\partial b_y} &= \sum_{t=1}^{3} (\hat{y}_t - y_t)
\end{aligned}
$$

<details markdown="1">
<summary>연쇄 법칙으로 직접 확인하기</summary>

$\ell_3$ 하나가 $w_h$에 주는 기울기를 BPTT 없이 연쇄 법칙으로 바로 구해 본다. 여기서는 $h_2$, $h_1$이 $w_h$에 따라 바뀌는 효과까지 모두 넣은 전미분 $d/dw_h$를 쓰고, 안쪽부터 차례로 미분한다.

$$
\begin{aligned}
\frac{dh_1}{dw_h} &= (1 - h_1^2)\, h_0 \\
\frac{dh_2}{dw_h} &= (1 - h_2^2)\Big(h_1 + w_h \frac{dh_1}{dw_h}\Big) \\
\frac{dh_3}{dw_h} &= (1 - h_3^2)\Big(h_2 + w_h \frac{dh_2}{dw_h}\Big)
\end{aligned}
$$

$\ell_3$은 $\hat{y}_3 = w_y h_3 + b_y$를 거치므로 $d\ell_3 / dw_h = (\hat{y}_3 - y_3)\, w_y\, dh_3 / dw_h$이다. 공통 인수 $(\hat{y}_3 - y_3)\, w_y\, (1 - h_3^2)$는 $\partial \ell_3 / \partial a_3$이다. 위의 식을 차례로 넣어 펼치면 다음과 같다.

$$
\frac{d\ell_3}{dw_h} = \frac{\partial \ell_3}{\partial a_3}\Big[\underbrace{h_2}_{a_3\text{에서}} + \underbrace{w_h (1 - h_2^2)\, h_1}_{a_2\text{에서}} + \underbrace{w_h (1 - h_2^2)\, w_h (1 - h_1^2)\, h_0}_{a_1\text{에서}}\Big]
$$

BPTT 쪽에서 $\ell_3$에서 온 부분만 보면, $\partial L / \partial a_3$은 $\partial \ell_3 / \partial a_3$이고, $\partial L / \partial a_2$는 거기에 $w_h (1 - h_2^2)$를, $\partial L / \partial a_1$은 다시 $w_h (1 - h_1^2)$를 곱한 것이다. 여기에 $h_2$, $h_1$, $h_0$을 곱해 더하면 위와 정확히 같다. BPTT는 연쇄 법칙의 항들을 뒤에서부터 묶어 계산한 것이다.

</details>

이 식이 말하는 바는 다음과 같다: $\ell_3$의 기울기가 먼 과거의 자리($a_1$)까지 가려면 $w_h (1 - h_t^2)$를 두 번 곱한다. 거리가 $k$이면 $k$번 곱해지므로, $|w_h (1 - h_t^2)|$가 1보다 작으면 먼 과거의 항일수록 작아진다. 이것이 다음 장의 기울기 소실이다.

### 3.3 벡터로 넓히기

스칼라 예제를 벡터로 바꿔도 계산의 틀은 그대로이고, 바뀌는 것은 셋이다.

- 곱셈의 상대 값이 행렬이 되어, 기울기를 넘길 때 전치가 붙는다: $w_y \to W_{hy}^\top$, $w_h \to W_{hh}^\top$
- $\tanh$의 국소 기울기가 성분마다 따로 곱해진다: $(1 - h_t^2) \to (1 - h_t \odot h_t)\, \odot$
- 가중치 쪽 곱이 열벡터와 행벡터의 곱이 된다: $(\partial L / \partial a_t)\, h_{t-1} \to (\partial L / \partial a_t)\, h_{t-1}^\top$($d_h \times d_h$, $W_{hh}$와 같은 크기)

그래서 0장 4단계의 식이 된다. 시퀀스 하나의 손실 $L = \sum_t \ell_t$에 대해 $\partial L / \partial h_t$와 $\partial L / \partial a_t$는 $h_t$와 같은 $d_h \times 1$ 벡터다.

$$
\begin{aligned}
\frac{\partial L}{\partial h_t} &= \underbrace{W_{hy}^\top \frac{\partial \ell_t}{\partial \hat{y}_t}}_{\text{지금 시점의 오차}} + \underbrace{W_{hh}^\top \frac{\partial L}{\partial a_{t+1}}}_{\text{미래에서 온 기울기}} \\
\frac{\partial L}{\partial a_t} &= (1 - h_t \odot h_t) \odot \frac{\partial L}{\partial h_t} \\
\frac{\partial L}{\partial W_{hh}} &= \sum_{t=1}^{T} \frac{\partial L}{\partial a_t} h_{t-1}^\top
\end{aligned}
$$

( $\partial L / \partial h_t$에는 $h_t$를 거쳐 가는 모든 길의 영향이 들어 있다. $h_t$를 살짝 바꿀 때 그 뒤의 계산이 따라 바뀌는 것까지 넣은 비율이기 때문이다. 다른 가중치의 기울기는 0장 4단계에 모아 두었다. )

<details markdown="1">
<summary>BPTT 식의 유도</summary>

기울기는 열벡터로 쓴다. 즉 $\partial L / \partial h_t$는 $h_t$와 같은 $d_h \times 1$ 벡터다. 연쇄 법칙으로 하나씩 구한다.

1단계: $h_t$가 손실에 영향을 주는 길은 둘이다. 같은 시점의 예측 $\hat{y}_t = W_{hy} h_t + b_y$를 거쳐 $\ell_t$로 가는 길과, 다음 시점의 $a_{t+1} = W_{hh} h_t + W_{xh} x_{t+1} + b_h$를 거쳐 미래의 손실로 가는 길이다. 두 길의 기여를 더한다.

$$
\begin{aligned}
\frac{\partial L}{\partial h_t} &= \Big(\frac{\partial \hat{y}_t}{\partial h_t}\Big)^{\!\top} \frac{\partial \ell_t}{\partial \hat{y}_t} + \Big(\frac{\partial a_{t+1}}{\partial h_t}\Big)^{\!\top} \frac{\partial L}{\partial a_{t+1}} \\
&= W_{hy}^\top \frac{\partial \ell_t}{\partial \hat{y}_t} + W_{hh}^\top \frac{\partial L}{\partial a_{t+1}}
\end{aligned}
$$

$\partial \hat{y}_t / \partial h_t = W_{hy}$($d_y \times d_h$), $\partial a_{t+1} / \partial h_t = W_{hh}$($d_h \times d_h$)이기 때문이다. 마지막 시점 $T$에는 다음 시점이 없으므로 $\partial L / \partial a_{T+1} = 0$이다.

2단계: $h_t = \tanh(a_t)$는 성분마다 적용되고, $(\tanh u)' = 1 - \tanh^2 u$이다. 그래서 $\partial h_t / \partial a_t = \operatorname{diag}(1 - h_t \odot h_t)$이다. $\operatorname{diag}(v)$는 벡터 $v$를 대각선에 놓은 대각 행렬이다.

$$
\frac{\partial L}{\partial a_t} = \operatorname{diag}(1 - h_t \odot h_t)\, \frac{\partial L}{\partial h_t} = (1 - h_t \odot h_t) \odot \frac{\partial L}{\partial h_t}
$$

3단계: $a_t = W_{hh} h_{t-1} + W_{xh} x_t + b_h$에서 $W_{hh}$의 $(i, j)$ 성분은 $a_t$의 $i$번째 성분에 $h_{t-1}$의 $j$번째 성분을 곱한 만큼 기여한다. 그래서 시점 $t$의 기여는 $(\partial L / \partial a_t)\, h_{t-1}^\top$($d_h \times d_h$)이고, 모든 시점에 같은 $W_{hh}$가 쓰이므로 이를 더한다.

$$
\frac{\partial L}{\partial W_{hh}} = \sum_{t=1}^{T} \frac{\partial L}{\partial a_t} h_{t-1}^\top
$$

$W_{xh}$, $b_h$도 같은 방법으로 $\sum_t (\partial L / \partial a_t)\, x_t^\top$, $\sum_t \partial L / \partial a_t$가 된다. 출력 쪽은 $\hat{y}_t = W_{hy} h_t + b_y$에서 바로 $\partial L / \partial W_{hy} = \sum_t (\partial \ell_t / \partial \hat{y}_t)\, h_t^\top$, $\partial L / \partial b_y = \sum_t \partial \ell_t / \partial \hat{y}_t$이다.

</details>

이 식이 말하는 바는 다음과 같다: 미래에서 온 기울기는 한 칸 거슬러 올 때마다 $\tanh$의 기울기와 $W_{hh}^\top$을 한 번씩 곱해서 온다. 그래서 먼 과거로 갈수록 같은 꼴의 곱이 쌓인다.

![BPTT에서 기울기가 흐르는 길](/assets/img/posts/rnn/image_05.png)
_Fig.5 BPTT에서 기울기가 흐르는 길(빨간 화살표). 과거로 한 칸 갈 때마다 같은 꼴의 행렬이 곱해진다_

---

## 4. 기울기 소실과 폭주 (Vanishing & Exploding Gradients)

3.2의 예제에서 $\ell_3$의 기울기는 과거로 한 칸 갈 때마다 $w_h (1 - h_t^2)$를 한 번 더 곱했다. 이 장은 마지막 시점의 손실 $\ell_T$가 먼 과거의 은닉 상태 $h_k$($k < T$)에 주는 기울기를 본다. 복잡한 것을 덜어 낸 꼴에서 시작해 하나씩 되돌린다.

**1단계: 숫자 하나, $\tanh$ 없이.** 3.2처럼 숫자 하나짜리 RNN에서 $\tanh$를 빼면 $h_t = w_h h_{t-1} + w_x x_t$이고, 한 칸의 국소 기울기는 $\partial h_t / \partial h_{t-1} = w_h$이다. $T - k$칸을 거슬러 오면 이것이 $T - k$번 곱해진다.

$$
\frac{\partial h_T}{\partial h_k} = w_h^{T-k}
$$

- $|w_h| < 1$이면 0으로 간다(소실). $w_h = 0.9$, 50 시점이면 $0.9^{50} \approx 0.005$로, 50 시점 전의 정보는 기울기가 약 200분의 1로 줄어 거의 배우지 못한다.
- $|w_h| > 1$이면 커진다(폭주). $w_h = 1.1$이면 $1.1^{50} \approx 117$로, 기울기 한 번에 파라미터가 크게 튀어 학습이 깨진다.

비유하면 귓속말 전달 게임이다. 사람(시점)을 거칠 때마다 말이 조금씩 작아지면(×0.9) 50명 뒤에는 거의 들리지 않고, 매번 조금씩 키우면(×1.1) 고함이 된다.

**2단계: 벡터로.** $h_t = W_{hh} h_{t-1} + W_{xh} x_t$이면 $w_h$ 대신 행렬이 거듭 곱해져 $\partial h_T / \partial h_k = W_{hh}^{T-k}$이다. 행렬의 크기는 노름 $\|\cdot\|$(벡터의 길이를 최대 몇 배로 늘리는지)로 재고, $W_{hh}$의 노름은 가장 큰 특이값 $\sigma_{\max}(W_{hh})$이다. 곱의 노름은 노름의 곱 이하이므로 다음이 성립한다. 1단계의 $|w_h|$ 자리에 $\sigma_{\max}(W_{hh})$가 들어간 것이다.

$$
\left\| \frac{\partial h_T}{\partial h_k} \right\| \le \sigma_{\max}(W_{hh})^{T-k}
$$

**3단계: $\tanh$를 되돌리기.** $h_t = \tanh(a_t)$이면 한 칸의 야코비안(편미분을 모은 행렬)은 $\partial h_t / \partial h_{t-1} = \operatorname{diag}(1 - h_t \odot h_t)\, W_{hh}$($d_h \times d_h$)이고, 연쇄 법칙으로 이것이 $T - k$번 곱해진다. $\prod$는 곱을 뜻한다.

$$
\frac{\partial \ell_T}{\partial h_k} = \Big(\frac{\partial h_T}{\partial h_k}\Big)^{\!\top} \frac{\partial \ell_T}{\partial h_T}, \qquad \frac{\partial h_T}{\partial h_k} = \prod_{t=k+1}^{T} \operatorname{diag}(1 - h_t \odot h_t)\, W_{hh}
$$

$\tanh$의 기울기는 0과 1 사이라, 칸마다 한 번씩 더 줄일 뿐 키우지는 않는다. 활성화 함수 기울기의 최댓값을 $\gamma$라 하면($\tanh$는 $\gamma = 1$, 시그모이드는 $\gamma = 1/4$) 상한은 다음과 같다.

$$
\left\| \frac{\partial h_T}{\partial h_k} \right\| \le \big(\gamma\, \sigma_{\max}(W_{hh})\big)^{T-k}
$$

- 소실: $\sigma_{\max}(W_{hh}) < 1/\gamma$이면 오른쪽이 지수적으로 0으로 간다. 먼 과거로 갈수록 기울기가 사라지므로, 멀리 떨어진 시점 사이의 관계를 배우기 어렵다(Bengio 외, 1994).
- 폭주: 기울기가 지수적으로 커지려면 $\sigma_{\max}(W_{hh}) > 1/\gamma$여야 한다(필요조건). 그렇지 않으면 위의 상한이 1 이하라 커질 수 없다.

<details markdown="1">
<summary>노름 상한의 증명</summary>

행렬 노름 $\|A\| = \max_{\|v\| = 1} \|Av\|$는 곱에 대해 $\|AB\| \le \|A\|\,\|B\|$를 만족한다. $B$가 늘린 벡터를 $A$가 다시 늘려도, 각자의 최대 배율을 곱한 것보다 더 늘어날 수는 없기 때문이다.

1단계: 대각 행렬의 노름은 대각 성분 절댓값의 최댓값이다. $1 - h_t \odot h_t$의 성분은 $\tanh$의 기울기 $1 - \tanh^2(a)$이고, 이는 $0$과 $\gamma = 1$ 사이다.

$$
\big\|\operatorname{diag}(1 - h_t \odot h_t)\big\| = \max_i \big(1 - h_{t,i}^2\big) \le \gamma
$$

2단계: $\|W_{hh}\| = \sigma_{\max}(W_{hh})$이다. 행렬의 노름은 가장 큰 특이값이기 때문이다.

3단계: 곱의 노름은 노름의 곱 이하이므로, $T - k$개의 인자에 1, 2단계를 쓴다.

$$
\left\| \prod_{t=k+1}^{T} \operatorname{diag}(1 - h_t \odot h_t)\, W_{hh} \right\| \le \prod_{t=k+1}^{T} \gamma\, \sigma_{\max}(W_{hh}) = \big(\gamma\, \sigma_{\max}(W_{hh})\big)^{T-k}
$$

( 이 조건을 정리한 Pascanu 외(2013)는 $W_{hh}$의 고윳값 중 절댓값이 가장 큰 것 $\lambda_1$로 $\lambda_1 < 1/\gamma$라 적는다. 대칭 행렬처럼 고윳값과 특이값이 같은 경우에는 같은 조건이다. 일반 행렬에서는 위처럼 노름으로 묶는 증명에 맞는 양이 특이값이라 이 글은 특이값으로 쓴다. 이는 이 글의 해석이다. )

</details>

**문제와 해결.** 두 현상과 그 해결책을 짝지으면 다음과 같다. 자세한 내용은 5장에 있다.

| 현상 | 조건 | 해결 |
|---|---|---|
| 폭주 | $\gamma\, \sigma_{\max}(W_{hh}) > 1$일 때만 일어날 수 있다 | 기울기 자르기 |
| 소실 | $\gamma\, \sigma_{\max}(W_{hh}) < 1$이면 반드시 일어난다 | 구조 바꾸기 (LSTM, 다음 글) |

---

## 5. 실전 트릭 (Practical Implementation)

- **기울기 자르기 (Gradient Clipping)**: 0장 5단계다. 폭주를 막는 표준 방법으로, 기울기의 길이가 문턱값 $c$를 넘으면 방향은 그대로 두고 길이만 $c$로 줄인다(Pascanu 외, 2013). 한 번의 업데이트가 아무리 커도 $\lambda c$ 이상 움직이지 않는다. 논문은 학습이 문턱값 선택에 크게 민감하지 않다고 적는다. 소실은 막지 못한다.
- **잘린 BPTT (Truncated BPTT)**: 시퀀스가 매우 길면 길이 $k$인 조각으로 나눠, 역전파는 조각 안에서만 하고 은닉 상태는 다음 조각으로 이어서 넘긴다. 메모리는 $T$ 대신 $k$에 비례하지만, $k$보다 먼 관계는 기울기로 배우지 못한다.
- **초기화**: $W_{hh}$를 직교 행렬로 초기화하면 특이값이 모두 1이라, 학습 초기에는 $W_{hh}$를 곱해도 길이가 커지지도 줄지도 않는다. 소실과 폭주의 경계에서 학습을 시작하는 셈이다.
- **패딩과 마스크 (Padding & Masking)**: 0장은 미니배치의 시퀀스 길이가 모두 $T$라고 두었지만, 실제 시퀀스는 길이가 제각각이다. 미니배치를 행렬 연산으로 한 번에 계산하려면 길이를 맞춰야 하므로, 가장 긴 길이에 맞춰 짧은 시퀀스 뒤를 채움 값(패딩)으로 채운다. 그리고 실제 시점이면 1, 채운 시점이면 0인 마스크 $m^{(b)}_t$를 손실에 곱해 채운 칸이 학습에 끼지 않게 한다.

  $$
\hat{J}(\theta) = \frac{1}{B}\sum_{b=1}^{B}\sum_{t=1}^{T} m^{(b)}_t\, \ell\big(\hat{y}^{(b)}_t, y^{(b)}_t\big)
$$

  모델이 길이에 묶인 것이 아니라 계산 편의를 위한 장치다. 다대일 구조라면 마지막 칸의 $h_T$ 대신 실제 마지막 시점의 은닉 상태를 써야 한다. 길이 차이가 크면 채운 칸에 계산이 낭비되므로, 길이가 비슷한 시퀀스끼리 묶어 미니배치를 만든다.
- **구조를 바꾸기**: 소실의 근본 원인은 기울기가 매 시점 곱셈으로 전해지는 것이다. LSTM(Hochreiter & Schmidhuber, 1997)은 곱셈 대신 덧셈으로 기울기가 흐르는 길(셀 상태)을 따로 만들어 이를 푼다. 다음 글에서 다룬다.

---

## 6. 요약 및 최종 정리

RNN의 핵심을 네 가지로 줄이면 다음과 같다.

1. 같은 셀의 반복: 셀 하나를 시점마다 같은 가중치로 반복하며, 은닉 상태 $h_t$에 지금까지 본 입력을 요약해 넘긴다.
2. BPTT: 시간축으로 펼친 그림에서의 역전파다. 모든 단계가 받은 기울기에 국소 기울기를 곱하는 같은 틀이고, 공유된 가중치는 갈래이므로 시점마다의 기여를 더한다.
3. 기울기 소실과 폭주: 과거로 갈수록 $\operatorname{diag}(1 - h_t \odot h_t)\, W_{hh}$가 반복해서 곱해져, $\gamma\, \sigma_{\max}(W_{hh}) < 1$이면 지수적으로 사라진다. 폭주는 이 값이 1보다 커야 일어난다.
4. 실전: 폭주는 기울기 자르기로 막고, 소실은 구조를 바꿔(LSTM) 푼다.

요즘 긴 시퀀스는 트랜스포머가 주로 다루지만, 신호가 한 스텝씩 들어오고 작은 메모리로 바로 답을 내야 하는 곳에서는 RNN 계열이 여전히 쓰인다. 상태 하나를 계속 고쳐 넘긴다는 생각 자체는 최근의 상태 공간 모델(S4, Mamba 등)로도 이어진다고 생각한다.

<!-- 학습 메모 (발행 전 삭제)
- 참고: Elman 1990 (Finding Structure in Time), Werbos 1990 (BPTT), Bengio, Simard, Frasconi 1994 (장기 의존성), Pascanu, Mikolov, Bengio 2013 (arXiv 1211.5063, 소실·폭주 조건과 기울기 자르기)
- Pascanu의 lambda_1은 절댓값이 가장 큰 고윳값으로 정의됨(ar5iv로 확인). 글은 특이값으로 썼고, 그 이유를 접기 블록에 밝힘
- 다음 글: LSTM (셀 상태로 덧셈 경로를 만드는 이유, 게이트)
-->
