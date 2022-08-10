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


### 參考
- [基礎非同步語法－async、await、Task 和 MainActor - Swift 新手入門](https://www.youtube.com/watch?v=s2PiL_Vte4E&ab_channel=ChaoCode)
- [looping with async await](https://www.biteinteractive.com/swift-5-5-asynchronous-looping-with-async-await/)