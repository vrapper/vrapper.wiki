## THIS PAGE NEEDS TO BE UPDATED

This page describes the steps necessary for setting up your own environment for Vrapper development.  It assumes you already have a GitHub account and that you've forked the Vrapper repository.  Also, I'm not going to describe how to actually push code to GitHub.  This is partially because there are plenty of tutorials online for doing this but also because I don't really know the right way to do it and I don't think I've been using eGit correctly.  I'd rather not explain my ignorant way of using eGit.


1. Download 'Eclipse for RCP and RAP Developers' from http://eclipse.org/.  This version of Eclipse contains the RCP libraries for plugin development and the eGit plugin we'll be using to connect to GitHub.

    ![x](http://vrapper.sourceforge.net/img/setupEnv/01.png)

2. Extract Eclipse wherever you want, launch Eclipse.

3. Fork the official vrapper repo into your personal repo by hitting the Fork button in the top right.

4. Go to File -> Import and select 'Import Projects from Git'.

    ![](http://vrapper.sourceforge.net/img/setupEnv/02.png)

5. Click the 'Clone...' button.

    ![](http://vrapper.sourceforge.net/img/setupEnv/03.png)

6. Enter git://github.com/`<your GitHub username>`/vrapper in URI.  Host and Repository Path will be automatically filled in.  Click Next.

    ![](http://vrapper.sourceforge.net/img/setupEnv/06.png)

7. Make sure 'master' branch is selected and click Finish.  This will checkout the code to `<your GitHub username>`/git/vrapper/.  If you don't want the code stored in that directory, click Next rather than Finish to change it.

    ![](http://vrapper.sourceforge.net/img/setupEnv/07.png)

8. You should now have a new repository in the Import Projects from Git dialog.  Make sure it is selected and click Next.

    ![](http://vrapper.sourceforge.net/img/setupEnv/08.png)

9. Leave 'Import existing projects' selected and click Next.

    ![](http://vrapper.sourceforge.net/img/setupEnv/09.png)

10. Make sure all projects are selected, and click Finish.

    ![](http://vrapper.sourceforge.net/img/setupEnv/10.png)

11. You should now have all the code checked out, with lots of errors about bundles not being resolved.  This is because they're depending on libraries you don't have installed.

    ![](http://vrapper.sourceforge.net/img/setupEnv/11.png)

12. If you want to work on the CDT plugin, install the CDT package.  Otherwise, close the CDT projects as well.

    ![](http://vrapper.sourceforge.net/img/setupEnv/12.png)

13. There are still errors in <tt>net.sourceforge.vrapper.core.tests</tt>.  This is because we're missing Mockito. Download a 1.x version of Mockito (e.g. <tt>mockito-all-1.9.5.jar</tt>) from http://mockito.org/.  Vrapper is known to work with version 1.9.5.  Alternatively, a version is available in Vrapper's <tt>lib/</tt> directory.

14. Go to Preferences -> Java -> Build Path -> User Libraries.  Click "New..." and enter "Mockito".  Select Mockito and click "Add JARs...".  Select the mockito jar file you just downloaded.

    ![](http://vrapper.sourceforge.net/img/setupEnv/13.png)

15.  All errors should now be gone!

    ![](http://vrapper.sourceforge.net/img/setupEnv/14.png)

16. Open a file in the <tt>net.sourceforge.vrapper.core</tt> project (like <tt>NormalMode.java</tt>)

    ![](http://vrapper.sourceforge.net/img/setupEnv/15.png)

17. Click the 'Run' button.

    ![](http://vrapper.sourceforge.net/img/setupEnv/16.png)

18. Select "Eclipse Application" in the resulting dialog.

    ![](http://vrapper.sourceforge.net/img/setupEnv/17.png)

19. This will launch a new instance of Eclipse.  This new instance is running your version of the vrapper plugin.

    ![](http://vrapper.sourceforge.net/img/setupEnv/18.png)

20. In this running version of eclipse, create a new project with a new file.  This is typically how I test vrapper features I'm working on.

    ![](http://vrapper.sourceforge.net/img/setupEnv/19.png)

21. You can now play with the code and test your changes!

22. If you have a feature you want to contribute back to the community, send us a pull request (Google for how to do this if you don't know what it means).