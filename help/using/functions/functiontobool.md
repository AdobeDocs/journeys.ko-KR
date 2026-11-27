---
product: adobe campaign
title: toBool
description: toBool 함수에 대해 알아보기
badge: label="레거시" type="Informative"
exl-id: 490144c2-1ecd-4772-ab15-e23b1b7d8f0c
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
source-git-commit: fb1fab0403c7e717d85ead842f3e4df7e34782c4
workflow-type: tm+mt
source-wordcount: '76'
ht-degree: 13%
---
# toBool {#toBool}

인수 유형에 따라 인수 값을 부울 값으로 변환합니다.

* From string: 문자열 값을 부울로 변환하고 문자열 값이 &quot;true&quot;이면 &quot;true&quot;를 반환하고 그렇지 않으면 false를 반환합니다
* 숫자에서: 숫자 값이 0이 아니면 true이고, 그렇지 않으면 false입니다

## 카테고리

전환

## 함수 구문

`toBool(<parameter>)`

## 매개변수

* decimal
* 부울
* 문자열
* 정수

## 서명 및 반환된 유형

`toBool(<decimal>)`

`toBool(<boolean>)`

`toBool(<string>)`

`toBool(<integer>)`

부울 반환.

## 예시

`toBool("true")`

`toBool(1)`

true를 반환합니다.

`toBool("this is not a boolean")`

false를 반환합니다.
