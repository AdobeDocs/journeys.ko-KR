---
product: adobe campaign
title: 문제 해결
description: 문제 해결에 대해 자세히 알아보기
badge: label="레거시" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: c678ba01-c868-49f2-99f3-1abe0302779e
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
source-wordcount: '1092'
ht-degree: 87%
---
# 문제 해결{#concept_nlv_bcv_2fb}


>[!CAUTION]
>
>**Adobe Journey Optimizer를 찾고 계신가요**? [여기](https://experienceleague.adobe.com/ko/docs/journey-optimizer/using/ajo-home){target="_blank"}를 클릭하여 Journey Optimizer 설명서를 확인할 수 있습니다.
>
>
>_이 설명서는 Journey Optimizer로 대체된 이전 Journey Orchestration 자료를 참조합니다. Journey Orchestration 또는 Journey Optimizer 액세스에 대한 질문이 있는 경우 계정 팀에 문의하십시오._



이 섹션에서는 테스트 또는 게시 전에 여정 문제를 해결하는 방법에 대해 알아봅니다. 아래 나열된 모든 검사는 여정이 테스트 모드에 있거나 여정이 라이브 상태일 때 수행할 수 있습니다. 테스트 모드에서 아래의 모든 검사를 수행한 후에 게시를 진행하는 것이 좋습니다. [이 페이지](../building-journeys/testing-the-journey.md)를 참조하십시오.

## 테스트하기 전에 오류 확인{#section_h3q_kqk_fhb}

여정을 테스트하고 게시하기 전에 모든 활동이 올바르게 구성되었는지 확인하십시오. 시스템에서 오류가 계속 감지되면 테스트나 게시를 수행할 수 없습니다.

오류는 캔버스의 활동 자체에 표시되는 경고 기호로 나타납니다. 커서를 느낌표 위에 놓으면 오류 메시지가 표시됩니다. 활동을 클릭하면 오류가 발생한 줄이 경고와 함께 표시됩니다. 예를 들어 필수 필드가 비어 있으면 오류가 표시됩니다.

![](../assets/journey63.png)

예를 들어 캔버스에서 두 활동이 끊어져 있으면 경고가 표시됩니다.

![](../assets/canvas-disconnected.png)

**[!UICONTROL Test]** 토글 및 **[!UICONTROL Publish]** 버튼 옆에 경고 기호가 표시될 수 있습니다. 이 경고 표시는 시스템에서 감지된 오류를 표시하며 테스트 모드가 활성화되거나 여정이 게시되는 것을 방지합니다. 대부분의 경우 시스템에서 감지된 오류는 활동에서 확인할 수 있는 오류와 연결되어 있지만, 때로는 다른 문제와 연결되어 있습니다. 그럴 경우에는 오류를 표시하고 오류 설명을 통해 문제를 파악할 수 있습니다. 문제를 파악할 수 없는 경우 세부 정보를 복사하여 관리자나 지원 팀에 보낼 수 있습니다. 테스트를 차단하는 오류와 게시를 차단하는 오류는 비슷합니다.

시스템에서는 오류와 경고의 두 가지 문제를 감지합니다. 오류는 게시 및 테스트 활성화를 차단합니다. 경고는 테스트 활성화 또는 게시를 차단하지 않는 잠재적인 문제를 나타냅니다. 문제에 대한 설명과 ERR_XXX_XXX 유형의 문제 로그 ID가 표시됩니다. 이 정보는 기술 지원 팀에서 문제를 파악하는 데 도움이 됩니다.

**[!UICONTROL Test]** 토글 및 **[!UICONTROL Publish]** 버튼 옆의 기호에 두 가지 색상이 표시될 수 있습니다. 오류의 경우 기호가 빨간색으로 표시됩니다. 경고의 경우 주황색으로 표시됩니다.

![](../assets/journey75.png)

여정에서 전체적으로 발생하는 오류와 경고가 목록에 먼저 나타납니다. 특정 활동과 관련된 오류와 경고는 그 뒤에 활동 순서별로 또는 여정 내 등장 순서별로 왼쪽에서 오른쪽으로 나열됩니다. **[!UICONTROL Copy details]** 버튼은 지원 팀이 문제를 해결하는 데 사용할 수 있는 여정 관련 기술 정보를 복사합니다.

작업 또는 조건에 오류가 발생하면 개별 여정이 중지됩니다. 이 작업을 계속 진행할 수 있는 유일한 방법은 **[!UICONTROL Add an alternative path in case of a timeout or an error]** 상자를 선택하는 것입니다 . [이 섹션](../building-journeys/using-the-journey-designer.md#paths)을 참조하십시오.

## 이벤트가 제대로 전송되었는지 확인{#section_rqz_11t_dgb}

여정의 시작점은 항상 이벤트입니다. Postman과 같은 도구를 사용하여 테스트를 수행할 수 있습니다.

이러한 도구를 통해 보내는 API 호출이 올바르게 전송되었는지 여부를 확인할 수 있습니다. 오류가 반환되면 호출에 문제가 있는 것입니다. 페이로드, 헤더(특히 조직 ID) 및 대상 URL을 다시 확인하십시오. 어떤 URL을 호출해야 하는지 관리자에게 물어볼 수 있습니다.

이벤트는 소스에서 [!DNL Journey Orchestration]으로 직접 푸시되지 않습니다. [!DNL Journey Orchestration]은(는) Adobe Experience Platform의 수집 API 스트리밍에 의존합니다. 따라서 이벤트 관련 문제가 발생하면 [이 페이지](https://experienceleague.adobe.com/docs/experience-platform/ingestion/streaming/troubleshooting.html?lang=ko)에서 수집 API 스트리밍 문제 해결을 참조할 수 있습니다.

## 사람들이 여정에 들어오는지 확인{#section_x4v_zzs_dgb}

[!DNL Journey Orchestration] 보고 기능은 여정에 들어오는 사람들을 실시간으로 측정합니다.

이벤트를 성공적으로 보냈는데 여정에 들어오는 사람이 없다면 여정에서 이벤트 보내기 및 이벤트 받기 사이에 무언가 잘못된 것입니다.

관리자가 확인해야 할 몇 가지 사항은 다음과 같습니다.

* 수신 이벤트를 기다리는 여정이 테스트 모드이거나 라이브 상태인 것이 확실합니까?
* 페이로드 미리 보기에서 페이로드를 복사하기 전에 이벤트를 저장했습니까?
* 이벤트 페이로드에 이벤트 ID가 포함되어 있습니까?
* 정확한 URL을 입력했습니까?
* 이벤트 구성 창에서 페이로드 구조 미리 보기를 사용하여 스트리밍 수집 API 페이로드 구조를 따랐습니까? [이 페이지](../event/previewing-the-payload.md)를 참조하십시오.
* 이벤트 헤더에 올바른 키/값 쌍을 사용했습니까?

  ```
  X-gw-ims-org-id - your ORGID
  Content-type - application/json
  ```

## 사람들이 여정을 탐색하는 방법 확인{#section_l5y_yzs_dgb}

[!DNL Journey Orchestration] 보고 기능은 여정 내에서 개인 사용자의 진행 상황을 측정합니다. 사람들이 어디에서 왜 멈췄는지를 쉽게 파악할 수 있습니다.

확인할 몇 가지 사항은 다음과 같습니다.

* 그 사람을 배제하는 조건 때문입니까? 예를 들어 조건이 &quot;gender = male&quot;인데 당사자가 여성입니다. 이 검사는 조건이 너무 복잡하지 않은 경우 비즈니스 사용자가 수행할 수 있습니다.
* 데이터 소스에 대한 호출이 응답하지 않기 때문입니까? 여정이 테스트 모드일 때는 이 정보를 테스트 모드 로그에서 볼 수 있습니다. 여정이 라이브 상태일 때는 관리자가 데이터 소스에 대한 직접 호출을 테스트하고 수신된 답변을 확인할 수 있습니다. 관리자가 여정을 복제하여 테스트할 수도 있습니다.

## 메시지를 성공적으로 보냈는지 확인{#section_qb1_yzs_dgb}

개인 사용자가 여정에서 플로우를 제대로 따랐는데 받아야 할 메시지를 받지 못하는 경우에는 다음을 확인하면 됩니다.

* 트랜잭션 메시지에서 메시지를 보낼 요청을 올바르게 고려했는지 여부. 비즈니스 사용자는 전송되어야 하는 트랜잭션 메시지에 액세스하여 최신 실행 시간이 여정의 실행 시간과 일치하는지 확인할 수 있습니다. 트랜잭션 메시징이 받은 최신 API 호출/이벤트도 확인할 수 있습니다.
* 트랜잭션 메시징이 메시지를 성공적으로 보냈는지 여부. 트랜잭션 메시지의 전송 로그에서 각 실행의 상태를 확인할 수 있습니다. 녹색인지, 빨간색인지 그리고 무엇이 문제인지를 볼 수 있습니다. 비즈니스 사용자는 이 화면에 액세스하고 추가 조사를 위해 관리자에게 로그를 보낼 수 있습니다.

사용자 지정 작업을 통해 전송된 메시지의 경우, 여정 테스트 중에 확인할 수 있는 유일한 사실은 사용자 지정 작업 시스템의 호출이 오류로 이어졌는지 여부입니다. 사용자 지정 작업과 연결된 외부 시스템에 대한 호출이 오류로 이어지지 않았는데 메시지가 전송되지 않은 경우에는 외부 시스템 쪽에서 몇 가지 조사를 수행해야 합니다.
