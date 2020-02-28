<h1>Report for assignment 4</h1>

- [Project](#project)
- [Onboarding experience](#onboarding-experience)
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

We also investigated a number of other projects, where the main contestors to Jabref was Zulip and Youtube-dl. Zulip was discarded, since it was not possible to run locally, while Youtube-dl was deemed a bit too unstructured in it's dealings with issues (a lot of them were requests from users).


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

Optional (point 3): trace tests to requirements.
- 6017FR11 is tested through `lowercaseEditsTheNextWord`.
- 6017FR12 is tested through `uppercasePreservesSpace`, `uppercasePreservesNewlines`, `uppercasePreservesTab`, `uppercasePreservesDoubleSpace`, `uppercaseIgnoresTrailingWhitespace` and `uppercasePreservesMixedSpaceNewLineTab`.
- 6017FR13 is tested through `capitalizePreservesNewlines`.
- 6017FR15 is tested through `killWordTrimsTrailingWhitespace`, `killWordRemovesFromPositionUpToNextWord` and `killWordRemovesNextWordIfPositionIsInSpace`.
- 6017FR16 is tested through `backwardsKillWordTrimsPreceedingWhitespace`.

#### Existing test cases relating to refactored code

There are no existing test cases relating to refactored code since this is new functionality.

#### Test results

[Before on Windows](https://gist.github.com/stevensdavid/cbe7a6508a440166d5c973e816d52e89)  
[Before on Mac](https://gist.github.com/stevensdavid/380866e8271494da92b8066ec876457d)

[After on Mac](https://gist.github.com/Zodbigt/819fe44f3fea576fed3429d7a11625a8)

<details>
<summary>12 new tests have been added</summary>
All new tests pass. They test for behavior edge cases in for the emacs comand. Such as right resulting text string and the position of the caret.

[New tests](https://github.com/stevensdavid/jabref/blob/0f5c9016677353f733b39fa8ad9dc73a538decee/src/test/java/org/jabref/logic/util/strings/EmacsStringManipulatorTest.java)

```patch

diff --git a/src/test/java/org/jabref/logic/util/strings/EmacsStringManipulatorTest.java b/src/test/java/org/jabref/logic/util/strings/EmacsStringManipulatorTest.java
new file mode 100644
index 000000000..b668e7674
--- /dev/null
+++ b/src/test/java/org/jabref/logic/util/strings/EmacsStringManipulatorTest.java
@@ -0,0 +1,125 @@
+package org.jabref.logic.util.strings;
+
+import org.jabref.model.util.ResultingEmacsState;
+
+import org.junit.jupiter.api.Test;
+
+import static org.junit.jupiter.api.Assertions.assertEquals;
+
+public class EmacsStringManipulatorTest {
+
+    @Test
+    public void capitalizePreservesNewlines() {
+        int pos = 5; // Position of the caret, between the two ll in the first hellO"
+        String textInput = "hello\n\nhELLO";
+        String whatTextShouldBe = "hello\n\nHello";
+        ResultingEmacsState textOutput = EmacsStringManipulator.capitalize(pos, textInput);
+        assertEquals(whatTextShouldBe, textOutput.text);
+    }
+
+    @Test
+    public void uppercasePreservesSpace() {
+        int pos = 3; // Position of the caret, between the two ll in the first hello
+        String textInput = "hello hello";
+        String whatTextShouldBe = "helLO hello";
+        ResultingEmacsState textOutput = EmacsStringManipulator.uppercase(pos, textInput);
+        assertEquals(whatTextShouldBe, textOutput.text);
+    }
+
+    @Test
+    public void uppercasePreservesNewlines() {
+        int pos = 3; // Position of the caret, between the two ll in the first hello
+        String textInput = "hello\nhello";
+        String whatTextShouldBe = "helLO\nhello";
+        ResultingEmacsState textOutput = EmacsStringManipulator.uppercase(pos, textInput);
+        assertEquals(whatTextShouldBe, textOutput.text);
+    }
+
+    @Test
+    public void uppercasePreservesTab() {
+        int pos = 3; // Position of the caret, between the two ll in the first hello
+        String textInput = "hello\thello";
+        String whatTextShouldBe = "helLO\thello";
+        ResultingEmacsState textOutput = EmacsStringManipulator.uppercase(pos, textInput);
+        assertEquals(whatTextShouldBe, textOutput.text);
+    }
+
+    @Test
+    public void uppercasePreservesDoubleSpace() {
+        int pos = 5; // Position of the caret, at the first space
+        String textInput = "hello  hello";
+        String whatTextShouldBe = "hello  HELLO";
+        ResultingEmacsState textOutput = EmacsStringManipulator.uppercase(pos, textInput);
+        assertEquals(whatTextShouldBe, textOutput.text);
+    }
+
+    @Test
+    public void uppercaseIgnoresTrailingWhitespace() {
+        int pos = 5; // First space
+        String textInput = "hello  ";
+        String whatTextShouldBe = "hello  ";
+        ResultingEmacsState textOutput = EmacsStringManipulator.uppercase(pos, textInput);
+        assertEquals(whatTextShouldBe, textOutput.text);
+        // Expected caret position is right after the last space, which is index 7
+        assertEquals(7, textOutput.caretPos);
+    }
+
+    @Test
+    public void killWordTrimsTrailingWhitespace() {
+        int pos = 5; // First space
+        String textInput = "hello  ";
+        String whatTextShouldBe = "hello";
+        ResultingEmacsState textOutput = EmacsStringManipulator.killWord(pos, textInput);
+        assertEquals(whatTextShouldBe, textOutput.text);
+        assertEquals(pos, textOutput.caretPos);
+    }
+
+    @Test
+    public void backwardsKillWordTrimsPreceedingWhitespace() {
+        int pos = 1; // Second space
+        String textInput = "  hello";
+        // One space should be preserved since we are deleting everything preceding the second space.
+        String whatTextShouldBe = " hello";
+        ResultingEmacsState textOutput = EmacsStringManipulator.backwardKillWord(pos, textInput);
+        assertEquals(whatTextShouldBe, textOutput.text);
+        // The caret should have been moved to the start.
+        assertEquals(0, textOutput.caretPos);
+    }
+
+    @Test
+    public void uppercasePreservesMixedSpaceNewLineTab() {
+        int pos = 5; // Position of the caret, after first hello
+        String textInput = "hello \n\thello";
+        String whatTextShouldBe = "hello \n\tHELLO";
+        ResultingEmacsState textOutput = EmacsStringManipulator.uppercase(pos, textInput);
+        assertEquals(whatTextShouldBe, textOutput.text);
+    }
+
+    @Test
+    public void lowercaseEditsTheNextWord() {
+        int pos = 5; // Position of the caret, right at the space
+        String textInput = "hello HELLO";
+        String whatTextShouldBe = "hello hello";
+        ResultingEmacsState textOutput = EmacsStringManipulator.lowercase(pos, textInput);
+        assertEquals(whatTextShouldBe, textOutput.text);
+    }
+
+    @Test
+    public void killWordRemovesFromPositionUpToNextWord() {
+        int pos = 3; // Position of the caret, between the two "ll in the first hello"
+        String textInput = "hello hello";
+        String whatTextShouldBe = "hel hello";
+        ResultingEmacsState textOutput = EmacsStringManipulator.killWord(pos, textInput);
+        assertEquals(whatTextShouldBe, textOutput.text);
+    }
+
+    @Test
+    public void killWordRemovesNextWordIfPositionIsInSpace() {
+        int pos = 5; // Position of the caret, atfer the first hello"
+        String textInput = "hello person";
+        String whatTextShouldBe = "hello";
+        ResultingEmacsState textOutput = EmacsStringManipulator.killWord(pos, textInput);
+        assertEquals(whatTextShouldBe, textOutput.text);
+    }
+
+}

```

</details>

#### Patch/fix
<details>
<summary>Patch</summary>
[git diff](https://github.com/stevensdavid/jabref/pull/10/files)

```patch

diff --git a/src/main/java/org/jabref/JabRefGUI.java b/src/main/java/org/jabref/JabRefGUI.java
index 3d9b20c3b..62b9df0ac 100644
--- a/src/main/java/org/jabref/JabRefGUI.java
+++ b/src/main/java/org/jabref/JabRefGUI.java
@@ -8,6 +8,7 @@ import java.util.stream.Collectors;

 import javafx.application.Platform;
 import javafx.scene.Scene;
+import javafx.scene.input.KeyEvent;
 import javafx.stage.Screen;
 import javafx.stage.Stage;

@@ -19,6 +20,7 @@ import org.jabref.gui.help.VersionWorker;
 import org.jabref.gui.icon.IconTheme;
 import org.jabref.gui.importer.ParserResultWarningDialog;
 import org.jabref.gui.importer.actions.OpenDatabaseAction;
+import org.jabref.gui.keyboard.EmacsKeyBindings;
 import org.jabref.gui.shared.SharedDatabaseUIManager;
 import org.jabref.logic.autosaveandbackup.BackupManager;
 import org.jabref.logic.importer.OpenDatabase;
@@ -87,6 +89,12 @@ public class JabRefGUI {
         root.getChildren().add(JabRefGUI.mainFrame);

         Scene scene = new Scene(root, 800, 800);
+
+        //Handle Emacs key bindings
+        scene.addEventFilter(KeyEvent.KEY_PRESSED, event -> {
+            EmacsKeyBindings.executeEmac(scene, event);
+        });
+
         Globals.getThemeLoader().installCss(scene, Globals.prefs);
         mainStage.setTitle(JabRefFrame.FRAME_TITLE);
         mainStage.getIcons().addAll(IconTheme.getLogoSetFX());
diff --git a/src/main/java/org/jabref/gui/keyboard/EmacsKeyBindings.java b/src/main/java/org/jabref/gui/keyboard/EmacsKeyBindings.java
new file mode 100755
index 000000000..1e2b24f5d
--- /dev/null
+++ b/src/main/java/org/jabref/gui/keyboard/EmacsKeyBindings.java
@@ -0,0 +1,103 @@
+package org.jabref.gui.keyboard;
+
+import java.util.Optional;
+
+import javafx.scene.Scene;
+import javafx.scene.control.TextInputControl;
+import javafx.scene.input.KeyEvent;
+
+import org.jabref.Globals;
+import org.jabref.logic.util.strings.EmacsStringManipulator;
+import org.jabref.model.util.ResultingEmacsState;
+import org.jabref.preferences.JabRefPreferences;
+
+public class EmacsKeyBindings {
+
+    public static void executeEmac(Scene scene, KeyEvent event) {
+        boolean EmacsFlag = Globals.prefs.getBoolean(JabRefPreferences.EDITOR_EMACS_KEYBINDINGS);
+        if (EmacsFlag && scene.focusOwnerProperty().get() instanceof TextInputControl) {
+            boolean CAFlag = Globals.prefs.getBoolean(JabRefPreferences.EDITOR_EMACS_KEYBINDINGS_REBIND_CA);
+            boolean CFFlag = Globals.prefs.getBoolean(JabRefPreferences.EDITOR_EMACS_KEYBINDINGS_REBIND_CF);
+            boolean CNFlag = Globals.prefs.getBoolean(JabRefPreferences.EDITOR_EMACS_KEYBINDINGS_REBIND_CN);
+            boolean AUFlag = Globals.prefs.getBoolean(JabRefPreferences.EDITOR_EMACS_KEYBINDINGS_REBIND_AU);
+
+            KeyBindingRepository keyBindingRepository = Globals.getKeyPrefs();
+            TextInputControl focusedTextField = (TextInputControl) scene.focusOwnerProperty().get();
+            Optional<KeyBinding> keyBinding = keyBindingRepository.mapToKeyBinding(event);
+            if (keyBinding.isPresent()) {
+                if (keyBinding.get().equals(KeyBinding.EMACS_DELETE)) {
+                    focusedTextField.deletePreviousChar();
+                    event.consume();
+                } else if (keyBinding.get().equals(KeyBinding.EMACS_BACKWARD)) {
+                    focusedTextField.backward();
+                    event.consume();
+                } else if (CFFlag && keyBinding.get().equals(KeyBinding.EMACS_FORWARD)) {
+                    focusedTextField.forward();
+                    event.consume();
+                } else if (CAFlag && keyBinding.get().equals(KeyBinding.EMACS_BEGINNING)) {
+                    focusedTextField.home();
+                    event.consume();
+                } else if (keyBinding.get().equals(KeyBinding.EMACS_END)) {
+                    focusedTextField.end();
+                    event.consume();
+                } else if (keyBinding.get().equals(KeyBinding.EMACS_BEGINNING_DOC)) {
+                    focusedTextField.home();
+                    event.consume();
+                } else if (keyBinding.get().equals(KeyBinding.EMACS_END_DOC)) {
+                    focusedTextField.end();
+                    event.consume();
+                } else if (keyBinding.get().equals(KeyBinding.EMACS_UP)) {
+                    focusedTextField.home();
+                    event.consume();
+                } else if (CNFlag && keyBinding.get().equals(KeyBinding.EMACS_DOWN)) {
+                    focusedTextField.end();
+                    event.consume();
+                } else if (keyBinding.get().equals(KeyBinding.EMACS_CAPITALIZE)) {
+                    int pos = focusedTextField.getCaretPosition();
+                    String text = focusedTextField.getText(0, focusedTextField.getText().length());
+                    ResultingEmacsState res = EmacsStringManipulator.capitalize(pos, text);
+                    focusedTextField.setText(res.text);
+                    focusedTextField.positionCaret(res.caretPos);
+                    event.consume();
+                }
+                else if (keyBinding.get().equals(KeyBinding.EMACS_LOWERCASE)) {
+                    int pos = focusedTextField.getCaretPosition();
+                    String text = focusedTextField.getText(0, focusedTextField.getText().length());
+                    ResultingEmacsState res = EmacsStringManipulator.lowercase(pos, text);
+                    focusedTextField.setText(res.text);
+                    focusedTextField.positionCaret(res.caretPos);
+                    event.consume();
+                }
+                else if (AUFlag && keyBinding.get().equals(KeyBinding.EMACS_UPPERCASE)) {
+                    int pos = focusedTextField.getCaretPosition();
+                    String text = focusedTextField.getText(0, focusedTextField.getText().length());
+                    ResultingEmacsState res = EmacsStringManipulator.uppercase(pos, text);
+                    focusedTextField.setText(res.text);
+                    focusedTextField.positionCaret(res.caretPos);
+                    event.consume();
+                }
+                else if (keyBinding.get().equals(KeyBinding.EMACS_KILLLINE)) {
+                    int pos = focusedTextField.getCaretPosition();
+                    focusedTextField.setText(focusedTextField.getText(0, pos));
+                    focusedTextField.positionCaret(pos);
+                    event.consume();
+                } else if (keyBinding.get().equals(KeyBinding.EMACS_KILLWORD)) {
+                    int pos = focusedTextField.getCaretPosition();
+                    String text = focusedTextField.getText(0, focusedTextField.getText().length());
+                    ResultingEmacsState res = EmacsStringManipulator.killWord(pos, text);
+                    focusedTextField.setText(res.text);
+                    focusedTextField.positionCaret(res.caretPos);
+                    event.consume();
+                }
+                else if (keyBinding.get().equals(KeyBinding.EMACS_BACKWARDKILLWORD)) {
+                    int pos = focusedTextField.getCaretPosition();
+                    String text = focusedTextField.getText(0, focusedTextField.getText().length());
+                    ResultingEmacsState res = EmacsStringManipulator.backwardKillWord(pos, text);
+                    focusedTextField.setText(res.text);
+                    focusedTextField.positionCaret(res.caretPos);
+                    event.consume();
+                }
+            }
+        }
+    }
+}
diff --git a/src/main/java/org/jabref/gui/keyboard/KeyBinding.java b/src/main/java/org/jabref/gui/keyboard/KeyBinding.java
index 7c4f66a19..7985d2296 100644
--- a/src/main/java/org/jabref/gui/keyboard/KeyBinding.java
+++ b/src/main/java/org/jabref/gui/keyboard/KeyBinding.java
@@ -3,6 +3,21 @@ package org.jabref.gui.keyboard;
 import org.jabref.logic.l10n.Localization;

 public enum KeyBinding {
+    EMACS_DELETE("Emacs delete", Localization.lang("Delete text"), "ctrl+D", KeyBindingCategory.EDIT),
+    EMACS_BACKWARD("Emacs move caret left", Localization.lang("Move caret left"), "ctrl+B", KeyBindingCategory.EDIT),
+    EMACS_FORWARD("Emacs move caret right", Localization.lang("Move caret right"), "ctrl+F", KeyBindingCategory.EDIT),
+    EMACS_BEGINNING("Emacs move caret to beginning", Localization.lang("Move caret to beginning"), "ctrl+A", KeyBindingCategory.EDIT),
+    EMACS_END("Emacs move caret to end", Localization.lang("Move caret to end"), "ctrl+E", KeyBindingCategory.EDIT),
+    EMACS_BEGINNING_DOC("Emacs move caret to beginning of the document", Localization.lang("Move the caret to the beginning of the document"), "alt+LESS", KeyBindingCategory.EDIT),
+    EMACS_END_DOC("Emacs move caret to end of the document", Localization.lang("Move the caret to the end of the document"), "alt+shift+LESS", KeyBindingCategory.EDIT),
+    EMACS_UP("Emacs move caret up", Localization.lang("Move the caret up"), "ctrl+P", KeyBindingCategory.EDIT),
+    EMACS_DOWN("Emacs move caret down", Localization.lang("Move the caret down"), "ctrl+N", KeyBindingCategory.EDIT),
+    EMACS_CAPITALIZE("Emacs capitalize next word", Localization.lang("Capitalize the next word"), "alt+C", KeyBindingCategory.EDIT),
+    EMACS_LOWERCASE("Emacs lowercase next word", Localization.lang("Make all characters in the next word lowercase"), "alt+L", KeyBindingCategory.EDIT),
+    EMACS_UPPERCASE("Emacs uppercase next word", Localization.lang("Make all characters in the next word uppercase"), "alt+U", KeyBindingCategory.EDIT),
+    EMACS_KILLLINE("Emacs remove line", Localization.lang("Remove words after the cursor"), "ctrl+K", KeyBindingCategory.EDIT),
+    EMACS_KILLWORD("Emacs remove the next word", Localization.lang("Remove the next word in the line"), "alt+D", KeyBindingCategory.EDIT),
+    EMACS_BACKWARDKILLWORD("Emacs remove the previous word", Localization.lang("Remove the previous word in the line"), "alt+DELETE", KeyBindingCategory.EDIT),

     ABBREVIATE("Abbreviate", Localization.lang("Abbreviate journal names"), "ctrl+alt+A", KeyBindingCategory.TOOLS),
     AUTOGENERATE_BIBTEX_KEYS("Autogenerate BibTeX keys", Localization.lang("Autogenerate BibTeX keys"), "ctrl+G", KeyBindingCategory.QUALITY),
diff --git a/src/main/java/org/jabref/gui/preferences/EntryEditorTab.fxml b/src/main/java/org/jabref/gui/preferences/EntryEditorTab.fxml
index 4458fb6ee..8741483ea 100644
--- a/src/main/java/org/jabref/gui/preferences/EntryEditorTab.fxml
+++ b/src/main/java/org/jabref/gui/preferences/EntryEditorTab.fxml
@@ -27,7 +27,27 @@
     </CheckBox>
     <CheckBox fx:id="enableLatexCitationsTab" text="%Show 'LaTeX Citations' tab"/>
     <CheckBox fx:id="enableValidation" text="%Show validation messages"/>
-
+    <CheckBox fx:id="enableEmacsKeyBindings" text="%Use Emacs key bindings"/>
+    <CheckBox fx:id="enableEmacsRebindCA" text="%Rebind C-a, too" disable="${!enableEmacsKeyBindings.selected}">
+        <padding>
+            <Insets left="20.0"/>
+        </padding>
+    </CheckBox>
+    <CheckBox fx:id="enableEmacsRebindCF" text="%Rebind C-f, too" disable="${!enableEmacsKeyBindings.selected}">
+        <padding>
+            <Insets left="20.0"/>
+        </padding>
+    </CheckBox>
+    <CheckBox fx:id="enableEmacsRebindCN" text="%Rebind C-n, too" disable="${!enableEmacsKeyBindings.selected}">
+        <padding>
+            <Insets left="20.0"/>
+        </padding>
+    </CheckBox>
+    <CheckBox fx:id="enableEmacsRebindAU" text="%Rebind A-u, too" disable="${!enableEmacsKeyBindings.selected}">
+        <padding>
+            <Insets left="20.0"/>
+        </padding>
+    </CheckBox>
     <Label styleClass="sectionHeader" text="%Autocompletion"/>
     <CheckBox fx:id="enableAutoComplete" text="%Use autocompletion"/>
     <VBox spacing="10.0">
diff --git a/src/main/java/org/jabref/gui/preferences/EntryEditorTabView.java b/src/main/java/org/jabref/gui/preferences/EntryEditorTabView.java
index 78b30681f..cf210d8cf 100644
--- a/src/main/java/org/jabref/gui/preferences/EntryEditorTabView.java
+++ b/src/main/java/org/jabref/gui/preferences/EntryEditorTabView.java
@@ -19,6 +19,11 @@ public class EntryEditorTabView extends AbstractPreferenceTabView<EntryEditorTab
     @FXML private CheckBox enableLatexCitationsTab;
     @FXML private CheckBox enableValidation;
     @FXML private CheckBox enableAutoComplete;
+    @FXML private CheckBox enableEmacsKeyBindings;
+    @FXML private CheckBox enableEmacsRebindCA;
+    @FXML private CheckBox enableEmacsRebindCF;
+    @FXML private CheckBox enableEmacsRebindCN;
+    @FXML private CheckBox enableEmacsRebindAU;
     @FXML private TextField autoCompleteFields;
     @FXML private RadioButton autoCompleteFirstLast;
     @FXML private RadioButton autoCompleteLastFirst;
@@ -48,6 +53,11 @@ public class EntryEditorTabView extends AbstractPreferenceTabView<EntryEditorTab
         enableLatexCitationsTab.selectedProperty().bindBidirectional(viewModel.enableLatexCitationsTabProperty());
         enableValidation.selectedProperty().bindBidirectional(viewModel.enableValidationProperty());
         enableAutoComplete.selectedProperty().bindBidirectional(viewModel.enableAutoCompleteProperty());
+        enableEmacsKeyBindings.selectedProperty().bindBidirectional(viewModel.enableEmacsKeyBindingsProperty());
+        enableEmacsRebindCA.selectedProperty().bindBidirectional(viewModel.enableEmacsRebindCAProperty());
+        enableEmacsRebindCF.selectedProperty().bindBidirectional(viewModel.enableEmacsRebindCFProperty());
+        enableEmacsRebindCN.selectedProperty().bindBidirectional(viewModel.enableEmacsRebindCNProperty());
+        enableEmacsRebindAU.selectedProperty().bindBidirectional(viewModel.enableEmacsRebindAUProperty());
         autoCompleteFields.textProperty().bindBidirectional(viewModel.autoCompleteFieldsProperty());
         autoCompleteFirstLast.selectedProperty().bindBidirectional(viewModel.autoCompleteFirstLastProperty());
         autoCompleteLastFirst.selectedProperty().bindBidirectional(viewModel.autoCompleteLastFirstProperty());
diff --git a/src/main/java/org/jabref/gui/preferences/EntryEditorTabViewModel.java b/src/main/java/org/jabref/gui/preferences/EntryEditorTabViewModel.java
index 6eaa08a10..948de1cbb 100644
--- a/src/main/java/org/jabref/gui/preferences/EntryEditorTabViewModel.java
+++ b/src/main/java/org/jabref/gui/preferences/EntryEditorTabViewModel.java
@@ -32,6 +32,11 @@ public class EntryEditorTabViewModel implements PreferenceTabViewModel {
     private final BooleanProperty firstNameModeAbbreviatedProperty = new SimpleBooleanProperty();
     private final BooleanProperty firstNameModeFullProperty = new SimpleBooleanProperty();
     private final BooleanProperty firstNameModeBothProperty = new SimpleBooleanProperty();
+    private final BooleanProperty enableEmacsKeyBindingsProperty = new SimpleBooleanProperty();
+    private final BooleanProperty enableEmacsRebindCAProperty = new SimpleBooleanProperty();
+    private final BooleanProperty enableEmacsRebindCFProperty = new SimpleBooleanProperty();
+    private final BooleanProperty enableEmacsRebindCNProperty = new SimpleBooleanProperty();
+    private final BooleanProperty enableEmacsRebindAUProperty = new SimpleBooleanProperty();

     private AutoCompletePreferences autoCompletePreferences;

@@ -52,6 +57,11 @@ public class EntryEditorTabViewModel implements PreferenceTabViewModel {
         acceptRecommendationsProperty.setValue(preferences.getBoolean(JabRefPreferences.ACCEPT_RECOMMENDATIONS));
         enableLatexCitationsTabProperty.setValue(preferences.getBoolean(JabRefPreferences.SHOW_LATEX_CITATIONS));
         enableValidationProperty.setValue(preferences.getBoolean(JabRefPreferences.VALIDATE_IN_ENTRY_EDITOR));
+        enableEmacsKeyBindingsProperty.setValue(preferences.getBoolean(JabRefPreferences.EDITOR_EMACS_KEYBINDINGS));
+        enableEmacsRebindCAProperty.setValue(preferences.getBoolean(JabRefPreferences.EDITOR_EMACS_KEYBINDINGS_REBIND_CA));
+        enableEmacsRebindCFProperty.setValue(preferences.getBoolean(JabRefPreferences.EDITOR_EMACS_KEYBINDINGS_REBIND_CF));
+        enableEmacsRebindCNProperty.setValue(preferences.getBoolean(JabRefPreferences.EDITOR_EMACS_KEYBINDINGS_REBIND_CN));
+        enableEmacsRebindAUProperty.setValue(preferences.getBoolean(JabRefPreferences.EDITOR_EMACS_KEYBINDINGS_REBIND_AU));
         enableAutoCompleteProperty.setValue(autoCompletePreferences.shouldAutoComplete());
         autoCompleteFieldsProperty.setValue(autoCompletePreferences.getCompleteNamesAsString());

@@ -84,6 +94,11 @@ public class EntryEditorTabViewModel implements PreferenceTabViewModel {
         preferences.putBoolean(JabRefPreferences.ACCEPT_RECOMMENDATIONS, acceptRecommendationsProperty.getValue());
         preferences.putBoolean(JabRefPreferences.SHOW_LATEX_CITATIONS, enableLatexCitationsTabProperty.getValue());
         preferences.putBoolean(JabRefPreferences.VALIDATE_IN_ENTRY_EDITOR, enableValidationProperty.getValue());
+        preferences.putBoolean(JabRefPreferences.EDITOR_EMACS_KEYBINDINGS, enableEmacsKeyBindingsProperty.getValue());
+        preferences.putBoolean(JabRefPreferences.EDITOR_EMACS_KEYBINDINGS_REBIND_CA, enableEmacsRebindCAProperty.getValue());
+        preferences.putBoolean(JabRefPreferences.EDITOR_EMACS_KEYBINDINGS_REBIND_CF, enableEmacsRebindCFProperty.getValue());
+        preferences.putBoolean(JabRefPreferences.EDITOR_EMACS_KEYBINDINGS_REBIND_CN, enableEmacsRebindCNProperty.getValue());
+        preferences.putBoolean(JabRefPreferences.EDITOR_EMACS_KEYBINDINGS_REBIND_AU, enableEmacsRebindAUProperty.getValue());

         autoCompletePreferences.setShouldAutoComplete(enableAutoCompleteProperty.getValue());
         autoCompletePreferences.setCompleteNames(autoCompleteFieldsProperty.getValue());
@@ -148,4 +163,15 @@ public class EntryEditorTabViewModel implements PreferenceTabViewModel {
     public BooleanProperty firstNameModeFullProperty() { return firstNameModeFullProperty; }

     public BooleanProperty firstNameModeBothProperty() { return firstNameModeBothProperty; }
+
+    public BooleanProperty enableEmacsKeyBindingsProperty() { return enableEmacsKeyBindingsProperty; }
+
+    public BooleanProperty enableEmacsRebindCAProperty() { return enableEmacsRebindCAProperty; }
+
+    public BooleanProperty enableEmacsRebindCFProperty() { return enableEmacsRebindCFProperty; }
+
+    public BooleanProperty enableEmacsRebindCNProperty() { return enableEmacsRebindCNProperty; }
+
+    public BooleanProperty enableEmacsRebindAUProperty() { return enableEmacsRebindAUProperty; }
 }
+
diff --git a/src/main/java/org/jabref/logic/util/strings/EmacsStringManipulator.java b/src/main/java/org/jabref/logic/util/strings/EmacsStringManipulator.java
new file mode 100644
index 000000000..4f2c72a97
--- /dev/null
+++ b/src/main/java/org/jabref/logic/util/strings/EmacsStringManipulator.java
@@ -0,0 +1,178 @@
+package org.jabref.logic.util.strings;
+import org.jabref.model.util.ResultingEmacsState;
+
+public class EmacsStringManipulator {
+    private enum LetterCase {
+        UPPER,
+        LOWER,
+        CAPITALIZED
+    }
+
+    private enum Direction {
+        NEXT, PREVIOUS
+    }
+
+    private static ResultingEmacsState setNextWordsCase(String text, int pos, LetterCase targetCase) {
+        StringBuilder res = new StringBuilder();
+
+        boolean firstLetter = true;
+        int i = pos;
+        boolean firstLoop = true;
+        StringBuilder newWordBuilder = new StringBuilder();
+        for (; i < text.length(); i++) {
+            // Swallow whitespace
+            while (firstLoop && i < text.length() && !String.valueOf(text.charAt(i)).matches("\\w")) {
+                newWordBuilder.append(text.charAt(i));
+                i++;
+            }
+            if (i >= text.length()) {
+                break;
+            }
+            if (firstLoop) {
+                firstLoop = false;
+            }
+            char currentChar = text.charAt(i);
+            if (String.valueOf(currentChar).matches("\\w")) {
+                switch (targetCase) {
+                    case UPPER:
+                        newWordBuilder.append(Character.toUpperCase(currentChar));
+                        break;
+                    case LOWER:
+                        newWordBuilder.append(Character.toLowerCase(currentChar));
+                        break;
+                    case CAPITALIZED:
+                        if (firstLetter) {
+                            newWordBuilder.append(Character.toUpperCase(currentChar));
+                            firstLetter = false;
+                        } else {
+                            newWordBuilder.append(Character.toLowerCase(currentChar));
+                        }
+                        break;
+                }
+            } else {
+                // We have reached the word boundary.
+                break;
+            }
+        }
+        res.append(text, 0, pos);
+        res.append(newWordBuilder);
+        res.append(text, i, text.length());
+
+        return new ResultingEmacsState(i, res.toString());
+    }
+
+    /**
+     * Delete all characters in a string from the given position to the next word boundary.
+     *
+     * @param pos The index to start from.
+     * @param text The text to manipulate.
+     * @param dir The direction to search.
+     * @return The resulting text.
+     */
+    public static ResultingEmacsState deleteUntilWordBoundary(int pos, String text, Direction dir) {
+        StringBuilder res = new StringBuilder();
+        int offset;
+        int wordBreak;
+        switch (dir) {
+            case NEXT:
+                res.append(text, 0, pos);
+                offset = 1;
+                wordBreak = text.length();
+                break;
+            case PREVIOUS:
+                res.append(text, pos, text.length());
+                offset = -1;
+                wordBreak = 0;
+                break;
+            default:
+                throw new AssertionError("Missing case in switch deleteUntilWordBoundary");
+        }
+
+        for (int i = pos; i < text.length() && i >= 0; i += offset) {
+            if (i == pos) {
+                // Swallow whitespace until we hit a word character or newline.
+                while (i < text.length()
+                        && i >= 0
+                        && !String.valueOf(text.charAt(i)).matches("\\w|[\\r\\n]")) {
+                    i += offset;
+                }
+            }
+            if (!(i < text.length() && i >= 0) || !String.valueOf(text.charAt(i)).matches("\\w")) {
+                wordBreak = i;
+                break;
+            }
+        }
+        int caretPosition;
+        if (dir == Direction.NEXT) {
+            res.append(text, wordBreak, text.length());
+            // Since we deleted forward, we're in the right place already.
+            caretPosition = pos;
+
+        } else {
+            // Since we deleted backwards, we need to move the caret appropriately.
+            // We need to protect against having stepped beyond the string during the while-loop.
+            if (wordBreak != -1) {
+                res.append(text, 0, wordBreak);
+                caretPosition = wordBreak;
+            } else {
+                caretPosition = 0;
+            }
+        }
+        return new ResultingEmacsState(caretPosition, res.toString());
+    }
+
+    /**
+     * Capitalize the next word on the right side of the cursor.
+     *
+     * @param pos the position of the cursor
+     * @param text String to analyze
+     * @return String the result text
+     */
+    public static ResultingEmacsState capitalize(int pos, String text) {
+        return setNextWordsCase(text, pos, LetterCase.CAPITALIZED);
+    }
+
+    /**
+     * Make all characters in the next word uppercase.
+     *
+     * @param pos the position of the cursor
+     * @param text String to analyze
+     * @return String the result text
+     */
+    public static ResultingEmacsState uppercase(int pos, String text) {
+        return setNextWordsCase(text, pos, LetterCase.UPPER);
+    }
+
+    /**
+     * Make all characters in the next word lowercase.
+     *
+     * @param pos the position of the cursor
+     * @param text String to analyze
+     * @return String the result text
+     */
+    public static ResultingEmacsState lowercase(int pos, String text) {
+        return setNextWordsCase(text, pos, LetterCase.LOWER);
+    }
+
+    /**
+     * Remove the next word on the right side of the cursor.
+     *
+     * @param pos the position of the cursor
+     * @param text String to analyze
+     * @return String the result text
+     */
+    public static ResultingEmacsState killWord(int pos, String text) {
+        return deleteUntilWordBoundary(pos, text, Direction.NEXT);
+    }
+
+    /**
+     * Remove the previous word on the left side of the cursor.
+     *
+     * @param pos the position of the cursor
+     * @param text String to analyze
+     * @return String the result text
+     */
+    public static ResultingEmacsState backwardKillWord(int pos, String text) {
+        return deleteUntilWordBoundary(pos, text, Direction.PREVIOUS);
+    }
+}
diff --git a/src/main/java/org/jabref/model/util/ResultingEmacsState.java b/src/main/java/org/jabref/model/util/ResultingEmacsState.java
new file mode 100644
index 000000000..b65acf6d2
--- /dev/null
+++ b/src/main/java/org/jabref/model/util/ResultingEmacsState.java
@@ -0,0 +1,12 @@
+package org.jabref.model.util;
+
+public class ResultingEmacsState {
+    public final int caretPos;
+    public final String text;
+
+
+    public ResultingEmacsState(int pos, String text) {
+        this.caretPos = pos;
+        this.text = text;
+    }
+}
diff --git a/src/main/java/org/jabref/preferences/JabRefPreferences.java b/src/main/java/org/jabref/preferences/JabRefPreferences.java
index 080376979..a0e413a9b 100644
--- a/src/main/java/org/jabref/preferences/JabRefPreferences.java
+++ b/src/main/java/org/jabref/preferences/JabRefPreferences.java
@@ -200,6 +200,8 @@ public class JabRefPreferences implements PreferencesService {
     public static final String EDITOR_EMACS_KEYBINDINGS = "editorEMACSkeyBindings";
     public static final String EDITOR_EMACS_KEYBINDINGS_REBIND_CA = "editorEMACSkeyBindingsRebindCA";
     public static final String EDITOR_EMACS_KEYBINDINGS_REBIND_CF = "editorEMACSkeyBindingsRebindCF";
+    public static final String EDITOR_EMACS_KEYBINDINGS_REBIND_CN = "editorEMACSkeyBindingsRebindCN";
+    public static final String EDITOR_EMACS_KEYBINDINGS_REBIND_AU = "editorEMACSkeyBindingsRebindAU";
     public static final String GROUPS_DEFAULT_FIELD = "groupsDefaultField";

     public static final String KEYWORD_SEPARATOR = "groupKeywordSeparator";
@@ -567,6 +569,8 @@ public class JabRefPreferences implements PreferencesService {
         defaults.put(EDITOR_EMACS_KEYBINDINGS, Boolean.FALSE);
         defaults.put(EDITOR_EMACS_KEYBINDINGS_REBIND_CA, Boolean.TRUE);
         defaults.put(EDITOR_EMACS_KEYBINDINGS_REBIND_CF, Boolean.TRUE);
+        defaults.put(EDITOR_EMACS_KEYBINDINGS_REBIND_CN, Boolean.TRUE);
+        defaults.put(EDITOR_EMACS_KEYBINDINGS_REBIND_AU, Boolean.TRUE);
         defaults.put(AUTO_COMPLETE, Boolean.FALSE);
         defaults.put(AUTOCOMPLETER_FIRSTNAME_MODE, AutoCompleteFirstNameMode.BOTH.name());
         defaults.put(AUTOCOMPLETER_FIRST_LAST, Boolean.FALSE); // "Autocomplete names in 'Firstname Lastname' format only"
diff --git a/src/main/resources/l10n/JabRef_en.properties b/src/main/resources/l10n/JabRef_en.properties
index 5e1bd848d..70253228a 100644
--- a/src/main/resources/l10n/JabRef_en.properties
+++ b/src/main/resources/l10n/JabRef_en.properties
@@ -673,6 +673,14 @@ Quit\ JabRef=Quit JabRef

 Read\ only=Read only

+Rebind\ C-a,\ too=Rebind C-a, too
+
+Rebind\ C-f,\ too=Rebind C-f, too
+
+Rebind\ C-n,\ too=Rebind C-n, too
+
+Rebind\ A-u,\ too=Rebind A-u, too
+
 Redo=Redo

 Refine\ supergroup\:\ When\ selected,\ view\ entries\ contained\ in\ both\ this\ group\ and\ its\ supergroup=Refine supergroup: When selected, view entries contained in both this group and its supergroup
@@ -903,6 +911,8 @@ Upgrade\ external\ PDF/PS\ links\ to\ use\ the\ '%0'\ field.=Upgrade external PD
 usage=usage
 Use\ autocompletion=Use autocompletion

+Use\ Emacs\ key\ bindings= Use Emacs key bindings
+
 Use\ regular\ expression\ search=Use regular expression search

 Username=Username
@@ -2115,3 +2125,19 @@ Optional=Optional
 Required=Required
 Entry\ type\ cannot\ be\ empty.\ Please\ enter\ a\ name.=Entry type cannot be empty. Please enter a name.
 Field\ cannot\ be\ empty.\ Please\ enter\ a\ name.=Field cannot be empty. Please enter a name.
+
+Delete\ text=Delete text
+Move\ caret\ left=Move caret left
+Move\ caret\ right=Move caret right
+Move\ caret\ to\ beginning=Move caret to beginning
+Move\ caret\ to\ end=Move caret to end
+Move\ the\ caret\ down=Move the caret down
+Move\ the\ caret\ to\ the\ beginning\ of\ the\ document=Move the caret to the beginning of the document
+Move\ the\ caret\ to\ the\ end\ of\ the\ document=Move the caret to the end of the document
+Move\ the\ caret\ up=Move the caret up
+Capitalize\ the\ next\ word=Capitalize the next word
+Make\ all\ characters\ in\ the\ next\ word\ lowercase=Make all characters in the next word lowercase
+Make\ all\ characters\ in\ the\ next\ word\ uppercase=Make all characters in the next word uppercase
+Remove\ all\ the\ words\ in\ the\ line=Remove all the words in the line
+Remove\ the\ next\ word\ in\ the\ line=Remove the next word in the line
+Remove\ the\ previous\ word\ in\ the\ line=Remove the previous word in the line



```

</details>

The fix can be copied or linked to (git diff).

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

Personally I have to say that this assignment was quite fun and valuable as well. Since coding took a backseat in my work, and I instead focused on the more documentation heavy side of the SE process, I do feel that I have learnt a lot about a subject which might be at the forefront of every aspiring developers mind. One of the key lessons I will take away from this is that the time required to actually take ideas that are so clear in your mind, and actually put them to paper (or some other form of deliverable), shouldn't be underestimated.

Optional (point 6): How would you put your work in context with best software engineering practice?

Optional (point 7): Is there something special you want to mention here?
