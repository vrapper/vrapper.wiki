# Find command id

## Method 1

* Create a new cheatsheet via `File` -> `New` -> `Other` and select `Cheat Sheet`
* Select `Simple Cheat Sheet` and specify a name
* Select the item in the new `Cheat Sheet`

![Preview](http://i.imgur.com/JhpUIlH.png)
* Press `Browse` in the right and select the desired command

![Preview](http://i.imgur.com/ZvkVmeQ.png)
* The command id is in the textbox in the rigth, something like: `org.eclipse.ltk.ui.refactoring.commands.renameResource`

## Method 2

* Temporarily assign a shortcut to the command you want to find action for;
* Export keyboard shortcuts via `File` -> `Export`.. -> `General` -> `Preferences` -> `Keys preferences`;
* Open the exported file (it's an unformatted text file) and "format" it with :%s/\\n/\r/g;
* Search for the shortcut to find the node (F11 in this case):
```xml
<keyBinding commandId="org.eclipse.ui.views.showView" contextId="org.eclipse.ui.contexts.window" keyConfigurationId="org.eclipse.ui.defaultAcceleratorConfiguration" keySequence="F11">
    <parameter id="org.eclipse.ui.views.showView.viewId" value="org.eclipse.mylyn.tasks.ui.views.tasks"/>
</keyBinding>
```
* `commandId` is the action name, and if it has parameters (like in the example) add them in parenthesis after the action name:
```vim
eclipseaction st org.eclipse.ui.views.showView(org.eclipse.ui.views.showView.viewId=org.eclipse.mylyn.tasks.ui.views.tasks)
```

This will make `:st` pop up Mylyn task list;


# Adding a map

With the `id` of the action and the parameters, you can create a `eclipseaction`, and later map it.

* Create a new action, like 
```
eclipseaction toggle org.eclipse.debug.ui.commands.ToggleBreakpoint
```
* Add a map for the action
```
map gb :toggle<cr>
```


# Useful maps

* Toggle a breakpoint with `gb`
<pre>
eclipseaction toggle org.eclipse.debug.ui.commands.ToggleBreakpoint
nmap gb :toggle<cr>
</pre>


# Sources

* https://github.com/vrapper/vrapper/issues/265#issuecomment-22112349
* http://evans-stuff.blogspot.com/2007/10/it-seems-that-im-not-only-one-still.html
* https://github.com/justinmk/config/blob/master/.vrapperrc