# Welcome to the App Architecture section

In each design pattern I will add some thoughts and annotations.

## MVC

Apple describes that MVC is made of these 3 sub-patterns:  
<br>
`Composite pattern` – The composite pattern describes a group of objects that is treated the same way as a single instance of the same type of object. In this case views and the view hierarchy.  
`Strategy pattern` – The controller defines the views strategy. Views are responsible for their own visual aspects but delegate all decisions to the controller.  
`Observer pattern` – All model changes should be observed for those who have interest.
<br>

### Notes
- In MVC the base controller usually have the main stored model.
- Controllers have to observe models and can do it through Notifications, using NotificationCenter for example.
- The app construction is based around UIApplication, AppDelegate, main window and it's root view controller.
- Controller layer is in charge of all construction.
- Views layer are kept apart from model and don't know about application details.
- Controller transforms model properties into child views.

#### Model changes:
- 