# 技術問題

## 多隻 API 的情境
### **問題：在 iOS 如何處理多支 API 的情境？**

<details>
  <summary>點擊查看答案</summary>

  在 iOS 開發中，處理多個 API 的情境可以使用不同的方法，包括 GCD、Combine 和 async/await。這裡提供三種常用的實現方式：

  ### 1. **使用 GCD（Grand Central Dispatch）**
  
  **步驟：**
  
  1. **創建 `DispatchGroup`：**
      - 使用 `DispatchGroup` 來追踪多個異步任務，確保所有 API 都完成後再處理結果。
  
  2. **執行 API 請求：**
      - 對於每個 API 請求，使用 `dispatchGroup.enter()` 來標記進入群組，然後在請求完成時使用 `dispatchGroup.leave()` 標記離開群組。
  
  3. **處理結果：**
      - 使用 `dispatchGroup.notify(queue:)` 方法，在所有請求完成後執行結果處理的代碼。
  
  **代碼範例：**
  
  ```swift
  import Foundation
  
  // 1. 創建 DispatchGroup
  let dispatchGroup = DispatchGroup()
  
  // 2. 執行 API 請求
  dispatchGroup.enter()
  performAPICall1 { result1 in
      // 處理 API 1 的結果
      print("API 1 完成")
      dispatchGroup.leave()
  }
  
  dispatchGroup.enter()
  performAPICall2 { result2 in
      // 處理 API 2 的結果
      print("API 2 完成")
      dispatchGroup.leave()
  }
  
  dispatchGroup.enter()
  performAPICall3 { result3 in
      // 處理 API 3 的結果
      print("API 3 完成")
      dispatchGroup.leave()
  }
  
  // 3. 在所有 API 完成後處理結果
  dispatchGroup.notify(queue: .main) {
      print("所有 API 請求已完成")
      // 處理合併後的結果或更新 UI
  }
  
  // 模擬的 API 請求方法
  func performAPICall1(completion: @escaping (String) -> Void) {
      DispatchQueue.global().asyncAfter(deadline: .now() + 1) {
          completion("Result from API 1")
      }
  }
  
  func performAPICall2(completion: @escaping (String) -> Void) {
      DispatchQueue.global().asyncAfter(deadline: .now() + 2) {
          completion("Result from API 2")
      }
  }
  
  func performAPICall3(completion: @escaping (String) -> Void) {
      DispatchQueue.global().asyncAfter(deadline: .now() + 1.5) {
          completion("Result from API 3")
      }
  }
  ```
  
  ### 2. **使用 Combine**
  
  **步驟：**
  
  1. **創建 Publishers：**
      - 每個 API 請求可以封裝成一個 Publisher。
  
  2. **使用 `combineLatest` 或 `zip`：**
      - 如果 API 的結果之間有依賴性，可以使用 `zip` 或 `combineLatest` 操作符來等待所有請求完成後再處理。
  
  3. **訂閱結果：**
      - 使用 `sink` 來訂閱合併後的結果並處理。
  
  **代碼範例：**
  
  ```swift
  import Combine
  import Foundation
  
  var cancellables = Set<AnyCancellable>()
  
  let publisher1 = performAPICall1().eraseToAnyPublisher()
  let publisher2 = performAPICall2().eraseToAnyPublisher()
  let publisher3 = performAPICall3().eraseToAnyPublisher()
  
  Publishers.Zip3(publisher1, publisher2, publisher3)
      .sink(receiveCompletion: { completion in
          switch completion {
          case .finished:
              print("所有 API 請求已完成")
          case .failure(let error):
              print("發生錯誤：\(error)")
          }
      }, receiveValue: { result1, result2, result3 in
          // 處理合併後的結果
          print("API 1: \(result1), API 2: \(result2), API 3: \(result3)")
      })
      .store(in: &cancellables)
  
  // 模擬的 API 請求方法
  func performAPICall1() -> Future<String, Error> {
      return Future { promise in
          DispatchQueue.global().asyncAfter(deadline: .now() + 1) {
              promise(.success("Result from API 1"))
          }
      }
  }
  
  func performAPICall2() -> Future<String, Error> {
      return Future { promise in
          DispatchQueue.global().asyncAfter(deadline: .now() + 2) {
              promise(.success("Result from API 2"))
          }
      }
  }
  
  func performAPICall3() -> Future<String, Error> {
      return Future { promise in
          DispatchQueue.global().asyncAfter(deadline: .now() + 1.5) {
              promise(.success("Result from API 3"))
          }
      }
  }
  ```
  
  ### 3. **使用 async/await**
  
  **步驟：**
  
  1. **將 API 請求封裝為 async 函數：**
      - 利用 Swift 5.5 引入的 async/await 特性，可以將 API 請求封裝為 async 函數。
  
  2. **使用 `async let` 並行執行：**
      - 使用 `async let` 關鍵字來並行執行多個 API 請求。
  
  3. **等待所有結果：**
      - 使用 `await` 關鍵字等待所有請求完成後再處理結果。
  
  **代碼範例：**
  
  ```swift
  import Foundation
  
  func fetchAllData() async {
      async let result1 = performAPICall1()
      async let result2 = performAPICall2()
      async let result3 = performAPICall3()
  
      do {
          let (response1, response2, response3) = try await (result1, result2, result3)
          print("API 1: \(response1), API 2: \(response2), API 3: \(response3)")
      } catch {
          print("發生錯誤：\(error)")
      }
  }
  
  // 模擬的 API 請求方法
  func performAPICall1() async throws -> String {
      try await Task.sleep(nanoseconds: 1 * 1_000_000_000)
      return "Result from API 1"
  }
  
  func performAPICall2() async throws -> String {
      try await Task.sleep(nanoseconds: 2 * 1_000_000_000)
      return "Result from API 2"
  }
  
  func performAPICall3() async throws -> String {
      try await Task.sleep(nanoseconds: 1.5 * 1_000_000_000)
      return "Result from API 3"
  }
  ```
  
  ### **結論：**
  
  - **GCD**：適合處理傳統的異步操作，對於需要手動控制任務流程的場景非常有效。
  - **Combine**：適合用於響應式編程，特別是在需要處理多個 Publisher 的場景下，可以更方便地組合和處理異步結果。
  - **async/await**：Swift 最新的並行處理特性，提供了更直觀和簡潔的語法來處理異步操作，適合現代 iOS 開發。

</details>

### **問題：在 iOS 中，如何處理需要互相等待的多支 API？**

