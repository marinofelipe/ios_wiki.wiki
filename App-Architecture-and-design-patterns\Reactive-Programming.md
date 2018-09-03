Reactive Programming is a pattern for describing data flows between sources and consumers of data as a pipeline of transformations. Data flowing through the pipeline is treated as a sequence and is transformed using functions similar as Swift's sequence map, filter and flatMap.

In a quick sample, image an model object with an optional String property that we want to observe and apply the observed values to a label. Assuming it is dynamic we can observe it in viewDidLoad method using KVO:
```swift
var modelObject: ModelObject!
var obs: NSKeyValueObservation? = nil
    
override func viewDidLoad() {
    super.viewDidLoad()
    obs = modelObject.observe(\ModelObject.value) { [unowned self] obj, change in
        if case let value?? = change.newValue {
           self.textLabel.string = "Selected value is: \(value)"
        } else {
           self.textLabel.string = "No value selected"
        }
    } 
}
```

Using RxSwift for reactive programming, we could instead write this:
``` swift
var modelObject: ModelObject!
var disposeBag = DisposeBag()

override func viewDidLoad() {
    super.viewDidLoad()
    modelObject.valueObservable.map { possibleValue -> String in
       if let value = possibleValue {
           return "Selected value is: \(value)"
       } else {
           return "No value selected"
       }
    }.bind(to: self.textLabel.rx.text).disposed(by: disposeBag)
}
```
The differences might look only aesthetic, but instead of having multiple places where the label value is set, the label is referenced just once at the end. Reactive programming asks us to start at the destination - subscriber of the data - an walk backward to the original data dependencies - the observables. In doing this it keeps separated three parts of a data pipeline - `Observables`, `Transformations` and `Subscriber`.