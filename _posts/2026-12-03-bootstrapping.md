---
title: "Par · Spot · Forward 곡선 직접 만들기: 미국채 데이터로 해 본 Bootstrapping (Excel)"
date: 2026-12-03 20:00:00 +0900
categories: [프로젝트]
tags: [채권, 금리, 퀀트, CFA Lv.1, Excel]
math: true
---

CFA Level 1 Fixed Income을 공부하며 Par Curve, Spot Curve, Forward Curve의 개념을 익히고 실제 데이터로 정리해봤습니다.
이 글에서는 미국 재무부가 발표한 **2026년 12월 2일 기준 Par Rate**(만기 6개월, 1년, 2년, 3년, 5년, 7년, 10년, 20년, 30년)로 **부트스트래핑(Bootstrapping)**을 해서 Spot과 Forward를 구하고, 세 곡선이 어떻게 다른지 정리합니다.

---

> 📎 **실습 파일:** [ust-bootstrapping.xlsx 다운로드](/assets/files/ust-bootstrapping.xlsx)
> Curve 시트(발표 만기 9개 요약)와 Bootstrap 시트(0.5년 간격 60줄)로 구성되어 있습니다.
{: .prompt-info }

## 1. 한눈에 보는 결론

- 금리가 만기에 따라 **오르는 구간**에서는 **Par < Spot < Forward**, **내리는 구간**에서는 **Par > Spot > Forward** 순서가 나타납니다.
- 이 관계는 곡선 전체가 아니라 **구간마다** 성립합니다. 실제로 이번 데이터에서 20년 이후 금리가 꺾이자 30년 지점에서는 **Forward < Par < Spot**이 되었습니다.
- **부트스트래핑**은 Par Rate에서 만기별 **할인계수(DF)**를 짧은 만기부터 하나씩 풀어내는 방법입니다. Spot은 DF를 금리로 바꾼 값이고, Forward는 DF 두 개의 비율로 계산합니다.

## 2. Par Curve: 재무부가 발표하는 출발점

### 2-1. Par Rate란?

Par Rate는 채권의 모든 현금흐름을 **하나**의 금리로 할인했을 때, 그 합이 액면가(par value)와 같아지게 하는 금리입니다. 이 Par Rate를 만기별로 이은 것이 Par Curve입니다.

미국채는 1년 이하 단기채(T-bill)는 쿠폰 없이 액면가보다 싸게 발행되는 무이표채로, 중·장기채(T-note, T-bond)는 6개월마다 이자를 지급하는 반기(semiannual) 이표채로 구분됩니다. 미국 재무부의 Par Curve는 모든 만기를 반기 이표채 기준으로 맞춰 발표하기 때문에, 이 글에서도 같은 기준으로 계산했습니다.

$$
P = \sum_{k=1}^{n} \frac{\frac{cF}{2}}{\left(1+\frac{y}{2}\right)^{k}} + \frac{F}{\left(1+\frac{y}{2}\right)^{n}}, \qquad n = 2T
$$

- $$P$$: 현재가치(Present Value), $$F$$: 액면가(Face Value)
- $$c$$: 연 쿠폰 금리(Coupon Rate), $$y$$: 연 만기수익률(YTM)
- $$T$$: 만기(년), $$n$$: 쿠폰 지급 횟수

$$P = F$$는 $$y = c$$일 때만 성립합니다. 즉, Par Rate는 그 채권의 YTM이면서 쿠폰 금리입니다. 하지만 쿠폰 금리는 발행 때 고정되고 YTM은 시장금리를 따라 움직이기 때문에, 시간이 지나며 쿠폰 금리가 YTM보다 높으면 가격이 액면가보다 비싼 프리미엄(premium) 채권, 낮으면 액면가보다 싼 할인(discount) 채권이 됩니다.

### 2-2. 예시: 2년 Par Rate 채권

미국 재무부 홈페이지의 Daily Treasury Par Yield Curve Rates에서 2026년 데이터를 CSV로 받아 Excel Power Query로 불러왔습니다. 이 글에서는 2026년 12월 2일 값을 사용했습니다.

{% comment %}
![재무부 Par Rate 데이터](/assets/img/posts/ust-bootstrapping/treasury-data.png){: w="800" .shadow }
_Power Query로 불러온 재무부 Par Rate (2026년)_

{% endcomment %}

| 6M | 1Y | **2Y** | 3Y | 5Y | 7Y | 10Y | 20Y | 30Y |
|---|---|---|---|---|---|---|---|---|
| 4.52% | 4.72% | **4.86%** | 4.88% | 4.91% | 4.98% | 5.07% | 5.46% | 5.42% |
{: style="width: auto; min-width: auto; margin: 0 auto;"}

Par Rate가 4.86%, 액면가가 100이고 반기 쿠폰 2.43이 0.5년마다 지급되는 2년 만기 채권의 현재가치는 이 수식으로 나타낼 수 있습니다.