<details>
  <summary>點擊查看答案</summary>

  當多個 API 需要依賴彼此的結果時，可以採用以下三種方法來處理：

  ### 1. **使用 GCD（Grand Central Dispatch）**

  **步驟：**

  1. **順序執行 API 請求：**
     - 使用異步的方式執行第一個 API 請求，在其完成的回調中執行下一個 API。

  2. **處理每個 API 的結果：**
     - 每個 API 完成後，將結果傳遞給下一個 API，直到所有請求完成。

  **代碼範例：**

  ```swift
  import Foundation

  performAPICall1 { result1 in
      // 使用 result1 作為下一個 API 的輸入
      performAPICall2(input: result1) { result2 in
          // 使用 result2 作為下一個 API 的輸入
          performAPICall3(input: result2) { result3 in
              // 所有 API 請求完成，處理結果
              print("API 1: \(result1), API 2: \(result2), API 3: \(result3)")
          }
      }
  }

  // 模擬的 API 請求方法
  func performAPICall1(completion: @escaping (String) -> Void) {
      DispatchQueue.global().asyncAfter(deadline: .now() + 1) {
          completion("Result from API 1")
      }
  }

  func performAPICall2(input: String, completion: @escaping (String) -> Void) {
      DispatchQueue.global().asyncAfter(deadline: .now() + 1.5) {
          completion("Processed \(input) and Result from API 2")
      }
  }

  func performAPICall3(input: String, completion: @escaping (String) -> Void) {
      DispatchQueue.global().asyncAfter(deadline: .now() + 2) {
          completion("Processed \(input) and Result from API 3")
      }
  }
  ```

  ### 2. **使用 Combine**

  **步驟：**

  1. **順序執行 Publishers：**
     - 使用 `flatMap` 來處理一個 API 的結果，並將其傳遞給下一個 API。

  2. **訂閱最終結果：**
     - 使用 `sink` 來處理最終 API 的結果。

  **代碼範例：**

  ```swift
  import Combine
  import Foundation

  var cancellables = Set<AnyCancellable>()

  performAPICall1()
      .flatMap { result1 in
          performAPICall2(input: result1)
      }
      .flatMap { result2 in
          performAPICall3(input: result2)
      }
      .sink(receiveCompletion: { completion in
          switch completion {
          case .finished:
              print("所有 API 請求已完成")
          case .failure(let error):
              print("發生錯誤：\(error)")
          }
      }, receiveValue: { result3 in
          print("最終結果: \(result3)")
      })
      .store(in: &cancellables)

  // 模擬的 API 請求方法
  func performAPICall1() -> Future<String, Error> {
      return Future { promise in
          DispatchQueue.global().asyncAfter(deadline: .now() + 1) {
              promise(.success("Result from API 1"))
          }
      }
  }

  func performAPICall2(input: String) -> Future<String, Error> {
      return Future { promise in
          DispatchQueue.global().asyncAfter(deadline: .now() + 1.5) {
              promise(.success("Processed \(input) and Result from API 2"))
          }
      }
  }

  func performAPICall3(input: String) -> Future<String, Error> {
      return Future { promise in
          DispatchQueue.global().asyncAfter(deadline: .now() + 2) {
              promise(.success("Processed \(input) and Result from API 3"))
          }
      }
  }
  ```

  ### 3. **使用 async/await**

  **步驟：**

  1. **順序執行 async 函數：**
     - 使用 `await` 來順序執行每個 API 請求，並將前一個結果傳遞給下一個。

  2. **等待結果：**
     - 使用 `try await` 處理每個 API 的返回值，直到所有請求完成。

  **代碼範例：**

  ```swift
  import Foundation

  func fetchAllData() async {
      do {
          let result1 = try await performAPICall1()
          let result2 = try await performAPICall2(input: result1)
          let result3 = try await performAPICall3(input: result2)
          print("API 1: \(result1), API 2: \(result2), API 3: \(result3)")
      } catch {
          print("發生錯誤：\(error)")
      }
  }

  // 模擬的 API 請求方法
  func performAPICall1() async throws -> String {
      try await Task.sleep(nanoseconds: 1 * 1_000_000_000)
      return "Result from API 1"
  }

  func performAPICall2(input: String) async throws -> String {
      try await Task.sleep(nanoseconds: 1.5 * 1_000_000_000)
      return "Processed \(input) and Result from API 2"
  }

  func performAPICall3(input: String) async throws -> String {
      try await Task.sleep(nanoseconds: 2 * 1_000_000_000)
      return "Processed \(input) and Result from API 3"
  }
  ```

  ### **結論：**

  - **GCD**：適合傳統的異步操作，適合需要明確控制任務順序的場景。
  - **Combine**：使用響應式編程來順序處理 API 請求，適合需要依賴鏈式操作的情境。
  - **async/await**：現代的並行處理方法，提供直觀的語法來處理順序 API 調用，特別適合複雜的依賴關係。

</details>

## Closure Capture list / Retain Cycle / @escaping @autoclosure 說明
### **問題：Closure Capture list 是什麼？**

<details>
  <summary>點擊查看答案</summary>

#### **1. Closure Capture List 的定義**

在 Swift 中，閉包（Closure）是一種自包含的功能塊，可以捕捉並存儲其周圍範圍內的變量和常量。這個過程稱為“捕捉”（capture）。當閉包在捕捉的過程中會導致循環引用時，我們可以使用“Capture List”來打破這種循環。

Capture List 是在閉包表達式的開頭使用的列表，通過它可以明確指定閉包如何捕捉外部變量（使用強引用或弱引用）。

#### **2. Capture List 的語法**

Capture List 是一組在方括號 `[]` 內的變量或常量，通常在閉包的參數列表之前。每個項目都是一個變量名稱後跟一個修飾符（例如 `weak` 或 `unowned`），用來明確指定閉包應該如何捕捉這些變量。

**範例**：
```swift
class SomeClass {
    var value: Int = 0
}

var instance = SomeClass()

let closure = { [weak instance] in
    print(instance?.value ?? 0)
}
```

在這個範例中，`instance` 是用 `weak` 捕捉的，這樣可以避免閉包和 `instance` 之間的強引用循環。

#### **3. Capture List 的應用場景**

- **避免強引用循環**：
  - 當閉包和它捕捉的對象之間形成強引用循環時，對象不會被釋放，導致內存洩漏。使用 Capture List 可以通過捕捉弱引用或無主引用來打破這個循環。

  **範例**：
  ```swift
  class ViewController {
      var buttonTitle: String = "Click me"
      lazy var buttonAction: () -> Void = { [unowned self] in
          print(self.buttonTitle)
      }
  }
  ```
  在這個範例中，`self` 是用 `unowned` 來捕捉的，以避免 `ViewController` 和 `buttonAction` 之間的強引用循環。

- **控制變量捕捉方式**：
  - 當需要確保變量在閉包執行時不會被釋放或變更時，可以使用 Capture List 強制閉包捕捉一個強引用或特定的值。

  **範例**：
  ```swift
  var count = 0
  let incrementer = { [count] in
      print("Count is \(count)")
  }
  count = 10
  incrementer() // 輸出：Count is 0
  ```
  在這個範例中，`count` 被捕捉為初始值 `0`，即使在閉包外將其更改為 `10`，閉包仍然使用的是當前捕捉時的值。

