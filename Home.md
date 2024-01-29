Here I keep track of some ideas I have regarding the improvement of the repo.

* General Cleanup
  - Many Init-Containers could be grouped to "wait for service xyz to be ready", using a template function might be a good solution here
  - Unifying Syntax ident / nident / with might be a good idea to reduce the number of LOCs
  - Grouping the different files not only with a prefix but also into different directories makes it a little better to read and easier to focus
* Passwords should be auto generated
* Pulsar Manager has some errors when initializing, check persistence?
* Roles / Rolebindings should be optional 

   