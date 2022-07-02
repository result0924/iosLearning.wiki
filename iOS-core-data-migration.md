### Core data migration
1. 判斷要不要migration
 - 完全不要migration? 直接清掉資料庫重建？
 - 版本不一樣才migration? 從那一版開始migration>
```
可以用NSManagedObjectModel的isConfiguration來比較差異

/* 
Compares the version information in the store metadata with the entity version of a given configuration. 
Returns NO if there are differences between the version information.  
(For information on specific differences, developers should utilize the entityVersionHashesByName method, and perform a comparison.)
*/
@available(iOS 3.0, *)
open func isConfiguration(withName configuration: String?, compatibleWithStoreMetadata metadata: [String : Any]) -> Bool

```

```
Both Lightweight and Standard migration techniques can be achieved automatically or manually. 
By default with NSPersistentContainer Core Data will attempt to perform Standard 
and then fall back to Lightweight if it can't find the needed mapping model. 
```

### Core data
The Core Data stack 處理與外部數據存儲的所有交互，以便您的應用程序可以專注於其業務邏輯

The stack consists of four primary objects: 
- managed object context ([NSManagedObjectContext](https://developer.apple.com/documentation/coredata/nsmanagedobjectcontext))
```
The managed object context (NSManagedObjectContext) is the object that your application will interact with the most, and therefore it is the one that is exposed to the rest of your application. 
```
- persistent store coordinator ([NSPersistentStoreCoordinator](https://developer.apple.com/documentation/coredata/nspersistentstorecoordinator))
```
The NSPersistentStoreCoordinator sits in the middle of the Core Data stack.
The coordinator is responsible for realizing instances of entities that are defined inside of the model. 
```
- managed object model ([NSManagedObjectModel](https://developer.apple.com/documentation/coredata/nsmanagedobjectmodel))
```
The NSManagedObjectModel instance describes the data that is going to be accessed by the Core Data stack.
```
- persistent container ([NSPersistentContainer](https://developer.apple.com/documentation/coredata/nspersistentcontainer)).
```
handles the creation of the Core Data stack and offers access to the NSManagedObjectContext as well as a number of convenience methods
```


### Refer:
- [progressive-core-data-migration](https://williamboles.com/progressive-core-data-migration/)
- [InitializingtheCoreDataStack](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/CoreData/InitializingtheCoreDataStack.html)