#### **4. 使用 Capture List 的最佳實踐**

- **避免循環引用**: 當閉包需要捕捉某個對象並且該對象可能會在閉包內被引用時，使用 Capture List 可以防止強引用循環，確保內存能夠被正確釋放。
- **明確捕捉行為**: 使用 Capture List 可以使捕捉行為變得更清晰，從而提高代碼的可讀性和可預測性。

#### **總結**

- Capture List 是 Swift 中閉包的一個重要特性，用於控制閉包如何捕捉外部變量。
- 它可以幫助我們避免強引用循環，從而防止內存洩漏。
- 在涉及到引用類型時，理解並正確使用 Capture List 是確保代碼高效和穩定的關鍵。

</details>

### **問題：如何避免 Retain Cycle？**

<details>
  <summary>點擊查看答案</summary>

#### **1. Retain Cycle 的定義**

在 Swift 中，當兩個或多個對象之間存在強引用，且它們互相保持對方的引用時，就會導致 `Retain Cycle`，也稱為“強引用循環”。這種情況下，涉及到的對象都無法被釋放，導致內存洩漏。

#### **2. 避免 Retain Cycle 的方法**

- **使用弱引用（`weak`）**:
  - `weak` 是一種不會增加引用計數的引用。當對象的引用計數降至 0 時，該對象會被釋放，而 `weak` 變量會自動設置為 `nil`。

  **範例**：
  ```swift
  class Person {
      var name: String
      weak var spouse: Person?

      init(name: String) {
          self.name = name
      }
  }

  var john: Person? = Person(name: "John")
  var jane: Person? = Person(name: "Jane")

  john?.spouse = jane
  jane?.spouse = john

  john = nil
  jane = nil
  ```
  在這個範例中，`spouse` 屬性被聲明為 `weak`，因此不會形成強引用循環，`john` 和 `jane` 會在釋放後正確地被回收。

- **使用無主引用（`unowned`）**:
  - `unowned` 也是一種不會增加引用計數的引用，不同於 `weak`，`unowned` 在對象被釋放後不會設置為 `nil`。因此，如果在對象被釋放後訪問 `unowned` 變量，會導致崩潰。

  **範例**：
  ```swift
  class Customer {
      var name: String
      var card: CreditCard?

      init(name: String) {
          self.name = name
      }
  }

  class CreditCard {
      let number: UInt64
      unowned var customer: Customer

      init(number: UInt64, customer: Customer) {
          self.number = number
          self.customer = customer
      }
  }

  var john: Customer? = Customer(name: "John")
  john?.card = CreditCard(number: 1234_5678_9012_3456, customer: john!)

  john = nil
  ```
  在這個範例中，`CreditCard` 類中的 `customer` 屬性被聲明為 `unowned`，這樣可以避免循環引用，並且確保在 `Customer` 被釋放時，`CreditCard` 不會保留對它的強引用。

- **使用 `Closure Capture List`**:
  - 當閉包內部捕捉了外部對象時，應使用 Capture List 明確指定閉包對這些對象的引用方式。通常使用 `weak` 或 `unowned` 來避免強引用循環。

  **範例**：
  ```swift
  class ViewController {
      var title: String = "ViewController"
      lazy var showTitle: () -> Void = { [weak self] in
          print(self?.title ?? "No title")
      }
  }

  var vc: ViewController? = ViewController()
  vc?.showTitle()
  vc = nil
  ```
  在這個範例中，使用了 `[weak self]` 捕捉 `self`，這樣可以避免 `ViewController` 和閉包之間形成循環引用，從而防止內存洩漏。

#### **3. 避免 Retain Cycle 的最佳實踐**

- **優先使用 `weak` 引用**: 在多數情況下，當對象之間不應該互相擁有時，應該使用 `weak` 引用。這適用於大多數 delegate、父子層級關係等場景。
- **在必須確保對象存在時使用 `unowned` 引用**: 當你確信引用的對象在整個應用程序的生命周期內都會存在時，可以使用 `unowned`，這樣可以避免循環引用的同時不需要處理可選值（`Optional`）。
- **使用 Capture List**: 當閉包內捕捉外部對象時，務必使用 Capture List 來明確指定對象的引用方式，避免形成循環引用。

#### **總結**

- 避免 Retain Cycle 的關鍵在於正確管理對象之間的引用關係。
- 使用 `weak` 和 `unowned` 來打破強引用循環，並使用 Closure Capture List 來避免閉包引發的引用循環，是保持內存健康的重要手段。

</details>

### **問題：@escaping 的用途和使用情境？**

<details>
  <summary>點擊查看答案</summary>

#### **1. @escaping 的定義**

在 Swift 中，閉包（Closure）默認是非逃逸（non-escaping）的，這意味著它們必須在函數返回之前執行完畢。如果閉包在函數返回後才被執行，那麼它就是“逃逸的”（escaping）。為了表示一個閉包是逃逸的，需要在閉包的參數類型前面加上 `@escaping` 關鍵字。

#### **2. @escaping 的用途**

`@escaping` 的主要用途是在閉包需要在函數返回後執行時使用。這種情況通常出現在需要將閉包保存起來，稍後在某個異步操作完成後再執行的場景。

#### **3. 使用情境**

- **異步操作**: 
  - 當你需要在異步操作（如網絡請求、讀寫文件等）完成後執行某個閉包，該閉包通常需要標記為 `@escaping`，因為這些操作會在函數返回後才結束。

  **範例**：
  ```swift
  func fetchData(completion: @escaping (String) -> Void) {
      DispatchQueue.global().async {
          // 模擬網絡請求
          let data = "Fetched Data"
          DispatchQueue.main.async {
              completion(data)
          }
      }
  }

  fetchData { data in
      print(data) // 當異步操作完成後，這裡才會被執行
  }
  ```

  在這個範例中，`completion` 閉包被標記為 `@escaping`，因為它在 `fetchData` 函數返回後才會執行。

- **將閉包存儲起來供以後使用**: 
  - 當你需要將閉包存儲在某個屬性或變量中，以便稍後在某個特定時刻執行，它也必須標記為 `@escaping`。

  **範例**：
  ```swift
  class TaskManager {
      var task: (() -> Void)?

      func setTask(_ task: @escaping () -> Void) {
          self.task = task
      }

      func executeTask() {
          task?()
      }
  }

  let manager = TaskManager()
  manager.setTask {
      print("Task executed")
  }
  manager.executeTask() // 輸出：Task executed
  ```

  在這個範例中，`task` 被保存為 `TaskManager` 的屬性，因此 `task` 閉包需要標記為 `@escaping`。

#### **4. 注意事項**

