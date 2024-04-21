
This page describes the steps necessary for setting up your own environment for Vrapper development.  It assumes you already have a GitHub account and that you've forked the Vrapper repository.  Also, I'm not going to describe how to actually push code to GitHub.  This is partially because there are plenty of tutorials online for doing this but also because I don't really know the right way to do it and I don't think I've been using eGit correctly.  I'd rather not explain my ignorant way of using eGit.


1. IDE prerequisites:

    * Eclipse with PDE (Plugin development tools), e.g. the Eclipse Committer.
      At the time of this writing, we use 2024-03.
    * Java 17 or higher as configured default JRE in Preferences.
    * Install CBI Target Platform Definition DSL, install from https://download.eclipse.org/cbi/updates/tpd/nightly/latest
    * Install LC DSL, install from https://mduft.github.io/lcdsl-latest/

2. Fork the official vrapper repo into your personal repo by hitting the Fork button in the top right.

3. Import the projects. Either via the Eclipse Git integration or over the import wizard as "existing projects".

    Initially there are many compile and build errors. That is OK, we are fixing them with the next step.

4. Activate the Vrapper target platform:

    In Eclipse, open the file `/net.sourceforge.vrapper.releng.target/net.sourceforge.vrapper.releng.target.target` and click the "Set as Active Target Platform" in the upper right corner of the editor.
    Now Eclipse retrieves all dependencies needed for Vrapper development and recompilation should run.

    After some time, all errors are expected to be gone!

6. To run/debug Vrapper:

    * open the view "Launch Configurations" (not the standard launch dialog, but the view that come with the installed "LC DSL" plugin)
    * double click the Eclipse Application » Vrapper

7. In this running version of eclipse, create a new project with a new file. This is typically how I test vrapper features I'm working on.

    ![](http://vrapper.sourceforge.net/img/setupEnv/19.png)

8. You can now play with the code and test your changes!

9. If you have a feature you want to contribute back to the community, send us a pull request (Google for how to do this if you don't know what it means).