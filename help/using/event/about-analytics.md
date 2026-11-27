---
product: adobe campaign
title: Adobe Analytics 데이터
description: Adobe Analytics 데이터를 활용하는 방법 알아보기
badge: label="레거시" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: e9b128be-9411-4b68-935e-4cc09eae3ef6
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
feature_v2:
  - id: 7de3230f-9523-5ba5-8d5c-2313288b27ef
    internal-label: Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '247'
ht-degree: 21%
---
# Adobe Analytics 데이터 활용{#analytics-data}


>[!CAUTION]
>
>**Adobe Journey Optimizer를 찾고 계신가요**? [여기](https://experienceleague.adobe.com/ko/docs/journey-optimizer/using/ajo-home){target="_blank"}를 클릭하여 Journey Optimizer 설명서를 확인할 수 있습니다.
>
>
>_이 설명서는 Journey Optimizer로 대체된 이전 Journey Orchestration 자료를 참조합니다. Journey Orchestration 또는 Journey Optimizer 액세스에 대한 질문이 있는 경우 계정 팀에 문의하십시오._


>[!NOTE]
>
>이 섹션은 Adobe Analytics 데이터를 사용해야 하는 규칙 기반 이벤트 및 고객에게만 적용됩니다.

이미 플랫폼에 캡처 및 스트리밍 되고 있는 모든 Adobe Analytics 행동 이벤트 데이터를 활용하여 고객을 위한 여정을 트리거하고 경험을 자동화할 수 있습니다.

이를 수행하려면 Adobe Experience Platform에서 활용할 보고서 세트를 활성화해야 합니다.

1. Adobe Experience Platform에서 **[!UICONTROL Sources]**&#x200B;을(를) 선택한 다음 Adobe Analytics 섹션에서 **[!UICONTROL Add data]**&#x200B;을(를) 선택합니다. 사용 가능한 Adobe Analytics 보고서 세트 목록이 표시됩니다.

1. 활성화할 보고서 세트를 선택하고 **[!UICONTROL Next]**&#x200B;을(를) 클릭한 다음 **[!UICONTROL Finish]**&#x200B;을(를) 클릭합니다.

1. 소스 데이터 ID를 Alpha 프로그램 담당자와 공유합니다.

이렇게 하면 해당 보고서 세트에 대한 Analytics 소스 커넥터가 활성화됩니다. 데이터가 들어올 때마다 경험 이벤트로 변환되어 Adobe Experience Platform으로 전송됩니다.

![](../assets/alpha-event9.png)

Adobe Analytics 소스 커넥터에 대한 자세한 내용은 [설명서](https://experienceleague.adobe.com/docs/experience-platform/sources/connectors/adobe-applications/analytics.html?lang=ko) 및 [자습서](https://experienceleague.adobe.com/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics.html?lang=ko)를 참조하세요.