- **內存管理**: 使用 `@escaping` 時要特別注意內存管理，因為閉包可能會捕捉對象並導致強引用循環（Retain Cycle）。這時候可以使用 `weak` 或 `unowned` 來避免循環引用。
  
  **範例**：
  ```swift
  class SomeClass {
      var value: String = "Hello"
      func performTask(completion: @escaping () -> Void) {
          DispatchQueue.global().async {
              [weak self] in
              print(self?.value ?? "No value")
              completion()
          }
      }
  }
  ```

  在這個範例中，使用 `[weak self]` 來避免 `SomeClass` 和閉包之間形成強引用循環。

#### **5. @escaping 的最佳實踐**

- **僅在必要時使用 `@escaping`**: 如果閉包在函數返回之前執行完畢，則不需要使用 `@escaping`。這可以使代碼更加簡潔並減少內存管理的複雜性。
- **正確處理內存管理**: 在需要捕捉引用類型對象時，使用 `weak` 或 `unowned` 來避免強引用循環，確保內存不會洩漏。

#### **總結**

- `@escaping` 用於標記那些可能在函數返回後執行的閉包，這些閉包通常與異步操作或延遲執行有關。
- 理解和正確使用 `@escaping` 能夠讓你的 Swift 代碼在處理閉包時更加靈活和安全。

</details>

### **問題：@autoclosure 的用途和使用情境？**

<details>
  <summary>點擊查看答案</summary>

#### **1. @autoclosure 的定義**

`@autoclosure` 是 Swift 中的一個屬性，用於自動將表達式包裝為閉包。這使得在呼叫函數時，可以省略顯式的閉包語法，而是直接傳入一個表達式。`@autoclosure` 主要用於延遲求值（Lazy Evaluation），即只有在閉包真正被執行時，表達式才會被求值。

#### **2. @autoclosure 的用途**

`@autoclosure` 的主要用途是簡化函數接口，讓函數的使用者可以傳入一個表達式，而不是明確地寫出一個閉包。這通常用於有條件的求值或延遲求值的場景，特別是在處理布爾表達式、斷言和錯誤處理時。

#### **3. 使用情境**

- **簡化布爾表達式的函數調用**:
  - `@autoclosure` 可以用來簡化布爾條件判斷函數的調用，使代碼更加易讀。

  **範例**：
  ```swift
  func check(condition: @autoclosure () -> Bool) {
      if condition() {
          print("Condition is true")
      } else {
          print("Condition is false")
      }
  }

  let isValid = true
  check(condition: isValid) // 這裡的 `isValid` 被自動包裝為閉包
  ```

  在這個範例中，`check` 函數接受一個 `@autoclosure` 參數，這樣你可以直接傳入 `isValid` 而不需要明確寫出 `{ isValid }`。

- **斷言或錯誤處理**:
  - `@autoclosure` 常用於斷言函數中，使得斷言消息或條件在出錯時才會被計算。

  **範例**：
  ```swift
  func assert(condition: @autoclosure () -> Bool, message: @autoclosure () -> String) {
      if !condition() {
          print("Assertion failed: \(message())")
      }
  }

  let number = 5
  assert(condition: number > 10, message: "Number is too small") // 只有當條件為 false 時，才會計算訊息
  ```

  在這個範例中，`@autoclosure` 使得 `message` 只有在 `condition` 為 `false` 時才會被計算，避免了不必要的性能開銷。

- **與 `??` 和 `&&`/`||` 等操作符一起使用**:
  - `@autoclosure` 經常用於實現操作符的函數，例如 Swift 標準庫中 `??` 操作符的實現。

  **範例**：
  ```swift
  func ??<T>(optional: T?, defaultValue: @autoclosure () -> T) -> T {
      switch optional {
      case .some(let value):
          return value
      case .none:
          return defaultValue()
      }
  }

  let name: String? = nil
  let displayName = name ?? "Default Name" // "Default Name" 只有在 `name` 為 nil 時才會被計算
  ```

  在這個範例中，`??` 操作符利用 `@autoclosure` 延遲計算默認值，只有在 `optional` 為 `nil` 時才會計算 `defaultValue()`。

#### **4. 注意事項**

- **避免濫用 `@autoclosure`**: 儘管 `@autoclosure` 可以讓代碼更簡潔，但過度使用可能會降低代碼的可讀性，特別是當使用者不了解其工作原理時。
- **與 `@escaping` 一起使用**: 默認情況下，`@autoclosure` 是非逃逸的（non-escaping），但如果你需要讓自動閉包逃逸，可以使用 `@autoclosure @escaping`。

  **範例**：
  ```swift
  func storeClosure(closure: @escaping @autoclosure () -> Bool) {
      let storedClosure = closure
      print("Closure stored: \(storedClosure())")
  }

  let isActive = true
  storeClosure(closure: isActive)
  ```

#### **5. @autoclosure 的最佳實踐**

- **合理使用 `@autoclosure` 來簡化函數調用**: 當你的函數需要延遲求值且希望保持接口簡潔時，可以考慮使用 `@autoclosure`。
- **保持代碼可讀性**: 使用 `@autoclosure` 時，確保代碼的邏輯清晰，以免未來的開發者難以理解閉包是何時執行的。

#### **總結**

- `@autoclosure` 用於將傳入的表達式自動轉換為閉包，常用於延遲求值的場景。
- 這使得函數接口更加簡潔，但使用時需謹慎，以免降低代碼的可讀性。

</details>

### **問題：`weak` 和 `unowned` 的差別？**

<details>
  <summary>點擊查看答案</summary>

#### **1. 基本定義**

在 Swift 中，`weak` 和 `unowned` 都是用來解決強引用循環（Retain Cycle）問題的引用類型修飾符。它們用於修飾對象之間的引用，以防止對象無法被釋放，導致內存洩漏。然而，`weak` 和 `unowned` 在使用方式和適用場景上有一些重要的差異。

- **`weak` 引用**：
  - **定義**：`weak` 是一種可選（Optional）的引用，當所引用的對象被釋放時，`weak` 引用會自動設置為 `nil`。
  - **特性**：
    - 必須聲明為可選類型（`Optional`）。
    - 不增加引用計數。
    - 適用於引用可能會變為 `nil` 的情況。

- **`unowned` 引用**：
  - **定義**：`unowned` 是一種非可選（Non-Optional）的引用，當所引用的對象被釋放後，`unowned` 引用不會變為 `nil`，但如果試圖訪問已釋放的對象，會導致運行時錯誤（Crash）。
  - **特性**：
    - 不需要聲明為可選類型。
    - 不增加引用計數。
    - 適用於引用在其生命週期內始終存在的情況。

#### **2. 使用場景比較**

