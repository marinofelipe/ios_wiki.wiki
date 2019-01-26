### Coordinator pattern

In smaller apps is common to have the view controllers responsible for create, set and present other view controllers. Each view controllers is use once and in a single context, so coupling them together isn't a problem. Once the app starts to grow, a view controller might be used in more contexts, places, iPad or in an extension maybe.
This reduces the reusability of view controllers because they have the flow logic inside them.

Coordinator to the rescue
In the above approach view controllers are the higher object in apps, but there are quite some advantages of having an even high object to manage and control view controllers in the app, which can be called Coordinators.



"The benefits to extracting the flow into a coordinator are myriad. View controllers now can focus on their goal of binding a model to a view. The can be reused more easily, such as in extensions or unbundled apps, without having complex conditionals to manage different contexts. A/B testing is as simple as creating a different coordinator object and using that to start the process. Flow logic now has a home, and things that have a home feel real nice."
Extracted from Khanlou - Coordinators - http://khanlou.com/2015/01/the-coordinator/

Here are some good sources:
https://www.hackingwithswift.com/articles/71/how-to-use-the-coordinator-pattern-in-ios-apps
http://khanlou.com/2015/10/coordinators-redux/
http://khanlou.com/2017/05/back-buttons-and-coordinators/
https://irace.me/navigation-coordinators


