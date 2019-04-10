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

