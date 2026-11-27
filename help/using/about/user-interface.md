---
product: adobe campaign
title: 사용자 인터페이스
description: 사용자 인터페이스에 대해 자세히 알아보기
badge: label="레거시" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 0d0e74c7-6cb0-4068-a69a-3c01f8b3552d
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
source-wordcount: '989'
ht-degree: 89%
---
# 사용자 인터페이스{#concept_rcq_lqt_52b}


>[!CAUTION]
>
>**Adobe Journey Optimizer를 찾고 계신가요**? [여기](https://experienceleague.adobe.com/ko/docs/journey-optimizer/using/ajo-home){target="_blank"}를 클릭하여 Journey Optimizer 설명서를 확인할 수 있습니다.
>
>
>_이 설명서는 Journey Optimizer로 대체된 이전 Journey Orchestration 자료를 참조합니다. Journey Orchestration 또는 Journey Optimizer 액세스에 대한 질문이 있는 경우 계정 팀에 문의하십시오._


## [!DNL Journey Orchestration]에 액세스{#accessing_journey_orchestration}

[!DNL Journey Orchestration]의 인터페이스에 액세스하려면 오른쪽 위의 **[!UICONTROL App Selector]** 아이콘을 클릭한 후 **[!UICONTROL Journey Orchestration]**&#x200B;을(를) 클릭합니다.

![](../assets/journey1.png)

Experience Cloud 홈 페이지의 **[!UICONTROL Quick access]** 섹션에서 [!DNL Journey Orchestration]에 액세스할 수도 있습니다.

![](../assets/journey1bis.png)

## 인터페이스 살펴보기{#section_jsq_zr1_ffb}

>[!CONTEXTUALHELP]
>id="jo_home"
>title="여정 목록"
>abstract="여정 목록에서는 모든 여정을 한꺼번에 보고 상태를 확인하고 기본적인 작업을 수행할 수 있습니다."
>additional-url="https://images-tv.adobe.com/mpcv3/38af62cb-9390-4bc0-a576-d336849adb97_1574809570.1920x1080at3000_h264.mp4" text="데모 비디오 보기"

상단 메뉴에서는 **[!UICONTROL Home]**(여정), **[!UICONTROL Data Sources]**, **[!UICONTROL Events]**, **[!UICONTROL Actions]**&#x200B;과 같은 [!DNL Journey Orchestration]의 다양한 기능 간을 이동할 수 있습니다.

![](../assets/journey2.png)

화면 오른쪽 위의 ![](../assets/icon-context.png) 아이콘을 클릭하면 상황별 도움말이 표시됩니다. 여정, 이벤트, 작업, 데이터 소스 등의 다양한 [!DNL Journey Orchestration] 목록 화면에서 이 아이콘이 제공됩니다. 이를 통해 현재 기능의 간략한 설명을 확인하고 관련 문서와 비디오에 액세스할 수 있습니다.

![](../assets/journey2bis.png)

## 검색 및 필터링{#section_lgm_hpz_pgb}

**[!UICONTROL Home]**,**[!UICONTROL Data Sources]**, **[!UICONTROL Events]** 및 **[!UICONTROL Actions]** 목록의 검색 창에서는 특정 항목을 검색할 수 있습니다.

목록 왼쪽 위의 필터 아이콘을 클릭하면 **[!UICONTROL Filters]**&#x200B;에 액세스할 수 있습니다. 필터 메뉴에서는 표시된 요소를 다양한 조건에 따라 필터링할 수 있습니다. 특정 유형이나 상태의 요소, 직접 만든 요소 또는 지난 30일 동안 수정된 요소만 표시하도록 선택할 수 있습니다.

**[!UICONTROL Data Sources]**, **[!UICONTROL Events]** 및 **[!UICONTROL Actions]** 목록에서 **[!UICONTROL Creation filters]**&#x200B;을(를) 사용하여 만든 날짜와 사용자를 기준으로 필터링합니다. 예를 들어 지난 30일 동안 만든 이벤트만 표시하도록 선택할 수 있습니다.

**[!UICONTROL Home]** 아래의 여정 목록에서는 **[!UICONTROL Creation filters]** 외에도 상태, 유형 및 버전(**[!UICONTROL Status and version filters]**)에 따라 표시된 여정을 필터링할 수도 있습니다. 형식은 **[!UICONTROL Unitary event]** 또는 **[!UICONTROL Segment qualification]**&#x200B;일 수 있습니다. **[!UICONTROL Activity filters]** 및 **[!UICONTROL Data filters]**&#x200B;를 사용하면 특정 이벤트, 필드 그룹 또는 작업을 사용하는 여정만 표시하도록 선택할 수도 있습니다. 그리고 **[!UICONTROL Publication filters]**&#x200B;를 사용하면 게시 날짜나 사용자를 선택할 수 있습니다. 예를 들어 어제 게시된 라이브 여정의 최신 버전만 표시하도록 선택할 수 있습니다. [이 페이지](../building-journeys/using-the-journey-designer.md)를 참조하십시오.

>[!NOTE]
>
>목록 오른쪽 위의 구성 버튼을 사용하면 표시되는 열을 개인화할 수 있습니다. 개인화는 내용은 각 사용자별로 저장됩니다.

**[!UICONTROL Last update]** 및 **[!UICONTROL Last update by]** 열에는 여정이 마지막으로 업데이트된 시간과 업데이트를 수행한 사용자를 표시할 수 있습니다.

![](../assets/journey74.png)

이벤트, 데이터 소스 및 작업 구성 창에서 **[!UICONTROL Used in]** 필드를 적용하면 특정 이벤트, 필드 그룹 또는 작업을 사용하는 여정 수가 표시됩니다. **[!UICONTROL View journeys]** 버튼을 클릭하여 해당 여정의 목록을 표시할 수 있습니다.

![](../assets/journey3bis.png)

여러 목록에서 각 요소에 대해 기본적인 작업을 수행할 수 있습니다. 예를 들어 항목을 복제하거나 삭제할 수 있습니다.

![](../assets/journey4.png)

## Adobe Experience Platform 필드 검색 {#friendly-names-display}

[이벤트 페이로드](../event/defining-the-payload-fields.md)와 [필드 그룹 페이로드](../datasource/field-groups.md)를 정의하고 [표현식 편집기](../expression/expressionadvanced.md)에서 필드를 선택할 때는 필드 이름과 함께 표시 이름도 표시됩니다. 이 정보는 Experience Data Model의 스키마 정의에서 검색됩니다.

스키마를 설정할 때 &quot;xdm:alternateDisplayInfo&quot;과 같은 설명자를 제공하면 사용자에게 친숙한 이름이 표시 이름을 대체합니다. 이 변수는 &quot;eVar&quot; 및 일반 필드로 작업할 때 특히 유용합니다.API 호출을 통해 친숙한 이름 설명자를 구성할 수 있습니다. 자세한 내용은 [스키마 레지스트리 개발자 안내서](https://experienceleague.adobe.com/docs/experience-platform/xdm/api/getting-started.html?lang=ko)를 참조하십시오.

![](../assets/xdm-from-descriptors.png)

친숙한 이름을 사용할 수 있으면 필드가 `<friendly-name>(<name>)`으로 표시됩니다. 친숙한 이름을 사용할 수 없으면 `<display-name>(<name>)`과 같이 표시 이름이 표시됩니다. 어떤 이름도 정의되어 있지 않으면 필드의 기술적 이름(`<name>`)만 표시됩니다.

>[!NOTE]
>
>스키마의 합집합에서 필드를 선택하면 친숙한 이름이 검색되지 않습니다.

## 접근성{#accessibility}

Adobe Journey Optimizer의 접근성 기능은 Adobe Experience Platform에서 제공합니다.

* 키보드 접근성
* 색상 대비
* 필수 필드 유효성 검사

Adobe Experience Platform 설명서에서 [자세히 알아보기](https://experienceleague.adobe.com/docs/experience-platform/accessibility/features.html?lang=ko){target="_blank"}.

Adobe Journey Optimizer에서 다음과 같은 일반적인 키보드 단축키를 사용할 수 있습니다.

| 작업 | 단축키 |
| --- | --- |
| 사용자 인터페이스 요소, 섹션, 메뉴 그룹 간 이동 | 탭 |
| 사용자 인터페이스 요소, 섹션, 메뉴 그룹 간에 뒤로 이동 | Shift + Tab |
| 섹션 내에서 이동하여 포커스를 개별 요소로 설정 | 화살표 |
| 포커스에 있는 요소 선택 또는 지우기 | Enter 또는 스페이스바 |
| 선택 취소, 패널 축소 또는 대화 상자 닫기 | Esc |

Adobe Experience Platform 설명서에서 [자세히 알아보기](https://experienceleague.adobe.com/docs/experience-platform/accessibility/custom.html?lang=ko){target="_blank"}.

Journey Optimizer의 특정 부분에서 다음 단축키를 사용할 수 있습니다.

<table>
  <thead>
    <tr>
      <th>인터페이스 요소</th>
      <th>작업</th>
      <th>단축키</th>
    </tr>
  </thead>
  <tr>
    <td>여정, 작업, 데이터 소스 또는 이벤트의 목록</td>
    <td>여정, 작업, 데이터 소스 또는 이벤트 만들기</td>
    <td>C</td>
  </tr>
  <tr>
    <td rowspan="3">초안 상태의 여정 캔버스</td>
    <td>왼쪽 팔레트의 사용 가능한 첫 번째 위치에 활동 추가(위에서 아래로)</td>
    <td>활동 두 번 클릭</td>
  </tr>
  <tr>
    <td>모든 활동 선택</td>
    <td>Ctrl + A(Windows)<br/>Command + A(Mac)</td>
  </tr>
  <tr>
    <td>선택한 활동 삭제</td>
    <td>[삭제]를 선택하거나 백스페이스를 누른 다음 Enter 키로 삭제 확인</td>
  </tr>
  <tr>
  <td rowspan="3">

다음 요소의 구성 창:

<ul>
  <li>여정의 활동</li>
  <li>이벤트</li>
  <li>데이터 소스</li>
  <li>작업</li>
</ul>

</td>
    <td>구성할 다음 필드로 이동</td>
    <td>탭</td>
  </tr>
  <tr>
    <td>변경 내용을 저장하고 구성 창 닫기</td>
    <td>Enter</td>
  </tr>
  <tr>
    <td>변경 내용을 취소하고 구성 창 닫기</td>
    <td>Esc</td>
  </tr>
  <tr>
    <td rowspan="4">테스트 모드 여정</td>
    <td>테스트 모드 활성화 또는 비활성화</td>
    <td>T</td>
  </tr>
  <tr>
    <td>이벤트 기반 여정에서 이벤트 트리거하기</td>
    <td>E</td>
  </tr>
  <tr>
    <td>

**[!UICONTROL Single profile at a time]** 옵션이 켜진 세그먼트 기반 여정에서 이벤트 트리거

</td>
    <td>P</td>
  </tr>
  <tr>
    <td>테스트 로그 표시</td>
    <td>L</td>
  </tr>
<!--
//Ajouter ce raccourci quand il marchera (actuellement, le raccourci Ctrl/Cmd+F du navigateur a priorité sur celui de AJO).//
  <tr>
    <td>Page with a search bar</td>
    <td>Select the search bar</td>
    <td>Ctrl/Command + F</td>
  </tr>
-->
  <tr>
    <td>텍스트 필드</td>
    <td>선택한 필드의 모든 텍스트 선택</td>
    <td>Ctrl + A(Windows)<br/>Command + A(Mac)</td>
  </tr>
  <tr>
    <td rowspan="2">팝업 창</td>
    <td>변경 내용을 저장하거나 작업 확인</td>
    <td>Enter</td>
  </tr>
  <tr>
    <td>창 닫기</td>
    <td>Esc</td>
  </tr>
  <tr>
    <td>단순 표현식 편집기</td>
    <td>필드 선택 및 추가</td>
    <td>필드 두 번 클릭</td>
  </tr>
  <tr>
    <td>XDM 필드 탐색</td>
    <td>노드의 모든 필드 선택</td>
    <td>상위 노드 선택</td>
  </tr>
  <tr>
    <td>페이로드 미리 보기</td>
    <td>페이로드 선택</td>
    <td>Ctrl + A(Windows)<br/>Command + A(Mac)</td>
  </tr>
</table>
