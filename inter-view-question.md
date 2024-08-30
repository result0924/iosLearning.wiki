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