- **使用 `weak` 的場景**：
  - **可選引用**：當引用的對象可能在引用存在期間被釋放，需要安全地處理引用變為 `nil` 的情況。
  - **避免強引用循環**：常見於 delegate 模式中，子對象引用父對象，且父對象不應被子對象強引用。

  **範例**：
  ```swift
  class Person {
      var name: String
      weak var spouse: Person?
      
      init(name: String) {
          self.name = name
      }
  }
  
  var john: Person? = Person(name: "John")
  var jane: Person? = Person(name: "Jane")
  
  john?.spouse = jane
  jane?.spouse = john
  
  john = nil
  jane = nil
  // 此時 john 和 jane 都會被正確釋放，因為 spouse 是弱引用
  ```

- **使用 `unowned` 的場景**：
  - **非可選引用**：當你確信引用的對象在引用存在期間不會被釋放。
  - **父子對象關係**：父對象持有子對象的強引用，而子對象持有父對象的無主引用，確保子對象不會延長父對象的生命週期。

  **範例**：
  ```swift
  class Customer {
      var name: String
      var card: CreditCard?
      
      init(name: String) {
          self.name = name
      }
  }
  
  class CreditCard {
      let number: UInt64
      unowned let customer: Customer
      
      init(number: UInt64, customer: Customer) {
          self.number = number
          self.customer = customer
      }
  }
  
  var john: Customer? = Customer(name: "John")
  john?.card = CreditCard(number: 1234_5678_9012_3456, customer: john!)
  
  john = nil
  // 當 john 被設為 nil 時，CreditCard 也會被釋放，因為 customer 是無主引用
  ```

#### **3. 主要差異點**

| 特性                     | `weak`                                           | `unowned`                                    |
|------------------------|--------------------------------------------------|----------------------------------------------|
| **可選性**               | 必須是可選類型（Optional）                           | 非可選類型（Non-Optional）                     |
| **引用對象釋放後的行為** | 自動設置為 `nil`                                    | 不會設置為 `nil`，試圖訪問會導致崩潰               |
| **適用場景**             | 引用可能會變為 `nil`，需要安全處理引用的消失           | 引用在生命週期內始終存在，且不會變為 `nil`            |
| **常見用途**             | Delegate 模式、父子對象中子對象對父對象的引用           | 父子對象中子對象對父對象的無主引用（確保父對象存在）  |

#### **4. 具體範例解析**

- **`weak` 的範例**：

  ```swift
  class Teacher {
      var name: String
      weak var student: Student?
      
      init(name: String) {
          self.name = name
      }
  }
  
  class Student {
      var name: String
      var teacher: Teacher
      
      init(name: String, teacher: Teacher) {
          self.name = name
          self.teacher = teacher
      }
  }
  
  var mrSmith: Teacher? = Teacher(name: "Mr. Smith")
  var alice: Student? = Student(name: "Alice", teacher: mrSmith!)
  
  mrSmith?.student = alice
  
  mrSmith = nil
  // 因為 teacher 對 student 是強引用，而 student 對 teacher 是弱引用，mrSmith 被釋放後，teacher 會自動設為 nil，不會造成強引用循環
  ```

- **`unowned` 的範例**：

  ```swift
  class Owner {
      var name: String
      var vehicle: Vehicle?
      
      init(name: String) {
          self.name = name
      }
  }
  
  class Vehicle {
      let model: String
      unowned let owner: Owner
      
      init(model: String, owner: Owner) {
          self.model = model
          self.owner = owner
      }
  }
  
  var owner: Owner? = Owner(name: "Alice")
  owner?.vehicle = Vehicle(model: "Tesla", owner: owner!)
  
  owner = nil
  // 當 owner 被設為 nil 時，vehicle 也會被釋放，因為 owner 是無主引用
  ```

#### **5. 使用上的注意事項**

- **選擇合適的引用類型**：
  - 如果不確定引用對象是否會在引用存在期間被釋放，應選擇 `weak`。
  - 如果確信引用對象在引用存在期間不會被釋放，並且希望避免可選類型帶來的額外處理，可以選擇 `unowned`。

- **避免使用 `unowned` 引用可變為 `nil` 的對象**：
  - 使用 `unowned` 引用的對象在引用存在期間應該始終存在，否則會導致運行時錯誤。

- **理解引用週期**：
  - 在設計類之間的引用關係時，應仔細考慮使用 `weak` 或 `unowned` 來避免強引用循環，確保內存能夠被正確釋放。

#### **6. 總結**

- **`weak`** 和 **`unowned`** 都是用來避免強引用循環的工具，但它們適用於不同的情境。
- **`weak`** 引用適用於引用可能會變為 `nil` 的情況，並且必須是可選類型。
- **`unowned`** 引用適用於引用在其生命週期內始終存在的情況，並且不需要是可選類型。
- 正確選擇和使用這兩種引用類型，有助於有效管理內存，避免內存洩漏和運行時錯誤。

</details>

## Race Condition
- Race Condition 什麼時候會發生？怎麼解決？

## Property Wrapper 說明
### **問題：Property Wrapper 是什麼？有什麼應用場景？**

<details>
  <summary>點擊查看答案</summary>

在 Swift 中，`Property Wrapper` 是一種強大的工具，允許你在不改變原有屬性行為的情況下，為屬性添加額外的邏輯或功能。通過使用 `Property Wrapper`，你可以重複使用屬性邏輯，減少代碼重複，並提升代碼的可讀性和可維護性。

#### **1. `Property Wrapper` 的定義**

`Property Wrapper` 是一個使用 `@propertyWrapper` 修飾的結構體或類，它封裝了屬性值的讀取和寫入邏輯。當你應用 `Property Wrapper` 到一個屬性時，該屬性將使用 `Property Wrapper` 提供的邏輯來管理其值。

**範例**：
```swift
@propertyWrapper
struct Capitalized {
    private var value: String = ""

    var wrappedValue: String {
        get { value }
        set { value = newValue.capitalized }
    }
}

struct Person {
    @Capitalized var name: String
}

var person = Person(name: "john doe")
print(person.name) // 輸出：John Doe
```

在這個範例中，`Capitalized` 是一個 `Property Wrapper`，它將字符串的首字母大寫。在 `Person` 結構體中，`@Capitalized` 被應用於 `name` 屬性，因此無論 `name` 被賦予什麼值，最終都會被自動轉換為首字母大寫的形式。

#### **2. `Property Wrapper` 的應用場景**

- **數據校驗與格式化**:
  - 你可以使用 `Property Wrapper` 自動地對屬性進行數據校驗或格式化。例如，你可以創建一個 `Property Wrapper` 來確保數值屬性永遠不會為負數，或將字符串屬性自動轉換為特定格式。

  **範例**：
  ```swift
  @propertyWrapper
  struct NonNegative {
      private var value: Int

      init(wrappedValue: Int) {
          self.value = max(0, wrappedValue)
      }

      var wrappedValue: Int {
          get { value }
          set { value = max(0, newValue) }
      }
  }

  struct Account {
      @NonNegative var balance: Int
  }

  var account = Account(balance: -10)
  print(account.balance) // 輸出：0
  ```

