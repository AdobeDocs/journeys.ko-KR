---
product: adobe campaign
title: inNextMonths
description: inNextMonths 함수에 대해 알아보기
badge: label="레거시" type="Informative"
exl-id: b5e8d514-a24d-42a2-b422-ec5d6617048a
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
source-git-commit: fb1fab0403c7e717d85ead842f3e4df7e34782c4
workflow-type: tm+mt
source-wordcount: '45'
ht-degree: 22%
---
# inNextMonths {#inNextMonths}

지정된 date 또는 dateTime이 now와 now + delta 개월 사이에 있으면 true를 반환합니다.

## 카테고리

일자

## 함수 구문

`inNextMonths(<dateTime>,<delta>)`

## 매개변수

| 매개 변수 | 유형 |
|-----------|------------------|
| 날짜 시간 | dateTime |
| 델타 | 정수 |

## 서명 및 반환된 유형

`inNextMonths(<dateTime>,<integer>)`

부울 반환.

## 예시

`inNextMonths(toDateTime('2020-01-12T01:11:00Z'), 4)`

true를 반환합니다.
