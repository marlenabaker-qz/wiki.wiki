This method is all about mounting react components to containers at render. This could be an ideal solution for bringing in components that don't need to be visible or interaction ready at page load. I was able to get it to render, but...

Issues so far: 
* Race condition between the container rendering and the component trying to mount to it. 
  * Trying to adjust when the component tries to mount. For now, trying to get that code wrapped up in the build process so that it's bundled up with the rest of the js.
  * Rendering script tag directly in the XHP components
     * Has no concept of the JS files in the project because they're being bundled on build. 
     * Doesn't really like me injecting js directly with a `return` in it. 

Learned:
* We don't actually need the CDN because we already have react brought in.