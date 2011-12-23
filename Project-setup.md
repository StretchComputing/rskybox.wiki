* The Eclipse project is part of the github repository. Just import the existing project into your workspace.
* There is an external build action that is disabled by default in Eclipse. To use it:
    * install the jekyll ruby gem, from the command line:
        * sudo gem install jekyll
    * enable the Jeykll build action under project Properties -> Builders

## Eclipse GAE Plugin/SDK Update Process

! Coordinate when the update should take place with all affected developers !

One developer should do the plugin/sdk update first:

* Update to the new SDK and clear up any build problems.
* Commit the changes to git.

Other developers should proceed as follows:

* Update to the new SDK/plugin within Eclipse.
* Exit Eclipse.
* Pull update changes from git.
* Reopen Eclipse and ensure new SDK version is being used.