# 技術問題

## 多隻 API 的情境
- 如何處理多隻 API？  

```
要使用 Combine 來處理三個 API 並行請求，並且在所有請求完成後執行某些操作，你可以使用 Combine 中的 zip 或 combineLatest 操作符來整合這些 API 的結果。
如果你希望只在所有 API 都返回成功結果後才處理數據，zip 是最適合的。
如果你希望處理任何 API 返回的最新結果，可以使用 combineLatest，這樣只要有任意一個 API 返回結果就會觸發閉包。
```

- API 沒有 dependency / 有 dependency 的情況下該如何處理？

```
如果三個 API 請求需要依序執行並等待前一個請求完成後再進行下一個請求，你可以使用 Combine 的 flatMap 運算子將它們串連起來。這樣可以確保每個 API 的請求按照順序執行，並且在前一個請求完成後才會執行下一個請求。
flatMap 操作符：flatMap 用於在目前請求完成後，執行並傳回下一個請求的結果。它會將前一個請求的結果傳遞給下一個請求。
依序執行：每個 flatMap 中的程式碼區塊都會在前一個請求成功傳回結果後執行，確保了 API 請求的順序性。
sink 訂閱者：最終的 sink 會在所有請求完成後接收最後一個 API 的結果，並且可以在此進行後續處理。
```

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
