# Snippets

Here are some various snippets that exhibit useful functionality. Please feel free to contribute something that may help others to be more efficient and utilize vrapper to the fullest extent.

## .vrapperrc snippets:

### Switch to unit test (and back again)

#### Description:
Exposes a "gototest" eclipseaction that allows to bind the functionality of switching from a class to its' unit test (e.g. from src/main/java/AwesomeBox.java to /src/test/java/AwesomeBoxTest.java) and back again.

#### Requirements:
* Eclipse plugin [MoreUnit](moreunit.sourceforge.net)

#### .vrapperrc:
```vimL
eclipseaction gototest org.moreunit.core.commands.jumpCommand
nnoremap gt :gototest<cr>
```

