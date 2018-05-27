## Convenience

- View Controller `extension` encapsulating logins to add and remove `child view controllers`

``` Swift
extension UIViewController {
    func add(_ child: UIViewController) {
        addChildViewController(child)
        view.addSubview(child.view)
        child.didMove(toParentViewController: self)
    }

    func removeFromParentController() {
        guard parent != nil else {
            return
        }

        willMove(toParentViewController: nil)
        removeFromParentViewController()
        view.removeFromSuperview()
    }
}
```

Excerpt From: [Swift by Sundell](https://www.swiftbysundell.com/posts/using-child-view-controllers-as-plugins-in-swift)