This is an example of using the message platform to deliver messages across topics more or less like a twitter only without any persistence. 

The demo is [live here](http://go2here.com) and the source is ``` WootWideChat.html ``` in the WebContent folder.

The basic messages to send to the server are:

```javascript
{
  "@C" : "org.gwems.Subscribe",
  "channel" : "#YourChannel"
}
```
and, of course:
```javascript
{
  "@C" : "org.gwems.Unsubscribe",
  "channel" : "#YourChannel"
}
```
To go with those we need a content push message, which is slightly more complicated.
```javascript
{
  "@C" : "org.gwems.Publish",
  "channel" : "na",
  "msg" : {
    "@C" : "org.gwems.Push2Client",
    "msg" : "somemsg"
  }
}
```
The reason that there is a message inside of a message is that these represent, in the Java code, instances of the interface Runnable. As such, when they arrive at a server they execute so the publish publishes the message ```javascript {"@C":"org.gwems.Push2Client","msg":"somemsg"} ``` and after that has gone through the various pipelines to where ever it is needed the Push2Client class executes and puts the message in a socket to go down to a client. The messages types are exactly defined in Java and this way we keep things transparent, readable, and organized.

The gwems is meant to be a lowest layer in an application stack that is entirely build out of serializations of subclasses of Runnable. After we introduce messages that execute javascript we will see how subsequent layers can add functionality.  
