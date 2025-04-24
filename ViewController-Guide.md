[ViewController Guide](https://developer.apple.com/library/archive/featuredarticles/ViewControllerPGforiPhoneOS/)


# Overview
## View Controllers 의 역할
뷰 컨트롤러는 앱 내부 구조의 기초입니다. 모든 앱에는 적어도 하나의 뷰 컨트롤러가 있으며, 대부분의 앱에는 여러 개의 뷰 컨트롤러가 있습니다. 각 뷰 컨트롤러는 앱 사용자 인터페이스의 일부와 해당 인터페이스와 기본 데이터 간의 상호 작용을 관리합니다. 뷰 컨트롤러는 또한 사용자 인터페이스의 다른 부분 간의 전환을 용이하게 합니다.

뷰 컨트롤러는 앱에서 매우 중요한 역할을 하기 때문에 거의 모든 일의 중심에 있습니다. [UIViewController](https://developer.apple.com/documentation/uikit/uiviewcontroller) 클래스는 뷰를 관리하고, 이벤트를 처리하고, 한 뷰 컨트롤러에서 다른 뷰 컨트롤러로 전환하고, 앱의 다른 부분과 조정하기 위한 메서드와 속성을 정의합니다. UIViewController(또는 그 하위 클래스 중 하나)를 하위 클래스하고 앱의 동작을 구현하는 데 필요한 사용자 지정 코드를 추가합니다.

뷰 컨트롤러에는 두 가지 유형이 있습니다.

* `콘텐츠 뷰 컨트롤러`는 앱 콘텐츠의 개별적인 부분을 관리하며 생성하는 주요 뷰 컨트롤러 유형입니다.

* `컨테이너 뷰 컨트롤러`는 다른 뷰 컨트롤러(자녀 뷰 컨트롤러라고 함)로부터 정보를 수집하고 탐색을 용이하게 하거나 해당 뷰 컨트롤러의 내용을 다르게 표시하는 방식으로 표시합니다.
대부분의 앱은 두 가지 유형의 뷰 컨트롤러가 혼합되어 있습니다.

### 뷰 관리
뷰 컨트롤러의 가장 중요한 역할은 뷰 계층을 관리하는 것입니다. 모든 뷰 컨트롤러에는 뷰 컨트롤러의 모든 콘텐츠를 둘러싸는 단일 루트 뷰가 있습니다. 해당 루트 뷰에 콘텐츠를 표시하는 데 필요한 뷰를 추가합니다. 그림 1-1은 뷰 컨트롤러와 뷰 간의 내장 관계를 보여줍니다. 뷰 컨트롤러는 항상 루트 뷰에 대한 참조를 가지고 있으며 각 뷰는 하위 뷰에 대한 강력한 참조를 가지고 있습니다.

<img src="https://developer.apple.com/library/archive/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_ControllerHierarchy_fig_1-1_2x.png" width=600>

> 참고:
[아울렛](https://developer.apple.com/library/archive/documentation/General/Conceptual/Devpedia-CocoaApp/Outlet.html#//apple_ref/doc/uid/TP40009071-CH4)을 사용하여 뷰 컨트롤러의 뷰 계층에 있는 다른 뷰에 액세스하는 것이 일반적인 관행입니다. 뷰 컨트롤러는 모든 뷰의 콘텐츠를 관리하기 때문에 아울렛을 사용하면 필요한 뷰에 대한 참조를 저장할 수 있습니다. 뷰가 스토리보드에서 로드될 때 아울렛 자체는 실제 뷰 객체에 자동으로 연결됩니다.

콘텐츠 뷰 컨트롤러는 모든 뷰를 자체적으로 관리합니다. 컨테이너 뷰 컨트롤러는 자체 뷰와 하나 이상의 자식 뷰 컨트롤러의 루트 뷰를 관리합니다. 컨테이너는 자식의 내용을 관리하지 않습니다. 컨테이너의 디자인에 따라 루트 뷰, 크기 조정 및 배치만 관리합니다. 그림 1-2는 분할 뷰 컨트롤러와 그 자식 간의 관계를 보여줍니다. 분할 뷰 컨트롤러는 자식 뷰의 전체 크기와 위치를 관리하지만 자식 뷰 컨트롤러는 해당 뷰의 실제 내용을 관리합니다.

<img src="https://developer.apple.com/library/archive/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_ContainerViewController_fig_1-2_2x.png" width=600>

뷰 컨트롤러의 뷰를 관리하는 방법에 대한 자세한 내용은 [뷰 레이아웃 관리](https://developer.apple.com/library/archive/featuredarticles/ViewControllerPGforiPhoneOS/DefiningYourSubclass.html#//apple_ref/doc/uid/TP40007457-CH7-SW6)를 참조하십시오.

### Data Marshaling
뷰 컨트롤러는 관리하는 뷰와 앱의 데이터 사이의 중개자 역할을 합니다. UIViewController 클래스의 메서드와 속성을 사용하면 앱의 시각적 표현을 관리할 수 있습니다. UIViewController를 하위 클래스로 할 때 하위 클래스에서 데이터를 관리하는 데 필요한 변수를 추가합니다. 사용자 지정 변수를 추가하면 그림 1-3과 같은 관계가 생성됩니다. 뷰 컨트롤러는 데이터와 해당 데이터를 표시하는 데 사용되는 뷰에 대한 참조를 가지고 있습니다. 둘 사이에서 데이터를 앞뒤로 이동하는 것은 당신의 책임입니다.


<img src="https://developer.apple.com/library/archive/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_CustomSubclasses_fig_1-3_2x.png" width=500>

뷰 컨트롤러와 데이터 개체 내에서 항상 책임의 깔끔한 분리를 유지해야 합니다. 데이터 구조의 무결성을 보장하기 위한 대부분의 논리는 데이터 객체 자체에 속합니다. 뷰 컨트롤러는 뷰에서 오는 입력을 검증한 다음 데이터 객체가 요구하는 형식으로 입력을 패키징할 수 있지만 실제 데이터를 관리하는 데 있어 뷰 컨트롤러의 역할을 최소화해야 합니다.

[UIDocument](https://developer.apple.com/documentation/uikit/uidocument) 객체는 뷰 컨트롤러와 별도로 데이터를 관리하는 한 가지 방법입니다. 문서 개체는 영구 저장소에 데이터를 읽고 쓰는 방법을 알고 있는 컨트롤러 개체입니다. 하위 클래스를 사용할 때 해당 데이터를 추출하는 데 필요한 논리와 메서드를 추가하고 뷰 컨트롤러 또는 앱의 다른 부분에 전달합니다. 뷰 컨트롤러는 뷰를 쉽게 업데이트할 수 있도록 수신한 데이터의 복사본을 저장할 수 있지만 문서는 여전히 실제 데이터를 소유합니다.

### 유저 인터페이스
뷰 컨트롤러는 [응답자 객체](https://developer.apple.com/library/archive/documentation/General/Conceptual/Devpedia-CocoaApp/Responder.html#//apple_ref/doc/uid/TP40009071-CH1)이며 응답자 체인에서 오는 이벤트를 처리할 수 있습니다. 뷰 컨트롤러는 그렇게 할 수 있지만 터치 이벤트를 직접 처리하는 경우는 거의 없습니다. 대신, 뷰는 일반적으로 자체 터치 이벤트를 처리하고 일반적으로 뷰 컨트롤러인 연관된 [대리자](https://developer.apple.com/library/archive/documentation/General/Conceptual/DevPedia-CocoaCore/Delegation.html#//apple_ref/doc/uid/TP40008195-CH14) 또는 대상 객체의 메서드에 결과를 보고합니다. 따라서 뷰 컨트롤러의 대부분의 이벤트는 대리 메서드 또는 [액션 메서드](https://developer.apple.com/library/archive/documentation/General/Conceptual/Devpedia-CocoaApp/TargetAction.html#//apple_ref/doc/uid/TP40009071-CH3)를 사용하여 처리됩니다.

뷰 컨트롤러에서 작업 메서드를 구현하는 방법에 대한 자세한 내용은 [사용자 상호 작용 처리](https://developer.apple.com/library/archive/featuredarticles/ViewControllerPGforiPhoneOS/DefiningYourSubclass.html#//apple_ref/doc/uid/TP40007457-CH7-SW11)를 참조하십시오. 다른 유형의 이벤트를 처리하는 방법에 대한 자세한 내용은 Event Handling Guide for iOS 를 참조하십시오.

### 자원 관리
뷰 컨트롤러는 뷰와 생성한 모든 개체에 대한 모든 책임을 집니다. UIViewController 클래스는 뷰 관리의 대부분의 측면을 자동으로 처리합니다. 예를 들어, UIKit은 더 이상 필요하지 않은 뷰 관련 리소스를 자동으로 해제합니다. UIViewController 하위 클래스에서 명시적으로 생성한 모든 개체를 관리할 책임이 있습니다.

사용 가능한 여유 메모리가 부족할 때 UIKit은 앱에 더 이상 필요하지 않은 리소스를 확보하도록 요청합니다. 이를 수행하는 한 가지 방법은 뷰 컨트롤러의 didReceiveMemoryWarning 메서드를 호출하는 것입니다. 이 메서드를 사용하여 더 이상 필요하지 않거나 나중에 쉽게 다시 생성할 수 있는 개체에 대한 참조를 제거합니다. 예를 들어, 이 메서드를 사용하여 캐시된 데이터를 제거할 수 있습니다. 메모리 부족 상태가 발생하면 가능한 한 많은 메모리를 해제하는 것이 중요합니다. 너무 많은 메모리를 소비하는 앱은 메모리를 복구하기 위해 시스템에 의해 완전히 종료될 수 있습니다.

### 적응형
뷰 컨트롤러는 뷰를 표시하고 기본 환경에 맞게 해당 표시를 조정할 책임이 있습니다. 모든 iOS 앱은 iPad와 다양한 크기의 iPhone에서 실행할 수 있어야 합니다. 각 장치에 대해 다른 뷰 컨트롤러와 뷰 계층을 제공하는 것보다 변화하는 공간 요구 사항에 맞게 뷰를 조정하는 단일 뷰 컨트롤러를 사용하는 것이 더 간단합니다.

iOS에서 뷰 컨트롤러는 거친 변경 및 세밀한 변경을 처리해야 합니다. 거친 변화는 뷰 컨트롤러의 특성이 바뀔 때 일어난다. 특성(Traits)은 디스플레이 스케일과 같이 전반적인 환경을 설명하는 속성입니다. 가장 중요한 두 가지 특성은 뷰 컨트롤러의 수평 및 수직 크기 클래스이며, 이는 뷰 컨트롤러가 주어진 차원에서 얼마나 많은 공간을 가지고 있는지를 나타냅니다. 그림 1-4와 같이 크기 클래스 변경을 사용하여 뷰 레이아웃 방식을 변경할 수 있습니다. 수평 크기 클래스가 `규칙적(regular)`일 때, 뷰 컨트롤러는 추가 수평 공간을 활용하여 콘텐츠를 배열합니다. 가로 크기 클래스가 `콤팩트(compact)`하면 뷰 컨트롤러가 콘텐츠를 수직으로 배열합니다.


<img src="https://developer.apple.com/library/archive/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG_SizeClassChanges_fig_1-4_2x.png" width=500>

주어진 크기 클래스 내에서, 더 세밀한 크기 변화가 언제든지 발생할 수 있습니다. 사용자가 iPhone을 세로에서 가로로 회전하면 크기 등급은 변경되지 않지만 화면 크기는 일반적으로 변경됩니다. 자동 레이아웃을 사용하면 UIKit이 새 치수와 일치하도록 뷰의 크기와 위치를 자동으로 조정합니다. 뷰 컨트롤러는 필요에 따라 추가 조정을 할 수 있습니다.

적응성에 대한 자세한 내용은 [적응형 모델](https://developer.apple.com/library/archive/featuredarticles/ViewControllerPGforiPhoneOS/TheAdaptiveModel.html#//apple_ref/doc/uid/TP40007457-CH19-SW1)을 참조하십시오.

## View Controller 계층
앱의 뷰 컨트롤러 간의 관계는 각 뷰 컨트롤러에 필요한 동작을 정의합니다. UIKit은 당신이 규정된 방식으로 뷰 컨트롤러를 사용하기를 기대합니다. 적절한 뷰 컨트롤러 관계를 유지하면 필요할 때 자동 동작이 올바른 뷰 컨트롤러에 전달됩니다. 규정된 격리 및 프레젠테이션 관계를 깨뜨리면 앱의 일부가 예상대로 동작하지 않게 됩니다.

### 루트 View Controller
루트 뷰 컨트롤러는 뷰 컨트롤러 계층 구조의 앵커(anchor)입니다. 모든 창에는 해당 창을 채우는 콘텐츠가 정확히 하나의 루트 뷰 컨트롤러가 있습니다. 루트 뷰 컨트롤러는 사용자가 보는 초기 콘텐츠를 정의합니다. 그림 2-1은 루트 뷰 컨트롤러와 윈도우 간의 관계를 보여줍니다. 윈도우에는 자체적으로 보이는 콘텐츠가 없기 때문에 뷰 컨트롤러의 뷰가 모든 콘텐츠를 제공합니다.

<img src="https://developer.apple.com/library/archive/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG-root-view-controller_2-1_2x.png" width=500>

루트 뷰 컨트롤러는 `UIWindow` 객체의 [rootViewController](https://developer.apple.com/documentation/uikit/uiwindow/1621581-rootviewcontroller) 속성에서 액세스할 수 있습니다. 스토리보드를 사용하여 뷰 컨트롤러를 구성하면 UIKit은 실행 시간에 해당 속성의 값을 자동으로 설정합니다. 프로그래밍 방식으로 생성한 창의 경우 루트 뷰 컨트롤러를 직접 설정해야 합니다.

## 컨테이너 뷰 컨트롤러
컨테이너 뷰 컨트롤러를 사용하면 관리하기 쉬우고 재사용 가능한 부품으로 정교한 인터페이스를 조립할 수 있습니다. 컨테이너 뷰 컨트롤러는 하나 이상의 하위 뷰 컨트롤러의 콘텐츠를 선택적 사용자 지정 뷰와 함께 혼합하여 최종 인터페이스를 만듭니다. 예를 들어, `UINavigationController` 객체는 탐색 컨트롤러에 의해 관리되는 탐색 모음 및 선택적 도구 모음과 함께 자식 뷰 컨트롤러의 콘텐츠를 표시합니다. UIKit에는 [UINavigationController](https://developer.apple.com/documentation/uikit/uinavigationcontroller), [UISplitViewController](https://developer.apple.com/documentation/uikit/uisplitviewcontroller) 및 [UIPageViewController](https://developer.apple.com/documentation/uikit/uipageviewcontroller)를 포함한 여러 컨테이너 뷰 컨트롤러가 포함되어 있습니다.

컨테이너 뷰 컨트롤러의 뷰는 항상 주어진 공간을 채웁니다. 컨테이너 뷰 컨트롤러는 종종 윈도우에 루트 뷰 컨트롤러로 설치되지만(그림 2-2와 같이), 모드로 제시되거나 다른 컨테이너의 자식으로 설치될 수도 있습니다. 컨테이너는 자식 뷰를 적절하게 배치할 책임이 있습니다. 그림에서 컨테이너는 두 개의 하위 뷰를 나란히 배치합니다. 컨테이너 인터페이스에 따라 다르지만, 자식 뷰 컨트롤러는 컨테이너 및 형제 뷰 컨트롤러에 대한 최소한의 지식을 가질 수 있습니다.

<img src="https://developer.apple.com/library/archive/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG-container-acting-as-root-view-controller_2-2_2x.png" width=500>

컨테이너 뷰 컨트롤러는 자식을 관리하기 때문에 UIKit은 사용자 지정 컨테이너에서 해당 자식을 설정하는 방법에 대한 규칙을 정의합니다. 사용자 지정 컨테이너 뷰 컨트롤러를 만드는 방법에 대한 자세한 내용은 [컨테이너 뷰 컨트롤러 구현](https://developer.apple.com/library/archive/featuredarticles/ViewControllerPGforiPhoneOS/ImplementingaContainerViewController.html#//apple_ref/doc/uid/TP40007457-CH11-SW1)을 참조하십시오.

## Presented View Controllers
뷰 컨트롤러를 표시하면 현재 뷰 컨트롤러의 내용을 새 뷰 컨트롤러의 콘텐츠로 대체하며, 일반적으로 이전 뷰 컨트롤러의 콘텐츠를 숨깁니다. 프레젠테이션은 새로운 콘텐츠를 모달로 표시하는 데 가장 자주 사용됩니다. 예를 들어, 사용자로부터 입력을 수집하기 위해 뷰 컨트롤러를 제시할 수 있습니다. 앱 인터페이스의 일반적인 빌딩 블록으로도 사용할 수 있습니다.

뷰 컨트롤러를 제시할 때, UIKit은 그림 2-3과 같이 제시된 뷰 컨트롤러와 제시된 뷰 컨트롤러 사이의 관계를 만듭니다. (제시된 뷰 컨트롤러에서 제시된 뷰 컨트롤러로의 역관계도 있다.) 이러한 관계는 뷰 컨트롤러 계층 구조의 일부를 구성하며 런타임에 다른 뷰 컨트롤러를 찾는 방법입니다.

<img src="https://developer.apple.com/library/archive/featuredarticles/ViewControllerPGforiPhoneOS/Art/VCPG-presented-view-controllers_2-3_2x.png" width=500>

컨테이너 뷰 컨트롤러가 관련된 경우, UIKit은 작성해야 하는 코드를 단순화하기 위해 프레젠테이션 체인을 수정할 수 있습니다. 프레젠테이션 스타일에 따라 화면에 표시되는 방식에 대한 규칙이 다릅니다. 예를 들어 전체 화면 프레젠테이션은 항상 전체 화면을 덮습니다. 뷰 컨트롤러를 발표할 때 UIKit은 발표에 적합한 컨텍스트를 제공하는 뷰 컨트롤러를 찾습니다. 많은 경우 UIKit은 가장 가까운 컨테이너 뷰 컨트롤러를 선택하지만 창의 루트 뷰 컨트롤러도 선택할 수 있습니다. 경우에 따라 UIKit에 어떤 뷰 컨트롤러가 프레젠테이션 컨텍스트를 정의하고 프레젠테이션을 처리해야 하는지 알려줄 수도 있습니다.

그림 2-4는 컨테이너가 일반적으로 프레젠테이션에 대한 컨텍스트를 제공하는 이유를 보여줍니다. 전체 화면 프레젠테이션을 수행할 때 새 뷰 컨트롤러가 전체 화면을 덮어야 합니다. 자식이 컨테이너의 경계를 알도록 요구하는 대신, 컨테이너가 프레젠테이션을 처리할지 여부를 결정합니다. 예제의 탐색 컨트롤러는 전체 화면을 커버하기 때문에 프레젠테이션 뷰 컨트롤러 역할을 하며 프레젠테이션을 시작합니다.


# View Controller Definition
# Presentations and Transitions
# Adaptivity and Size Changes
# Revision History