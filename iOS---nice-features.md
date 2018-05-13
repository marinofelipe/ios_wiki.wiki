# iOS nice features

This pages store some features that were seen and kept here to future research and implementation.

### List
- State Restoration:  <br>


Part of storyboard system. To restore a controller you should set the `Restoration ID` in controller's Identity Inspector in your Storyboard.  
In AppDelegate `shouldSaveApplicationState` and `shouldStoreApplicationState` must be implemented returning `true | YES`.  
Restoring the last shown controller is very nice but that controller will have to restore some information, like some model `ID` or `key` that can be used to fetch API or fetch CoreData saved objects for example. This info can be stored and restored overriding `decodeRestorableState` and `encodeRestorableState`. Example:  
```Swift
override func encodeRestorableState(with coder: NSCoder) {
    super.encodeRestorableState(with: coder)
    coder.encode(model.ID, forKey: .modelID)
}

override func decodeRestorableState(with coder: NSCoder) {
super.decodeRestorableState(with: coder)
    If let id = coder.decodeObject(forKey: .modelID) as? Int {
        self.model = Store.shared.item(withID: id)
    } else {
        //do something - maybe fetch item again..
    }
}
```
 