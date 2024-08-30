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
- Closure Capture list 是什麼？
- 如何避免 Retain Cycle？
- @escaping 的用途和使用情境？
```
在 Swift 中，閉包（Closure）是一種自包含的程式碼區塊，可以在程式碼中傳遞和使用。當我們在函數或方法中使用閉包時，有時需要指定閉包的生命週期，即閉包是否會在函數返回後繼續執行。這就牽涉到 @escaping 關鍵字的使用。

@escaping 的概念
@escaping 是用來標記一個閉包可以逃逸出其定義的作用域。通常情況下，閉包會作為參數傳遞給函數時，如果這個閉包在函數傳回後才會執行，那麼這個閉包就是「逃逸」的，必須使用 @escaping 標記。

逃逸閉包的使用場景
- 非同步操作： 當閉包作為參數傳遞給一個非同步操作時，閉包不會立即執行，而是等待某個事件（例如網路請求完成）發生後再執行。由於非同步操作可能在函數返回後才完成，因此此時閉包是逃逸的。
- 持久化閉包： 如果閉包被儲存在函數外部的某個屬性中，並在函數傳回後使用，這個閉包也是逃逸的。例如，閉包被賦值給一個類別的屬性，然後稍後再呼叫
```
- @autoclosure 的用途和使用情境？
- weak & unowned 的差別？

## Race Condition
- Race Condition 什麼時候會發生？怎麼解決？

## Property Wrapper 說明
- Property Wrapper 是什麼？有什麼應用場景？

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
- class 和 struct 有什麼差別？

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
