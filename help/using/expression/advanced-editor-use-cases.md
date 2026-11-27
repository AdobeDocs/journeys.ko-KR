---
product: adobe campaign
title: 고급 표현식 편집기 사용
description: 고급 표현식을 작성하는 방법에 대해 알아보기
badge: label="레거시" type="Informative"
feature: Journeys
role: Developer
level: Experienced
exl-id: 724ae59e-d1b5-4de9-b140-d37064e22ac6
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
source-wordcount: '555'
ht-degree: 10%
---
# 고급 표현식 예


>[!CAUTION]
>
>**Adobe Journey Optimizer를 찾고 계신가요**? [여기](https://experienceleague.adobe.com/ko/docs/journey-optimizer/using/ajo-home){target="_blank"}를 클릭하여 Journey Optimizer 설명서를 확인할 수 있습니다.
>
>
>_이 설명서는 Journey Optimizer로 대체된 이전 Journey Orchestration 자료를 참조합니다. Journey Orchestration 또는 Journey Optimizer 액세스에 대한 질문이 있는 경우 계정 팀에 문의하십시오._


고급 표현식 편집기를 사용하여 여정에서 사용자를 필터링할 수 있는 조건을 만들 수 있습니다. 이러한 조건을 사용하면 여정에서 다시 타깃팅할 수 있도록 시간, 날짜, 위치, 기간 또는 장바구니 구매 또는 포기와 같은 작업을 타깃팅할 수 있습니다.

>[!NOTE]
>
>이벤트는 @으로 시작하며 데이터 소스는 #으로 시작합니다.

## 경험 이벤트에 대한 조건 구축

고급 표현식 편집기는 구매 목록 또는 과거 메시지 클릭과 같은 시계열에 대한 쿼리를 수행해야 합니다. 이러한 쿼리는 단순 편집기를 사용하여 수행할 수 없습니다.

경험 이벤트는 Adobe Experience Platform에서 역시간 순서로 컬렉션으로 검색됩니다. 따라서 다음과 같습니다.

* 첫 번째 함수는 가장 최근 이벤트를 반환합니다.
* last 함수는 가장 오래된 함수를 반환합니다.

예를 들어 지난 7일 동안 장바구니 포기를 통해 고객이 스토어에 가까워지면 스토어에 있는 원하는 항목에 대한 오퍼와 함께 메시지를 보내기 위해 고객을 타겟팅한다고 가정해 보겠습니다.

**다음 조건을 만들어야 합니다.**

우선 온라인 매장을 찾아보았지만 지난 7일 동안 주문이 확정되지 않은 고객을 대상으로 했다.

<!--
**This expression looks for a specified value in a string value:**

`In ("addToCart", #{field reference from experience event})`
-->

**이 식은 지난 7일 동안 지정한 이 사용자의 모든 이벤트를 찾습니다.**

그런 다음 completePurchase로 변환되지 않은 모든 addtocart 이벤트를 선택합니다.

>[!NOTE]
>
>표현식에 필드를 빠르게 삽입하려면 편집기의 왼쪽 패널에서 필드를 두 번 클릭합니다.

지정된 타임스탬프가 날짜 시간 값으로 작동하고 있으며 두 번째는 일 수입니다.

```json
        in( "addToCart", #{ExperiencePlatformDataSource
                        .ExperienceEventFieldGroup
                        .experienceevent
                        .all(
                        inLastDays(currentDataPackField.timestamp, 7 ))
                        .productData
                        .productInteraction})
        and
        not(in( "completePurchase", #{ExperiencePlatformDataSource
                        .ExperienceEventFieldGroup
                        .experienceevent
                        .all(
                        inLastDays(currentDataPackField.timestamp, 7 ))
                        .productData
                        .productInteraction}))
```

이 표현식은 부울을 반환합니다.

**이제 제품의 재고 여부를 확인하는 식을 만들어 보겠습니다**

* Inventory에서 이 표현식은 제품의 수량 필드를 찾고 0보다 커야 한다고 지정합니다.

`#{Inventory.fieldgroup3.quantity} > 0`

* 오른쪽에서 필요한 값이 지정됩니다. 여기에서는 이벤트 &quot;ArriveLumaStudio&quot;의 위치에서 매핑된 스토어의 위치를 검색해야 합니다.

`#{ArriveLumaStudio._acpevangelists1.location.location}`

* `first` 함수를 사용하여 가장 최근의 &quot;addToCart&quot; 상호 작용을 검색하는 SKU를 지정하십시오.

  ```json
      #{ExperiencePlatformDataSource
                      .ExperienceEventFieldGroup
                      .experienceevent
                      .first(
                      currentDataPackField
                      .productData
                      .productInteraction == "addToCart"
                      )
                      .SKU}
  ```

여기에서 제품이 스토어에 없는 경우 여정에 다른 경로를 추가하고 참여 오퍼와 함께 알림을 전송할 수 있습니다. 이에 따라 메시지를 구성하고 개인화 데이터를 사용하여 메시지 타겟을 향상시킵니다.

## 고급 표현식 편집기를 사용한 문자열 조작의 예

**조건**

이 조건은 &quot;Arlington&quot;에서 트리거된 지오펜스 이벤트만 검색합니다.

```json
        @{GeofenceEntry
                    .placeContext
                    .POIinteraction
                    .POIDetail
                    .name} == "Arlington"
```

설명: 이는 엄격한 문자열 비교(대/소문자 구분)입니다. `Is sensitive`이(가) 선택된 상태에서 `equal to`을(를) 사용하는 단순 모드의 쿼리와 같습니다.

`Is sensitive`을(를) 선택 취소한 동일한 쿼리는 고급 모드에서 다음 식을 생성합니다.

```json
        equalIgnoreCase(@{GeofenceEntry
                        .placeContext
                        .POIinteraction
                        .POIDetail
                        .name}, "Arlington")
```

**작업에서**

다음 표현식을 사용하면 작업 개인화 필드에서 CRM ID를 정의할 수 있습니다.

```json
substr(
   @{MobileAppLaunch
   ._myorganization
   .identification
   .crmid},
   1, 
   lastIndexOf(
     @{MobileAppLaunch
     ._myorganization
     .identification
     .crmid},
     '}'
   )
)
```

설명: 이 예제에서는 `substr` 및 `lastIndexOf` 함수를 사용하여 모바일 앱 실행 이벤트와 함께 전달된 CRM ID를 둘러싸는 중괄호를 제거합니다.

고급 표현식 편집기를 사용하는 방법에 대한 자세한 내용은 [이 비디오](https://experienceleague.adobe.com/docs/platform-learn/tutorials/journey-orchestration/create-a-journey.html?lang=ko)를 시청하십시오.
