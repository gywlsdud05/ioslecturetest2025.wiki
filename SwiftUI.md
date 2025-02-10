SwiftUI는 애플에서 개발한 선언형(Declarative) UI 프레임워크로, Swift 언어를 사용하여 iOS, macOS, watchOS, tvOS 앱의 UI를 쉽게 만들 수 있게 해줌. 기존의 UIKit과 달리 코드의 양을 줄이고, 상태 기반 UI(State-driven UI) 방식으로 UI를 더욱 직관적으로 관리할 수 있음.  

---

## 1. **기본 구조**  
SwiftUI의 기본 구조는 `View` 프로토콜을 따르는 구조체(`struct`)로 이루어짐.  

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        Text("Hello, SwiftUI!")
            .font(.title)
            .foregroundColor(.blue)
    }
}
```
- `body` 프로퍼티는 `some View` 타입을 반환해야 함.
- `Text("Hello, SwiftUI!")`는 화면에 텍스트를 표시하는 SwiftUI의 기본적인 뷰임.

---

## 2. **기본적인 SwiftUI 뷰**
SwiftUI에서는 여러 가지 기본적인 UI 요소를 제공함.

### 📌 **텍스트 (Text)**
```swift
Text("안녕하세요!")
    .font(.largeTitle)
    .foregroundColor(.red)
    .bold()
```

### 📌 **버튼 (Button)**
```swift
Button(action: {
    print("버튼이 눌렸다!")
}) {
    Text("클릭하세요")
        .padding()
        .background(Color.blue)
        .foregroundColor(.white)
        .cornerRadius(10)
}
```
- `action` 클로저 안에 버튼 클릭 시 실행할 코드를 작성.
- 버튼 스타일을 커스터마이징할 수도 있음.

### 📌 **이미지 (Image)**
```swift
Image(systemName: "star.fill")
    .resizable()
    .frame(width: 50, height: 50)
    .foregroundColor(.yellow)
```
- `systemName`을 사용하면 SF Symbols 아이콘을 사용할 수 있음.

### 📌 **텍스트 필드 (TextField)**
```swift
@State private var name: String = ""

TextField("이름을 입력하세요", text: $name)
    .textFieldStyle(RoundedBorderTextFieldStyle())
    .padding()
```
- `@State` 프로퍼티를 사용하여 입력 값을 저장함.
- `$name`처럼 앞에 `$`을 붙여 바인딩(binding)해야 함.

---

## 3. **상태(State)와 데이터 바인딩**
SwiftUI는 `@State`, `@Binding`, `@ObservedObject`, `@EnvironmentObject` 등을 사용하여 상태를 관리함.

### 📌 **@State**
`@State`는 간단한 값의 변화를 감지하는 데 사용됨.

```swift
struct CounterView: View {
    @State private var count = 0

    var body: some View {
        VStack {
            Text("Count: \(count)")
                .font(.largeTitle)

            Button("증가") {
                count += 1
            }
            .padding()
            .background(Color.green)
            .foregroundColor(.white)
            .cornerRadius(10)
        }
    }
}
```
- `@State`로 선언된 변수 값이 변경되면 `body`가 다시 렌더링됨.

### 📌 **@Binding**
`@Binding`은 다른 뷰의 `@State` 값을 공유할 때 사용함.

```swift
struct ChildView: View {
    @Binding var isOn: Bool

    var body: some View {
        Toggle("스위치", isOn: $isOn)
    }
}

struct ParentView: View {
    @State private var isSwitchOn = false

    var body: some View {
        ChildView(isOn: $isSwitchOn)
    }
}
```
- `@Binding`을 사용하면 `ParentView`의 `@State` 값을 `ChildView`에서도 조작할 수 있음.

### 📌 **@ObservedObject & @Published**
복잡한 데이터 모델을 관리할 때 `ObservableObject`를 사용함.

```swift
class CounterModel: ObservableObject {
    @Published var count = 0
}

struct CounterView: View {
    @ObservedObject var counter = CounterModel()

    var body: some View {
        VStack {
            Text("Count: \(counter.count)")

            Button("증가") {
                counter.count += 1
            }
        }
    }
}
```
- `@Published`가 붙은 프로퍼티가 변경되면 이를 감지하고 뷰를 업데이트함.

---

## 4. **레이아웃 시스템**
SwiftUI는 `HStack`, `VStack`, `ZStack`을 사용하여 UI를 배치함.

### 📌 **HStack (가로 정렬)**
```swift
HStack {
    Text("왼쪽")
    Text("가운데")
    Text("오른쪽")
}
```

### 📌 **VStack (세로 정렬)**
```swift
VStack {
    Text("위")
    Text("중간")
    Text("아래")
}
```

### 📌 **ZStack (겹쳐서 배치)**
```swift
ZStack {
    Color.blue
        .ignoresSafeArea()
    Text("앞에 있는 뷰")
        .foregroundColor(.white)
}
```

---

## 5. **네비게이션 & 리스트**
SwiftUI에서는 `NavigationView`와 `List`를 사용하여 화면 간 이동 및 리스트를 쉽게 만들 수 있음.

### 📌 **NavigationView & NavigationLink**
```swift
NavigationView {
    VStack {
        NavigationLink(destination: Text("두 번째 화면")) {
            Text("다음 화면으로 이동")
                .padding()
                .background(Color.blue)
                .foregroundColor(.white)
                .cornerRadius(10)
        }
    }
    .navigationTitle("홈 화면")
}
```

### 📌 **List (목록 뷰)**
```swift
struct Item: Identifiable {
    let id = UUID()
    let name: String
}

struct ListView: View {
    let items = [Item(name: "사과"), Item(name: "바나나"), Item(name: "오렌지")]

    var body: some View {
        List(items) { item in
            Text(item.name)
        }
    }
}
```
- `Identifiable` 프로토콜을 구현하면 `List`에서 고유한 식별자를 가질 수 있음.

---

## 6. **애니메이션**
SwiftUI에서는 간단한 코드만으로 애니메이션을 적용할 수 있음.

```swift
struct AnimationView: View {
    @State private var isExpanded = false

    var body: some View {
        VStack {
            Rectangle()
                .frame(width: isExpanded ? 200 : 100, height: 100)
                .animation(.easeInOut, value: isExpanded)

            Button("변경") {
                isExpanded.toggle()
            }
        }
    }
}
```
- `animation(.easeInOut, value: isExpanded)`을 사용하여 애니메이션을 적용함다.

---

## 7. **다크 모드 지원**
SwiftUI는 기본적으로 다크 모드를 지원함.

```swift
Color.primary // 다크 모드에서 자동 변경
```

배경색을 다크 모드에 따라 다르게 설정하려면 `@Environment(\.colorScheme)`을 사용함.

```swift
struct DarkModeView: View {
    @Environment(\.colorScheme) var colorScheme

    var body: some View {
        Text("현재 모드: \(colorScheme == .dark ? "다크" : "라이트")")
            .padding()
            .background(colorScheme == .dark ? Color.black : Color.white)
            .foregroundColor(colorScheme == .dark ? Color.white : Color.black)
    }
}
```

---

SwiftUI는 UIKit보다 코드가 간결하고 유지보수하기 쉬운 장점이 있음.