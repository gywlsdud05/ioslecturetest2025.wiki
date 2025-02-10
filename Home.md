Welcome to the ioslecturetest2025 wiki!


### 📌 **Swift의 클로저(Closure)란?**  
클로저(Closure)는 **코드 블록을 변수처럼 저장하고, 전달하고, 실행할 수 있는 기능**.   
Swift에서는 **익명 함수(Anonymous Function)**의 역할을 하며, 함수와 비슷하지만 조금 더 유연하게 사용될 수 있음.  

💡 **주요 특징**  
- 코드 블록을 변수처럼 저장하여 전달할 수 있음.  
- 함수와 유사하지만, 함수보다 간결하고 가벼운 형태임.  
- `in` 키워드를 사용하여 매개변수와 실행 코드 블록을 구분함.  
- 클로저는 **값 캡처(Capture)** 기능을 통해 외부 변수에 접근할 수 있음.  

---

## 1. **기본적인 클로저 문법**
클로저의 기본 형태는 다음과 같음.

```swift
{ (매개변수 목록) -> 반환 타입 in
    실행 코드
}
```

### 📌 **예제 1: 기본적인 클로저**
```swift
let greet = { (name: String) -> String in
    return "Hello, \(name)!"
}

print(greet("Swift"))  // 출력: Hello, Swift!
```
- `greet` 변수에 클로저를 저장함.  
- `name` 매개변수를 받아 문자열을 반환하는 구조임.  

---

## 2. **함수의 매개변수로 클로저 전달**
클로저는 **함수의 매개변수로 전달**할 수도 있음.

```swift
func performOperation(a: Int, b: Int, operation: (Int, Int) -> Int) {
    let result = operation(a, b)
    print("결과: \(result)")
}
```

### 📌 **예제 2: 클로저를 함수의 매개변수로 전달**
```swift
performOperation(a: 5, b: 3, operation: { (x, y) in
    return x + y
})  
// 출력: 결과: 8
```
- `operation` 매개변수에 `(Int, Int) -> Int` 형태의 클로저를 전달함.  
- `x + y` 계산 후 결과를 반환함.  

---

## 3. **클로저 문법 축약 (Closure Expression Syntax)**
Swift에서는 **클로저를 더 간결하게 표현**할 수 있음.  

### 📌 **축약 1: 타입 유추(Type Inference)**
매개변수의 타입과 반환 타입은 Swift가 유추할 수 있음.  
```swift
performOperation(a: 5, b: 3, operation: { x, y in x + y })
```

### 📌 **축약 2: 후행 클로저(Trailing Closure)**
함수의 마지막 매개변수가 클로저라면, **함수 호출 뒤에 바로 클로저를 작성할 수 있음.**  
```swift
performOperation(a: 5, b: 3) { x, y in x + y }
```

### 📌 **축약 3: 단축 인자 이름($0, $1 사용)**
Swift에서는 매개변수를 `$0, $1, $2` 등의 단축된 이름으로 접근 가능함.  
```swift
performOperation(a: 5, b: 3) { $0 + $1 }
```
- `$0` → 첫 번째 매개변수 (`x`)  
- `$1` → 두 번째 매개변수 (`y`)  

---

## 4. **클로저의 값 캡처 (Capture)**
클로저는 **외부 변수의 값을 캡처(Capture)하여 내부에서 사용할 수 있음.**  

```swift
func makeCounter() -> () -> Int {
    var count = 0
    return {
        count += 1
        return count
    }
}

let counter = makeCounter()

print(counter())  // 1
print(counter())  // 2
print(counter())  // 3
```
- `count` 변수는 `makeCounter()` 함수의 내부에서 선언되었지만, 반환된 클로저 내부에서 계속 유지됨.
- `counter()`가 실행될 때마다 `count` 값이 증가함.  
- **클로저가 `count` 변수를 캡처하여 유지하기 때문**에 `count` 값이 계속 증가함.  

---

## 5. **@escaping 클로저**
일반적으로 클로저는 **함수 내부에서 실행되지만**, 특정 상황에서는 **함수가 종료된 후에도 실행**될 수 있음.  
이럴 때 `@escaping` 키워드를 사용해야 함.

```swift
var completionHandlers: [() -> Void] = []

func addCompletionHandler(handler: @escaping () -> Void) {
    completionHandlers.append(handler)
}

addCompletionHandler {
    print("나중에 실행될 클로저!")
}

// 이후에 실행 가능
completionHandlers.first?()  // 출력: 나중에 실행될 클로저!
```
- `@escaping`을 사용하면 클로저가 함수의 실행이 끝난 후에도 유지됨.  
- 네트워크 요청이나 비동기 작업에서 많이 사용됨.  

---

## 6. **자동 클로저 (@autoclosure)**
`@autoclosure`를 사용하면 **매개변수로 전달된 표현식을 자동으로 클로저로 감싸줌.**  

```swift
func delayedPrint(_ message: @autoclosure () -> String) {
    print(message())
}

delayedPrint("자동 클로저!")  // 출력: 자동 클로저!
```
- `@autoclosure`를 사용하면 `delayedPrint("자동 클로저!")`처럼 클로저를 `{ "자동 클로저!" }`로 감싸지 않고도 사용 가능함.  

---

### 📌 **정리**
✅ 클로저는 **코드 블록을 변수처럼 저장하고 전달하는 기능**임.  
✅ `in` 키워드로 매개변수와 실행 블록을 구분함.  
✅ 후행 클로저(Trailing Closure), `$0, $1` 등의 단축 문법을 사용하여 간결하게 작성할 수 있음.  
✅ 클로저는 **값을 캡처(Capture)하여 외부 변수에 접근**할 수 있음.  
✅ `@escaping`을 사용하면 **클로저가 함수 종료 후에도 유지될 수 있음.**  
✅ `@autoclosure`를 사용하면 **표현식을 자동으로 클로저로 변환할 수 있음.**  

Swift에서 클로저는 **콜백(callback)**, **비동기 작업**, **UI 이벤트 처리** 등에서 자주 사용됨.