$$
100 = \frac{2.43}{1.0243} + \frac{2.43}{1.0243^{2}} + \frac{2.43}{1.0243^{3}} + \frac{102.43}{1.0243^{4}}
$$

| 횟수 | 시점 | 현금흐름 | 할인 | 현재가치 |
|---|---|---|---|---|
|1| 0.5년 | 2.43 | $$1.0243^{1}$$ | 2.372 |
|2| 1년 | 2.43 | $$1.0243^{2}$$ | 2.316 |
|3| 1.5년 | 2.43 | $$1.0243^{3}$$ | 2.261 |
|4| 2년 | 102.43 | $$1.0243^{4}$$ | 93.051 |
| **합계** | | | | **100.000** |

{: style="width: auto; min-width: auto; margin: 0 auto;"}

이와 같이 채권의 쿠폰 금리와 Par Rate가 같으면 현재가치와 액면가가 동일함을 볼 수 있습니다.

### 2-3. 미국채의 관행: BEY 그리고 EAR

2-2의 반기 수익률 2.43%를 두 번 복리로 쌓으면 1년 동안의 실제 수익률(EAR, 실효 연이율)은 $$1.0243^{2} - 1 = 4.919\%$$로, 표시된 4.86%보다 높습니다. 4.86%는 반기 수익률에 단순히 2를 곱한 값이고, 이 표시 방식을 BEY(bond-equivalent yield)라고 합니다.

미국채가 EAR 대신 BEY를 쓰는 이유는 두 가지입니다.

1. **쿠폰 금리와 단위가 같아집니다.** 쿠폰 금리도 반기 쿠폰에 2를 곱해 표시하기 때문에, 수익률도 같은 방식으로 써야 Par 채권에서 쿠폰 금리 = YTM이 그대로 성립합니다.
2. **쿠폰이 없는 단기채(T-bill)와 비교할 수 있습니다.** T-bill은 액면가 기준, 1년 360일로 계산한 할인율로 표시됩니다. 이를 가격 기준, 365일로 바꿔 이표채와 같은 기준에 맞춘 것이 BEY입니다. 따라서 재무부는 단기채부터 장기채까지 하나의 곡선으로 나타낼 수 있습니다.

대신 이자 지급 횟수가 다른 상품이나 다른 종류의 증권과 비교할 때는 EAR로 바꾸는 것이 적절합니다. 이 글에서는 미국채의 Par, Spot, Forward를 비교하므로 BEY 기준으로 설명하겠습니다.


## 3. 보간법(Interpolation): 빈 만기를 채우는 두 번의 추정

### 3-1. 보간법이란?

보간법은 이미 알고 있는 점들 사이에 있는 값을 추정해 채우는 방법입니다. 실제 국채는 만기가 정확히 5년, 7년으로 떨어지기보다 4.75년, 6.99년처럼 제각각이기 때문에, 원하는 만기의 수익률을 얻으려면 보간이 필요합니다.

보간법에는 여러 종류가 있습니다. 가장 간단한 직선 보간(linear interpolation)은 두 점을 직선으로 잇고, 그 사이의 값을 거리에 비례해 구합니다.

$$
Y(t) = Y_{lo} + (Y_{hi} - Y_{lo}) \times \frac{t - t_{lo}}{t_{hi} - t_{lo}}
$$

- $$t$$: 구하려는 만기 (예: 1.5년)
- $$t_{lo}, t_{hi}$$: $$t$$를 양옆에서 감싸는 아는 만기 (예: 1년, 2년)
- $$Y_{lo}, Y_{hi}$$: 그 두 만기의 수익률 (예: 4.72%, 4.86%)

### 3-2. 예시: 1.5년 Par Rate 구하기

데이터에 없는 1.5년 Par Rate를 1년(4.72%)과 2년(4.86%)의 값으로 직선 보간해 추정해 봅니다.

$$
Y(1.5) = 4.72\% + (4.86\% - 4.72\%) \times \frac{1.5 - 1}{2 - 1} = 4.79\%
$$

1.5년은 1년과 2년의 정가운데이므로, 1.5년 Par Rate도 두 수익률의 정가운데인 4.79%가 됩니다.

재무부는 Par Rate를 만들 때 직선 보간이 아닌, 최근 발행된 국채들로 Forward 금리를 구한 뒤 이를 매끄럽게 잇는 monotone convex 보간 방식을 사용합니다. 이 글에서는 계산이 간단한 직선 보간으로 빈 만기를 채웠고, 이 값은 4장에서 할인계수(DF)를 구할 때 쓰입니다.


{% comment %}