- **數據持久化**:
  - `Property Wrapper` 可以用來將屬性值與用戶預設、檔案系統或資料庫中的數據同步。例如，使用 `Property Wrapper` 自動將屬性值保存到 `UserDefaults`。

  **範例**：
  ```swift
  @propertyWrapper
  struct UserDefault<T> {
      let key: String
      let defaultValue: T

      var wrappedValue: T {
          get { UserDefaults.standard.object(forKey: key) as? T ?? defaultValue }
          set { UserDefaults.standard.set(newValue, forKey: key) }
      }
  }

  struct Settings {
      @UserDefault(key: "isDarkMode", defaultValue: false) var isDarkMode: Bool
  }

  var settings = Settings()
  settings.isDarkMode = true
  print(UserDefaults.standard.bool(forKey: "isDarkMode")) // 輸出：true
  ```

- **行為綁定與依賴注入**:
  - `Property Wrapper` 還可以用來將依賴項注入到屬性中，或在屬性改變時觸發特定行為。例如，當屬性值改變時自動更新界面，或在屬性設置時觸發數據更新。

  **範例**：
  ```swift
  @propertyWrapper
  struct Logged<T> {
      private var value: T

      init(wrappedValue: T) {
          self.value = wrappedValue
          print("Initial value set to \(wrappedValue)")
      }

      var wrappedValue: T {
          get { value }
          set {
              print("Value changed from \(value) to \(newValue)")
              value = newValue
          }
      }
  }

  struct User {
      @Logged var username: String
  }

  var user = User(username: "JohnDoe")
  user.username = "JaneDoe" 
  // 輸出：
  // Initial value set to JohnDoe
  // Value changed from JohnDoe to JaneDoe
  ```

#### **總結**:

- `Property Wrapper` 提供了一種簡潔而強大的方式來封裝屬性的邏輯，使得屬性的處理更加可重用和一致。
- 它們在數據校驗、格式化、持久化以及行為綁定等應用場景中非常有用，能顯著提高代碼的可維護性。

透過了解和使用 `Property Wrapper`，你可以創建更乾淨、更具表達力的代碼，並在保持代碼簡潔的同時實現複雜的功能。

</details>

## Concurrency (async/await)
- 如何在 Swift 中使用 async/await 處理 Concurrency？

## 用過 Combine / RxSwift 嗎？
- 你有使用過 Combine 或 RxSwift 嗎？有什麼經驗？

## 用過 SwiftUI 嗎？
- 你有使用過 SwiftUI 嗎？分享你的經驗？

## 如何解析 JSON？
- 怎麼 parse JSON？使用 Codable 還是其他套件？

## 用過 local 資料庫嗎？
- 你有使用過本地資料庫嗎？使用什麼工具或框架？

## Callback 設計
- 你如何決定使用 closure 或 delegate 作為 callback？

## Xcode 分析工具
- 你有使用過什麼 Xcode Analyze 工具？（例如 Zombie,…etc）

## Design Pattern 應用
- 你有應用過什麼設計模式？可以分享一下嗎？

## MVVM
- 什麼是 MVVM？它的主要目的是什么？  
- MVVM 的優點有哪些？  
- 如何實現 Binding？

## Coordinator 模式
- 你有使用過 Coordinator 嗎？如何應用？

## 平常使用什麼架構？
- 你通常使用什麼架構來開發應用？

## UnitTest / UITest
- 你會寫 UnitTest 或 UITest 嗎？  
- Mock 和 Stub 之間有什麼差別？

## Debug 方法
- 你如何進行 Debug？

## Objective-C 和 Swift 的差異
- Objective-C 和 Swift 有什麼差別？

## class 和 struct 的差異
### **問題：在 iOS 中，值類型 (Value Types) 和參考類型 (Reference Types) 有什麼不同？**

<details>
  <summary>點擊查看答案</summary>

在 iOS 開發中，值類型 (Value Types) 和參考類型 (Reference Types) 是兩種不同的數據存儲和操作方式，了解它們的區別對於編寫高效和正確的代碼非常重要。

1. **值類型 (Value Types)**:
   - **定義**: 當你將一個值類型賦值給另一個變量或常量時，它會產生一個副本，兩者之間不會相互影響。Swift 中的結構體 (`struct`)、枚舉 (`enum`)、以及基本數據類型如 `Int`、`Double`、`Bool` 和 `String` 都是值類型。
   - **特性**: 
     - 值類型的變量各自擁有獨立的數據，這意味著在多線程環境下使用時，它們更具安全性，因為不會產生競爭條件 (Race Conditions)。
     - 在傳遞值類型時，會進行**值拷貝 (Pass by Copying)**，即每次傳遞時都會複製一份新的副本，而不是傳遞原始數據的引用。因此，修改副本不會影響原始數據。
   - **存儲方式**: 值類型的數據通常存儲在堆疊 (Stack) 中，這是一種快速且高效的記憶體管理方式。由於每個變量都有自己的副本，值類型不會因為變量之間的賦值而共享記憶體。
   - **應用場景**: 使用值類型的場合通常是數據較為簡單，且你希望確保每個實例彼此獨立不受影響時。

   **範例**:
   ```swift
   struct Point {
       var x: Int
       var y: Int
   }

   var point1 = Point(x: 0, y: 0)
   var point2 = point1 // 這裡 point2 是 point1 的拷貝
   point2.x = 10 // 修改 point2 不會影響 point1

   print(point1.x) // 輸出 0
   print(point2.x) // 輸出 10
   ```

2. **參考類型 (Reference Types)**:
   - **定義**: 當你將一個參考類型賦值給另一個變量或常量時，兩者將共享同一塊內存，修改其中一個變量會影響到另一個。Swift 中的類 (`class`) 是參考類型。
   - **特性**: 
     - 參考類型通過引用來共享相同的數據，因此更適合用於需要共享或互相影響的數據結構。它們適用於表示需要擁有單一共享實例的對象，例如在應用中需要維持狀態的管理器或控制器。
     - 在傳遞參考類型時，會進行**引用傳遞 (Pass by Reference)**，即傳遞的是對內存中實例的引用，而不是實例的副本。因此，對引用的修改會直接影響到原始實例。
   - **存儲方式**: 參考類型的實例通常存儲在堆積 (Heap) 中。堆積是一個較大的記憶體區域，用於存儲動態分配的數據。變量之間的賦值只會傳遞內存地址，而不會複製整個數據。當一個參考類型的變量不再被任何參考時，系統會通過自動引用計數 (ARC) 來回收這部分記憶體。
   - **應用場景**: 當你希望不同的對象共享數據，或需要表示一個具有身份的對象時，使用參考類型會比較合適。

   **範例**:
   ```swift
   class Point {
       var x: Int
       var y: Int

       init(x: Int, y: Int) {
           self.x = x
           self.y = y
       }
   }

   var point1 = Point(x: 0, y: 0)
   var point2 = point1 // 這裡 point2 只是引用了 point1 的內存
   point2.x = 10 // 修改 point2 也會影響 point1

   print(point1.x) // 輸出 10
   print(point2.x) // 輸出 10
   ```

