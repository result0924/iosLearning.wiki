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

### Refer
[Swift array sort string](https://sarunw.com/posts/different-ways-to-sort-array-of-strings-in-swift/)

