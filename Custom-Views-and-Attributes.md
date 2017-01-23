You can plug in your own views into proteus by extending a `WrappableParser` and calling `registerHandler`

For e.g. 


`public class CircleViewParser extends WrappableParser<CircleView> { /* Your code here */}`

and then


`layoutBuilder.registerHandler("CircleView", new CircleViewParser(parser));`
