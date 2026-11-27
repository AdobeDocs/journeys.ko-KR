---
product: adobe campaign
title: endWith
description: endWith 함수에 대해 알아보기
badge: label="레거시" type="Informative"
exl-id: 6eee6057-1daf-4b9d-ae94-2b35843e3a49
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
source-git-commit: fb1fab0403c7e717d85ead842f3e4df7e34782c4
workflow-type: tm+mt
source-wordcount: '44'
ht-degree: 27%
---
# endWith {#endWith}

두 번째 매개 변수가 첫 번째 매개 변수의 접미사인 경우 true를 반환합니다.

## 카테고리

문자열

## 함수 구문

`endWith(<parameters>)`

## 매개변수

| 매개 변수 | 유형 |
|-----------|------------------|
| 문자열 | 문자열 |
| 접미사 | 문자열 |

## 서명 및 반환된 유형

`endWith(<string>,<string>)`

부울 반환.

## 예

`endWith("Hello World", "World")`

true를 반환합니다.

`endWith("Hello World", "Hello")`

false를 반환합니다.
