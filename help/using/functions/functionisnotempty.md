---
product: adobe campaign
title: isNotEmpty
description: isNotEmpty 함수에 대해 알아봅니다.
badge: label="레거시" type="Informative"
feature: Journeys
role: Developer
level: Experienced
exl-id: 32bb3d72-7abe-4220-acae-f19a09f83657
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
feature_v2:
  - id: 7de3230f-9523-5ba5-8d5c-2313288b27ef
    internal-label: Journeys
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '37'
ht-degree: 21%
---
# isNotEmpty {#isNotEmpty}

매개 변수의 문자열이 비어 있지 않으면 true를 반환합니다.

## 카테고리

문자열

## 함수 구문

`isNotEmpty(<parameters>)`

## 매개변수

* 문자열

## 서명 및 반환된 유형

`isNotEmpty(<string>)`

부울 반환.

## 예

`isNotEmpty("")`

false를 반환합니다.

`isNotEmpty("hello")`

true를 반환합니다.
