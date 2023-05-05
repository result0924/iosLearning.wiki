### 語法說明
- import _Concurrency

```
func download() async {
    let data = await startSync()
    process(data)
}

- async: 表示這段closure會用asynchronous的方式執行
- await: 表示暫停點，後面接著的內容可以被暫停、稍後再來執行
  await會搭配一個asynchronous的closure
  await不代表一定會暫停、只是一個暫停點

要從synchronous建立一個asynchronous的code
可以用Task

Task {
    await download()
}

- async、Task都能用來建立一段asynchronous的空間
- Task：在synchronous的空間建立一段Asynchronous code

```
我們要建立一個 asynchronous Code 的空間、
我們可以用`async`這個關鍵字把它放在closure的宣告
就可以讓這整個closure的空間變asynchronous的
或者我們可以在任何一個地方新增一個`Task`
那Task裡面就可以使用asynchronous的code
然後呼叫asynchronous的方法一定要搭配`await`
awiait並不代表現在馬上暫停、它只是明確告訴你、這裡可能會被暫停
但實際到底會不會被暫停或暫停多久我們都不知道
在等待asynchronous的code時要非常小心、
因為可能有不同thread正在存取相同的變數
```

＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝
MainActor

@MainActor
func uiRefresh() {

}

Task { @MainActor in
    uiRefresh()
}

- 在function前面加上@MainActor這樣子function裡面的code都會在main thread上面執行
- 也可以在Task建立一個@MainActor這樣也可以讓Task裡面的code在main thread上面執行
- 上面二個寫法其實是一樣的

如果要針對Task某一段code單獨把它執行在mian thread上面的話可以用下面這種寫法
因為main thread不一定能馬上執行、所以要加上await

Task {
    await MainActor.run {
        uiRefresh()
    }
}

=================

DispatchQueue.main.async {

}
Apple希望以後改為
Task.detached { @MainActor in

}
.detached可加可不加

=============
@sendable: 可以安全地傳遞的內容
意思是這裡面不會發生、一起被存取或修改的奇怪情況
這個closure就算被多個thread同時執行也沒有關系
在標了@sendable後、如果做了任何不安全的行為、
XCode都是會發出警告的
=============
TaskGroup:會等待整個task的gruop任務都完成才會往下
```

```
- Parallel(平行執行)：在不同thread上同時執行
- Asynchronous(非同步執行)：透過暫停在切換不同工作，讓等待時間也能進行工作
- Concurrency：(Parallel + Asynchronous)　同一段時間中處理了多件事情
- Concurrency 的語法都是建立在「 Task 」之上。(async let, Task, TaskGroup)
```

### Task 可以設定優先度、local變數和Actor、也可以被取消
- Global Actor: 預設直接繼承
- Actor: 如果有用到local變數才繼承
- 不想繼承的話要使用Task.detached

### Structured Concurrency
- 當整段 block 可以透過由上往下的閱讀就知道實際被執行時的順序，就是結構化的(Structured)

|         | 建立方式 | 可建立的地方 | 取消方式 | 結束時間 |
| :-----: | :-----: | :--------: | :------: | :----: |
| 結構化 | async let<br> Task Group | 非同步的區塊中 | 自動 | 可判斷 |
| 非結構化 | Task | 任何地方 | 手動 | 無法判斷 |

- 結構化的容易從閱讀理解、能自動管理錯誤和取消。
- 非結構化的更有彈性，可以從任何地方啟動，也能透過Task從其他地方取消任務

### actor
- 確保一次只有一件事情發生、它幫我們避免的事情是data race
- 沒有辦法確保執行的順序、沒辦法確保reentrancy
- reentrancy這件事、是我們自已在設計程式碼時要注意的

### Data Race
- 有多個地方、存取同一筆資料、而且其中一個地方正在嘗試修改它、這樣的狀況導致資料不正確

### Reentrancy
- 這段程式碼是不是可以安全的暫停、然後在任何的時間點、重新回來
- 所謂安全的意思、無論暫停了多久、重新回來的時候、這段程式碼所代表的意義都不會被影響

### `group.addTask` `group.next`
```
let indices = Array(0...10)
try await withThrowingTaskGroup(of: Void.self, body: { group in
    let maxConcurrentTaskCount = 4
    var concurrentTaskCount = 0
    
    for i in indices {
        concurrentTaskCount += 1
        
        if concurrentTaskCount >= maxConcurrentTaskCount {
            _ = try await group.next()
            concurrentTaskCount -= 1
        }
        
        group.addTask {
            try await Task.sleep(for: .seconds(3))
            print(i)
        }
    }
    
})
```

