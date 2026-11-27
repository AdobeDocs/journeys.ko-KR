---
product: adobe campaign
title: inLastHours
description: inLastHours 함수에 대해 알아보기
badge: label="레거시" type="Informative"
exl-id: 9baeb836-e029-4e19-b08e-7b7b5f27ff8f
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
source-git-commit: fb1fab0403c7e717d85ead842f3e4df7e34782c4
workflow-type: tm+mt
source-wordcount: '46'
ht-degree: 21%
---
# inLastHours {#inLastHours}

지정된 날짜 시간이 지금부터 델타 시간 사이인 경우 true를 반환합니다.

## 카테고리

일자

## 함수 구문

`inLastHours(<dateTime>,<delta>)`

## 매개변수

| 매개 변수 | 유형 |
|-----------|------------------|
| 날짜 시간 | dateTime |
| 델타 | 정수 |

## 서명 및 반환된 유형

`inLastHours(<dateTime>,<integer>)`

부울 반환.

## 예시

`inLastHours(toDateTime('2019-12-12T01:11:00Z'), 4)`

true를 반환합니다.

`inLastHours(@{MyEvent.timestamp}, 4)`

true를 반환합니다.
