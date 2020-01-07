Got an error about brining in the XHPReact trait because it's not hack and that isn't allowed in strict mode. 

In order to bring a react component via this library `x:js-scope` needs to be in our component tree to render the JS.

Need this trait to implement `<x:js-scope>`
use XHPHelpers;

Need these traits to implement `constructReactInstance()`
use XHPHelpers;
use XHPReact;