```
Task.yield()是一個 async 函式，它告訴編譯器現在可以讓別的任務佔用 CPU 資源。
這樣做是為了避免當前操作長時間佔用 CPU，導致其他任務無法執行或者系統變得非常緩慢。

總體來說，使用 await Task.yield() 可以幫助我們更好地管理非同步操作，避免長時間佔用 CPU 資源，提高應用程序的效率和性能。

func veryLongLoop() async {
  for item in veryLongList {
    // process the item
    await Task.yield()
  }
}
```

Making a basic net work call
```
let (data, response) = try await URLSession.shared.data(from: someURL)
```

So we should always make sure to await on a background thread, right?
You said the await meas that we might suspend execution.
So aren't we blocking our thread?
An await does not block your current thread.
It allows suspension of the current task.

swithcing threads is really expensive, 
especially when compared to what swift concurrency does in terms of tasks
so system currency uses task instead of threads
so if we suspend a task we don't suspend a thread we actually free up the thread
to allow it to handle a different tasks

While we're suspended, other tasks can make progress
mind that threads and tasks are not the same thing, 
if you're blocking a task you're not blocking a thread

At this point in a workshop, there's almost always one person
that i see thinking really hard.

So, how can we know?
Should we use Task or Task.detached to be sure?

Functions run on:
1. Main Actor(Main thread)
2. Global executor(Every thread except main)

Opting out of main actor isolation
```
@MainActor
class MyViewModel: ObservaleObject {
    nonisolated func performSomeWOrk() async {
        // this will not run on the main actor / thread
    }
}
```

Async functions will run on the global executor 
unless the were specifically instructed to not do that

SwiftUI views get an implicit main actor annotation
when they hold an observable object

So.. what can we take away form this?
- key rule: Functions run on the global executor unless otherwise specified.
- Mark method or enclosing object as @MainActor to enforce main actor
- Use nonisolated to break free specific methods
- SwiftUI views with observable objects are implicitly @MainActor

So what about Tasks?
What good are they if they don't affect where stuff runs?
there's two kinds of tasks that we can create in sift concurrency
```
Creating an unstructured task
- an unstructured task inherits a bounch of thins from its creation context where the detached task does not more on that in moment
Task {
    // I'm an unstructured task
}

Creating a detached task
- the detached task does not more on that in a moment
Task.detached {
    // I'm a detached task
}
```

What happens when we create a task..
- Unstructured tasks inherit parts of their creation context
- Unstructured tasks are not child tasks of their creation context
- Detached task inherit noting
- Both tasks are their own islands of concurrency

So when do we use each?
- As little as possible
- Generally speaking we should use unstructured tasks
- Detached should only be used as a last resort

What about structured concurrency?
It's one of the few actually recently `invented` paradigms in programming

Structured concurrency relates to task and their children
```
// Fetching multiple things concurrently

func fetchUserInformation() async throws -> Profile {
    let user = try await userProvider.currentUser()

    asyn let favorites = userInfoProvider.favorites(for: user)
    asyn let friends = userInfoProvider.friends(for: user)
    asyn let posts = userInfoProvider.posts(for: user)

    retry try await Profile(for: user.favorites: favorites, friends: friends, posts: posts)
}
```
Because this is structured concurrency, the parent task cannot complete before its children complete.

Actors synchronize access to their (mutable) state

Concurrent call to formatter(using:) will be serialized

So an actor is like a serial queue then?
A suspended actor is not locked, because we have a concpet call actor `re-entrancy`

In summary
- Building a mental model around what runs where isn't trivial
- Await is not a blocking operation
- Functions run on the global executor unless instructed otherwise
- Create tasks only when needed
- Strucured concurrency describes the relationship between parent and child tasks
- Actors are not like serials queues


### 參考
- [基礎非同步語法－async、await、Task 和 MainActor - Swift 新手入門](https://www.youtube.com/watch?v=s2PiL_Vte4E&ab_channel=ChaoCode)
- [looping with async await](https://www.biteinteractive.com/swift-5-5-asynchronous-looping-with-async-await/)
- [async-await-combine-closures mix](https://quickbirdstudios.com/blog/async-await-combine-closures/)
- [wwdc technical notes](https://curia.me/wwdc21-technical-notes/) 主要是看到health asynchronous的方法
- [reduce async](https://arbyswift.com/adding-async-variant-of-reduce-to-swift-collections)
- [Swift concurrency](https://swiftsenpai.com/tag/swift-concurrency/)
- [How to cancel a background task in swift](https://swdevnotes.com/swift/2023/how-to-cancel-a-background-task-in-swift/?utm_campaign=SwiftlyRush%2BMonthly&utm_medium=web&utm_source=SwiftlyRush_Monthly_60)
- [Your Brain 🧠 on Swift Concurrency](https://www.youtube.com/watch?v=zgCtube1DSg&ab_channel=iOSConfSG)