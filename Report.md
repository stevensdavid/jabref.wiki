<h1>Report for assignment 4</h1>

- [Project](#project)
- [Onboarding experience](#onboarding-experience)
- [UML class diagram and its description](#uml-class-diagram-and-its-description)
- [Selected issue(s)](#selected-issues)
  - [Integrate ShortScience #6015](#integrate-shortscience-6015)
    - [Requirements affected by functionality being refactored](#requirements-affected-by-functionality-being-refactored)
    - [Existing test cases relating to refactored code](#existing-test-cases-relating-to-refactored-code)
    - [Test results](#test-results)
    - [Patch/fix](#patchfix)
  - [Integrate BibSonomy #5888](#integrate-bibsonomy-5888)
    - [Requirements affected by functionality being refactored](#requirements-affected-by-functionality-being-refactored-1)
    - [Existing test cases relating to refactored code](#existing-test-cases-relating-to-refactored-code-1)
      - [Frontend](#frontend)
      - [Backend](#backend)
    - [Test results](#test-results-1)
    - [Patch/fix](#patchfix-1)
    - [Work plan](#work-plan)
  - [Keyboard shortcuts for data entry/editing #6017](#keyboard-shortcuts-for-data-entryediting-6017)
    - [Requirements affected by functionality being refactored](#requirements-affected-by-functionality-being-refactored-2)
    - [Existing test cases relating to refactored code](#existing-test-cases-relating-to-refactored-code-2)
    - [Test results](#test-results-2)
    - [Patch/fix](#patchfix-2)
    - [UML Class Diagram](#uml-class-diagram)
      - [Before implementation:](#before-implementation)
      - [After implementation:](#after-implementation)
- [Effort spent](#effort-spent)
  - [David](#david)
  - [Felix](#felix)
  - [Kristoffer](#kristoffer)
  - [Meng-Jin](#meng-jin)
  - [Tommy](#tommy)
- [Overall experience](#overall-experience)

## Project

Name: Jabref

URL: https://github.com/JabRef/jabref

JabRef is an open-source, cross-platform citation and reference management tool.

## Onboarding experience

> Did it build and run as documented?
* Yes.

> See the assignment for details; if everything works out of the box,
there is no need to write much here. If the first project(s) you picked
ended up being unsuitable, you can describe the "onboarding experience"
for each project, along with reason(s) why you changed to a different one.

> Did you have to install a lot of additional tools to build the software?
* No, the project used a gradle wrapper which took care of the different dependencies. The only thing we had to supply on our own was Java 13.

> Did the build conclude automatically without errors?
* The build passed without errors.

> How well do examples and tests run on your system(s)?
* All tests concluded without errors on Linux and Windows, while one single test failed on mac.

We also investigated a number of other projects, but other main contestors to Jabref was Zulip and Youtube-dl. Zulip was discarded, since it was not possible to run it locally, while Youtube-dl was deemed a bit too unstructured in it's dealings with issues (a lot of them were requests from users).


## UML class diagram and its description

Optional (point 1): Architectural overview.

Optional (point 2): relation to design pattern(s).

## Selected issue(s)

### Integrate ShortScience #6015
<details>
<summary>Title: Integrate ShortScience #6015</summary>

URL: https://github.com/JabRef/jabref/issues/6015

Summary in one or two sentences
* To integrate ShortScience which is a web page that provides user written summaries of papers.

#### Requirements affected by functionality being refactored
- 6015FR1 *Search ShortScience from JabRef*: There should be an easy way to query ShortScience based on the article title from within JabRef.  
- 6015FR2 *Special character support*: The ShortScience querying functionality should support reserved special URL characters as defined by RFC3986.

Optional (point 3): trace tests to requirements.
- 6015FR1 is tested through `getShortScienceSearchURLLinksToSearchResults` and `getShortScienceSearchURLReturnsEmptyOnMissingTitle`.
- 6015FR2 is tested through `getShortScienceSearchURLEncodesSpecialCharacters`.

#### Existing test cases relating to refactored code
No existing tests relate to the functionality being added.

#### Test results
[Before on Windows](https://gist.github.com/stevensdavid/cbe7a6508a440166d5c973e816d52e89) and after on Windows](), [before on Mac](https://gist.github.com/stevensdavid/380866e8271494da92b8066ec876457d) and [after on Mac](https://gist.github.com/stevensdavid/4668ad872a0f3c5f074ea316679b18bc).

New tests pass, and the unrelated failing test on MacOS still fails.

<details>
<summary>3 new tests have been added</summary>

```patch
diff --git a/src/test/java/org/jabref/gui/maintable/OpenShortScienceActionTest.java b/src/test/java/org/jabref/gui/maintable/OpenShortScienceActionTest.java
new file mode 100644
index 000000000..facf9cc95
--- /dev/null
+++ b/src/test/java/org/jabref/gui/maintable/OpenShortScienceActionTest.java
@@ -0,0 +1,56 @@
+package org.jabref.gui.maintable;
+
+import org.junit.jupiter.api.Test;
+
+import java.net.MalformedURLException;
+import java.net.URISyntaxException;
+import java.net.URL;
+import java.util.Optional;
+
+import org.jabref.model.entry.BibEntry;
+import org.jabref.model.entry.field.StandardField;
+
+import static org.jabref.gui.maintable.OpenShortScienceAction.getShortScienceSearchURL;
+import static org.junit.jupiter.api.Assertions.assertTrue;
+
+class OpenShortScienceActionTest {
+
+    /**
+     * Validates URL conformance to RFC2396. Does not perform complex checks such as opening connections.
+     */
+    private boolean urlIsValid(String url) {
+        try {
+            // This will throw on non-compliance to RFC2396.
+            new URL(url).toURI();
+            return true;
+        } catch (MalformedURLException | URISyntaxException e) {
+            return false;
+        }
+    }
+
+    @Test
+    void getShortScienceSearchURLEncodesSpecialCharacters() {
+        BibEntry entry = new BibEntry();
+        String rfc3986ReservedCharacters = "!*'();:@&=+$,/?#[]";
+        entry.setField(StandardField.TITLE, rfc3986ReservedCharacters);
+        Optional<String> url = getShortScienceSearchURL(entry);
+        assertTrue(url.isPresent() && urlIsValid(url.get()));
+    }
+
+    @Test
+    void getShortScienceSearchURLReturnsEmptyOnMissingTitle() {
+        BibEntry entry = new BibEntry();
+        assertTrue(getShortScienceSearchURL(entry).isEmpty());
+    }
+
+    @Test
+    void getShortScienceSearchURLLinksToSearchResults() {
+        BibEntry entry = new BibEntry();
+        // Take an arbitrary article name
+        String title = "JabRef bibliography management";
+        entry.setField(StandardField.TITLE, title);
+        Optional<String> url = getShortScienceSearchURL(entry);
+        // Expected behaviour is to link to the search results page, /internalsearch
+        assertTrue(url.isPresent() && url.get().equals("https://www.shortscience.org/internalsearch?q=JabRef+bibliography+management"));
+    }
+}
```

</details>

#### Patch/fix
The solution consists of a new class, `OpenShortScienceAction`, and some integration in various methods.
![UML Diagram](uml_shortscience.png)
`git diff 16409e3226d3fcae3dc820518794418286371740 issue/3`
<details>
<summary>Patch</summary>

```patch
diff --git a/src/main/java/org/jabref/gui/actions/StandardActions.java b/src/main/java/org/jabref/gui/actions/StandardActions.java
index c1b7a2dfa..e8ee9ca41 100644
--- a/src/main/java/org/jabref/gui/actions/StandardActions.java
+++ b/src/main/java/org/jabref/gui/actions/StandardActions.java
@@ -33,6 +33,7 @@ public enum StandardActions implements Action {
     SEND_AS_EMAIL(Localization.lang("Send as email"), IconTheme.JabRefIcons.EMAIL),
     OPEN_EXTERNAL_FILE(Localization.lang("Open file"), IconTheme.JabRefIcons.FILE, KeyBinding.OPEN_FILE),
     OPEN_URL(Localization.lang("Open URL or DOI"), IconTheme.JabRefIcons.WWW, KeyBinding.OPEN_URL_OR_DOI),
+    OPEN_SHORTSCIENCE(Localization.lang("Search ShortScience")),
     MERGE_WITH_FETCHED_ENTRY(Localization.lang("Get BibTeX data from %0", "DOI/ISBN/...")),
     ATTACH_FILE(Localization.lang("Attach file"), IconTheme.JabRefIcons.ATTACH_FILE),
     PRIORITY(Localization.lang("Priority"), IconTheme.JabRefIcons.PRIORITY),
diff --git a/src/main/java/org/jabref/gui/maintable/OpenShortScienceAction.java b/src/main/java/org/jabref/gui/maintable/OpenShortScienceAction.java
new file mode 100644
index 000000000..34c21a9ce
--- /dev/null
+++ b/src/main/java/org/jabref/gui/maintable/OpenShortScienceAction.java
@@ -0,0 +1,76 @@
+package org.jabref.gui.maintable;
+
+import java.io.IOException;
+import java.net.URISyntaxException;
+import java.util.List;
+import java.util.Optional;
+
+import javafx.beans.binding.BooleanExpression;
+
+import org.apache.http.client.utils.URIBuilder;
+import org.jabref.gui.DialogService;
+import org.jabref.gui.StateManager;
+import org.jabref.gui.actions.SimpleCommand;
+import org.jabref.gui.desktop.JabRefDesktop;
+import org.jabref.logic.l10n.Localization;
+import org.jabref.model.entry.BibEntry;
+import org.jabref.model.entry.field.StandardField;
+
+import static org.jabref.gui.actions.ActionHelper.isFieldSetForSelectedEntry;
+import static org.jabref.gui.actions.ActionHelper.needsEntriesSelected;
+
+
+public class OpenShortScienceAction extends SimpleCommand {
+    private final DialogService dialogService;
+    private final StateManager stateManager;
+    private static final String BASIC_SEARCH_URL = "https://www.shortscience.org/internalsearch";
+
+    public OpenShortScienceAction(DialogService dialogService, StateManager stateManager) {
+        this.dialogService = dialogService;
+        this.stateManager = stateManager;
+
+        BooleanExpression fieldIsSet = isFieldSetForSelectedEntry(StandardField.TITLE, stateManager);
+        this.executable.bind(needsEntriesSelected(1, stateManager).and(fieldIsSet));
+    }
+
+    @Override
+    public void execute() {
+        stateManager.getActiveDatabase().ifPresent(databaseContext -> {
+            final List<BibEntry> bibEntries = stateManager.getSelectedEntries();
+
+            if (bibEntries.size() != 1) {
+                dialogService.notify(Localization.lang("This operation requires exactly one item to be selected."));
+                return;
+            }
+            getShortScienceSearchURL(bibEntries.get(0)).ifPresent(url -> {
+                try {
+                    JabRefDesktop.openExternalViewer(databaseContext, url, StandardField.URL);
+                } catch (IOException ex) {
+                    dialogService.showErrorDialogAndWait(Localization.lang("Unable to open ShortScience."), ex);
+                }
+            });
+        });
+    }
+
+    /**
+     * Get a URL to the search results of ShortScience for the BibEntry's title
+     * @param entry The entry to search for. Expects TITLE to be set for successful return.
+     * @return The URL if it was successfully created
+     */
+    public static Optional<String> getShortScienceSearchURL(BibEntry entry) {
+        Optional<String> title = entry.getField(StandardField.TITLE);
+        if (!title.isPresent()) {
+            return Optional.empty();
+        }
+        URIBuilder uriBuilder;
+        try {
+            uriBuilder = new URIBuilder(BASIC_SEARCH_URL);
+        } catch (URISyntaxException e) {
+            // This should never be able to happen as it would require the field to be misconfigured.
+            throw new AssertionError("ShortScience URL is invalid.");
+        }
+        // Direct the user to the search results for the title.
+        uriBuilder.addParameter("q", title.get());
+        return Optional.of(uriBuilder.toString());
+    }
+}
diff --git a/src/main/java/org/jabref/gui/maintable/RightClickMenu.java b/src/main/java/org/jabref/gui/maintable/RightClickMenu.java
index 441c1698e..8937fcd83 100644
--- a/src/main/java/org/jabref/gui/maintable/RightClickMenu.java
+++ b/src/main/java/org/jabref/gui/maintable/RightClickMenu.java
@@ -63,6 +63,7 @@ public class RightClickMenu {
         contextMenu.getItems().add(factory.createMenuItem(StandardActions.OPEN_FOLDER, new OpenFolderAction(dialogService, stateManager, preferencesService)));
         contextMenu.getItems().add(factory.createMenuItem(StandardActions.OPEN_EXTERNAL_FILE, new OpenExternalFileAction(dialogService, stateManager, preferencesService)));
         contextMenu.getItems().add(factory.createMenuItem(StandardActions.OPEN_URL, new OpenUrlAction(dialogService, stateManager)));
+        contextMenu.getItems().add(factory.createMenuItem(StandardActions.OPEN_SHORTSCIENCE, new OpenShortScienceAction(dialogService, stateManager)));

         contextMenu.getItems().add(new SeparatorMenuItem());

diff --git a/src/main/resources/l10n/JabRef_en.properties b/src/main/resources/l10n/JabRef_en.properties
index 52d29e224..96af670ff 100644
--- a/src/main/resources/l10n/JabRef_en.properties
+++ b/src/main/resources/l10n/JabRef_en.properties
@@ -2114,3 +2114,6 @@ Optional=Optional
 Required=Required
 Entry\ type\ cannot\ be\ empty.\ Please\ enter\ a\ name.=Entry type cannot be empty. Please enter a name.
 Field\ cannot\ be\ empty.\ Please\ enter\ a\ name.=Field cannot be empty. Please enter a name.
+
+Search\ ShortScience=Search ShortScience
+Unable\ to\ open\ ShortScience.=Unable to open ShortScience.
diff --git a/src/test/java/org/jabref/gui/maintable/OpenShortScienceActionTest.java b/src/test/java/org/jabref/gui/maintable/OpenShortScienceActionTest.java
new file mode 100644
index 000000000..facf9cc95
--- /dev/null
+++ b/src/test/java/org/jabref/gui/maintable/OpenShortScienceActionTest.java
@@ -0,0 +1,56 @@
+package org.jabref.gui.maintable;
+
+import org.junit.jupiter.api.Test;
+
+import java.net.MalformedURLException;
+import java.net.URISyntaxException;
+import java.net.URL;
+import java.util.Optional;
+
+import org.jabref.model.entry.BibEntry;
+import org.jabref.model.entry.field.StandardField;
+
+import static org.jabref.gui.maintable.OpenShortScienceAction.getShortScienceSearchURL;
+import static org.junit.jupiter.api.Assertions.assertTrue;
+
+class OpenShortScienceActionTest {
+
+    /**
+     * Validates URL conformance to RFC2396. Does not perform complex checks such as opening connections.
+     */
+    private boolean urlIsValid(String url) {
+        try {
+            // This will throw on non-compliance to RFC2396.
+            new URL(url).toURI();
+            return true;
+        } catch (MalformedURLException | URISyntaxException e) {
+            return false;
+        }
+    }
+
+    @Test
+    void getShortScienceSearchURLEncodesSpecialCharacters() {
+        BibEntry entry = new BibEntry();
+        String rfc3986ReservedCharacters = "!*'();:@&=+$,/?#[]";
+        entry.setField(StandardField.TITLE, rfc3986ReservedCharacters);
+        Optional<String> url = getShortScienceSearchURL(entry);
+        assertTrue(url.isPresent() && urlIsValid(url.get()));
+    }
+
+    @Test
+    void getShortScienceSearchURLReturnsEmptyOnMissingTitle() {
+        BibEntry entry = new BibEntry();
+        assertTrue(getShortScienceSearchURL(entry).isEmpty());
+    }
+
+    @Test
+    void getShortScienceSearchURLLinksToSearchResults() {
+        BibEntry entry = new BibEntry();
+        // Take an arbitrary article name
+        String title = "JabRef bibliography management";
+        entry.setField(StandardField.TITLE, title);
+        Optional<String> url = getShortScienceSearchURL(entry);
+        // Expected behaviour is to link to the search results page, /internalsearch
+        assertTrue(url.isPresent() && url.get().equals("https://www.shortscience.org/internalsearch?q=JabRef+bibliography+management"));
+    }
+}

```

</details>
The fix can be copied or linked to (git diff).

[PR is open towards JabRef](https://github.com/JabRef/jabref/pull/6018)

Optional (point 4): the patch is clean.

Optional (point 5): considered for acceptance (passes all automated checks).
</details>

### Integrate BibSonomy [#5888](https://github.com/JabRef/jabref/issues/5888)
<details>
<summary>Title: Integrate BibSonomy #5888</summary>

URL: https://github.com/JabRef/jabref/issues/5888

Summary in one or two sentences
* To integrate BibSonomy.org which is a tool to collect bibliographic information. This functionality was implemented via a no longer supported plugin in a previous version of JabRef (since version 2.12, plugin support was removed), which could be ported into the new UI framework used by JabRef, JavaFX.

#### Requirements affected by functionality being refactored
- 5888FR1 *BibSonomy Settings*: The user should be able to customize the BibSonomy features.
  - 5888FR1.1 *Set BibSonomy credentials*: The user should be able to user their own credentials
    - 5888FR1.1.1 *Set username*
    - 5888FR1.1.2 *Set API key*
  - 5888FR1.2 *Set preferences for Tag Cloud*:
    - 5888FR1.2.1 *Tag Cloud size*: The user should be able to set the number of tags shown inside the Tag Cloud.
    - 5888FR1.2.2 *Tag Cloud ordering*: The user should be able to set the ordering of the tags inside the Tag Cloud.
      - 5888FR1.2.2.1 *Frequency*: The user should be able to order tags by frequency of use.
      - 5888FR1.2.2.2 *Alphabetical*: The user should be able to order tags alphabetically.
      - 5888FR1.2.2.3 *Folkrank*: The user should be able to order tags according to their Folkrank.
      - 5888FR1.2.2.4 *Date*: The user should be able to order tags according to their date.
  - 5888FR1.3 *Set preferences Fetching new BibSonomy entries*: The user should be able to customize options for how the fetching of new entries is handled.
    - 5888FR1.3.1 *Fetch size*: The user should be able to set the number of posts to fetch per request.
    - 5888FR1.3.1 *Pagination*: The user should be able to set if they should be warned if more posts are available.
    - 5888FR1.3.2 *Missing tags*: The user should be able to set if they should be warned if posts are missing tags.
    - 5888FR1.3.3 *Updates*: The user should be able to set whether the tags should be updated on startup.
    - 5888FR1.3.4 *Upload*: The user should be able to set whether documents should be uploaded on export.
    - 5888FR1.3.5 *Download*: The user should be able to set whether documents should be downloaded on import.
  - 5888FR1.4 *Set default visibility*: The user should be able to set their default visibility.
    - 5888FR1.4.1 *Private*: Entries are only available to the user
    - 5888FR1.4.2 *Public*: Entries are available to all users
  - 5888FR1.5 *Extra fields*: The user should be able to set which BibTex fields should be visible on the Extra tab of the entry editor


- 5888FR2 *Fetch new entries from BibSonomy*: The user should be able to fetch new bibliographic entries from BibSonomy.
  - 5888FR2.1 *Fetch new entries via Full Text Search*: The user should be able to fetch new bibliographic entries via Full Text Search.
  - 5888FR2.2 *Fetch new entries via Tag Search*: The user should be able to fetch new bibliographic entries via Tag Search.
  - 5888FR2.3 *Fetch new entries via the BibSonomy Tag Cloud*: The user should be able to fetch new bibliographic entries via the Tag Cloud from BibSonomy.
    - 5888FR2.3.1 *Set source of Tag Cloud*: The user should be able to specify the source of the tags, i.e. tags from the user, a group the user is a part of or all users.


- 5888FR3 *Present new entries*: The user should be presented with the found entries in some manner.
  - 5888FR3.1 *Select new entries*: The user should be able to select entries to import.
  - 5888FR3.2 *Deselect new entries*: The user should be able to deselect entries, i.e. discarding them from the list of entries to import, but still leaving the option to select again.
  - 5888FR3.3 *Deselect duplicate entries*: The user should be able to deselect duplicate entries.
  - 5888FR3.4 *Delete new entries*: The user should be able to remove entries from the list of possible entries to import, without leaving the option to select again.
  - 5888FR3.5 *Generate BibTeX key*: The user should be able easily generate a BibTeX key for the new entries.
  - 5888FR3.6 *Import new entries*: The user should be able to import selected entries.
  - 5888FR3.7 *Cancel import*: The user should be able to abort the importing of the new entries.


- 5888FR4 *Export entries to BibSonomy*: The user should be able to export their collection to BibSonomy.


- 5888FR5 *Delete entries from BibSonomy publication collection*: The user should be able to remove entries from their personal collection on BibSonomy.


- 5888FR6 *Synchronize local and remote BibSonomy publication collection*: The user should be able to synchronize their local and remote BibTeX entries.
  - 5888FR6.1 *Solve synchronize conflicts*: The user should be able to solve conflicts between local and remote BibTeX entries.


- 5888FR7 *Download documents*: The user should be able to download their documents BibTeX entries.


- 5888FR8 *Proxy settings*: The user should be able to access BibSonomy features via a proxy.

#### Existing test cases relating to refactored code

##### Frontend
There are no existing test cases relating to refactored code since this is new functionality.

##### Backend
According to the JabRef team, the old plugin should still be able to handle the backend. Looking though the source code for the plugin, it seems that it is currently lacking tests as well.

#### Test results

Since this task will not be completed due to time restrictions, no changes to the source code has been made at this stage, and therefore this section is not applicable.

#### Patch/fix

Since this task will not be completed due to time restrictions, no changes to the source code has been made at this stage, and therefore this section is not applicable.

#### Work plan
The plan for this issue was the following:
1. Identifying the requirements of the BibSonomy features, based on the old plugin.
  * This was completed, and the list of requirements can be found above in a list format, or in a text format [here](https://github.com/stevensdavid/jabref/wiki/GUI_Requirements).
2. Make UI mockups for the new functionality, based on the previously identified requirements.
  * This was completed, and the mockups can be found [here](https://github.com/stevensdavid/jabref/wiki/GUI_Mockup).
3. Present the mockups to the JabRef team, and gather feedback from them.
  * This was completed, and their comments can be found [here](https://github.com/JabRef/jabref/issues/5888#issuecomment-591793881)
4. Continue on the work introduced in [#2157](https://github.com/JabRef/jabref/pull/2157) by cherry-picking the first commit of the pull request.
5. Design project architecture and testing strategy.
  * Try to connect with existing frameworks, for example fetching new entries from BibSonomy should probably be tested in a similar manner to the tests performed on the same functionality for Google Scholar and CiteSeerX.  
6. Implement each of the UI-elements
  * Settings [#11](https://github.com/stevensdavid/jabref/issues/11)
  * Direct Search [#12](https://github.com/stevensdavid/jabref/issues/12)
  * Tag Cloud [#13](https://github.com/stevensdavid/jabref/issues/13)
  * Filtering through new entries [#14](https://github.com/stevensdavid/jabref/issues/14)
  * Export and Delete [#15](https://github.com/stevensdavid/jabref/issues/15)
  * Synchronize and Download[#16](https://github.com/stevensdavid/jabref/issues/16)
  * Synchronize Conflict Resolution [#17](https://github.com/stevensdavid/jabref/issues/17)
    * There is no need for an explicit UI-element for this, since this functionality is already implemented, and just needs to be called.
  * Proxy Settings [#18](https://github.com/stevensdavid/jabref/issues/18)
    * There is no need for an explicit UI-element for this either, as this functionality is already implemented on a application level via Options &rarr; Preferences &rarr; Advanced &rarr; Network for JabRef. However, there might be a need to look over how this global setting can be utilized by BibSonomy features.  
  * Test-credentials [#20](https://github.com/stevensdavid/jabref/issues/20)
7. Write a user documentation for the BibSonomy features [#21](https://github.com/stevensdavid/jabref/issues/21)

The points 1-3 has been completed, while the others are left untouched for the scope of this assignment. It is quite hard to estimate the time needed to complete this assignment, since the work done so far has been code independent. However, since the backend logic in large part seems to be implemented, and a lot of the GUI elements needed could be largely influenced by already existing implementations, the task might not be as big as it may seem. A rough estimate would be around 20-30 hours, documentation for the report included.

</details>

### Keyboard shortcuts for data entry/editing [#6017](https://github.com/JabRef/jabref/issues/6017)
<details>
<summary>Title: Keyboard shortcuts for data entry/editing #6017</summary>

URL: https://github.com/JabRef/jabref/issues/6017

Summary in one or two sentences
* Add Emacs keyboard shortcuts when editing data in the program. This was implemented in previous versions 3.X.X but was removed in the project refactoring.

#### Requirements affected by functionality being refactored

- 6017FR01 *Toggle the use of Emacs key bindings*: The functionality to use the Emacs key bindings should be able to be toggled on and off.

- 6017FR02 *Toggle the use of conflicting Emacs key bindings*: The functionality to use Emacs key bindings that conflict with standard shortcuts, should be able to be toggled on and off.

- 6017FR03 *Ctrl + F (move cursor right one step)*: Pressing the key combination Ctrl + F should move the cursor one step to the right when in a text-field.

- 6017FR04 *Ctrl + B (move cursor left one step)*: Pressing the key combination Ctrl + B should move the cursor one step to the left when in a text-field.

- 6017FR05 *Ctrl + D (delete character at cursor)*: Pressing the key combination Ctrl + D should remove the character to the right of the cursor when in a text-field.

- 6017FR06 *Ctrl + A (move cursor to the beginning of the line)*: Pressing the key combination Ctrl + A should move the cursor to the beginning of the line when in a text-field.

- 6017FR07 *Alt + < (move cursor to the beginning of the document )*: Pressing the key combination Alt + < should move the cursor to the beginning of the text-field.

- 6017FR08 *Alt + Shift + < (move cursor to the end of the document )*: Pressing the key combination Alt + Shift + < should move the cursor to the end of the text-field.

- 6017FR09 *Ctrl + P (move cursor up one line)*: Pressing the key combination Ctrl + P should move the cursor up one line when in a text-field.

- 6017FR10 *Ctrl + N (move cursor down one line)*: Pressing the key combination Ctrl + N should move the cursor down one line when in a text-field.

- 6017FR11 *Alt + L (lowercase word to the right of the cursor)*: Pressing the key combination Alt + L should lowercase the word right to the cursor in a text-field.

- 6017FR12 *Alt + U (uppercase word to the right of the cursor)*: Pressing the key combination Alt + L should uppercase the word right to the cursor in a text-field.

- 6017FR13 *Alt + C (capitalize word to the right of the cursor)*: Pressing the key combination Alt + L should  capitalize the word right to the cursor in a text-field.

- 6017FR14 *Ctrl + K (remove line)*: Pressing the key combination Ctrl + K should remove all the characters to the right of the cursor on a line in a text-field.

- 6017FR15 *Alt + D (remove word to the right of the cursor)*: Pressing the key combination Alt + D should remove the word to the right of the cursor's current position in a text-field. If the cursor is in a word, the characters to the right of the cursor in the aformetioned word should be removed.

- 6017FR16 *Alt + DELETE (remove word to the left of the cursor)*: Pressing the key combination Alt + D should remove the word to the left of the cursor's current position in a text-field. If the cursor is in a word, the characters to the left of the cursor in the aformetioned word should be removed.

#### Existing test cases relating to refactored code

There are no existing test cases relating to refactored code since this is new functionality.

#### Test results

[Before on Windows](https://gist.github.com/stevensdavid/cbe7a6508a440166d5c973e816d52e89)  
[Before on Mac](https://gist.github.com/stevensdavid/380866e8271494da92b8066ec876457d)

<summary>12 new tests have been added</summary>
All new tests pass. They test for behavior edge cases in for the emacs comand. Such as right resulting text string and the position of the caret.

[New tests](https://github.com/stevensdavid/jabref/blob/0f5c9016677353f733b39fa8ad9dc73a538decee/src/test/java/org/jabref/logic/util/strings/EmacsStringManipulatorTest.java)

#### Patch/fix

The fix can be copied or linked to (git diff).

[git diff](https://github.com/stevensdavid/jabref/pull/10/files)

Optional (point 4): the patch is clean.

Optional (point 5): considered for acceptance (passes all automated checks).

#### UML Class Diagram

##### Before implementation:  
![before_implementation](UML_Emacs_before.png)

##### After implementation:  
![after_implementation](UML_Emacs_after.png)

</details>

## Effort spent

### David
For each team member, how much time was spent in

1. plenary discussions/meetings;

2. discussions within parts of the group;

3. reading documentation;

4. configuration and setup;

5. analyzing code/output;

6. writing documentation;

7. writing code;

8. running code?

For setting up tools and libraries (step 4), enumerate all dependencies
you took care of and where you spent your time, if that time exceeds
30 minutes.

### Felix
For each team member, how much time was spent in

1. plenary discussions/meetings;

2. discussions within parts of the group;

3. reading documentation;

4. configuration and setup;

5. analyzing code/output;

6. writing documentation;

7. writing code;

8. running code?

For setting up tools and libraries (step 4), enumerate all dependencies
you took care of and where you spent your time, if that time exceeds
30 minutes.

### Kristoffer
For each team member, how much time was spent in

1. plenary discussions/meetings;

2. discussions within parts of the group;

3. reading documentation;

4. configuration and setup;

5. analyzing code/output;

6. writing documentation;

7. writing code;

8. running code?

For setting up tools and libraries (step 4), enumerate all dependencies
you took care of and where you spent your time, if that time exceeds
30 minutes.

### Meng-Jin
For each team member, how much time was spent in

1. plenary discussions/meetings;

2. discussions within parts of the group;

3. reading documentation;

4. configuration and setup;

5. analyzing code/output;

6. writing documentation;

7. writing code;

8. running code?

For setting up tools and libraries (step 4), enumerate all dependencies
you took care of and where you spent your time, if that time exceeds
30 minutes.

### Tommy
For each team member, how much time was spent in

1. plenary discussions/meetings;

2. discussions within parts of the group;

3. reading documentation;

4. configuration and setup;

5. analyzing code/output;

6. writing documentation;

7. writing code;

8. running code?

For setting up tools and libraries (step 4), enumerate all dependencies
you took care of and where you spent your time, if that time exceeds
30 minutes.

## Overall experience

What are your main take-aways from this project? What did you learn?

I think it was realy fun and a learning experince. Maybe our team was lucky in picking a good projekt where the owner were super friendly. I have learned among other thing that it is easy to underestimate how much work a feature might need. Also how important a good structure and documentation is for jumping in to bigger projects.

Optional (point 6): How would you put your work in context with best software engineering practice?

Optional (point 7): Is there something special you want to mention here?
