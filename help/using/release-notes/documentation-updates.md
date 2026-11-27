---
product: adobe campaign
title: 설명서 업데이트
description: 설명서 업데이트에 대해 알아보기
badge: label="레거시" type="Informative"
feature: Journeys
role: User
level: Beginner
hide: true
exl-id: ac5d2cec-0b48-4863-afe3-19ac5f61c9fd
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
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '1002'
ht-degree: 100%
---
# 설명서 업데이트

이 페이지에는 [!DNL Journey Orchestration]의 설명서 업데이트 내용이 모두 포함되어 있습니다.
[!DNL Journey Orchestration] [릴리스 정보](../release-notes/release-notes.md)도 확인할 수 있습니다.

## 2022년 7월 {#july-2022}

* 여정 속성에서 **프로필 시간대** 옵션이 이제 기본적으로 비활성화됩니다. [자세히 보기](../building-journeys/timezone-management.md#timezone-from-profiles)
* **대기** 활동에서, **고정 날짜** 옵션을 더 이상 사용할 수 없습니다. [자세히 보기](../building-journeys/wait-activity.md)

## 2022년 6월 {#june-2022}

* 새 쿼리 예제가 이 [페이지](../building-journeys/query-examples.md)에 추가되었습니다.

## 2022년 3월 {#march-2022}

* 표현식 편집기에서 표현식을 기본값으로 추가하는 방법에 대한 예를 추가했습니다. [자세히 보기](../expression/field-references.md#default-value)

## 2022년 2월 {#feb-2022}

* 다음 [replace](../functions/functionreplace.md#example_2) 및 [replaceAll](../functions/functionreplaceall.md#example) 함수 설명서 페이지가 target 매개변수에 대한 추가 정보 및 예를 포함하여 업데이트되었습니다.
* 모범 사례가 [연산자](../expression/operators.md#important-notes) 페이지에 추가되었습니다.

## 2021년 9월

* 함수 페이지 업데이트: [sethours](../functions/functionsethours.md), [getListItem](../functions/functiongetlistitem.md), [inSegment](../functions/functioninsegment.md)
* 함수 추가: [filter](../functions/functionfilter.md), [intersect](../functions/functionintersect.md), [toDateOnly](../functions/functiontodateonly.md)
* 표현식 편집기 설명서에 dateOnly 날짜 유형을 추가했습니다. [자세히 보기](../expression/data-types.md)
* 사용자 지정 작업 캐시 지속 시간에 대해 자세한 정보를 추가했습니다. [자세히 보기](../datasource/external-data-sources.md#section_wjp_nl5_nhb)
* 사용자 지정 작업 기본 포트에 대한 정보를 추가했습니다. [자세히 보기](../action/url-configuration.md)
* 데이터 레이크에서 여정 단계 이벤트를 쿼리하는 데 자주 사용되는 예를 추가했습니다. [자세히 보기](../building-journeys/query-examples.md)

## 2021년 8월

* 동적 URL 경로 및 동적 헤더가 있는 사용자 지정 작업을 구성하는 절차를 업데이트했습니다. [자세히 보기](../action/url-configuration.md)
* 접근 가능성 기능에 대한 섹션을 추가했습니다. [자세히 보기](../about/user-interface.md#accessibility)
* 세그먼트 평가 방법에 대한 섹션을 추가했습니다. [자세히 보기](../segment/about-segments.md#evaluation-method-in-journey-orchestration)

## 2021년 3월 {#march-2021}

* Adobe Experience Platform에서 테스트 프로필을 만드는 전체 절차를 자세히 설명했습니다. [자세히 보기](../building-journeys/creating-test-profiles.md).

## 2021년 1월 {#january-2021}

* 프로필 만들기와 동시에 여정을 트리거할 때 모범 사례를 추가했습니다. [자세히 보기](../about/limitations.md#journeys-limitation-profile-creation).

## 2020년 10월 {#october-2020}

* 이벤트에 대한 시간 제한을 구성하는 방법에 대한 정보를 추가했습니다. [자세히 보기](../building-journeys/event-activities.md#listening-to-events-during-a-specific-time).

## 2020년 9월 {#september-2020}

* 인터페이스 설명 섹션이 새 **모든 선택기** 메뉴를 반영하도록 업데이트했습니다. [자세히 보기](../about/user-interface.md)
* 반복되지 않는 세그먼트 기반 여정의 새 버전에 대한 메모가 추가되었습니다.

## 2020년 8월 {#august-2020}

* 세그먼트 목록에 표시할 열을 정렬 및 선택하는 방법에 대한 정보가 추가되었습니다. [자세히 보기](../building-journeys/segment-qualification-events.md)
* 세그먼트를 선택한 후 해당 이름과 ID를 복사하는 방법에 대한 정보가 추가되었습니다. [자세히 보기](../building-journeys/segment-qualification-events.md)
* 여러 페이지에서 Experience Platform의 표기가 일관되게 통일되었습니다.

## 2020년 7월 {#july-2020}

* 이벤트 활동 섹션은 각 이벤트 유형에 대한 전용 하위 섹션으로 재구성되었습니다. [자세히 보기](../building-journeys/event-activities.md)
* 세그먼트 선별로 오버로드를 방지하기 위한 모범 사례를 추가했습니다. [자세히 보기](../building-journeys/segment-qualification-events.md#speed-segment-qualification)
* 작업 또는 조건에 오류가 발생한 후 여정을 계속하는 방법을 설명하는 메모가 추가되었습니다. [자세히 보기](../about/troubleshooting.md#section_h3q_kqk_fhb)
* 제한된 고객 집합 속에서 테스트한 알파 기능에 대한 새로운 섹션이 추가되었습니다.
* Intelligent Services 통합에 대한 새로운 섹션이 추가되었습니다. [자세히 보기](../ai-services/ai-services-overview.md)
* 테스트 프로필 만들기에 대한 새로운 섹션이 추가되었습니다. [자세히 보기](../building-journeys/testing-the-journey.md)
* 여정 조건 또는 작업에서 **[!UICONTROL SegmentQualification]** 노드를 사용하는 방법에 대한 정보가 추가되었습니다. [자세히 보기](../building-journeys/segment-qualification-events.md)
* Campaign 트랜잭션 메시지 및 이벤트 게시에 대한 메모가 추가되었습니다. [Adobe Campaign 작업](../action/working-with-adobe-campaign.md) 및 [Adobe Campaign 작업 사용](../building-journeys/using-adobe-campaign-actions.md)을 참조하십시오.
* Campaign Standard 인스턴스 URL을 테스트할 때 수행되는 검사에 대한 정보가 추가되었습니다. [자세히 보기](../action/working-with-adobe-campaign.md)
* AWS 또는 Azure 서버에서 호스팅되는 Campaign Standard 인스턴스와의 반응 이벤트 호환성에 대한 정보가 추가되었습니다. [자세히 보기](../building-journeys/reaction-events.md)
* Campaign Standard 트랜잭션 메시징을 작업할 때 상한 설정 규칙을 설정해야 할 필요성에 대한 메모가 추가되었습니다. [자세히 보기](../action/working-with-adobe-campaign.md)
* 테스트 모드를 사용하여 이벤트를 트리거할 때의 실제 이벤트 생성에 대한 메모가 추가되었습니다. [자세히 보기](../building-journeys/testing-the-journey.md#firing_events)

## 2020년 6월 {#june-2020}

* 사용자 지정 인증 데이터 소스에 대해 토큰의 캐시 기간을 변경하는 방법에 대한 정보가 추가되었습니다. [자세히 보기](../datasource/external-data-sources.md#section_wjp_nl5_nhb)
* **[!UICONTROL Finished]** 여정 상태가 **[!UICONTROL Closed (no entrance)]**(으)로 이름이 바뀐 것을 반영하도록 스크린샷 및 텍스트가 업데이트되었습니다.
* 인터페이스의 언어를 정의하는 방법에 대한 정보가 추가되었습니다. [자세히 보기](../about/user-interface.md)
* 개별 여정의 상태 목록이 [테스트 모드 로그](../building-journeys/testing-the-journey.md#viewing_logs) 섹션으로 이동했습니다.

## 2020년 4월 {#april-2020}

* 사용자가 첫 번째 이벤트를 구성하는 데 도움이 되도록 경험 이벤트 스키마 정의에 대한 새로운 섹션이 추가되었습니다. [자세히 보기](../event/experience-event-schema.md)
* [!DNL Journey Orchestration] 설명서의 홈페이지가 유용한 링크를 추가하여 업데이트되었습니다. [자세히 보기](../../journey-orchestration-home.md)

## 2020년 3월 {#march-2020}

* 테스트 로그 섹션에 _actionExecutionErrors_ 및 _fetchErrors_&#x200B;의 매개 변수 설명이 추가되었습니다. [자세히 보기](../building-journeys/testing-the-journey.md#viewing_logs)
* 여정에 사용되는 사용자 지정 작업 관련 제한이 업데이트되었습니다. **[!UICONTROL URL]** 필드 및 **[!UICONTROL Authentication]** 매개 변수도 수정할 수 있습니다. [자세히 보기](../action/about-custom-action-configuration.md)
* 새로운 상황별 도움말 항목이 추가되었습니다. 이제 작업 및 데이터 소스의 사용자 지정 인증 페이로드 창에 도움말 아이콘이 포함되어 있습니다. 해당 아이콘을 클릭하면 이 [섹션](../datasource/external-data-sources.md#section_wjp_nl5_nhb)으로 이동합니다.
* 이제는 닫힌 여정도 정지할 수 있습니다. [자세히 보기](../building-journeys/using-the-journey-designer.md)
* 인터페이스 설명 섹션의 구성이 변경되었습니다. [자세히 보기](../about/user-interface.md)
* 여러 이벤트를 트리거하는 방법이 테스트 모드 섹션에 추가되었습니다. [자세한 내용](../building-journeys/testing-the-journey.md#firing_events)
* 테스트 모드 섹션이 새 **[!UICONTROL Wait time in test]** 매개 변수에 대해 업데이트되었습니다. [자세히 보기](../building-journeys/testing-the-journey.md)
* 외부 호출 오류 코드 및 응답이 추가되어 테스트 로그 섹션이 업데이트되었습니다. [자세히 보기](../building-journeys/testing-the-journey.md#viewing_logs)
* 이제는 여정 속성 패널에서 중앙 집중식으로 시간대를 관리할 수 있습니다. [여기](../building-journeys/changing-properties.md#timezone)와 [여기](../building-journeys/timezone-management.md)에서 자세한 내용을 확인할 수 있습니다.
* 최근 향상된 기능을 반영하여 여정 디자이너 섹션이 업데이트되었습니다. [자세히 보기](../building-journeys/using-the-journey-designer.md)
* 상황별 도움말 관련 정보가 추가되어 인터페이스 설명이 업데이트되었습니다. [자세히 보기](../about/user-interface.md#section_ksq_zr1_ffb)
* 이제 **XDM 필드**&#x200B;를 탐색할 때 친숙한 이름이 표시됩니다. 해당 내용을 반영하여 관련 섹션이 업데이트되었습니다. [자세히 보기](../about/user-interface.md#friendly-names-display)

## 2020년 2월 {#february-2020}

* 바로 가기 섹션이 업데이트되었습니다. **C** 바로 가기를 사용하면 모든 목록 화면에서 새 항목을 만들 수 있습니다. [자세히 보기](../about/user-interface.md#section_ksq_zr1_ffb)
* [데이터 소스](../datasource/about-data-sources.md) 및 [작업](../action/action.md) 개요 페이지가 개선되었습니다.

## 2020년 1월 {#january-2020}

* [경험 이벤트](../datasource/adobe-experience-platform-data-source.md) 및 [세그먼트](../functions/functioninsegment.md)의 가져오기 제한 사항이 추가되었습니다.
  <!--* The [getBestSendTime documentation](../functions/functiongetbestsendtime.md) has been updated.-->

## 2019년 12월 {#december-2019}

* 인터페이스 변경 사항을 반영하여 모든 스크린샷이 업데이트되었습니다.
* 테스트 모드 섹션이 업데이트되었습니다. [자세히 보기](../building-journeys/testing-the-journey.md)
  <!--* A warning has been added in the [email send time optimization](../building-journeys/wait-activity.md) and [predictive fatigue scores](../ai-services/leveraging-fatigue-scores.md) sections. These capabilities are only available to customers who use the [Adobe Experience Platform Data Connector](https://experienceleague.adobe.com/docs/campaign-standard/using/integrating-with-adobe-cloud/adobe-experience-platform/data-connector/aep-about-data-connector.html?lang=ko).-->
* 이제는 정지된 여정을 삭제할 수 있습니다. 관련 설명서 페이지가 업데이트되었습니다.
* 이제는 여정에서 문제가 탐지되면 두 가지 색상이 표시됩니다. 오류의 경우 빨간색, 경고의 경우에는 주황색이 표시됩니다. [자세히 보기](../about/troubleshooting.md)
* 고급 표현식 편집기 섹션이 업데이트되었습니다. [자세히 보기](../expression/expressionadvanced.md).
* [조건부 지침](../expression/conditional-instruction.md) 및 [컬렉션 관리](../expression/collection-management-functions.md) 섹션이 이동/업데이트되었습니다.
* [함수](../expression/functions.md) 섹션이 업데이트되었으며 새 예제가 추가되었습니다.
* 시간대 구문 변경 사항을 반영하여 [toDateTime function](../functions/functiontodatetime.md) 설명서가 업데이트되었습니다.
