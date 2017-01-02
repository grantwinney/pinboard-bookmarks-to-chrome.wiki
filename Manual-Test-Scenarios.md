I've put no effort into automating tests for this yet, but here's a slew of manual tests.

```
Given a fresh install of the extension
When the "Options" page is opened
Then the API Token validity icon is a red X
  and the "Help" panel is open
```

```
Given a fresh install of the extension
  and a valid API Token has not yet been entered
When the "Generate Bookmarks" button is pressed
Then I receive a message that starts with "API token is missing."
```

```
Given a fresh install of the extension
When I enter an invalid API Token
  and press the Verify Token button ("refresh" image)
Then the API Token validity icon remains a red X
```

```
Given a fresh install of the extension
When I enter a valid API Token
  and press the Verify Token button ("refresh" image)
Then the API Token validity icon changes to a green checkmark
  and available tags from the account attached to the token is loaded below it
```

```
Given I previously entered a valid API Token
  and pressed the Verify Token button
  and the available tags loaded below
When I enter an invalid API Token
  and press the Verify Token button
Then the API Token validity icon changes back to a red X
  and the list of available tags below it is cleared and removed from the screen
```

```
Given I previously entered a valid API Token
  and pressed the Verify Token button
  and the available tags loaded below
  and the Generate Bookmarks button was not pressed (in the last 5 minutes)
When I enter an invalid API Token
  and press the Verify Token button
  and press the Generate Bookmarks button
Then I get a message indicating the call failed with a 401 (unauthorized) code
```

```
Given I previously entered a valid API Token
  and pressed the Verify Token button
  and the available tags loaded below
  and the Generate Bookmarks button was not pressed (in the last 5 minutes)
When I change my API Token via the Pinboard site
  and press the Generate Bookmarks button
Then I get a message indicating the call failed with a 401 (unauthorized) code
```

```
Given I previously entered a valid API Token
  and pressed the Verify Token button
  and the available tags loaded below
  and the Generate Bookmarks button was pressed (in the last 5 minutes)
When I enter an invalid API Token
  and press the Verify Token button
  and press the Generate Bookmarks button
Then bookmarks are still generated, using cached data
```

```
Given the "API Token" textbox contains no characters
When I press the Verify Token button
Then nothing happens
```

```
Given the "API Token" textbox contains one or more spaces and nothing else
When I press the Verify Token button
Then nothing happens
```

```
When the Verify Token button is pressed
Then the Filter textbox is cleared
```

```
Given that the "automatically create a parent folder" option is not selected
When I click on a tag
Then it shows up in the treeview under the selected folder
```

```
Given that the "automatically create a parent folder" option is selected
When I click on a tag
Then it shows up in the treeview under the selected folder
  and it's inside a folder of its own that shares the same name as the tag
```

```
Given that the "add all bookmarks directly to the bookmarks bar" option is not selected
  and the root folder in the treeview is named "My Bookmarks"
When I press the Generate Bookmarks button
Then I see a new folder named "My Bookmarks" appear in the Bookmarks Bar
  and the new folder contains the generated bookmarks
```

```
Given that the "add all bookmarks directly to the bookmarks bar" option is selected
  and the root folder in the treeview is named "My Bookmarks"
When I press the Generate Bookmarks button
Then I don't see a new folder named "My Bookmarks" appear in the Bookmarks Bar
  and all folders and bookmarks created as a result of nodes directly (a single level) under "My Bookmarks" in the treeview are placed directly in the Bookmarks Bar
```

```
Given that the "prompt for confirmation before deleting folder" option is not selected
  and there is a folder in the treeview with at least one item inside it
When I delete that folder from the treeview
Then I am not prompted to confirm the deletion
```

```
Given that the "prompt for confirmation before deleting folder" option is selected
  and there is a folder in the treeview with at least one item inside it
When I delete that folder from the treeview
Then I am prompted to confirm the deletion before the folder is actually deleted
```

```
Given that the "remove previous folders and bookmarks" option is not selected
  and bookmarks and folders have been previously generated and are present in the Bookmarks Bar
When I press the Generate Bookmarks button
Then previous bookmarks and folders are not deleted
  and bookmarks and folders, potentially of the same name, are placed along side the old ones
```

```
Given that the "remove previous folders and bookmarks" option is selected
  and bookmarks and folders have been previously generated and are present in the Bookmarks Bar
When I press the Generate Bookmarks button
Then previous bookmarks and folders are deleted before generating the new ones
```

```
Given the "Ignore tag delimiters" option is unselected
  and the "Desired AND operator" is set to ";"
  and there are 4 bookmarks with tag "one"
  and there are 3 bookmarks with tag "two"
  and there is only 1 bookmark that has both tags "one" and "two"
When I add a tag and name it "one;two"
  and I press the Generate Bookmarks button
Then I should only have the 1 bookmark that matched both tags
```

```
Given the "Ignore tag delimiters" option is unselected
  and the "Desired OR operator" is set to "|"
  and there are 4 bookmarks with tag "one"
  and there are 3 bookmarks with tag "two"
  and there is only 1 bookmark that has both tags "one" and "two"
When I add a tag and name it "one|two"
  and I press the Generate Bookmarks button
Then I should have all 7 bookmarks that had either of the tags
```

```
Given the "Ignore tag delimiters" option is selected
When I add a tag and rename it to include the AND/OR operators
  and I press the Generate Bookmarks button
Then I should only get bookmarks that literally have the tag with the operator character in it
    (no parsing of the tag should actually be done)
```

```
Given I have tags in the treeview selected and stored
When I press the Delete Tags Only button
  and press OK to confirm my decision
Then selected tags are cleared for the extension
  and the page is reloaded
  and the treeview is empty of all previously selected tags
  and all other settings remain intact
```

```
Given I have data stored (tags, options, API Token, etc)
When I press the Delete All Cache button
  and press OK to confirm my decision
Then all storage is cleared for the extension
  and the page is reloaded
  and the experience is similar to the extension first being installed
  and the "Help" panel is open
```

```
Given I add any number of folders and tags to the treeview
  and I have not pressed the Save Tags or Generate Bookmarks buttons
When I reload the page
Then any folders or tags added since the last time either of those buttons were pressed are not loaded
```

```
Given I add any number of folders and tags to the treeview
  and I press the Save Tags button
When I reload the page
All folders and tags added before Save Tags was pressed are reloaded too
```

```
Given I add any number of folders and tags to the treeview
  and I press the Generate Bookmarks button
When I reload the page
All folders and tags added before Generate Bookmarks was pressed are reloaded too
```