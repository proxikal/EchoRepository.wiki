## Using your package!
> Hey good job, you've done great so far!  
However, this is where we really need to focus, let me tell you why.  
  
## Check your Package Syntax!
> If you don't do this, Echo will ignore your package.  
  
[http://jsonlint.com/](http://jsonlint.com/)  
[https://jsonformatter.curiousconcept.com/](https://jsonformatter.curiousconcept.com/)  
  

## Naming your package
> Make sure to keep your package name simple so you can remember!
  
## Uploading to Github
> Echo will use github api to connect to and execute your functions.  
An example would be `proxikal/EchoRepository/packagename` don't add the `.json`  
this means that I (proxikal) have a repository on github named `EchoRepository`  
And in the main repo directory i have the file `packagename.json`!
  
## Add the import
> Continuing from the top example, We need to import the uploaded package now!  
```php
.auto &.giveme {params}={init}
import "githubaccount/reponame/packagefile"
call::GiveMeRole(Admin, {params});
```
Ok now we are using the `GiveMeRole` example in the [Secure Commands](https://github.com/proxikal/EchoRepository/wiki/Secure-Commands!) Example.  
What we're having echo do here is. `IF` the user has the role `Admin` they can type  
`.giveme Role Name` and echo will give them that role `As long as his role is above theirs`  
  
## Structure Conclusion
> So that's pretty much the basics, make sure to reference anything else from our main `README.md`  
Now if you give anyone the above code with the correct import url, they will have access to use your  
function.