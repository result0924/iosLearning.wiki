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
