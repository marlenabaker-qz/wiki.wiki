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
  * Chron job runs `next export` behind the scenes? 
* getInitialProps
  * [Docs](https://nextjs.org/docs/api-reference/data-fetching/getInitialProps)
  * If you use next export with getInitialProps there is another problem that surfaces. getInitialProps is called at build time (which is great), but then when you use next/link to move between pages getInitialProps is called client-side, instead of using the next export result. [Source](https://github.com/zeit/next.js/issues/9524)
  * Turns on server side rendering for a page. The absence of this static method allows for [Automatic Static Optimization](https://nextjs.org/docs/advanced-features/automatic-static-optimization), which will pre-render pages that don't need to wait on data.
* getStaticProps
  * timneutkens commented: @HofmannZ @homoky seems that you're both misunderstanding what getStaticProps does , it renders the provided paths from getStaticPaths to static HTML at build time. [Source](https://github.com/zeit/next.js/issues/10071)
  * [RFC](https://github.com/zeit/next.js/issues/9524)
    * Partially implemented? Found a reference to it being used by someone, but the RFC is still open. May not want to bet the farm on a beta feature. 
    * Suggesting CDN caching.
* [Data Fetching](https://nextjs.org/docs/basic-features/data-fetching)
* Server side rendering
  * [Docs](https://nextjs.org/docs/basic-features/pages#server-side-rendering)
  * Can be slower and requires a Node server.