This method is all about mounting react components to containers at render. This could be an ideal solution for bringing in components that don't need to be visible or interaction ready at page load. I was able to get it to render, but...

Issues so far: 
* Race condition between the container rendering and the component trying to mount to it. 
  * Trying to adjust when the component tries to mount. For now, trying to get that code wrapped up in the build process so that it's bundled up with the rest of the js. 