출처: U.S. Department of the Treasury, [Treasury Yield Curve Methodology](https://home.treasury.gov/policy-issues/financing-the-government/interest-rate-statistics/treasury-yield-curve-methodology)

{% endcomment %}

## 4. 할인계수(DF)와 부트스트래핑(Bootstrapping)

### 4-1. Discount Factor(DF)란?
DF는 $$t$$년 뒤에 받는 1달러의 현재가치입니다. 그 만기의 Spot Rate $$S_t$$로 한 번에 할인한 값이므로, DF를 알면 Spot Rate도 구할 수 있습니다.

$$
DF_t = \frac{1}{(1 + \frac{S_t}{2})^{2t}}
$$

문제는 시장에서 보이는 것이 Spot Rate가 아니라 Par Rate라는 점입니다. 그래서 Par Rate에서 DF를 먼저 뽑아내야 하고, 이때 쓰는 방법이 부트스트래핑입니다.

### 4-2. 부트스트래핑
부트스트래핑은 짧은 만기의 DF부터 구하고, 이미 구한 DF를 이용해 다음 만기의 DF를 푸는 방법입니다. 액면가를 1로 두면, Par 채권은 가격이 1이므로 다음 식이 성립합니다.

$$
1 = \underbrace{\frac{c}{2}\left(DF_{0.5} + DF_{1} + \cdots + DF_{T-0.5}\right)}_{\text{이전 DF로 할인한 쿠폰의 합}} + \underbrace{\left(1 + \frac{c}{2}\right)}_{\text{마지막 쿠폰 + 원금}} DF_{T}
$$

따라서,

$$
DF_{T} = \frac{1 - \frac{c}{2}\left(DF_{0.5} + DF_{1} + \cdots + DF_{T-0.5}\right)}{1 + \frac{c}{2}}
$$

- **0.5년 만기 채권** (Par 4.52%): 현금흐름이 만기 한 번뿐이므로 $$DF_{0.5} = \frac{1-0}{1 + 0.0452/2} = 0.97790$$
- **1년 만기 채권** (Par 4.72%): 0.5년 쿠폰은 방금 구한 $$DF_{0.5}$$로 할인하고, 남은 $$DF_1$$을 풉니다.

$$
DF_{1} = \frac{1 - 0.0236 \times 0.97790}{1.0236} = 0.95440
$$

- **2년 만기 채권** (Par 4.86%)

$$
DF_{2} = \frac{1 - 0.0243 \times \left(DF_{0.5} + DF_{1} + DF_{1.5}\right)}{1.0243}
$$

2년 만기 채권은 $$DF_{1.5}$$을 필요로 하고, $$DF_{1.5}$$은 1.5년 Par Rate를 필요로 합니다. 여기에 3장에서 보간법으로 구한 Par Rate 4.79%를 사용합니다.

$$
DF_{1.5} = \frac{1 - 0.02395 \times (0.97790 + 0.95440)}{1.02395} = 0.93141
$$

$$
DF_{2} = \frac{1 - 0.0243 \times (0.97790 + 0.95440 + 0.93141)}{1.0243} = 0.90834
$$


같은 방식으로 30년까지 60개의 DF를 차례로 구해 총 60개의 DF를 엑셀에 저장합니다.

## 5. Spot Curve

### 5-1. Spot Rate(현물이자율)란?

Spot Rate는 미래의 특정 시점에 단 한 번 지급되는 무이표채(Zero-coupon bond)의 수익률입니다. 2-1의 Par Rate 식과 비교하면 다음과 같습니다.

$$
P = \sum_{k=1}^{n} \frac{\frac{cF}{2}}{\left(1+\frac{S_{t_k}}{2}\right)^{k}} + \frac{F}{\left(1+\frac{S_{t_n}}{2}\right)^{n}}, \qquad n = 2T
$$

Par Rate는 하나의 이표채에서 모든 현금흐름을 하나의 금리로 할인하지만, Spot Rate는 각 시점의 현금흐름을 그 시점에 해당하는 각각의 금리로 할인합니다.

위 식에는 모르는 Spot Rate가 여러 개 있어 바로 풀 수 없습니다. 그래서 4장에서 부트스트래핑으로 구한 DF를 이용하고, 4-1의 DF 식을 Spot Rate에 대해 거꾸로 풉니다.

$$
S_{t} = 2\left(DF_{t}^{-\frac{1}{2t}} - 1\right)
$$

### 5-2. 예시

2-2의 2년 Par 채권(쿠폰 2.43)을 그대로 사용합니다.

$$
100 = \frac{2.43}{\left(1+\frac{S_{0.5}}{2}\right)} + \frac{2.43}{\left(1+\frac{S_1}{2}\right)^{2}} + \frac{2.43}{\left(1+\frac{S_{1.5}}{2}\right)^{3}} + \frac{102.43}{\left(1+\frac{S_2}{2}\right)^{4}}
$$

4장에서 구한 DF는 다음과 같습니다.

| 만기 $$t$$ | 0.5년 | 1년 | 1.5년 | 2년 |
|---|---|---|---|---|
| $$DF_t$$ | 0.97790 | 0.95440 | 0.93141 | 0.90834 |
{: style="width: auto; min-width: auto; margin: 0 auto;"}

- \$$S_{0.5} = 2\left(0.97790^{-1} - 1\right) = 4.520\%$$
- \$$S_1 = 2\left(0.95440^{-\frac{1}{2}} - 1\right) = 4.722\%$$
- \$$S_{1.5} = 2\left(0.93141^{-\frac{1}{3}} - 1\right) = 4.794\%$$
- \$$S_2 = 2\left(0.90834^{-\frac{1}{4}} - 1\right) = 4.865\%$$

## 6. Forward Curve

### 6-1. Forward Rate(선도이자율)란?
Forward Rate는 미래의 특정 시점($$i$$년)부터 일정 기간($$j$$년) 동안 적용될 금리를 오늘의 Spot Rate로부터 계산한 값이며, 관행적으로 $$F_{i,j}$$로 나타내거나 $$i$$y$$j$$y로 나타내기도 합니다.

$$i+j$$년 동안 Spot Rate로 한 번에 투자한 결과와, $$i$$년 Spot Rate로 투자한 뒤 Forward Rate로 이어서 투자한 결과는 같아야 합니다.

$$
(1 + S_{i+j})^{i+j} = (1 + S_i)^{i} (1 + F_{i,j})^{j}
$$

따라서,

$$
F_{i,j} = \left(\frac{(1 + S_{i+j})^{i+j}}{(1 + S_i)^{i}}\right)^{\frac{1}{j}} - 1
$$

미국채 금리는 반기 복리 기준이므로,

$$
F_{i,j} = 2\left[\left(\frac{\left(1 + \frac{S_{i+j}}{2}\right)^{2(i+j)}}{\left(1 + \frac{S_i}{2}\right)^{2i}}\right)^{\frac{1}{2j}} - 1\right]
$$

4-1에서 DF와 Spot Rate의 관계 $$DF_t = \frac{1}{(1 + \frac{S_t}{2})^{2t}}$$를 이용하면, 위 식의 분자와 분모는 각각 $$\frac{1}{DF_{i+j}}$$, $$\frac{1}{DF_i}$$가 됩니다.

$$
F_{i,j} = 2\left[\left(\frac{DF_i}{DF_{i+j}}\right)^{\frac{1}{2j}} - 1\right]
$$

따라서 Forward Rate는 DF 두 개만으로도 계산할 수 있습니다.

### 6-2. 예시
$$
F_{1,1} = 2\left[\left(\frac{\left(1 + \frac{S_{2}}{2}\right)^{4}}{\left(1 + \frac{S_1}{2}\right)^{2}}\right)^{\frac{1}{2}} - 1\right]
$$

$$
F_{1,1} = 2\left[\left(\frac{\left(1 + \frac{4.865\%}{2}\right)^{4}}{\left(1 + \frac{4.722\%}{2}\right)^{2}}\right)^{\frac{1}{2}} - 1\right] = 5.008\%
$$

DF로 계산해도 같은 값이 나옵니다.

$$
F_{1,1} = 2\left[\left(\frac{DF_1}{DF_2}\right)^{\frac{1}{2}} - 1\right] = 2\left[\left(\frac{0.95440}{0.90834}\right)^{\frac{1}{2}} - 1\right] = 5.008\%
$$

## 7. 세 곡선의 결과

### 7-1. 결과 비교


|Rate | 6M | 1Y | **2Y** | 3Y | 5Y | 7Y | 10Y | 20Y | 30Y |
|---|---|---|---|---|---|---|---|---|---|
|Par| 4.52% | 4.72% | **4.86%** | 4.88% | 4.91% | 4.98% | 5.07% | 5.46% | 5.42% |
|Spot| 4.520% | 4.722% | **4.865%** | 4.884% | 4.915% | 4.994% | 5.099% | 5.65% | 5.506% |

{: style="width: auto; min-width: auto; margin: 0 auto;"}

Rate | 6M Spot | 0.5y0.5y | 1y1y | 2y1y | 3y2y | 5y2y | 7y3y | 10y10y | 20y10y |
|---|---|---|---|---|---|---|---|---|---|
|Forward| 4.520% | 4.925% | **5.008%** | 4.923% | 4.961% | 5.190% | 5.345% | 6.203% | 5.217% |


![Par, Spot, Forward Curve](/assets/img/posts/ust-bootstrapping/Par_Spot_Forward_Curve.png){: w="800" .shadow }
_2026년 12월 2일 미국채 Par · Spot · Forward Curve (Forward는 구간이 끝나는 만기에 표시)_



### 7-2. 한계와 다음 단계

