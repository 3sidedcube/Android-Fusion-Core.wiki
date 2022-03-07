### Preamble
The Fusion library provides a number of Views that we believe will be useful for building modern mobile UI.
However, you may at some point need Fusion to display a View that we haven't provided for in the base library.
The specific implementation of the UI logic will depend on what UI framework you're working on, however there is one necessary step independent of the UI lib being used.

Every Fusion UI library demo demonstrates the implementation of a custom "Card" View.
This will be used as an example of a custom View.

### Creating the `Model` class for your View
When the data for your custom view is retrieved in JSON format from the data source, it must be parsed into a `Model`, which is simply a class storing information about what to render to the UI.
This model class must inherit from `com.cube.fusion.core.model.Model`, as seen in the [example Card view from the AndroidUi library](https://github.com/3sidedcube/Android-Fusion-AndroidUi/blob/main/demoapp/src/main/java/com/cube/fusion/android/demoapp/model/Card.kt):

```kotlin
import com.cube.fusion.core.model.ImageSource
import com.cube.fusion.core.model.Model
...
class Card : Model() {
    val title: String? = null
    val subtitle: String? = null
    val type: String? = null
    val image: ImageSource? = null
}
```

Some important points to note:
* This class should have a property for every piece of information necessary to specify the state of the UI element you wish to create.
* As seen in the example, your model may include properties from `com.cube.fusion.core.model` such as ImageSource, or even other Model subclasses, such as Text.
* The base Model class provides some generic properties that you do not need to specify: backgroundColor, cornerRadius, padding, margin and border.
* Your Model class should be named the same as the class attribute for a view of this type in the JSON data provided by the CMS.