總結來說，值類型傾向於使用於不可變和簡單數據的場景，而參考類型則適合複雜且需要共享狀態的對象。Swift 的 `struct` 和 `class` 是這兩種不同概念的主要代表。理解它們在記憶體中的存儲方式以及值的傳遞方式，有助於你做出更好的架構決策。

</details>

### **問題：Heap memory allocation 與 Stack memory allocation 有什麼不同？**

<details>
  <summary>點擊查看答案</summary>

在計算機科學中，堆積記憶體 (Heap Memory) 和堆疊記憶體 (Stack Memory) 是兩種主要的記憶體管理方式，各有其特點和用途。理解它們的差異對於有效地管理記憶體和編寫高效的代碼非常重要。

1. **堆積記憶體 (Heap Memory)**:
   - **定義**: 堆積記憶體是一個動態分配的記憶體區域，通常用於存儲需要長期存在或大小不固定的數據。記憶體的分配和釋放由程式員或自動垃圾回收機制管理。
   - **特性**:
     - **動態分配**: 堆積記憶體可以在運行時動態分配和釋放，這意味著你可以在程序執行過程中根據需要分配內存。
     - **管理**: 需要手動或自動 (如自動引用計數 ARC) 管理內存的分配和釋放。不正確的管理可能會導致內存洩漏 (Memory Leak)。
     - **速度**: 分配和釋放內存的速度通常較慢，因為它涉及到內存的動態管理和搜索空閒區域。
     - **分配時機**: 堆積記憶體的分配是在運行時進行的。當程序需要存儲一個大小不確定或壽命較長的數據時（例如，對象實例或大型數據結構），堆積記憶體會在運行時進行分配。
   - **多線程**: 在多線程環境中，堆積記憶體對不同線程是共享的。這意味著如果多個線程對同一個堆積記憶體區域進行讀寫操作，可能需要額外的同步機制來避免競爭條件和數據不一致。使用鎖 (Locks) 或其他同步技術來保護對堆積記憶體的訪問是常見的做法。
   - **應用場景**: 適合用於需要存儲大量數據或具有不確定大小的數據，如大型對象或需要共享的實例。

   **範例**:
   ```swift
   class Node {
       var value: Int
       var next: Node?

       init(value: Int) {
           self.value = value
       }
   }

   var head = Node(value: 1)
   head.next = Node(value: 2) // Node 和其鏈表結構存儲在堆積記憶體中
   ```

2. **堆疊記憶體 (Stack Memory)**:
   - **定義**: 堆疊記憶體是一個靜態分配的記憶體區域，主要用於存儲局部變量和函數調用的資訊。記憶體的分配和釋放由系統自動管理，遵循先進後出 (LIFO) 原則。
   - **特性**:
     - **靜態分配**: 堆疊記憶體的大小和生命周期在編譯時已知，且內存的分配和釋放是自動進行的。每當函數被調用時，相關的局部變量會被壓入堆疊中，當函數結束時，變量會被自動釋放。
     - **管理**: 系統會自動管理堆疊記憶體的分配和釋放，不需要額外的管理工作。
     - **速度**: 分配和釋放內存的速度非常快，因為它只是簡單地更新堆疊指針。
     - **分配時機**: 堆疊記憶體的分配是靜態的，通常在編譯時期就確定了內存的大小。每當函數調用時，相關的局部變量會自動分配到堆疊上，函數返回後，這些變量會自動釋放。
   - **多線程**: 每個線程擁有自己的堆疊記憶體，因此線程之間的堆疊記憶體不會相互影響。每個線程獨立管理自己的堆疊，這有助於避免多線程之間的競爭條件。由於堆疊記憶體是線程私有的，所以不需要進行同步。
   - **應用場景**: 適合用於存儲簡單數據和局部變量，如函數參數和返回值。

   **範例**:
   ```swift
   func sum(a: Int, b: Int) -> Int {
       let result = a + b // result 變量存儲在堆疊記憶體中
       return result
   }

   let total = sum(a: 5, b: 10) // 當函數執行結束，局部變量 result 會被自動釋放
   ```

**總結**:
- **堆積記憶體 (Heap Memory)** 用於動態分配的長期存在的數據，速度較慢，需要手動管理內存。分配是在運行時進行的。
- **堆疊記憶體 (Stack Memory)** 用於靜態分配的局部變量，速度快，由系統自動管理內存。分配是在編譯時期進行的。

理解這兩種記憶體的分配和管理方式有助於你更有效地控制內存使用，避免常見的內存管理問題。

| Heap      | Stack       |
|------------|------------|
| Dynamic memory allocation   | Static memory allocation   |
| Allocated at run time   | Allocated at compile time   |
| Complex search for an available block to allocate   | Simply increment and decrement the stack pointer   |
| Work across multiple threads at the same time | Each threads has it's own Stack |

</details>

### **問題：如何在數據建模時選擇使用 `struct` 還是 `class`？**

<details>
  <summary>點擊查看答案</summary>

在 Swift 中，`struct`（結構體）和 `class`（類）是兩種基本的數據類型，用於建模和管理數據。它們各自有不同的特性，理解這些特性有助於在設計數據模型時做出明智的選擇。

#### **1. `struct`（結構體）**

- **特性**:
  - **值類型**: `struct` 是值類型。當你將一個 `struct` 的實例賦值給另一個變量或傳遞給函數時，會進行複製，兩者之間的變化互不影響。
  - **內存分配**: 結構體通常分配在堆疊記憶體中，這使得它們的內存管理更高效，特別是對於小型或短期存在的數據。
  - **性能**: 由於結構體是值類型，通常在性能上比類型更優，特別是在頻繁創建和傳遞小型實例的情境中。
  - **初始化**: 結構體自動生成成員初始化器，使得創建和初始化實例變得簡單。
  - **不可繼承**: `struct` 不能被繼承，這意味著它們不能有子類別。

- **適用場景**:
  - 用於建模簡單的數據結構，如坐標、範圍、點、大小等。
  - 當你需要值的複製，而不是對同一實例的引用時。
  - 適合於不需要繼承或多態的場景。

**範例**:
```swift
struct Point {
    var x: Int
    var y: Int
}

var point1 = Point(x: 10, y: 20)
var point2 = point1 // point2 是 point1 的複製品
point2.x = 30
// point1 的 x 值仍然是 10
```

#### **2. `class`（類）**

