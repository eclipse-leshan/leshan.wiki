There is several way to contribute to Leshan like : 
 - test and report [bugs](https://github.com/eclipse/leshan/issues),
 - share your needs/experiences in github [issues](https://github.com/eclipse/leshan/issues) or on the [mailing list](https://dev.eclipse.org/mailman/listinfo/leshan-dev),
 - enhance [documentation](https://github.com/eclipse/leshan/wiki),
 - contribute code by sending github [pull-request](https://github.com/eclipse/leshan/pulls). 

In this guide we will focus on code contribution.

# How to contribute code
Here we consider that you already played with Leshan, if this is not the case please have a look to our [Getting-started](https://github.com/eclipse/leshan/wiki/Getting-started).  
Before to propose code, you should consider to open a github [issues](https://github.com/eclipse/leshan/issues) to discuss about your changes with the community.  
Code contribution is done via github pull-request, so if you're not so familiar with that, you can have a look to [this guide](https://help.github.com/articles/github-flow/).

## Legal stuff ...

Apologies in advance for the extra work required here. This is necessary to comply with the Eclipse Foundation's
strict IP policy.

In order for any contributions to be accepted you MUST do the following things.
* Sign the [Eclipse Contributor Agreement](https://www.eclipse.org/legal/ECA.php).
To sign the Eclipse ECA you need to:
  * Create an eclipse account if you don't already have one. Anyone who currently uses Eclipse Bugzilla or Gerrit systems already has one of those.
If you don’t, you need to [register](https://accounts.eclipse.org/user/register).
  * [Login to sign ECA](https://accounts.eclipse.org/user/login?destination=user/eca), select the “Contributor License Agreement” tab.
* Add your github username in your Eclipse Foundation account settings. Log in it to Eclipse and go to account settings.
* "Sign-off" your commits

Every commit you make in your patch or pull request MUST be "signed off".
You do this by adding the `-s` flag when you make the commit(s), e.g.

    git commit -s -m "Shave the yak some more"
    
For more details, you can read the [eclipse contribution guide](https://wiki.eclipse.org/Development_Resources/Contributing_via_Git).

## Get Ready to Code !
First step, you need to fork the leshan repository, clicking `Fork` button on top-right corner of the [page](https://github.com/eclipse/leshan). For more details [about forking](https://help.github.com/articles/fork-a-repo/).  
Now get the code locally,
```
git clone git@github.com:YourGithubId/leshan.git
```
then build leshan,
```
mvn clean install
```
then create a new branch for your feature.
```
git checkout -b yourBranchName
```

If you are coding with [eclipse](https://www.eclipse.org/downloads/eclipse-packages/), you should [configure it like this](https://github.com/eclipse/leshan/wiki/How-to-contribute#configure-eclipse).  
We strongly advice you to read our [Code-&-design-guidelines](https://github.com/eclipse/leshan/wiki/Code-&-design-guidelines).  
You should also have a look to the description of each [Leshan modules](https://github.com/eclipse/leshan/wiki/Modules).

You are now reading to modify Leshan !

## Test it !
Before to share your work, you should consider to run automatic tests using :
```bash
mvn clean install
```
If you have a [Redis](https://redis.io/) instance available, you can also test our redis store implementation using :
```bash
# run test with default Redis URI : redis://localhost:6379
mvn clean install -Predis 
# you can use the REDIS_URI environment variable to change the URI
# using this format : redis://:password@hostname:port/db_number
```
You should also consider to write some [JUnit](http://junit.org/junit4/) tests.

## Share it !
Commit your changes in your feature branches (do not forgot to [sign it](https://github.com/eclipse/leshan/wiki/How-to-contribute#legal-stuff-)), then push it to your remote fork.

Now you need to [send a pull-request](https://help.github.com/articles/about-pull-requests/).  
:warning: Do not use this branch for any **other** development, otherwise further changes that you make will be visible in the PR.

## Refine it!
Committers/Users will review it and give you some feedbacks.  
To fix your code depending on their remarks, **no need** to create a new PR.  
Just modify your works in the same git branch then push it again.  

You can even rewrite your git history if you want using rebase and push --force : 
- https://anavarre.net/how-to-rebase-a-github-pull-request/
- https://help.github.com/articles/about-git-rebase/



# Configure Eclipse
You need to add the M2_REPO to your java classpath variables. To do that you can execute the following command:

```
mvn -Declipse.workspace=<path-to-eclipse-workspace> eclipse:add-maven-repo
```
An eclipse restart is needed (if you already have it open).

You can also do that inside eclipse: From the menu bar, select Window > Preferences. Select the *Java > Build Path > Classpath Variables* page.

Now, you need to "eclipsify" leshan java projects,so run:

```
mvn eclipse:eclipse
```