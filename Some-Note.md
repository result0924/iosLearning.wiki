### 快速鍵
###### 快速找到file在左側導航欄的位置
- refer: https://stackoverflow.com/a/5801279
```
Right click and choose Reveal in Project Navigator or press ⇧ + ⌘ + J
```
###### 開比對分頁
```
option + k
```

### self vs Self
```
self The current value of struct  ex. 55, "hello", true

Self The current type of struct   ex. Int, String, Bool
```

### Any vs AnyObject
```
Any: 任何類型
AnyObject: 任何class
Any包含的物件比AnyObject更多
```
### Type Casting
- `is` 確認類型 -> return bool
- `as?` 嘗試轉型 -> return optional
- `as!` 強制轉型 -> 回傳對應類型
- `as` Bridge from Obj-C ex.(String to NSString)

### Dictionary

###### 如何在Dictionary的某個key的值設為nil
- refer: https://stackoverflow.com/a/40853128
```
var dict = ["aaa": "bbb"]
dic["aaa"] = nil
此時連key都會不見
/// If you assign `nil` as the value for the given key, the dictionary
/// removes that key and its associated value.

要用
dict.updateValue(value: nil, forKey: "aaa")
才能正確設為nil
```

### 時間相關
- https://yourcalendricalfallacyis.com/

### inout
- [出處波肥電子報08](https://pofat.substack.com/p/08)

```
把一個掛有 didSet 的 property 丟入接受 inout 參數的方法，就算啥都沒做，didSet 仍會被觸動。
因為 inout 本身採取的做法是複製一份出來傳給方法修改，改完後再寫回去原本的地方，所以 didSet 就被觸發了。
一個理解原理但沒留心過的事實，從使用者的角度有點不太合乎邏輯，當留心。
```

### Protocol　用途
- 把特色獨立出來、套用通用的功能、提供設計的藍圖。
```
protocol SomeProtocol {
    var name: String { get set }
    var age: Int { get }
    static func == (lhs: Self, rhs: Self) -> Bool
}

extension SomeProtocol {
    var age: Int {
        18
    }
}

#### 屬性
- 所有屬性都用var宣告，只需要寫名稱、類型、以及是只要能get和set

####　方法
- 只要定義名稱、參數、回傳值。
- 描述該如何設計某個東西。
- 可能是描述某種特性或一系列相關的功能。

#### extension
- 在extension中設定同樣的名稱的屬性或方法、conform的時候就不一定要設定

### conforms to other protocol
protocol SomeProtocol: Equatable {

}
- 不能透過extension來增加protocol的增加其它protocol的要求、
因為其它protocol的要求可能要影響現在已經順利conform的類型、
讓它們變成不符合規範的、這就像我們不能夠在class的extension裡面、
要求新增儲存屬性一樣、那些都會影響到現在已經順利執行的Code
extension可以做的是可以在不影響現在功能的情況上、再加上更多東西
```

### static let
- In swift, `static let` is constant and lazy loaded.
- https://docs.swift.org/swift-book/LanguageGuide/Properties.html
```
Stored type properties are lazily initialized on their first access. 
They’re guaranteed to be initialized only once, even when accessed by multiple threads simultaneously, 
and they don’t need to be marked with the lazy modifier.
```

### Refer
[Swift array sort string](https://sarunw.com/posts/different-ways-to-sort-array-of-strings-in-swift/)

