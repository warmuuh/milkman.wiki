Plugins in milkman can extend various functionality. For this, an explanation of how a request is structured is necessary first.

# Getting Started
A sample plugin was created that shows how to add an Aspect Tab to a Request.

# Data Model

A request is of a specific type and might contain some basic data. In the case of an HttpRequest, this might be the URL and the Method.

A request can also contain several `RequestAspects` which describe the request object further. In our example, this might be headers or the body of a request, but can also contain totally unrelated and auxiliary attributes.

All Aspects and the container gets serialized using Jackson and stored in a local Database.

# Extension Points

 * RequestTypePlugin
 * RequestAspectsPlugin
 * ContentTypePlugin
 * ImporterPlugin
 * OptionPageProvider

# Common Components
 * TableEditor
 * ContentEditor
 * Dialogs

# Testing
milkman uses TestFX for testing.

# Gotchas
JavaFX uses a lot of weak references. That means, if you dont keep references to e.g. bindings or controllers even (if they are not referred to by e.g. FXML-onActions), they get garbage-collected and the bindings simply dont work.
You can use `setUserData` in some cases to have a strong reference of the UI element to e.g. the controller, so they both get garbage-collected at the same time.
