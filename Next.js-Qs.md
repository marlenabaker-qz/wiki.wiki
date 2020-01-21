* Build time
  * cache style (build expires)
  * diff check
    * code vs data
  * use webpack-dev-server rather than have a node server
  * build async?
* Audit what we would need to rebuild and complexity
* How to make the change
* Pros
  * better performance with pre-rendering
  * maintenance (not as important)
  * flexibility (AMP)
* Cons
  * 
* New pages only to start
  * lowers initial workload
  * Keywords pages
* Infra work
  * Build step
  * Rendering them
  * Storing them
* Unknowns
  * Any benefits for client side pages
  * How do we bring in components from monolith
  * Where are they going to live?
    * Amp caching?
    * Other caching?
  * How are we serving them?