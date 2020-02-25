# GUI Requirements

#### Fetching new entries
It should be possible to find new bibliographical entries to the user's collection. These new entries can be found in 2 ways:
  * Direct Search
  * The Tag Cloud

## Direct Search
It should be possible to search for new entries via:
  * Full text
  * Tags

This is how this functionality was implemented previously(where "Full text" can be excahanged for "Tag" in a dropdown menu):

![Search](BibSonomy_search.png)

## Tag cloud
There should be a list of tags which can be used to find new entries, based on the mode used:
 * User mode
    * Fetch tags based on frequency of use by
      * The specific User
      * All local users
      * A group the user is a part of
 * World mode
    * Fetch public tags

This is how the functionality was implemented before. It was also possible to reload the tag cloud by using the *Refresh* button:

![Tag cloud](BibSonomy_tag_cloud.png)

## Filter found entries
The above mentioned actions(Tag Cloud and Direct Search), finds a collection of new entries to the user. All of these should be presented to the user, where the following information should be presented:
  * Checkbox for selecting/deselecting the entry ("Keep" in the old version)
  * Bibliographical data
    * Author
    * Title
    * Etc

The following actions should be possible to take:
  * Select all entries
  * Deselect all entries
  * Deselect all duplicates
  * Delete entry
  * Generate key option
  * Save all selected entries
  * Stop querying the BibSonomy API
  * Cancel the search
  * Help
    * Extra information about the currently selected page

This is how the old functionality was presented:

![Found entries](BibSonomy_found_entries.png)
