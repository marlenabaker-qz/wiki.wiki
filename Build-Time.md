* Build time
  * cache style (build expires)
  * diff check
    * code vs data
  * use webpack-dev-server rather than have a node server
  * build async?

***
* Static HTML Export
  * [Docs](https://nextjs.org/docs/advanced-features/static-html-export)
  * [Example](https://github.com/zeit/next.js/tree/canary/examples/with-static-export)
  * On start (deploy), pre-generates the app as HTML, including async calls, and stores them locally, then serves it up as a fully functioning React app. 
* getInitialProps
  * [Docs](https://nextjs.org/docs/api-reference/data-fetching/getInitialProps)
  * Turns on server side rendering for a page. The absence of this static method allows for [Automatic Static Optimization](https://nextjs.org/docs/advanced-features/automatic-static-optimization), which will pre-render pages that don't need to wait on data. 
  * [Data Fetching](https://nextjs.org/docs/basic-features/data-fetching)
* Server side rendering
  * [Docs](https://nextjs.org/docs/basic-features/pages#server-side-rendering)
  * Can be slower and requires a Node server.