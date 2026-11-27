---
product: adobe campaign
title: matchRegExp
description: matchRegExp 함수에 대해 알아봅니다.
badge: label="레거시" type="Informative"
exl-id: 751fdcde-0af5-4f98-8cea-aae3ebefdb04
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
source-git-commit: fb1fab0403c7e717d85ead842f3e4df7e34782c4
workflow-type: tm+mt
source-wordcount: '62'
ht-degree: 19%
---
# matchRegExp {#matchRegExp}

첫 번째 매개 변수의 문자열이 두 번째 매개 변수의 정규 표현식과 일치하면 true를 반환합니다. 자세한 내용은 [이 페이지](https://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html)를 참조하세요.

## 카테고리

문자열

## 함수 구문

`matchRegExp(<parameters>)`

## 매개변수

| 매개 변수 | 유형 |
|--- |--- |
| 문자열 | 문자열 |
| regexp | 문자열 |

## 서명 및 반환된 유형

`matchRegExp(<string>,<string>)`

부울 반환.

## 예

`matchRegExp("username@adobe.com", "*adobe")`

true를 반환합니다.