- **特性**:
  - **引用類型**: `class` 是引用類型。當你將一個 `class` 的實例賦值給另一個變量或傳遞給函數時，實際上是傳遞對實例的引用，兩者之間的變化會互相影響。
  - **內存分配**: 類的實例通常分配在堆積記憶體中，這意味著內存管理可能會比結構體更複雜，特別是對於長期存在的實例。
  - **性能**: 由於類是引用類型，傳遞引用的開銷可能比值複製的開銷更高，尤其是對於大型數據結構。
  - **繼承**: `class` 支持繼承，這意味著你可以創建子類並覆蓋或擴展基類的功能。
  - **初始化**: 類不會自動生成成員初始化器，這意味著需要顯式定義初始化方法。

- **適用場景**:
  - 當你需要共享實例或對象的狀態時，例如在 MVC 或 MVVM 模式中共享 ViewModel。
  - 當你需要使用繼承來擴展功能時。
  - 適合於需要多態和引用語義的情況。

**範例**:
```swift
class Rectangle {
    var width: Int
    var height: Int

    init(width: Int, height: Int) {
        self.width = width
        self.height = height
    }
}

var rect1 = Rectangle(width: 10, height: 20)
var rect2 = rect1 // rect2 和 rect1 引用同一個實例
rect2.width = 30
// rect1 的 width 也變成了 30
```

#### **總結**:

- **選擇 `struct`**：
  - 當你的數據模型是簡單的且不需要繼承。
  - 當你需要值的複製，而不是對實例的引用。
  - 當你需要較高的性能，尤其是在頻繁創建和傳遞數據時。

- **選擇 `class`**：
  - 當你的數據模型需要繼承和多態。
  - 當你需要對象共享和引用語義。
  - 當你需要更靈活的初始化和管理功能。

了解這些特性可以幫助你在設計數據模型時做出最佳選擇，從而提高代碼的效率和可維護性。

</details>

### **問題：Static memory allocation 與 Dynamic memory allocation 有什麼不同？**

<details>
  <summary>點擊查看答案</summary>

在計算機科學中，靜態記憶體分配 (Static Memory Allocation) 和動態記憶體分配 (Dynamic Memory Allocation) 是兩種主要的記憶體管理技術。了解這些技術的差異有助於你更好地管理內存和設計高效的程序。

#### **1. 靜態記憶體分配 (Static Memory Allocation)**

- **定義**: 靜態記憶體分配是在編譯時期進行的內存分配。程序在編譯時就確定了所需的內存量，並在程序執行前分配好記憶體。
- **特性**:
  - **固定大小**: 內存的大小在編譯時已經確定，不能在運行時改變。
  - **生命周期**: 內存的生命周期與程序的生命周期一致，直到程序結束，內存才會被釋放。
  - **速度**: 由於內存分配在編譯時已經確定，這使得靜態記憶體分配的速度非常快。
  - **管理**: 內存的管理由編譯器自動處理，無需額外的手動管理。
  
- **使用場景**:
  - 用於全局變量和靜態變量，這些變量的大小和位置在編譯時已知且不會改變。
  - 適合於內存需求固定且預測的情境。

**範例**:
```swift
var globalVariable: Int = 10 // 靜態記憶體分配，編譯時確定
```

#### **2. 動態記憶體分配 (Dynamic Memory Allocation)**

- **定義**: 動態記憶體分配是在運行時期進行的內存分配。程序可以在執行過程中根據需要分配和釋放內存。
- **特性**:
  - **可變大小**: 內存的大小在運行時決定，這使得程序可以靈活地根據實際需求進行內存分配。
  - **生命周期**: 內存的生命周期由程序控制，可以在需要時分配，並在不再需要時釋放。
  - **速度**: 由於需要在運行時進行內存分配和管理，相對靜態記憶體分配的速度較慢。
  - **管理**: 需要程序員或垃圾回收機制（如 ARC）手動管理內存的分配和釋放。

- **使用場景**:
  - 用於需要在運行時動態調整大小或數量的數據結構，例如動態數組、鏈表、樹等。
  - 適合於內存需求不確定或需要靈活管理的情境。

**範例**:
```swift
class Node {
    var value: Int
    var next: Node?

    init(value: Int) {
        self.value = value
    }
}

var head = Node(value: 1) // 動態記憶體分配，運行時確定
head.next = Node(value: 2)
```

#### **靜態 vs 動態記憶體分配的比較**

- **分配時機**:
  - **靜態**: 在編譯時分配，內存大小和位置已知且固定。
  - **動態**: 在運行時分配，內存大小和位置可變，根據需求調整。

- **內存管理**:
  - **靜態**: 由編譯器自動管理，不需手動操作。
  - **動態**: 需要程序員手動管理或依賴垃圾回收機制，可能導致內存洩漏或碎片化。

- **靈活性**:
  - **靜態**: 靈活性差，適合內存需求固定的情況。
  - **動態**: 靈活性高，適合內存需求變化多端的情況。

- **性能**:
  - **靜態**: 分配和釋放速度快，效率高。
  - **動態**: 分配和釋放速度較慢，性能受內存管理策略影響。

**總結**:
- **靜態記憶體分配** 適合於內存需求固定且預測的情況，具有更快的分配速度和簡單的內存管理。
- **動態記憶體分配** 適合於內存需求變化多端或需要靈活管理的情況，提供了更大的靈活性，但需要更複雜的內存管理。

理解這些差異可以幫助你在編程時選擇合適的記憶體分配方式，以提高程序的性能和穩定性。

</details>

## 離線功能設計
- 如果要實現離線功能，你會如何設計？

## mutating 和 lazy 的使用時機
- 什麼時候會使用 mutating？什麼時候會使用 lazy？

## TableView 性能優化
- 如果你發現 TableView 卡頓，你會如何檢查並改善性能？

# 團隊合作

## 工作進度估算
- 你如何估算自己的工作進度？有參與過 Scrum 嗎？

## Code Review
- 你如何進行 Code Review？

## 意見不合的處理
- 當你與同事意見不合時，你會怎麼處理？

## 最不喜歡的同事類型
- 你最不喜歡哪種類型的同事？

## 團隊領導經驗
- 你有帶過團隊嗎？分享你的經驗？

# 自我進修

## 社群與博客
- 你有參加什麼技術社群？或寫自己的 Blog 嗎？

## 下班後的學習
- 下班後你會繼續學習程式相關的知識嗎？

## 技術 Blog 閱讀
- 你有閱讀什麼技術 blog 嗎？

# 個性與經驗

## 近期重要的 Feature
- 近三個月你負責的最重要的 feature 是什麼？

## 學習新知的方法與資源
- 你通常使用什麼方式與資源來學習新知？

## 面試動機
- 為什麼會想來面試我們公司？

## 使用經驗與改善建議
- 你有使用過我們的 App 嗎？你覺得我們 App 有什麼需要改善的地方？

## 技術導入經驗
- 過去你有在公司導入過什麼技術或活動，影響產品的方向嗎？

## 好的工程師特質
- 你認為一個好的工程師需要具備什麼特質？
