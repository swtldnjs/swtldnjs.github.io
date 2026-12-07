---
title: "Par · Spot · Forward 곡선 직접 만들기: 미국채 데이터로 해 본 부트스트래핑 (Excel)"
date: 2026-12-03 20:00:00 +0900
categories: [프로젝트]
tags: [채권, 금리, 퀀트, CFA Lv.1, Excel]
math: true
---

CFA Level 1 Fixed Income을 공부하며 Par Curve, Spot Curve, Forward Curve의 개념을 익히고 실제 데이터로 정리해봤습니다.
이 글에서는 미국 재무부가 발표한 **2026년 12월 2일 기준 Par 수익률**(만기 6개월, 1년, 2년, 3년, 5년, 7년, 10년, 20년, 30년)로 **부트스트래핑(Bootstrapping)**을 해서 Spot과 Forward를 구하고, 세 곡선이 어떻게 다른지 정리합니다.

---

> 📎 **실습 파일:** [ust-bootstrapping.xlsx 다운로드](/assets/files/ust-bootstrapping.xlsx)
> Curve 시트(발표 만기 9개 요약)와 Bootstrap 시트(0.5년 간격 60줄)로 구성되어 있습니다.
{: .prompt-info }

## 1. 한눈에 보는 결론

- 금리가 만기에 따라 **오르는 구간**에서는 **Par < Spot < Forward**, **내리는 구간**에서는 **Par > Spot > Forward** 순서가 나타납니다.
- 이 관계는 곡선 전체가 아니라 **구간마다** 성립합니다. 실제로 이번 데이터에서 20년 이후 금리가 꺾이자 30년 지점에서는 **Forward < Par < Spot**이 되었습니다.
- **부트스트래핑**은 Par 수익률에서 만기별 **할인계수(DF)**를 짧은 만기부터 하나씩 풀어내는 방법입니다. Spot은 DF를 금리로 바꾼 값이고, Forward는 DF 두 개의 비율로 계산합니다.
