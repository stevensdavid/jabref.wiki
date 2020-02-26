Table of Contents
=================

   * [Mockup](#mockup)
      * [Settings](#settings)
      * [Fetching new entries](#fetching-new-entries)
         * [Direct Search](#direct-search)
            * [Full Text and Tag search](#full-text-and-tag-search)
         * [Tag cloud](#tag-cloud)
         * [Filter found entries](#filter-found-entries)
      * [Export to BibSonomy and Deleting entries](#export-to-bibsonomy-and-deleting-entries)
      * [Synchronize and Download documents](#synchronize-and-download-documents)
         * [Synchronize conflict resolution](#synchronize-conflict-resolution)
      * [Proxy Settings](#proxy-settings)
      * [Test-Credentials](#test-credentials)

# Mockup
## Settings
This is the current settings window for JabRef:
![Settings](BibSonomy_new_settings.png)

Since BibSonomy would be implemented as a base package, as opposed to the previous plugin, the most simple solution would be to incorporate the old BibSonomy settings window into the current JabRef settings window. This could be done by adding a new entry to the overview to the left, while still offering the same functionality as the old version:

![Add BibSonomy](BibSonomy_updated_settings.png)

## Fetching new entries
There should be two ways of finding new BibSonomy entries:
  * Direct Search
  * Tag Cloud

### Direct Search
This feature seems closely related to the current *Web search* feature seen below:
![Web Search](BibSonomy_web_search.png)

This could be taken advantage of by adding BibSonomy to the list of available search options:
![Add WS BibSonomy](BibSonomy_ws_add_bibson.png)

#### Full Text and Tag search
There should be functionality for searching for *Full Text* and *Tags*. The old implementation:
![Old Search](BibSonomy_search.png)

A similar solution could be incorporated in one of 2 ways:
1. Adding separate entries to the *Web Search*
  * This solution is perhaps a bit adhoc, and won't scale well with added functionality from BibSonomy (added methods of searching for example)
  * Would look something like this:
    * ![Tag Search](BibSonomy_ws_full_text.png)
    * ![Tag Search](BibSonomy_ws_tags.png)
2. Keeping the BibSonomy search option as presented above, and adding a second dropdown menu where the user can specify which of the methods should be used.
  * This one is probably preferred to the first one.
  * Could be implemented in a similar way to the old plugin:
    * ![Old search](BibSonomy_search.png)

### Tag cloud
This functionality is based on the tag cloud which can be found on the BibSonomy website. It looks like this:
![Web Tags](BibSonomy_web_tag.png)

There really isn't a large need to change much in terms of the cloud presentation from the old plugin, as it mimics the website quite sufficiently:
![Old Tag Cloud](BibSonomy_tag_cloud.png)

 The plugin seems to have implemented the Tag Cloud as a SidePaneComponent, which would still be a valid solution. The possibility to toggle the Tag Cloud could be implemented in the main menu bar:
 ![Toggle Cloud](BibSonomy_toggle_tag_cloud.png)

 One thing that may be worth to consider is to move the option of how the Tag Cloud is ordered from the BibSonomy Settings, to this view instead. The new UI would look similar to this (with the second dropdown being optional):
 ![Tag Cloud Mock](BibSonomy_tag_cloud_mock.png)

### Filter found entries
This part of the UI should also be able to utilize a feature that is currently implemented in the current version of JabRef. When using the *Web Search* functionality, with for example CiteSeerX, this window presents the result of that search:
![Search result](BibSonomy_ws_res.png)

This functionality should be used to broadcast the result of the Direct Search and the Tag Cloud, especially if the proposed implementation of the Direct Search presented above is acted upon. If this where the case, already experienced users would have no problem understanding the added feature, as it would be so similar to the already existing options (Google Scholar, CiteSeerX, etc).

## Export to BibSonomy and Deleting entries
These two are handled simultaneously, since they are so closely related. This functionality could be implemented via right click, i.e. marking entries in the bibliography, and then right clicking to show a menu with options:
![Export/Delete](BibSonomy_export_delete.png)

This makes more sense than having it as an option via the menu bar, which was how it was implemented in the plugin (Plugins &rarr; BibSonomy &rarr; Action):
![Old export/delete](BibSonomy_export.png)

## Synchronize and Download documents
Like the previous entry, these two are quite similar as well, and will be handled at the same time. Since these two actions are global, i.e. acts on all entries, and not only selected entries (as export and delete), we want to distinguish this functionality from those actions. This could be implemented in the main menu bar:
![Sync and Download](BibSonomy_sync_download.png)

### Synchronize conflict resolution
I have not been able to find a component in the current version of JabRef where this functionality could be incorporated as seamlessly as the others. Mimicking the method used by the plugin should suffice though:
![Sync](BibSonomy_sync_conflict.png)

## Proxy Settings
Currently the proxy settings can be configured via Options &rarr; Preferences &rarr; Advanced &rarr; Network for JabRef. This should stay the same, but also apply to all the actions taken concerning BibSonomy.
![Proxy](BibSonomy_proxy.png)

## Test-Credentials
> Proposal is to restrict the number of interactions with the test key and then guide the user to the preferences to set a BibSonomy key.

The solution presented above seems to be reasonable. The user could be shown the following message when trying to use BibSonomy features with test credentials:
![Test Credentials](BibSonomy_credentials.png)

* *Login* would take the user to the BibSonomy settings, where they can supply their login details
* *Sign up* would open the users browser and visit `https://www.bibsonomy.org/register`
* *Cancel* would bring the user back to the state they were previously in
