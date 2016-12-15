This is a READ-ONLY historical page containing old release notes.
New versions announces will take place in the documentation Web Site: http://doc.ccw-ide.org/ChangeLog.html


# Version 0.20.0
_Release date: 2013-10-10_

Supported JRE: Java 7 for running Eclipse

Supported Eclipse Versions: Indigo, Kepler

## TL;DR

  * Introduces no breaking change
  * New Software Update Site http://updatesite.ccw-ide.org/stable
  * Editor: new awesome autoshift feature, slurp/barf paredit commands support

## Changelog

  * https://github.com/laurentpetit/ccw/blob/master/ChangeLog.md#changes-between-counterclockwise-0123-and-0200

## Installation

  * Software Update Site : http://updatesite.ccw-ide.org/stable/

  * Windows 64 bits Standalone Product : http://updatesite.ccw-ide.org/branch/master/master-0.20.0.STABLE001/products/ccw-win32.win32.x86_64.zip
  * Windows 32 bits Standalone Product : http://updatesite.ccw-ide.org/branch/master/master-0.20.0.STABLE001/products/ccw-win32.win32.x86.zip
  * Linux 64 bits Standalone Product : http://updatesite.ccw-ide.org/branch/master/master-0.20.0.STABLE001/products/ccw-linux.gtk.x86_64.zip
  * Linux 32 bits Standalone Product : http://updatesite.ccw-ide.org/branch/master/master-0.20.0.STABLE001/products/ccw-linux.gtk.x86.zip
  * OS X 64 bits Standalone Product : http://updatesite.ccw-ide.org/branch/master/master-0.20.0.STABLE001/products/ccw-macosx.cocoa.x86_64.zip


# Version 0.12.0.STABLE001
_Release date: 2013-03-14_

Uses Clojure 1.5.1 internally

