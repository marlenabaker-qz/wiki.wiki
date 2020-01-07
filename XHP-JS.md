Got an error about brining in the XHPReact trait because it's not hack and that isn't allowed in strict mode. 

In order to bring a react component via this library `x:js-scope` needs to be in our component tree to render the JS.

Need this trait to implement `<x:js-scope>`
use XHPHelpers;

Need these traits to implement `constructReactInstance()`
use XHPHelpers;
use XHPReact;

Not actually rendering. Adds `<script> var XHPJS = window.XHPJS ? window.XHPJS : require('xhpjs'); new XHPJS( [], [["XHPJS","renderReactElement",[["e","ef8c3ba46c"],["v","UIHeading"],["v",{"size":1,"children":"This is a heading."}]]]] ); </script>` to each card, which then isn't rendered.