## Compatibility with Eclipse Juno SR2
  * Fixes problem with the REPL View ( Issue #535 (on Google Code): Ctrl+Up in REPL input area doesn't work unless Alt+Tab out then back in)

## CCW internal refactorings

Simplifying CCW internals so that we get eventual robustness wrt Eclipse integration.

Simplifying CCW internals so that it's far easier to hack on CCW. See the new [How to install a development environment](HowToBuild.md).

## Clojure Builder

  * Fixed the builder to honor the state of the Eclipse Preference "Clojure > General > Automatic namespaces load on start and on save" (Issue 389 (on Google Code) - Clojure Builder builds every namespace of the project when sending one namespace to the repl)


## Clojure Editor
  * Back to no magic (auto insertion of closing stuff) in default editing mode. Fixes Issue 524 (on Google Code) and many (justified) community complaints
  * Content Assist was skipping a line in the tooltip text. Fixes Issue #510 (on Google Code)

## Clojure REPL

  * Fix annoying popup showing up when REPL tries to log to status bar (Fix Issue #520 (on Google Code))

## Project Creation Wizard

  * Simplified Project creation wizards: removed old "New Clojure Project" one, and renamed the "New Leiningen Project" one as "New Clojure Project"
  * Removed one of the "project locations" control that was displayed twice (Fix Issue #530 (on Google Code))

## Editor

  * Fix cases where completion would stop working ( Issue #532 (on Google Code)), e.g. after having tried to invoke it for a java static method (java.io.File/f...)

# Version 0.11.1.STABLE001
_Release date: 2013/01/24_

Patch release for issue  Issue 505 (on Google Code) - Create new Leiningen project broken, hangs at wizard

# Version 0.11.0.STABLE001
_Release date: 2013/01/10_


## Important Upgrades

  * Counterclockwise now uses Clojure 1.5.0-beta-2 internally.
  * Leiningen 2 embedded with Counterclockwise has been upgraded to master (which is close to being promoted as either preview11 either rc1, so quite stable)

## Clojure Builder
Certain aspects of the interactivity of the REPL are hampered by the fact that the Clojure Builder is running
in the background.

So, we've decided that:
  * From now on, there'll be no more difference in starting a project from the root node, or from a specific file (except of course starting from a specific file will load the file)
  * The default behavior will be that no magic is done on your behalf by CCW: that is, no automatic reload-on-save (and no full load on start)

Link to full discussion on the topic: http://groups.google.com/group/clojuredev-users/browse_thread/thread/6d89ae335b340312

## Editor
  * Clojure symbols now get documentation hovers ( Issue 492 (on Google Code) )
  * Documentation popups have the original docstring lines preserved (auto-completion, doc hover)
  * Editors populated from the search command had incorrect namespace and outline, fixed ( Issue 476 (on Google Code) )
  * Evaluating expression in the REPL, changing the REPL's default namespace now uses (ns ...) instead of (in-ns ...) to prevent frustrations when the namespace's declaration was not loaded yet ( Issue 484 (on Google Code) )
  * The Editor was reported to make Eclipse freeze when autocompletion was active (which is the case by default): safety code has been added to prevent a total freeze of Eclipse (should not freeze more than 4 secs in case of problem, e.g. connectivity problem with the REPL, etc.)
  * "Toggle comments" keyboard shortcut: ( Issue 495 (on Google Code) )
    * new default is now <CTRL+SHIFT+C> / <CMD+SHIFT+C> (Win/Lin , OSX resp.) to align with standard out of the box Eclipse shortcuts.
    * An alternative keyboard shortcut is also introduced: <CTRL+;> / <CMD+;>
    * Previous <CTRL+/> / <CMD+/> shortcut kept around for backward compatibility.
  * open-round / open-square / open-paren / open-quote are now available in defaut/unrestricted editing mode ( Issue 499 (on Google Code) )

## REPL Launcher
  * If a user tries to launch a Clojure Application more than once for the same project (Issue 496 (on Google Code): warn if project is already running) :
    * Ask user for confirmation
    * In case the user doesn't confirm, brings the existing REPL for the project to the front, and gives focus to it.

## REPL Connect Dialog
  * When selecting "Connect to REPL" menu option, the associated Dialog now remembers the last things typed in ( Issue 498 (on Google Code) ).

## REPL
  * Regression fixed which prevented to print detailed exception ( Issue 483 (on Google Code) )
  * Closing a REPL now automatically terminates the underlying JVM if it was started by a launch configuration ( Issue 482 (on Google Code) , Issue 168 (on Google Code) ):
    * Does not System/exit remote connections, only terminates() launch configurations
    * If you started new repl sessions from a REPL view, they will not have the possibility to terminate the underlying JVM. Only the one primarily created when launching will.

## Leiningen Support
  * The leiningen Wizard now accepts project names of the form some.group.id/artifactId the same way Leiningen 2 accept it to infer groupId / starting namespace from the groupId, while naming the project only after the artifactId ( Issue 488 (on Google Code) )

# Version 0.10.2.STABLE001
_Release date: 2012/11/15_

## Project Builder
  * Fixed Eclipse full hangs when REPL happened to be killed during a background build ( Issue 405 (on Google Code) )

## Editor
  * Paredit corner case with comments at the end of an editor ( Issue 457 (on Google Code) )
  * Fix regression with paredit forward delete inside metadata ( Issue 450 (on Google Code) )
  * Auto-gensyms syntax coloring problem ( Issue 446 (on Google Code) )
  * File's namespace recognition is now rock solid even when exposed to namespaces with metadata on forms, symbols, etc. ( Issue 441 (on Google Code) )
  * Indentation handles more standard forms: letfn, foo/with-foobar, defrecord, defprotocol, deftype, extend-protocol, extend-type, reify, proxy ( Issue 439 (on Google Code) )
  * In strict/paredit mode, typing ] or } or ) which are proven to break the parse tree are forbidden ( Issue 437 (on Google Code) )
  * Paredit regression fixed: brackets were not correctly handled inside String literals ( Issue 435 (on Google Code) )
  * Fixed an issue preventing to fully being able to use Dark Themes ( REPL background color was white only ) ( Issue 311 (on Google Code) )
  * Syntax coloration of old-way metadata (`#``^`:foo) and new-way metadata (`^`:foo) have been made consistent ( Issue 473 (on Google Code) )

## REPL
  * Fix issue with forward delete (removing 2 characters instead of one) ( Issue 461 (on Google Code) )
  * The Eclipse log file was unduly filled with error messages for casual REPL interaction with CCW ( Issue 459 (on Google Code) )
  * Content printed from futures, agents, etc. now shows up in the REPL log ( Issue 440 (on Google Code) )
  * Make user-triggered context information work from the input area ( Issue 436 (on Google Code) )
  * Addition of undo / redo keyboard shortcuts in the input area
  * Fixed weird behavior of the REPL view buttons/actions being not reliably activated in Eclipse Juno (Juno bug, but found a workaround) ( Issue 408 (on Google Code) )
  * "Connect to REPL" dialog: It's now possible to paste the port in "Port field" ( Issue 472 (on Google Code) )
  * REPL ready for Clojure 1.5 (thanks @cemerick)
  * Fix Issue 458 (on Google Code) : New repl on second "Send to REPL" when content of file threw exception before

## Miscellaneous
  * Leiningen menu entries gets an icon ( Issue 463 (on Google Code) )
  * Incompatibility with TestNG Eclipse plugin solved ( Issue 207 (on Google Code), Issue 460 (on Google Code) )

# Version 0.10.1.STABLE001
_Release date: 2012/09/27_

**This is a patch version for 0.10.0**

## Namespace / File name in the editor
  * Make compressed file name on editor tab a preference ( Issue #423 (on Google Code) )

## New code completion
  * Fix broken code completion with certain classes of code (e.g. hiccup library) ( Issue #430 (on Google Code) )
  * Fix Exception when changing auto-activate code completion in preferences ( Issue #424 (on Google Code) )

## Editor
  * Fix issues with Clojure file extensions for certain platforms (Linux) ( Issue #427 (on Google Code) )
  * Support for Datomic (.dtm) and EDN (.edn) files : really, it's just opening these files with the Clojure editor by default ( Issue #420 (on Google Code) )
  * Support for Clojure 1.4+ reader litterals: correctly displayed, correctly handled by structural selection commands ( Issue #422 (on Google Code), Issue #426 (on Google Code) )
  * Fix rendering problems of auto-gensyms ( Issue #432 (on Google Code) )

## REPL Launcher
  * Fix Issue #397 (on Google Code) - File context menu misses "Run As > Clojure Application (preload file)
  * Fix Issue #425 (on Google Code) - Second "Load File in REPL" triggers Clojure Builder on the whole project (CCW 0.10.0)

## REPL
  * Fix Issue #431 (on Google Code) - Eclipse's REPL view fails with NullPointerException


# Version 0.10.0.STABLE001
_Release date: 2012/09/06_

**This version provides an improved code completion feature**

## New Code Completion
  * Code completion has been rewritten almost from scratch, in Clojure.
  * It is based on an heavily hacked clojure-complete project codebase. I intend to eventually bring code back to clojure-complete project

Key features:
  * filters and sorts possible completions based on a "textmate-like" algorithm: it will match the letters you type anywhere in the suggested completion, as long as they can be found in the same order
  * better try it by yourself !
  * Code completion activates automatically by default, as soon as you start typing a symbol
    * You can disable this feature in the Clojure preferences

Some  screenshots:

![http://wiki.counterclockwise.googlecode.com/hg/images/dynamic-var.png](http://wiki.counterclockwise.googlecode.com/hg/images/dynamic-var.png)

![http://wiki.counterclockwise.googlecode.com/hg/images/predicates.png](http://wiki.counterclockwise.googlecode.com/hg/images/predicates.png)

![http://wiki.counterclockwise.googlecode.com/hg/images/camel-case.png](http://wiki.counterclockwise.googlecode.com/hg/images/camel-case.png)


## Namespace / File name in the editor
_( Issue #387 (on Google Code) )_

Lots of clojure namespaces tend to end with common segments ("core", "api", etc.). Having "core.clj" written in the tab does not give a lot of information. Especially if you have several "core.clj" files open at the same time.

Furthermore, the .clj prefix is rather redundant with the Clojure icon in the tab.

Thus what has been done:
  * Dropped the .clj suffix
  * Display the whole namespace name, but in a "shrinked" way: the last and next to last segments would be entirely displayed, the other segments (before the next to last) would just get their first letter rendered.

e.g. :
  * a namespace file clojure/core.clj, usually displayed as "core.clj", would display as "clojure.core"
  * namespace file net/cgrand/parsley/core.clj, usually displayed as "core.clj", would display as "n.c.parsley.core"
  * namespace included (missing a ns form) clojure/core\_pprint.clj would remain displayed as core\_pprint.clj

Also, the full name of the namespace now always appears in a slim bar right under the tab.

![http://wiki.counterclockwise.googlecode.com/hg/images/namespace-tab.png](http://wiki.counterclockwise.googlecode.com/hg/images/namespace-tab.png)

## New quick function preview feature
  * You can invoke a popup showing the arglist of the current function!
  * Windows/Linux keyboard shortcut: Ctr+Alt+Space
  * OSX keyboard shortcut: Cmd+Alt+Space
  * Fixes Issue #124 (on Google Code)

Screenshot:

![http://wiki.counterclockwise.googlecode.com/hg/images/context-info.png](http://wiki.counterclockwise.googlecode.com/hg/images/context-info.png)

## Syntax Highlighting bug fixes
  * Issue #192 (on Google Code) - `*`Earmuffed`*` vars from referred namespaces not highlighted
  * Issue #390 (on Google Code) - Syntax-Highlighting for "`*` in callable position" fails for fn-shortcut
  * Issue #391 (on Google Code) - paredit failure on (+), (-)

## Paredit
  * Issue #400 (on Google Code) - Alt+R does not keep the selection of the risen form
  * Issue #414 (on Google Code) - Add support for paredit-splice-sexp (kudos Tom Hickey)
    * bound to Ctrl+S on OSX. Not yet bound on Windows/Linux (you can bind it via Window > Preferences > General > Keys ...)

## REPL
  * Issue #311 (on Google Code) - REPL background color is white only -- cannot use dark theme
  * Issue #376 (on Google Code) - leading whitespace in REPL won't allow content to be sent
  * Issue #398 (on Google Code) - syntax highlight wrong for +' and -'; fail to eval /'
  * Issue #402 (on Google Code) - Send load-file message if corresponding middleware is available
    * This will enable the same load-file command to transparently work for Clojure and ClojureScript files (kudos Chas Emerick)
  * Issue #403 (on Google Code) - Add "new session" action to REPLView (kudos Chas Emerick)
  * Issue #404 (on Google Code) - Ensure new REPLs always open in the same spot in the IDE (kudos Chas Emerick)

## Leiningen support stability enhancements
  * Issue #395 (on Google Code) - Cannot create Leiningen project with name not being valid symbol
  * Issue #397 (on Google Code) - File context menu misses "Run As > Clojure Application (preload file)"
  * Issue #401 (on Google Code) - Leiningen: Missing error message for unresolved dependencies
  * Issue #409 (on Google Code) - Problem with Leiningen plugins and hooks

## Miscellaneous bug fixes
  * Issue #132 (on Google Code) - "Run as Clojure REPL" not working for linked source folders
  * Issue #133 (on Google Code) - Make it more visible when in an escape sequence (via esc key) (Thanks Timo Mihaljov)
  * Issue #148 (on Google Code) - Jump to definition in a jar in a m2eclipse Container
  * Issue #247 (on Google Code) - Issue with spring roo 'integration'. And also Groovy, etc. (everything provided by STS aka Spring Tool Suite)
  * Issue #377 (on Google Code) - wrong asser in GenericExecutableExtension.java



# Version 0.9.0.STABLE001
_Release date: 2012/06/21_

**This version adds Leiningen 2 support to Eclipse**

More precisely: it enables the java class path of your Eclipse project to be driven by leiningen's project.clj. Support for launching tasks from Eclipse will come later.

## I. Leiningen Integration with Eclipse

Where do you start from if you want to ...

### I. a) Add Leiningen Support to an existing Eclipse project already including a project.clj file

  * Open the contextual menu of your project, select Configure > Convert to Leiningen Project

**THAT'S ALL FOLKS**

Once Leiningen support has been added, you can notice the following in your project:
  * A new node named "Leiningen dependencies" inside your project in the Package Explorer View
    * This is an addition to the classpath containing all dependencies (including transitive ones) declared in project.clj (it's called a "class path container" in Eclipse jargon):
    * It is automatically updated when changes in project.clj are detected (your changes, or changes you get by refreshing the project, merging from Git, etc.)
    * New dependencies are automatically downloaded (no need to call "lein deps")
  * The source paths for the project's class path have been adjusted by taking into account the contents of project.clj's :source-paths, :java-source-paths, :resources-paths, etc.
  * A new "Leiningen" entry in the contextual menu of your project, containing currently 2 subentries:
    * Reset project configuration : recreates from scratch the class path (java build path in Eclipse jargon) of your project from project.clj's content. Useful to come back to a repeatable configuration if you've messed up with the class path manually.
    * Update dependencies : Forces the "Leiningen dependencies" class path container to refresh itself

**Of course, when you have an active REPL, and once a namespace from a dependency's jar has been loaded in the REPL, you can open vars from this namespace as usual, via F3, Ctrl/Cmd+Click in the REPL or from the editor, and also by double-clicking on the var from the Namespace Browser**.

**Native deps are also correctly supported. Meaning you can start hacking with Overtone or Quil and their Sound / OpenGL supports right now!!!**

### I. b) Add Leiningen Support to an Eclipse project having no project.clj file

  * Create the file project.clj, edit it, save it
  * See above to add leiningen support, now that you have a project.clj file (you'll see the "Convert to Leiningen Project" subentry appear in your project's contextual menu "Configure")

### I. c) Create a new Leiningen Project from scratch

There is a new Wizard named "Leiningen Project" for creating new Leiningen projects from scratch, with the help of Lein2's lein-newnew plugin **(`*`)**.

  * Use the File > New > Leiningen Project command **(`**`)**
  * In the first page of the wizard, choose a project name, location, etc., as usual
  * Notice the "Leiningen template to use":
    * By default it uses the "default" template
    * You can change it to use another lein-newnew template released somewhere in a maven repository (generally in clojars) **(`*`)**

Hit, finish, that's all. You can see in the previous section to learn about the currently available features.

**(`*`)** Lein2's Lein-newnew plugin allows you to create new leiningen projects from "project templates".
  * To find the list of currently available project templates, you can ask clojars for "lein-template" artifacts : https://clojars.org/search?q=lein-template

**(`**`)**
If you don't see the "File > New > Leiningen Project" command:
  * check that you're in the "Java" or "Plugin Development" Perspective ( Window > Open Perspective > ... )
  * If you still don't see the command, then Reset your Perspective ( Window > Reset Perspective ... )

This fixes
Issue #91 (on Google Code),
Issue #200 (on Google Code),
Issue #343 (on Google Code),
Issue #352 (on Google Code),
Issue #360 (on Google Code),
Issue #361 (on Google Code),
Issue #364 (on Google Code),
Issue #365 (on Google Code),
Issue #370 (on Google Code),
Issue #371 (on Google Code) and
Issue #374 (on Google Code)

## II. General Enhancements

  * Fix Issues #106 and #107 related to the placement of "Enable/disable Clojure language support" in the menus, as well as have a more informative tip about the current enabled/disabled state of the project
    * The "enabling" command has been moved to "Configure > Convert to Clojure project" in the project's contextual menu
    * The "removing" command has been placed inside a new "Clojure" submenu in the project's contextual menu (only relevant once project has been converted in a clojure project)
  * AUTOMATIC addition of Clojure support ("nature" in Eclipse jargon) for projects having a clojure jar in their classpath
    * Meaning from now on, by default, **you don't need to manually enable Clojure support anymore**
    * If this automatic feature causes troubles in your particular case, you can disable it from the "Window > Preferences (Win/Lin) / Eclipse > Preferences (MacOS)" Clojure's menus

## III. Clojure 1.4 Support enhancements
  * Fix Issue #346 (on Google Code): Paredit does not cope well with symbols with trailing quote

## IV. REPL enhancements
  * Fix Issue #362 (on Google Code): Connect to REPL dialog won't let you edit port number
  * Addition of a "Quiet mode" for the commands sent to the REPL (Issue #366 (on Google Code))
    * Quiet mode disabled: This is the default. All commands you trigger which interact with the REPL are logged in the REPL log area, as if you had typed it manually.
    * Quiet mode enabled: Commands produce only a "summary" of what they did in the REPL log area.
    * You can change the quiet mode from the "Window > Preferences (Win/Lin) / Eclipse > Preferences (MacOS) > Clojure > REPL > Quiet commands" menu


# Version 0.8.0.STABLE001
_Release date: 2012//05/03_

This version is mostly a bugfix release for Version 0.7.0.

Notably, it fixes the issue reported in version 0.7.0, wrt nRepl and Agents usage.

It also paves the way for the upcoming release of the Leiningen Integration Plugin for Eclipse.

  * Fix Issue 260 (on Google Code): Missing 'classes' directory
```
if the 'classes' directory is missing, the builder will create it automatically, instead of complaining
```
  * Fix Issue 347 (on Google Code): Do not automatically create per-file durable launch configurations
  * Fix Issue 348 (on Google Code): Navigate to Definition not working
  * Fix Issue 349 (on Google Code): Poor error reporting on REPL launch failure
```
by durably removing the root cause: now the REPL started is not tied to the launch of the selected file
```
  * Fix Issue 350 (on Google Code): REPL and code completion integration
```
now if you type "clojure.s", trigger auto-completion, and select "clojure.select", then hitting Enter will no longer automatically send the symbol for evaluation
```

# Version 0.7.0.STABLE001
_Release date: 2012/04/12_

## !!! Issue !!!
nRepl runs Clojure Functions in its own agents. This may cause a disturbance if using agents in the code which is executed by nRepl. Especially if `await` is used to force a wait until an agent finished his operations.

If you use Agents in your Clojure Program it is better to stay with Counterclockwise 0.6.0 instead of 0.7.0, and wait for version 0.7.1, which will fix the issue.

_Update site: http://ccw.cgrand.net/updatesite-betas_

## REPL Enhancements (thanks Chas Emerick !)

  * Now uses nrepl 0.2.0
  * Interrupt Evaluation command (Forcibly interrupt the currently-running evaluation for this session) (Cmd + I or Ctrl + I )
  * Reading input from **in** (e.g. via (read-line) or (read)) will now prompt for input via an input dialog
  * Don't (anymore) elide whitespace from logged data; otherwise, (println " ") yields no output
  * New keybindings for MacOS for Previous/Next history command: Ctrl+P and Ctrl+N (in addition to Ctrl+UP/DOWN)

## Outline view enhancements (thanks Chas Emerick !)

  * Outline view now indicates private vars appropriately, and the sorting is much improved
  * Fix an annoying exception in the code Outline (an IndexOutOfBoundsException caught by the outline when handing forms containing < 2 elements)

## REPL bug fixes

  * The "Load file" and "Switch namespace" commands are no longer notified as a message in the REPL log (fixes #256)

## Editing bug fixes
  * On MacOS: changed 'switch repl's namespace' back to Cmd+Alt+N (this was an error introduced in 0.6.0)
  * Fix Issue 321 (on Google Code) - Double clicking not switching between strict and default mode:
    * Remove misleading indication on the status bar that clicking on it would change the mode
    * Add the "Switch mode" command to the global Clojure Menu


# Version 0.6.0.STABLE001
_Release date: 2012/03/22_

_Update site: http://ccw.cgrand.net/updatesite_

This is a long awaited release.
It includes a bunch of changes and bug fixes, among which:
  * Clojure 1.3 support both internally and externally (creating a new project includes an 1.3 clojure jar)
  * Totally revamped Syntax Highlighting

## Editor

  * Totally revamped Syntax Highligthing : Both internally (in code), in the editor (new default theme aligned with JDT colors), and in the preferences (almost everything is customizable, even the colors of the rainbow parens!)
  * Rainbow parens are now optional
    * A flag in the preferences controls if they are On or Off by default
    * A Keyboard shortcut enables the user to switch them On/Off at any time in the current editor ( "Ctr + (" on Windows/Linux, "Cmd + (" on Mac)
  * "Smart paste": Pasting into literal Strings can take care of automatically escaping special characters for you !
    * There is a preference for this, you must trigger the behaviour via the Clojure Preferences
      * As usual with all advanced "strict/paredit" commands, it's possible to disable this behaviour for the next "keystroke" by hitting the Esc key before pasting
  * Strict/paredit mode enhancements:
    * It's easier than it's ever been to wrap a selection of text with double quotes to transform it in a String literal: just select the text, and type " (the double quote character) (Issue 324 (on Google Code))
    * Fix Issue 292 (on Google Code) - quote mark will quote next line automatically & related Issues "313 - Unwanted linebreak inserted when typing ' in default editing mode" and "319 - typing quote ' inserts quote at the end of the document" and "291 - Unable to see the REPL prompt after running the REPL"
    * Fix Issue 320 (on Google Code) - weird behaviour inside String literals with paredit commands
    * Fix Issue 326 (on Google Code) - Typing backslash causes Java Heap exception
  * Fix Issue 304 (on Google Code) - Multiple "Structural Edition: X" buttons
  * Enhancement of keybindings in MacOS: structural selection keyboard shortcuts were duplicate both with the Windows/Linux mapping and the MacOS mapping, thus inappropriately overriding in MacOS the default text selection mappings (Shift+Alt+[LEFT/RIGHT/UP/DOWN])
  * Fix Issue 334 (on Google Code) - Eclipse line endings conversions not working (especially annoying for cross-OS collaboration such as Linux/Windows)
  * Fix Issue 335 (on Google Code) - Other plugins cannot depend on ccw.core

## Clojure Script
  * Timid start of ClojureScript support by enabling the creation of ".cljs" files from the File > New Clojure namespace menu

## REPL
  * Code will by default be automatically sent to the REPL server as soon as the cursor is at the end of the text, and the content is valid (parseable) clojure code
    * There is an option in the Preferences to disable the automatic sending and fall back to manual sending via Ctrl + Enter (Cmd + Enter on Mac)
    * This fixes Issues 291, 295 related to "problems" with evaluating code from REPL
    * This also fixes Issue 265 (on Google Code) - Selecting (pb with auto-completion)
  * In the top right corner of the Text Input Area, a "Hint" is displayed explaining e.g. how to Send commands to the REPL Server
    * Displaying this hint is configurable via the Preferences
  * Fixed Issue 286 (on Google Code): REPLView text components should respect font preferences (@cemerick)

## Miscellaneous

nREPL URLs, such as nrepl://my.server:8932, are marked as hyperlinks inside text editors and Java console => this way you can make your program embedding nrepl dumb very easily to stdout its nrepl "URL", and by clicking on it, a nREPL client view is automatically opened.

## Plugin development

To help the development of Counterclockwise itself, a new (fork, currently) version of clojure.osgi has been integrated, and utility namespaces have been created, which enable the REPL server to execute sent commands in the (classpath) context of the bundles we want.

For example, when in the REPL in ccw, calling (ccw.util.bundle-utils/set-bundle-classloadder! "ccw.core") will enable the following commands, which may e.g. try to access classes only visibile from ccw.core, work.

# Version 0.5.0.STABLE002
_Release date: 2011/11/06_

_Update site: http://ccw.cgrand.net/updatesite_

This version builds on top of the previous one : corrects bugs introduced, but also adds some new enhancements/features.

## Corrects following regressions introduced with 0.4.0

  * Fixes #288 - can not set breakpoint in clj files
  * Fixes #287 - Syntax coloration preferences page broken

## REPL Enhancements/changes

  * Replaced hard-coded keyboard bindings for previous/next history in REPL UI with true rebindable Eclipse Commands (currently still bound to Ctrl+Up resp. Ctrl+Down)
  * Fixes #274 - Autofocus for the code completion box's root cause : hitting the Enter key does not send code for evaluation anymore. Only "Ctrl+Enter" does this now.
  * Created a proper "context" for REPL commands. Practically, this means keyboard shortcut for REPL specific commands "Print Error Detail", "Clear Log", "Reconnect", "Show Console" are not active in Clojure editor anymore, which is a good thing (they were only pollution in the context of the editor)

## Editor new features
  * Support for `ClojureScript` (.cljs) files : it's just the same editor, but registered to also open .cljs files
  * New 'paredit wrap quote' command : previously, if you selected a form, and hit ' (quote), the normal text edition occured: the selected text was deleted. Now, it is not deleted (typing quote is considered to be a 'wrap with quote' command)
  * New 'toggle comments on selection' command : adds/removes a start-of-line-semi-colon (as does the java editor with single line java comments, e.g. //). Works with or without line selections (current line, or selected lines)

# Version 0.4.0.STABLE002
_Release date: 2011/10/06_

_Update site: http://ccw.cgrand.net/updatesite_

**Upgrade note: Before the version upgrade, please close your open editors. Or if you forgot to do this, no problem, just close and reopen them after seeing the error message at Eclipse restart**

This version is meant to further improve the user experience wrt source code editor performance with big files.

This is thanks to improvements in paredit.clj, as well as the generalization of the usage of cgrand's excellent parsley parser library.

Indeed, this new version of CCW does not use antlr anymore. It's parsley everywhere, with its already excellent support for true incremental (not just restartable) parsing : paredit.clj uses it, syntax coloration uses it, even a specialized "Eclipse damager / repairer" (the logic which tells the text editor framework which portions of the editor to re-colorize after each change made to the source code) based on information deduced from parsley-based parse-tree.

Please also note that the current version already goes beyond what the previous one did for syntax coloration : the previous one only leveraged the "lexer" part of antlr. This new version works with a parse-tree representation of the source code, always in sync. This opens the door to new real-time interesting coloration capabilities.

The first visible feature related to the use of the parse-tree for syntax coloration is the coloration of "reader-macro commented forms" as a whole (e.g. #(foo bar) colored in red as a whole).

Also, parsley has become a total parser (thanks cgrand !) so now the editor's background should never ever turn gray : unexpected chars will be handled by parsley, and by the editor (the editor will colorize their background in red, as it already does for superfluous closing brackets).


So now for the detailed list of issues fixed / new features :

  * Even when hitting newline, will the editor perform well when doing auto-indentation (editing clojure/core.clj finally becomes a pleasure!)
  * Made structural selection of parent form first select all sibling children (without the parent's 'punctuation' e.g. opening / closing chars), then (if called again) select all children including parent's 'punctuation'
  * #280 - Correction on the auto-indentation algorithm: interop calls (e.g. (.toString foo)) are not anymore considered "function calls". They will indent only 2 spaces.
  * #45 - `#_` handling in syntax highlighting
  * #277 - error when opening .clj file -> (old bug in now removed antlr code)
  * #281 - Literal parenthesis breaks matching parenthesis highlighting
  * #284 - Conflicts with ANTLR 3.2 / Xtext 2.0.1


# Version 0.3.0.STABLE001

This version is meant to drastically improve the user experience wrt source code editor performance with big files.

Internally, it's using a brand new version of parsley, the parser generator library written by cgrand.

This new version brings incremental parsing to the table, making the editor ultra-fast at recomputing new parse trees while the user is typing.

# Version 0.2.1.STABLE001

This version offers better out-of-the-box compatibility with projects already using Clojure 1.3.

(fixes #258 - Upgrade bundled nREPL to 0.0.5 for Clojure 1.3.0 compatibility)

# Version 0.2.0.STABLE001

To access to this version you need to uninstall a previously installed one if necessary, and then use the new updatesite located at http://ccw.cgrand.net/updatesite

## Editor
  * Added better auto-indentation based on heuristics (closer to what auto-indentation does in emacs & vim, trying to distinguish between functions & macros)
  * Fixes #244 - error markers disappeared : the markers are there again !
  * Fixes #250 - parser corner case for (') & al (when special symbols were just before closing parens, square brackets, curly brackets)
  * Fixes #242 - clojure editor still dirty after having undone all changes
## Clojure Application Launcher
  * Fixes #248 - shortcut run/debug error conflict : you should now be able to use the shortcuts to start Clojure Apps in Run or Debug mode ("Shift+Alt+X C" in Run mode on windows/linux, "Shift+Alt+D C" in Debug mode on windows/linux)

# Version 0.2.0.RC09
  * Updated nrepl version to official org.clojure.tools.nrepl 0.0.4

## Bugs fixed
  * REPL related
    * #229 - "Eliminate one-minute timeout when waiting for REPL response"
    * #220: Avoid out-of-sync preference node issues when saving REPL command history + attempt to recover when a preference node is touched outside of eclipse
    * #231: Stop persisting loaded file content to REPL command history prefs
    * #228: Prefix evaluated expressions in REPL log with =>
    * #241: Restored Navigate to definition in jar deps of a project
    * #240: Key binding for "Evaluate current selection or Top Level S-Expression" defaults to cmd+enter on macs (good), also in REPL input area now.
    * #239: "Run as ..." on a file with a clojure namespace now correctly initializes the REPL's current namespace
    * #243: "Load file in REPL" works again if no REPL is found, and starts a new Clojure Application
  * Editor related
    * #191: Fixed a regression in namespace detection
    * Made the parser recognize more incorrect syntax

# Version 0.2.0.RC08
## Bugs fixed
  * Fixes #210 and #209 related to UI freeze on Eclipse startup
  * Fixes #135 - ArrayIndexOutOfBoundsException on file save
  * Fixes #149 - wrap s-expr works incorrectly at end-of-file

## Enhancements
  * Based on a suggestion by cgrand: added Ctrl+Enter as  a way to send top level form or selected text to the active REPL (so it works as in the REPL input area)

# Version 0.2.0.RC07
## Bugs fixed
  * Fixes #208 - ccw.core/src/ccw/builder/ClojureVisitor.java
  * Fixes #209 - Eclipse UI deadlock
  * Editor: background color restored when parser is working again

# Version 0.2.0.RC6
## Repl
  * Add a (somewhat hidden) command for starting a repl client ('embedded') on the working Eclipse instance. Keyboard shortcut is (on Windows/Linux): 'Ctrl+Alt+Q E'
## Editor commands
  * Enhanced ns detection: if there's a top level in-ns, it's used
## Editor grammar
  * Fixes #167 - Auto-Indent Fails With Files Using CR-LF
  * Fixes #193 - Return when multiple lines are selected doesn't delete the selected area
  * Fixes #206 - #" adds an unexpected space
  * Made a lot of special chars (meta, discard, etc.) not break paredit if they have no following expr (backed by regression tests)
  * Single ' does not break paredit anymore (backed by regression test)
  * Better handling of exceptional characters (e.g. not only US-ASCII works), addition of a test suite for the grammar, etc.
  * Slight refactoring, correction of bug with ratios


# Version 0.2.0.RC5

## Builder
  * corrected problem with ClojureVisitor not recognizing enough clojure libs.
  * Issue #203 (on Google Code) - Project rebuild on Clojure Application startup: temporary (Thread/sleep) related hack, to fix most of it, and try to prove a point.

## Repl
  * repl connexion: raised the timeout from 10s to 30s

## Editor grammar
  * Fixed problem with character # in keywords
  * Fixed bug with wrap round and character \` (and \' btw)
  * Evaluate expression: made it use the namespace of the file, not the current namespace of the REPL

# Version 0.2.0.RC4
yes, no RC2, no RC3.

## Editor with structural edition more reliable
  * it now lets you know if it's in an "unworkable" state (grayed background, tooltip message).
  * structural edition commands automatically disabled in case the editor is not able to reliably parse the source
  * note that in an eventual version of ccw, we'll be able to have a parse tree in all cases, so sometimes in the future, you'll not see this grayed background anymore.
  * In the mean time, this will help you feel less stressed, and also help us catch corner cases of the current parser

## REPL UI improvements
  * code completion
  * true hyperlinks (not just F3 keyboard shortcut)
  * visual matching brackets
  * addition of reindent line (ctrl+alt+I) command
  * Added a 'connect to embedded nrepl server' command and keyboard shortcut for the command: 'Ctrl+Alt+E R'
  * made the repl acknowledgement wait progress bar smoother
  * correction of all known bugs in the input area
  * Additional Structural Edition commands:
    * Expand selection left/right/up, and select previous structure edition commands
    * Split/Join sexprs structure edition commands
    * raise over parent sexpr
    * Go to matching bracket
    * Switch between strict/default structural edition mode (as in the editor: Alt+D, or double click on status bar message)

  * REPL Connect dialog: made 127.0.0.1 the default, and put focus on the port by default

## Bug fixes
  * #183 - Bare colons break structured editing
  * #191 - Namespace detection needs improvement
    * ccw now uses the parse tree of the source code. E.G. it should successfully detect namespace name like
> > > (ns ^{:author "Me!" :doc "
> > > > blableh
> > > > "}
> > > > ^:deprecated
> > > > ; some comment
> > > > my-namespace ...)
  * #194 - 'Waiting for new REPL process ack' stays in the status bar
  * #182 - Ratios break structured editing (in fact, now exception in structured editing results in just going back to default editing)

# Version 0.2.0.RC1

## New REPL support

### New REPL server: clojure.tools.nrepl
  * maven coordinates: org.clojure:tools.nrepl:0.0.3 (groupId=org.clojure , artifactId=tools.nrepl , version=0.0.3 ; available in maven central repo)
  * Embedd it by some way in your application environment, and you'll be able to connect to it, locally or remotely.
  * Automatically added for you when launching your application via "Run Clojure Application"

### New REPL View

Composed of **2 Areas**:
  * **Input area** where you enter code to be sent
  * **Log area** where code sent and REPL server answer are logged.

  1. **REPL Input Area**
    * Messages sent asynchronously to server, client never hangs
    * Command History Recall via Ctrl+Up/Ctrl+Down, persistent per project (up to 1000 entries).
    * Syntax coloration & rainbow parens & paren matching
    * Open declaration (F3)
    * Structural Edition subset
    * Auto-indentation, line reindentation (Tab)
    * Redirection of page-up/page-down to Log Area

> 2. **REPL Log Area**
    * Syntax coloration & rainbow parens
    * Line highlighting/background on expressions sent for evaluation in the REPL
    * Redirection of "typed" keyboard keys to the input area
> 3. **REPL View other Commands**
    * Print last exception's stacktrace button and key-binding (Ctrl+J)
    * Clear log view (Ctrl+K)
    * Show Console
    * Reconnect
> 4. **Clojure Editor**
    * "Load file" command now sends the full file's content (instead of using load-file), enabling the use of ccw with remote servers
    * Loading a file does not change the REPL's current namespace anymore
    * New command for switching to REPL and changing its namespace as well (Ctrl+Alt+N)
    * New command fo switching to REPL (without changing REPL's namespace) (Ctrl+Alt+Q R)
> 5. **REPL View to Clojure Editor commands**
    * Go back to editor = Eclipse's out-of-the-box "Activate Editor" command (F12 / Cmd-F12)
> 6. **General new features**
    * Connect to any local/remote nrepl server (Window > Connect to REPL)
    * Run Clojure Application automatically adds clojure.tools.nrepl if not present on project's classpath



# Version 0.0.64

## Bugs fixed
  1. issue #138 (on Google Code): Evaluate current selection sends cursor to the REPL window
  1. issue #147 (on Google Code): keyword like :1 (colon + number)
  1. issue #152 (on Google Code): Cannot delete characters/insert new lines....
  1. issue #154 (on Google Code): literal \8 inside string literal "aaa \8 bbb" breaks grammar parser

# Version 0.0.63

## Bugs fixed
  1. issue #136 (on Google Code): Cannot start REPL on Eclipse 3.4
  1. issue #141 (on Google Code): Labrepl wizard does not download dependencies of labrepl project
  1. issue #142 (on Google Code): Code editor does not work with Eclipse Helios and IBM V6.0 JRE / gets a java.lang.ClassFormatError
  1. issue #143 (on Google Code): Take into account the modularization of clojure-contrib
  1. Miscellaneous:
    * **Jump to definition feature**: corrected errors
    * made **load file in namespace** command open the namespace of the file

# Version 0.0.62

## Bugs fixed
  1. corrected a bug that prevented the project's clojure JVM console to reappear should it have been previously closed
  1. changed the text of several commands to better reflect underlying semantics

## Features added
  1. added the default behaviours for auto-reload mode: if Clojure VM started from the project, auto-reload is ON by default, else (started from a file, etc.) it is OFF
  1. Issue #119 (on Google Code): made "load file in Clojure VM", "load sexpr in Clojure VM", etc. start a new Clojure VM if none already exists
  1. Issue #43 (on Google Code): displays text hyperlinks for jumping to symbols declarations. Currently works with global var symbols. CCW only displays an hyperlink if the symbol is recognized. Correctly follows aliases.
    * On windows/Linux, hyperlinks are usually triggered by pressing the Control key at the same time the mouse hovers a symbol's text.

# Version 0.0.61

> Whoops, no version 0.0.61.

# Version 0.0.60

  * "auto-load-on-startup" now totally uses the Clojure Builder. This implies that if the builder is disabled, this feature is disabled as well (desired behaviour).
  * Now starting a Clojure JVM with selected files to load always blocks automatic load of the full project's namespaces
  * Changed the label of the clojure Launch shortcut to better reflect the semantics of the command. Different label depending on the selected nodes in the project explorer (project node, or clojure file)

# Version 0.0.59

## Editor's Structural Editing
### Features added
  * Issue #110 (on Google Code): Migration of the editor source code parser to a new parser. Should be as stable as before, but if you encounter weird issues, please report !
  * Issue #36 (on Google Code): Adapt s-expression selection to Clojure syntax.
  * Issue #117 (on Google Code): create a configuration parameter for tab-as-indent-line (true by default)
    * Now, you can configure the behavior of the Tab key. By default, it's purpose is to reindent the current line, wherever the cursor currently is in the current line. If you don't like this behaviour, you can disable it via Window > Preferences > Clojure > Editor
    * Note that the keyboard shortcut Ctrl+I always works for reindenting the current line
  * Issue #116 (on Google Code): Make esc. behave as an escape key for paredit. When you type the Escape Key, the next typed key will never be interpreted specially by the editor (e.g. allows you to add this damn closing paren the editor would maybe not enable you to enter otherwise in the Strict mode)
  * Issue #118 (on Google Code): Now in "default structure edition mode", typing an opening paren/square bracket/curlybracket does not add the closing counterpart anymore
  * Issue 123 (on Google Code): editor: remove open-[round|square|curly] command from the default structural editing mode
### Bugs fixed
  * Issue #127 (on Google Code): file ending with single line comment does not work with paredit
  * Issue #114 (on Google Code): Paredit deleted some lines when tab is pressed

## Editor miscellaneous
### Bugs fixed
  * Issue #101 (on Google Code): Error when opening the clojure editor (pb with the IBM jdk). Tentatively corrects the weird "java.lang.ClassFormatError: JVMCFRE114 field name is invalid;" error by upgrading ccw to clojure 1.2-beta1 which is known to have corrected the bug
  * Issue #112 (on Google Code): problem markers now work for any project with any number of declared source folders

## Builder / REPL
### Bugs fixed
  * Issue #7 (on Google Code): Namespace with :gen-class is not precompiled.
    * Now, everytime a configuration/REPL for the project is launched, the project files are AOT compiled
    * Before solving this issue, when a configuration/REPL for the project was launched, the project files were not AOT compiled until the first time the user would save a file
  * Issue #105 (on Google Code): Ctrl-alt-l shortcut in gnome is map to Lock Screen
    * now on Linux/GTK, the default is Ctrl+Alt+S, and it's also possible to use Ctrl+Alt+S on Windows, so that Linux/GTK users can use it
consistently when they are forced to work on Windows.
  * Issue #111 (on Google Code): problem while stepping in clojure files, problem opening clojure files
  * Issue #115 (on Google Code): remove backdoor runtime dep on clojure contrib. Now you're not supposed anymore to have clojure-contrib as a project's dependency to be able to start a REPL.

## ! ! New Feature ! ! Labrepl Plugin ! ! (experimental support, feedback welcome)
  * Issue #87 (on Google Code): Provide a labrepl plugin. Thanks again Stephan Mühlstrasser for writing this invaluable extension !
    * To try it:
      * You must install feature "Counterclockwise Examples Feature" from the Counterclockwise Update site
      * then, File > New ... > Example ... > Counterclockwise Examples > Create Labrepl Project
    * Get more help in the inline documentation: Help > Help contents > Counterclockwise Plugin > Getting Started > Create labrepl Project


# Version 0.0.58
## Bugs fixed

  * Issue #6 (on Google Code): tried a fix for removing the problem at the source. The idea is to always place the source folders first in the runtime classpath list, so that
    * the REPL always sees up-to-date source files (be the Clojure Builder be placed before or after the Java Builder)
    * the REPL and the Java Builder do not work on the same files in the output folders (with this fix, the REPL should never work with the output folders, but rather directly with source folders)
  * Issue #93 (on Google Code): Code completion (minor enhancement) rearranged a bit:
    * clojure completions comes first in the list
    * java completion lists limited to the first 50 matches
    * java completion requires 4 characters at least to be started
    * those last 2 points will hopefully limit the "hang" of code completion when finding java methods

# Version 0.0.57
## Bugs fixed

  * Issue #86 (on Google Code) : Project setup should not create absolute pathnames for Clojure JAR files in .classpath (thanks Stephan !)
  * Issue #89 (on Google Code) : Update syntax coloring for ^String et al.

## Features added

  1. Structural Edition mode
    * New name of what was called "paredit" (in reference to the famous emacs mode, but not so famous among Eclipse users)
    * 2 modes: the "default one", which does not get in the way of people, and the "strict one", which requires more knowledge of the commands, but does its best to keep your document parseable.
    * The current mode is visible in the status bar.
    * By default, the "Default mode" is set. It's modifiable via Global clojure preferences
    * In each clojure source file editor, you can toggle between Default/Strict mode by
      * new keyboard shortcut Alt+D (D as "Default Structural Edition" ...)
      * contextual menu entry
      * by clicking on the status bar report for the current mode
  1. Structural Edition mode Eclipse Help
    * The Eclipse help reference page for all the possibilities of the editor (including structural edition mode) has been updated
    * You can invoke it via "classic" Eclipse dynamic help activation (F1 on Windows, Ctrl+F1 on Linux/GTK, Help on Mac)
  1. Mac keyboard shortcut bindings enhancements
    * They have been enhanced and are visible in the reference page for the Editor
  1. Editor outline
    * Add alphabetical sorter in the outline (thanks Nicolas Lambert !)

# Version 0.0.56
## Bugs fixed
  1. Issue #55 (on Google Code) : Stack overflow in "Run as Clojure REPL" (when a clojure file was incorrectly set in the project's root folder)
  1. Issue #76 (on Google Code) : ccw prevents setting of breakpoints in CDT
  1. Issue #81 (on Google Code) : On Eclipse Helios, "Could not initialize class ccw.editors.antlrbased.ExpandSelectionUpAction"
  1. Issue #83 (on Google Code) : problem with the "Expand Selection" contextual menu
  1. Issue #84 (on Google Code) : broken paredit-split-sexp test "(defn hello |[world](world.md))"

## Features added
  1. Paredit : Issue #77 (on Google Code) : paredit join forms : Place the cursor between 2 sibling forms. Hit Alt + J : the forms will be joined.

# Version 0.0.55
## Bugs fixed
  1. Paredit: some behavioral problems corrections (some NPE on limit cases, some corner cases)
  1. "Evaluate current selection to REPL action": in fact it was already present via the "Evaluate top level sexpression", which has been renamed "Evaluate current selection or top level sexpr" to make the feature clearer

## Features added
  1. Paredit: added feature to raise a form over its parent form. Keyboard shortcut = Alt+R (R as in "Raise" in english or "Rehausser" in french)
  1. Paredit: added feature to split a form. Keyboard shortcut = Alt+S (S as in "Split" in english or "Separer" in french). Works for splitting strings, too.

# Version 0.0.54
## Bugs fixed
  1. Paredit: Corrected some bugs when wrapping form inside another form
  1. Syntax coloring with dark backgrounds : fixed #71 - "The Clojure editor will now honor the settings for foreground and background colors and selection foreground and background colors from the "General"->"Text Editors" preferences." (Thanks to Stephan Mühlstrasser)
  1. Problems cleaning projects: try to better handle project/clean problems on windows (experimental, feedback welcome grmlml ;-) )
## Features added
  1. Paredit: structural selection (same keyboard shortcut as for java editing). E.g. on Linux/Windows
    * Shift+Alt+"Up Arrow" => expand selection to enclosing form,
    * Shift+Alt+"Left Arrow" => expand selection to sibling form on the left (or, if no sibling form on the left, to the enclosing form)
    * Shift+Alt+"Right Arrow" => expand selection to sibling form on the right (or, if no sibling form on the right, to the enclosing form)
    * Shift+Alt+"Down Arrow" => restore previous selection

# Version 0.0.53
No release named 0.0.53

# Version 0.0.52
## Bugs fixed
  1. Problem with the clojure contextual menu reported by Stephan

## Features added
  1. Paredit: possibility to wrap selections with parens, square brackets or curly brackets, just by hitting the corresponding keys while selection active : '(' '[' or '{'

# Version 0.0.51
## Bugs fixed
  1. fixes 2 paredit problems
    * when the parse tree was incorrected, sometimes text was removed (ouch)
    * was unable to correctly handle newlines at the very end of the file

# Version 0.0.50

## Bugs fixed
  1. mainly some bugs in paredit's parser

## Features added

  1. auto-indentation (at last !)
  1. line re-indentation: just hit the tab key (wherever in a line), and the line will be reindented

And Lot of new features contributed by Tuomas Karkkainen:

  1. **Expand selection to enclosing element**
    * Same keyboard shortcut as the one for java (e.g. Shift+Alt+Up on Linux)
  1. **Same word highlighting** (only for words that are not already colorized or "fontified")
  1. **Run Tests keyboard shortcut**
    * Hit Ctrl + T for automatic all of (run-tests) for namespace declared by editor, or namespace with same prefix as namespace declared by editor and ending with -test
    * Change repl background color to red, green or yellow (doesn't compile), based on the results
  1. **Keyboard shortcut for quickly launching a REPL** from a file or from the opened file
    * follows eclipse conventions, e.g. Shift+Alt+X C for running clojure REPL, Shift+Alt+D C for launching clojure REPL in debug mode
  1. **Open definition in an editor via F3**
  1. **Hyperlinks in REPL StackTraces**
  1. **For ccw developers: possibility to reload counterclockwise clojure code from within a launched dev target**
    * Following the convention on "launching things" : Shift+Alt+X R (R as in "Reload")
  1. **REPL will automatically make itself visible in context**
    * e.g. if you try a command that needs to execute in the REPL, the REPL will become visible in the console, and the console will become the visible View in its folder

Other changes:

  1. **Namespace browser**
    * Lighter namespace browser: removed the checkboxes. The search always works on var name and var docstring from now on.
    * Namespace browser now also filters on namespace documentation and names. And empty namespaces are totally removed from the filtered tree


# Version 0.0.49

## Bugs fixed
  1. Paredit: fixed some weird behaviors (too many spaces inserted, inability to insert a closing paren/[square|curly]bracket in a literal string.


# Version 0.0.48

## Features added
  1. Paredit like functionality
    * paredit can be enabled / disabled via a global option via clojure's global preferences (Menu Window > Preferences > Clojure > Editor)
    * The following commands are already implemented : :paredit-open-round, :paredit-open-square, :paredit-open-curly, :paredit-close-round, :paredit-close-square, :paredit-close-curly, :paredit-doublequote

## Bugs fixed
  1. Issue #51 (on Google Code): paren Literal chars breaking matching pairs ...
  1. Issue #54 (on Google Code): Compatibility to Clojure 1.1
  1. Issue #50 (on Google Code): bracket matching to handle literal chars correctly
  1. Issue #46 (on Google Code): keyboard shortcut for switch forth and back editor / REPL
    * Ctrl+F6 to switch between editors
    * Ctrl+F7 to give focus between current editor and other views


# Version 0.0.43

## Bugs fixed
  1. Issue #40 (on Google Code): Source Lookup fails for .clj files
  1. Issue #41 (on Google Code): Evil string compare bug in ClojureLineBreakpointAdapter when file has no extension
  1. Issue #47 (on Google Code): Activate "org.eclipse.ui.textEditorScope" context in ccw.console.ConsolePageParticipant (purely technical)

## Features added
  1. Namespace browser
    1. Resolved problem with namespace browser which sometimes failed to correctly initialize. From an initial patch by Gorsal (thanks!)
  1. Source code editor:
    1. Made highlight matching bracket work with cursor before or after bracket


# Version 0.0.42

## Bugs fixed
  1. Issue #39 (on Google Code): Clojure Editor misparses regex with special character
  1. Issue with literal metadata

# Version 0.0.41

## Bugs fixed
  1. Correction of bug preventing the loading of the files when launching the REPL

# Version 0.0.40

## Features added
  1. **DEBUG plugin** :
    * Trying to add ability to set breakpoints on clj files that are in the attached src jars of clojure libraries
    * made breakpoints markers work inside jars
    * added ability to load files from zip source archives attached to libraries
  1. Change when creating a new project:
    * When creating a new clojure project, 4 files are added to the root of the project : clojure.jar, clojure-src.jar, clojure-contrib.jar, clojure-contrib-src.jar (instead of making the project depend on the -somewhat- volatile versions of clojure & clojure-contrib used internally by ccw

## Bugs fixed
  1. Issue #5 (on Google Code): Spellchecker marks clojure keywords
  1. Clojure project nature: Corrected error when adding the clojure nature to a java project with an already existing classes/ folder in the classpath

# Version 0.0.39

No 0.0.39

# Version 0.0.38

## Features added
  1. "new Clojure file" wizard:  replaced ;; filename by (ns name.space.filename) when creating a clojure file (by C.Grand)
  1. Internal renamings of clojuredev to Counterclockwise / ccw
  1. **DEBUG plugin** : possibility to add breakpoints in clojure code edited via default text editor or Counterclockwise clojure source code editor. (by C.Grand)
  1. Counterclockwise help in Eclipse: (by S. Müehlstrasser)
    * Reorganized help files to resemble the layout commonly used
    * Edited the help files to follow conventions for Eclipse help
    * Added copyright notices
    * Added help support for the preference pages


## Bugs fixed
  1. Issue #70 (on Google Code): Currently unused(?) import of PixelConverter has been deleted in Galileo

# Version 0.0.37

## Features added
  1. Made clojuredev compatible with Eclipse Galileo (3.5). **Please note, however**, that there has been reports of slugginess of the clj files editor with Eclipse Galileo. We do not know yet for sure whether this is specific to Galileo. In doubt, please do not upgrade your eclipse if possible. We're actively working on correcting this issue.
  1. Syntax color : fix for recognizing Unicode character constants
  1. Issue #57 (on Google Code): Option to terminate REPL after execution

## Bugs fixed
  1. Issue #51 (on Google Code): Keyassist shows variable names
  1. Issue #55 (on Google Code): On Mac, text field in namespace browser is tiny.
    * Not tested on Mac, but a correction has been done to make the text zone fill the extra available space
  1. Issue #58 (on Google Code): error reporting and class compilation regression
    * Version 0.0.34 introduced auto-attribution of a port number when launching a clojure environment with a backend REPL server. This also introduced a problem with error reporting (markers) when saving files and class compilation regression. It is now fixed
  1. Issue #60 (on Google Code): After restarting workspace, Namespace Browser view dissappears

# Version 0.0.36

Reminder : see everything about how to install on this wiki page:

http://code.google.com/p/clojure-dev/wiki/Documentation#Install_cloju...

## Features added
  1. Stephan did a wonderful job by creating a syntax colors preference page ( Window > Preferences > Clojure > Syntax coloring )
  1. Laurent did some improvements on the code completion part - still a work in progress, but should be stable. Please don't hesitate to report any problem you encounter !
  1. Syntax highlighting enhancement: java symbols starting with package names are now also displayed in Italic (e.g. now the following form is displayed in italic: (java.util.Collections/emptyList) )

# Version 0.0.35

Quick interim version, see 0.0.36.

# Version 0.0.34

This is mainly a bug fix + 1 interesting feature, since many bug reports had
been issued during the last days on version 0.0.33.

## Features added
  1. You no longer need to specify a port manually for starting a launch configuration. If you specify -1, clojuredev will automatically determine a port for you (-1 is now the default value when creating a new launch configuration).

## Bugs fixed
  1. Correction of initialization problems.
  1. When the builder is unable to delete resources in classes folder, it no longer makes the build or clean fail, but instead it just reports an error.
  1. Corrected an error introduced by previous correction on the plugin (use now asyncExec instead of syncExec to avoid deadlock)
  1. Fixes issue 42 (on Google Code) - Pb with clojuredev builder
  1. Fixed docstring rendering when displayed for clojure vars in code completion