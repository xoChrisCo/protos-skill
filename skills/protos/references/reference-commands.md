# Menu Commands and Shortcuts

> Every Protos menu command, its keyboard shortcut and its action id.

Applies to Protos 1.0.

This page lists every command in the Protos menu bar with its keyboard shortcut and its action id. The action id is the name a script or the command-line tool uses for the command.

A command that changes stored data never changes Apple Photos by itself; what Photos can take waits in Changes to Write. See [Write Changes to Apple Photos](write-back.md). A few commands live in a toolbar or the Command Palette (⌘K) instead of the menu they are listed under.

The menus, in the order of the menu bar: [Protos](#protos-menu-commands), [File](#file-menu-commands), [Edit](#edit-menu-commands), [View](#view-menu-commands), [Image](#image-menu-commands), [Filter](#filter-menu-commands), [Go](#go-menu-commands), [Query](#query-menu-commands), [Run](#run-menu-commands), [Window](#window-menu-commands), [Help](#help-menu-commands), [Tool](#tool-menu-commands).

## Protos menu commands

These are the commands in the Protos menu of the Protos menu bar.

| Command | What it does | Shortcut | Action id |
|---|---|---|---|
| About Protos | Shows the version of Protos. | – | `app.about` |
| Settings… | Opens Settings, with the app's defaults, limits and keys. | ⌘, | `app.settings` |
| Unlock Protos… | Opens the window where you buy Protos or restore a purchase. | – | `app.unlock` |

## File menu commands

These are the commands in the File menu of the Protos menu bar.

| Command | What it does | Shortcut | Action id |
|---|---|---|---|
| New Album… | Makes a new album; with photos selected, it makes the album from them. | ⌘N | `file.new-album` |
| New Smart Album… | Opens the sheet where you choose the filters of a new Smart Album. | ⌥⌘N | `file.new-smart-album` |
| Edit Smart Album… | Opens the open Smart Album's filters so you can change what it holds. | – | `file.edit-smart-album` |
| New AI Album… | Opens the sheet where you make a trained AI Album from one of your albums. | ⌥⌘N | `file.new-ai-album` |
| New Folder | Makes a new folder for albums in the sidebar, with its name ready to type. | ⇧⌘N | `file.new-folder` |
| Train AI Album from Album | Trains an AI Album at once from the open album, using its photos as examples. | – | `file.train-ai-album` |
| Train AI Album Again | Trains the selected AI Album again, as a new version. | – | `file.retrain-ai-album` |
| New Query | Opens a new, empty query in Data Studio. | ⌘N | `file.new-query` |
| Rename Album | Renames the selected album, Smart Album or folder; renaming one from Apple Photos waits in Changes to Write. | – | `file.rename-album` |
| Duplicate Album | Makes a copy of the selected album or Smart Album; an AI Album is copied as a plain album of its photos. | – | `file.duplicate-album` |
| Duplicate as Album | Copies the photos the selected Smart Album finds now into a new plain album. | – | `file.duplicate-as-album` |
| Rename Apple Photos Folder | Renames the Apple Photos folder you choose by its path; the rename waits in Changes to Write. | – | `file.rename-photos-folder` |
| Move to Folder | Moves the selected album into a folder you choose; moving one from Apple Photos waits in Changes to Write. | – | `file.move-to-folder` |
| Add Album to Apple Photos… | Adds the selected album you made in Protos, with its folders, to Apple Photos at the next write. | – | `file.add-to-photos` |
| New Album in Apple Photos… | Makes an album of the selected photos, or of every photo the page lists, and adds it to Apple Photos at the next write. | – | `file.new-photos-album` |
| Open Protos Database… | Opens a Protos database file, with the library it belongs to. | ⇧⌘O | `file.open-session` |
| Open Sample Library | Opens the sample library that comes with the App Store version of Protos, in its own window. | – | `file.open-sample` |
| Open Apple Photos Library… | Opens another Apple Photos library in place of this one. | – | `file.open-library` |
| Close Database | Closes the open database and its window. | ⇧⌘W | `file.close-session` |
| Show Database in Finder | Shows the open database's file in the Finder. | – | `file.show-session` |
| Close | Closes the front window. | ⌘W | `file.close` |
| Save Query | Saves the query in the Data Studio editor. | ⌘S | `file.save` |
| Save Album… | Saves the open temporary album as a Smart Album. | ⌘S | `file.save-album` |
| Revert Album | Undoes the changes to the open album that wait in Changes to Write, so it matches Apple Photos again. | – | `file.revert-album` |
| Save as New Query… | Saves the query in the editor as a new saved query, under a name you type. | ⇧⌘S | `file.save-as-new` |
| Save Changes | Saves the values you changed in Data Studio's results, all at once. | ⌘S | `file.save-changes` |
| Export Log… | Saves the lines the Console shows as a text file. | ⇧⌘E | `file.save-console-log` |
| Update from Apple Photos | Brings new, removed and edited photos from Apple Photos into Protos. | – | `file.update-from-photos` |
| Prepare Library | Gets the Analytics pages and Data Quality results ready in the background, so they open without waiting. | – | `file.prepare` |
| Prepare Library Again | Prepares every Analytics page and Data Quality result again, even those that are up to date. | – | `file.prepare-again` |
| Write Changes to Apple Photos… | Opens the review of your changes to write, where you write them to Apple Photos. | – | `file.write-to-photos` |
| Changes Written to Apple Photos | Lists the writes made to Apple Photos, newest first, and lets you undo chosen changes. | – | `file.changes-written` |
| Import… | Opens one panel for every import and sends the file you pick to the right place by its type. | ⇧⌘I | `file.import` |
| Import Protos Data… | Imports Protos data, or another Protos database, into the open database after you review what it matched. | – | `file.import-data` |
| Import Location History… | Imports your Google location history, to suggest places for photos that have none. | – | `file.import-location-history` |
| Import Table… | Imports a .csv, .tsv or .txt table into the database, for use in Data Studio. | – | `file.import-table` |
| Import from Clipboard… | Makes a table in the database from table data on the clipboard. | – | `file.new-table-from-clipboard` |
| Show in All Photos | Shows the selected or open photo among all your photos, with the filters cleared except locked ones. | – | `file.show-in-all-photos` |
| Show All Photos in Burst | Opens a page of every frame in the selected photo's burst, including the frames Apple Photos did not pick. | – | `file.show-burst` |
| Show in Apple Photos | Shows the selected photo in Apple Photos. | – | `file.show-in-apple-photos` |
| Show in Album | Lists the albums that hold the selected photo, and opens the one you choose with the photo shown. | – | `file.show-in-album` |
| Share | Shares the selected photos through a service you choose, such as Mail or Messages. | – | `file.share` |
| Export Page Data… | Exports the data behind the Analytics page's cards to a JSON file or a folder of CSV files. | – | `file.export-page` |
| Export Page Cards… | Exports the Analytics page's cards and their queries, not their numbers, to a file. | – | `file.export-page-cards` |
| Export All Analytics Cards… | Exports every Analytics page's cards and their queries to one file. | – | `file.export-all-cards` |
| Create Report… | Opens the sheet where you make a PDF report of Analytics pages. | – | `file.create-report` |
| Export Photos… | Opens the sheet where you choose folders and file names, then exports the selected photos, or those in view, as files. | ⇧⌘E | `file.export-photos` |
| Export Unmodified Originals… | Exports the unmodified originals of the selected photos, or those in view, without edits made in Apple Photos. | ⌥⇧⌘E | `file.export-originals` |
| Update Export… | Opens the sheet that brings a folder you exported with its record up to date; not in the App Store version. | – | `file.update-export` |
| Export Protos Data… | Opens the sheet where you choose which of your Protos data to save to a file. | – | `file.export-data` |
| Export… | Exports data about the selected or shown photos as JSON, CSV or text. | – | `file.export` |
| Phone | Marks the camera of the open Camera page as a phone; Protos keeps the correction, not Apple Photos. | – | `view.set-camera-kind-phone` |
| Mirrorless Camera | Marks the camera of the open Camera page as a mirrorless camera; Protos keeps the correction, not Apple Photos. | – | `view.set-camera-kind-mirrorless` |
| DSLR | Marks the camera of the open Camera page as a DSLR; Protos keeps the correction, not Apple Photos. | – | `view.set-camera-kind-dslr` |
| Compact Camera | Marks the camera of the open Camera page as a compact camera; Protos keeps the correction, not Apple Photos. | – | `view.set-camera-kind-compact` |
| Video Camera | Marks the camera of the open Camera page as a video camera; Protos keeps the correction, not Apple Photos. | – | `view.set-camera-kind-video` |
| Action or 360 Camera | Marks the open Camera page's camera as an action or 360 camera; Protos keeps the correction, not Apple Photos. | – | `view.set-camera-kind-action` |
| Smart Glasses | Marks the camera of the open Camera page as smart glasses; Protos keeps the correction, not Apple Photos. | – | `view.set-camera-kind-glasses` |
| Drone | Marks the camera of the open Camera page as a drone; Protos keeps the correction, not Apple Photos. | – | `view.set-camera-kind-drone` |
| Scanner | Marks the camera of the open Camera page as a scanner; Protos keeps the correction, not Apple Photos. | – | `view.set-camera-kind-scanner` |
| Tablet or Computer | Marks the camera of the open Camera page as a tablet or computer; Protos keeps the correction, not Apple Photos. | – | `view.set-camera-kind-tablet` |
| Use Automatic Kind | Drops the kind you gave a camera, on its Camera page or with its sidebar row chosen, and goes back to the kind its clues give. | – | `view.use-automatic-camera-kind` |
| Open Recent | Lists the databases you opened recently, and opens the one you choose. | – | `file.open-recent` |
| Clear Menu | Empties the list of recently opened databases. | – | `file.clear-recent` |
| Revert To | Puts back the last saved version of the query, or one of up to 10 earlier saved versions. | – | `query.revert-to` |
| Rename… | Renames the selected saved query. | – | `query.rename` |
| Duplicate | Makes a copy of the selected query in My Queries, where you can change it. | – | `query.duplicate` |
| Library Info | Opens a small window about the front library: where it is, its size, and its database. | – | `file.library-info` |

## Edit menu commands

These are the commands in the Edit menu of the Protos menu bar.

| Command | What it does | Shortcut | Action id |
|---|---|---|---|
| Delete Album | Deletes the album or folder selected in the sidebar at once; Undo brings it back. Albums from Apple Photos are deleted in Photos. | – | `edit.delete-album` |
| Deselect All | Deselects every selected photo. | ⇧⌘A | `edit.deselect-all` |
| Select Group | Adds the photos of the current group to the selection, in a grouped grid. | – | `edit.select-group` |
| Select Next Group | Selects the photos of the next group, in a grouped grid. | ⌥↓ | `edit.select-next-group` |
| Select Previous Group | Selects the photos of the previous group, in a grouped grid. | ⌥↑ | `edit.select-previous-group` |
| Select Screenshots | Selects the screenshots in No Location's Assign Location tool. | – | `edit.select-screenshots` |
| Copy Pixel Color | Copies the color of the pixel under the pointer in the open photo. | – | `edit.copy-pixel-colour` |
| Copy Filename | Copies the file names of the selected photos, or of the open photo. | ⌥⇧⌘C | `edit.copy-filename` |
| Copy Photo ID | Copies the Photo ID of the selected photos, or of the open photo, one a line: the id Apple Photos gives each photo, which the command-line tool's ids prints and ascii takes. | – | `edit.copy-photo-id` |
| Copy Metadata as JSON | Copies the metadata of the selected photos as JSON. | – | `edit.copy-metadata` |
| Copy Metadata with Options… | Opens the sheet where you choose which data to copy about the selected photos, and in what format. | – | `edit.copy-metadata-options` |
| Copy with Headers | Copies the selected result cells, or every row shown, with the column names first. | – | `edit.copy-with-headers` |
| CSV | Copies the selected result cells, or every row shown, as CSV. | – | `edit.copy-as-csv` |
| JSON | Copies the selected result cells, or every row shown, as JSON. | – | `edit.copy-as-json` |
| SQL | Copies the selected result cells, or every row shown, as SQL. | – | `edit.copy-as-sql` |
| Set to Empty Text | Sets the selected text cells to empty text, while you edit a table in Data Studio. | – | `edit.set-empty-text` |
| Fill Down | Copies the top selected cell's value into the cells below it, while you edit a table. | ⌘D | `edit.fill-down` |
| Fill Right | Copies the leftmost selected cell's value into the cells to its right, while you edit a table. | ⌘R | `edit.fill-right` |
| Select Row | Selects the whole row of the active cell in Data Studio's results. | – | `edit.select-row` |
| Select Column | Selects the whole column of the active cell in Data Studio's results. | – | `edit.select-column` |
| Find… | Moves to the Library's search field, or opens the find bar in Data Studio's editor. | ⌘F | `edit.find` |
| Advanced Search… | Opens the Filter Builder as a search of the whole library, starting from the words you typed. | ⇧⌘F | `edit.advanced-search` |
| Find Next | Finds the next match in Data Studio's editor. | ⌘G | `edit.find-next` |
| Find Previous | Finds the previous match in Data Studio's editor. | ⇧⌘G | `edit.find-previous` |
| Use Selection for Find | Uses the selected text as the text to find in Data Studio's editor. | ⌘E | `edit.use-selection-for-find` |
| Clear Search History… | Clears every search kept on this Mac and the temporary albums made by Advanced Search, after asking. | – | `edit.clear-search-history` |
| Clear Console | Empties the Console window; the lines stay in the saved log. | – | `edit.clear-console` |
| Copy Text | Copies the text Apple Photos read in the open photo. | – | `image.copy-text` |
| Delete Table… | Deletes the selected table you imported; Undo brings it back. | – | `query.delete-table` |
| Delete… | Deletes the selected saved query. | – | `query.delete` |

## View menu commands

These are the commands in the View menu of the Protos menu bar.

| Command | What it does | Shortcut | Action id |
|---|---|---|---|
| Show Info | Shows or hides Info for the selected photo; in Data Studio it shows or hides the column profile. | ⌘I | `view.info` |
| Show Filter Bar | Shows or hides the Filter Bar under the toolbar. | ⌥⌘P | `view.filter-bar` |
| Hide Answer Bar | Folds the Answer Bar to a strip, or opens it again. | – | `view.step-bar` |
| Show Status Bar | Shows or hides the status bar at the bottom of the window. | – | `view.status-bar` |
| Hide Editor | Hides the SQL editor so the result grid fills Data Studio, or shows it again. | – | `view.editor` |
| Zoom In | Makes the thumbnails larger, or zooms in on the open photo. | ⌘+ | `view.zoom-in` |
| Zoom Out | Makes the thumbnails smaller, or zooms out of the open photo. | ⌘- | `view.zoom-out` |
| Default Size | Returns the thumbnails to the size set in Settings. | ⌘0 | `view.zoom-to-fit` |
| Actual Size | Shows the open photo at one image pixel for each screen pixel. | ⌘0 | `view.actual-size` |
| Pixel Grid | Shows or hides a line around each pixel when the open photo is zoomed to 800 % or more. | ⌘' | `view.pixel-grid` |
| Left | Moves a zoomed-in photo to show more of its left side. | ⇧← | `view.move-left` |
| Right | Moves a zoomed-in photo to show more of its right side. | ⇧→ | `view.move-right` |
| Up | Moves a zoomed-in photo to show more of its top. | ⇧↑ | `view.move-up` |
| Down | Moves a zoomed-in photo to show more of its bottom. | ⇧↓ | `view.move-down` |
| Make Text Bigger | Makes the SQL text in Data Studio's editor and results larger. | ⌥⌘+ | `view.text-bigger` |
| Make Text Smaller | Makes the SQL text in Data Studio's editor and results smaller. | ⌥⌘- | `view.text-smaller` |
| Make Text Normal Size | Returns the SQL text in Data Studio's editor and results to its normal size. | – | `view.text-normal` |
| Compare Photos | Shows the selected photos side by side to compare them. | – | `view.compare-photos` |
| Swap Photos | Swaps the places of the photos you are comparing. | – | `view.swap-photos` |
| Show Photo Below | Hides the top photo of an overlay comparison to show the one below, or shows it again. | – | `view.compare-top-photo` |
| Compare | Shows the compared photos as a grid, a row, a column or an overlay. | – | `view.compare-mode` |
| Compare Details | Shows a table with one column per selected photo and one row per value from Info. | – | `view.compare-details` |
| Remove from Comparison | In Compare Details, takes the photo you choose out of the table; at least two photos stay. | – | `view.remove-from-comparison` |
| Show Measure Histograms | Shows or hides the histogram of every Apple measure in Info at once. | – | `view.measure-histograms` |
| Only Show Differences | In Compare Details, hides or shows again the rows where every photo has the same value. | – | `view.only-show-differences` |
| as Years | Shows the photos as one wide card for each year. | ⌃⌘1 | `view.as-years` |
| as Months | Shows the photos in a section for each month, with its best photos. | ⌃⌘2 | `view.as-months` |
| as Grid | Shows the photos in the plain grid. | ⌃⌘3 | `view.as-grid` |
| as One Photo | Shows one large photo with a strip of its neighbors while a Tool is open. | – | `view.as-one-photo` |
| as One Group | Shows one group of duplicates at a time while the Duplicates tool is open. | – | `view.as-one-group` |
| as Faces | Shows the faces in the photos instead of the photos. | ⌃⌘4 | `view.as-faces` |
| as Map | Shows the photos on a map. | ⌃⌘5 | `view.as-map` |
| Aspect Ratio Grid | Switches the grid between whole photos and square crops. | – | `view.aspect-ratio-grid` |
| Advanced Sort… | Opens the sheet where you sort the photos by several fields in turn. | – | `view.advanced-sort` |
| Manage Saved Sorts… | Opens the sheet where you rename, reorder or delete your saved sorts. | – | `view.manage-saved-sorts` |
| Reset Sort | Puts the view back in the sort set in Settings. | – | `view.reset-sort` |
| Show Full Histogram | Shows the selected score's histogram at full size. | – | `view.full-histogram` |
| Refresh Suggestions | Works out the open fix's suggestions again; on Analytics, refreshes every card. | – | `view.refresh` |
| Pin or Unpin Row | Pins the selected sidebar row at the top of the sidebar, or unpins it. | – | `view.pin-quality` |
| Move Row Up | Moves the selected Library sidebar row one place up among the rows of its section. | – | `view.move-row-up` |
| Move Row Down | Moves the selected Library sidebar row one place down among the rows of its section. | – | `view.move-row-down` |
| Show Face Names | Shows or hides a circle and a name on each face in the open photo. | – | `view.face-names` |
| Show Text Outlines | Shows or hides an outline around each line of text Apple Photos read in the open photo. | – | `view.text-outlines` |
| Show Crop Boxes | Shows or hides the open face's crop boxes on the photo in the viewer. | – | `view.crop-boxes` |
| Show Age Confidence | Shows or hides how sure Estimated Age is, under the age in Info. | – | `view.age-confidence` |
| Show Age Difference | Shows or hides how far Estimated Age is from the real age, under the age in Info. | – | `view.age-difference` |
| Show Thumbnail Statistics | Shows or hides live counts of the thumbnails shown, and whether each came from memory, from disk or was decoded. | – | `view.thumbnail-statistics` |
| Pause Console | Stops new lines scrolling into the Console while it keeps recording, or resumes them. | – | `view.pause-console` |
| Jump to Latest | Scrolls the Console to its newest line and follows new lines again, ending a pause. | ⌘↓ | `view.jump-to-latest` |
| Collapse Group | Collapses the group under the selected heading. | ⌥← | `view.collapse-group` |
| Expand Group | Expands the group under the selected heading. | ⌥→ | `view.expand-group` |
| Collapse All Groups | Collapses every group in the view. | – | `view.collapse-all-groups` |
| Expand All Groups | Expands every group in the view. | – | `view.expand-all-groups` |
| Overlay Alignment | Chooses the size and position of the top photo when you compare two photos as an overlay. | – | `view.overlay-alignment` |
| Map Style | Switches the map between Standard and Satellite. | – | `view.map-style` |
| Sort | Sorts the photos by the field you choose, such as date or a score. | – | `view.sort` |
| Saved Sorts | Applies one of your saved sorts. | – | `view.saved-sort` |
| Delete Saved Sort | Deletes the saved sort you choose from the list. | – | `view.delete-saved-sort` |
| Rank By | Chooses what Best and Worst sort by: a measure, a ranking, or face quality or size. | – | `view.rank-by` |
| Group By | Groups the photos under headings, such as an AI Album's answer or similar faces, in a review, a Data Quality row or an AI Studio row. | – | `view.group-by` |
| Columns | Shows or hides a column of AI Studio's Recipes table; Recipe always shows. | – | `view.recipe-columns` |
| Exclude Colors… | Opens the list of colors to leave out of the cards on the Color page, in the Filter Bar. | – | `view.exclude-colors` |
| Hide Sidebar | Hides or shows the sidebar. | ⌃⌘S | `view.sidebar` |
| Search Sidebar | Puts the cursor in the sidebar's search field, to find a row by name. | ⌥⌘J | `view.search-sidebar` |

## Image menu commands

These are the commands in the Image menu of the Protos menu bar.

| Command | What it does | Shortcut | Action id |
|---|---|---|---|
| Approve Skipped Photos | Turns on or off approving the photos you pass over in a review. | – | `view.approve-skipped` |
| Skipped | Chooses what happens to the photos you pass over: Shown, Hidden or Approved. | – | `view.skipped` |
| Skip Direction | Sets whether skipping covers the photos above your answers or below them. | – | `view.skip-direction` |
| Open Photo | Opens the selected photo in the viewer. | ⌘O | `image.open-photo` |
| Play Video | Plays or pauses the open video. | ⌥Space | `image.play-video` |
| Review AI Album | Starts or ends the review of the open AI Album, where you approve or decline its photos. | ⌃⌘R | `image.review-album` |
| Approve | Approves the selected photos' answer in a review. | – | `image.approve` |
| Decline | Declines the selected photos' answer in a review. | – | `image.decline` |
| Clear Answer | Takes the answer off the selected photos, so they are back in To Review. | ⌫ | `image.clear-answer` |
| Remove from Set | Removes the selected photos from the open album. | ⌫ | `image.remove-from-set` |
| Make Album Cover | Makes the selected photo the open album's cover. | ⇧⌘K | `image.make-album-cover` |
| Suggest Tags… | Opens the Run dialog to have a model suggest tags for the selected photos. | – | `image.suggest-tags` |
| Approve All… | Approves every photo left in the review, or only those shown when you set a confidence filter or close a group, after asking. | – | `image.approve-all` |
| Decline All… | Declines every photo left in the review, or only those shown when you set a confidence filter or close a group, after asking. | – | `image.decline-all` |
| Hide Photo | Hides the selected photos, or shows them again; the change waits in Changes to Write. | ⌘L | `image.hide` |
| Keep | Keeps the selected photos on Clutter, or in a Clutter or Received Photos fix; they leave the problem. | – | `image.keep` |
| Mark for Deletion | Marks the selected photos for deletion in Protos, or unmarks them; Apple Photos keeps them. | ⌘⌫ | `image.mark-for-deletion` |
| Rotate Left | Turns the selected photos a quarter turn to the left; the change waits in Changes to Write. | ⌘R | `image.rotate-left` |
| Rotate Right | Turns the selected photos a quarter turn to the right; the change waits in Changes to Write. | ⌥⌘R | `image.rotate-right` |
| Rotate 180° | Turns the selected photos upside down; the change waits in Changes to Write. | – | `image.rotate-180` |
| Mark Not Rotated | Answers that the selected photos on a Rotated row are the right way up. | – | `image.mark-not-rotated` |
| Revert to Photos' Rotation | Takes back the turns you gave the selected photos, back to their rotation in Apple Photos. | – | `image.revert-rotation` |
| Add to Favorites | Adds the selected photos to Favorites, or removes them; the change waits in Changes to Write. | . | `image.favourite` |
| Ignore Gem | Stops Forgotten Gems proposing the selected photos, or proposes them again. | – | `image.ignore-gem` |
| Edit Title and Caption… | Opens Info on the selected photo's Title, to type a title and a caption. | – | `image.edit-title-caption` |
| Add Keywords… | Opens a sheet to add keywords to the selected photos; the change waits in Changes to Write. | ⌥⌘K | `image.add-keywords` |
| Move to Recently Deleted | Marks the selected photos for deletion and sets them to move to Recently Deleted at the next write. | – | `image.move-to-recently-deleted` |
| Move Marked Photos to Recently Deleted | Sets every photo marked for deletion to move to Recently Deleted in Apple Photos at the next write. | – | `image.move-marked-to-recently-deleted` |
| Discard Changes to Write | Discards the selected photos' changes that wait in Changes to Write. | – | `image.revert-changes` |
| Move to Class | Moves the selected photos to another class, in the review of an AI Album with classes. | – | `image.move-to-class` |
| Add Activities… | Opens a sheet to add activities to the selected photos. | – | `image.add-activities` |
| Remove Activity | Removes the activity you choose from the selected photos. | – | `image.remove-activity` |
| Revert Activities to Guess | Takes back your activity changes on the selected photos, back to the model's guess. | – | `image.revert-activities` |
| Add to Album | Adds the selected photos to the album you choose, or to a new one. | – | `image.add-to-album` |
| Add to Last Album | Adds the selected photos to the album you used last. | ⌃⌘A | `image.add-to-last-album` |
| Remove from Album | Removes the selected photos from the album you choose among those that hold them. | – | `image.remove-from-album` |
| Rating | Gives the selected photos 0 to 5 stars; the rating waits in Changes to Write. | – | `image.rating` |
| Enrich All Photos | Opens the Run dialog to run an enrichment on the selected or shown photos. | – | `image.enrich` |
| Clear Answer | Clears your answer to the photo shown in Review Photos. | ⌫ | `image.review-clear-answer` |
| Add Note | Adds a note to the photo shown in Review Photos. | – | `image.review-add-note` |
| Copy Location | Copies the selected photo's location. | – | `image.copy-location` |
| Paste Location | Gives the selected photos the location you copied; the change waits in Changes to Write. | – | `image.paste-location` |
| Revert to Photos' Location | Takes back the location you gave the selected photos, back to their place in Apple Photos. | – | `image.revert-location` |

## Filter menu commands

These are the commands in the Filter menu of the Protos menu bar.

| Command | What it does | Shortcut | Action id |
|---|---|---|---|
| Filter by Person… | Opens the Filter Builder with a People line, to show the photos of the person you choose. On an Analytics subject page, changes its subject. | ⌃⌘P | `view.choose-person` |
| Remove Subject | Removes the Analytics page's chosen person, camera, lens, place, period, label or search. | – | `view.remove-subject` |
| Compare With… | Adds a subject to compare side by side on the Analytics page, up to four. | – | `view.compare-with-person` |
| Compare With Same Period Last Year | Compares the Analytics page's period with the same period a year earlier. | – | `view.compare-same-period` |
| Make Main | Makes the subject you choose the page's main subject while you compare. | – | `view.swap-people` |
| Stop Comparing | Removes the compared subjects from the Analytics page, keeping the main one. | – | `view.stop-comparing-people` |
| Update Album from Filter | Changes the open album to hold what the Filter Bar shows, as one undo step. | – | `view.update-album` |
| Filter Builder… | Opens the filters in a sheet, as groups or as SQL; in a Smart Album, it edits the album. | ⌥⌘E | `view.edit-filters` |
| Search Filters and Fields… | Opens the Filter Bar's + chooser, to find a sidebar row or a field to filter by. | ⌃⌘E | `view.search-filters` |
| Write Filters from a Description… | Opens the AI Helper that writes filters from a description you type. | ⇧⌘L | `view.ask-filters` |
| Lock Filters | Keeps your filters in place when you click another sidebar row, or lets a row replace them again. | – | `view.lock-filters` |
| Leave Set | Goes from the open album to All Photos and keeps your filters. | – | `view.leave-set` |
| Show as SQL | Opens the filters in use as SQL in Data Studio. | – | `view.show-as-sql` |
| Clear Filters | Removes the filters in the Filter Bar. | – | `view.clear-filters` |
| Show All Photos | Shows all photos again, as when you click All Photos in the sidebar. | – | `view.show-all-photos` |
| AI Album Includes | Sets how many photos the selected trained AI Album includes: Very Likely, Likely or Possible. | – | `file.ai-album-includes` |
| AI Album Learns From | Switches what the selected trained AI Album learns from, Scene Print or Embeddings, and trains a new version. | – | `file.ai-album-learns-from` |
| Search Within | Chooses how near a photo must be to a searched place: inside its area, within a distance, or text only. | – | `view.search-within` |
| Include Synonyms and Narrower Words | Lets a broad search word also find photos labeled with narrower words, or turns that off. | – | `view.search-expand` |
| Search By | Turns each kind of search on or off: Scene Labels, Keywords, Titles and Captions, and Meaning. | – | `view.search-by` |
| Search Confidence | Sets how sure a search by meaning must be for a photo to show. | – | `view.search-confidence` |
| Suggestion Confidence | Sets the range of confidence that Suggested Places shows. | – | `view.place-confidence` |
| Reset Confidence Range | Puts the open fix's confidence range back to its default. | – | `view.face-confidence-reset` |
| Person Appears | Chooses how a person filter counts a person: anywhere in the photo, as the subject or in the background. | – | `view.person-appears` |
| Libraries | Shows both libraries, only your Personal Library or only the Shared Library, when you use an iCloud Shared Library. | – | `view.library-scope` |
| Add Filter | Adds a sidebar row, saved query or album to the filters you already have, as ⌘-click does. | – | `view.add-filter` |
| Remove Filter | Removes one of the filters now in use, chosen from a list. | – | `view.remove-filter` |
| Show in Review | Chooses which photos an AI Album review shows: To Review, Reviewed or All. | – | `view.review-show` |
| Review Result | Chooses which answer's photos an AI Album review lists. | – | `view.review-result` |
| Minimum Confidence | Sets the lowest confidence of the photos an AI Album review shows. | – | `view.minimum-confidence` |
| Show by Confidence | Limits an AI Album review to photos above or below a confidence you set. | – | `view.confidence-side` |

## Go menu commands

These are the commands in the Go menu of the Protos menu bar.

| Command | What it does | Shortcut | Action id |
|---|---|---|---|
| Command Palette… | Opens the Command Palette, where you run any command, or open an album, person or place, by typing its name. | ⌘K | `view.command-palette` |
| Back | Goes back to the place you were before, such as the previous page, row or album. | ⌘[ or ⌘← | `view.back` |
| Forward | Goes forward again to the place you went back from. | ⌘] or ⌘→ | `view.forward` |
| Go Back To | Lists the pages behind you in this window's history; choosing one jumps back to it. | – | `view.go-back-to` |
| Go Forward To | Lists the pages ahead of you in this window's history; choosing one jumps forward to it. | – | `view.go-forward-to` |
| Library | Switches to the Library tab, where you browse, search and filter photos. | ⌘1 | `view.tab.library` |
| Analytics | Switches to the Analytics tab, with charts and counts for the photos your filters show. | ⌘2 | `view.tab.analytics` |
| AI Studio | Switches to AI Studio, where you run recipes and manage models. | ⌘3 | `view.tab.ai-studio` |
| Data Studio | Switches to Data Studio, where you run SQL queries on the library's database. | ⌘4 | `view.tab.data-studio` |
| Previous Person | Shows the previous person, camera, lens or place on its Analytics page. | ⌥⌘← | `view.previous-person` |
| Next Person | Shows the next person, camera, lens or place on its Analytics page. | ⌥⌘→ | `view.next-person` |
| Show in Analytics | Opens Analytics with the open album as its filter, so most cards count only its photos. | – | `view.show-album-in-analytics` |
| Analytics Page | Chooses the Analytics page to show, such as Overview, Time or Places. | – | `view.dashboard` |
| Data Quality | Opens one of the Data Quality Tools, or closes it when it is already open. | – | `view.mode` |
| Curation | Opens one of the Curation Tools, such as Cull or Forgotten Gems, or closes the Tool when you choose it again. | – | `view.curation` |
| Previous Group | Moves to the previous group in Duplicates, Similar Shots or Match Imported Photos. | – | `tool.previous-group` |
| Next Group | Moves to the next group in Duplicates, Similar Shots or Match Imported Photos. | – | `tool.next-group` |
| Previous Photo | Shows the previous photo in the viewer or in Review Photos. | ← | `image.previous-photo` |
| Next Photo | Shows the next photo in the viewer or in Review Photos. | → | `image.next-photo` |

## Query menu commands

These are the commands in the Query menu of the Protos menu bar.

| Command | What it does | Shortcut | Action id |
|---|---|---|---|
| Run | Runs the selected SQL, or the statement under the cursor when nothing is selected. | ⌘↩ | `query.run` |
| Stop | Cancels the query that is running. | ⌘. | `query.stop` |
| Write SQL from a Description… | Has an AI Helper write SQL into the editor from a description; it never runs the query. | ⇧⌘L | `query.ask` |
| Build Query… | Opens the sheet where you build a whole query by clicking instead of typing. | ⌥⌘E | `query.build` |
| Toggle Comment | Comments out the selected lines of SQL, or makes them part of the query again. | ⌘/ | `query.toggle-comment` |
| Show in Library | Opens the photos the query lists in the Library. | – | `query.show-in-library` |
| Add to Analytics… | Opens the sheet where you make an Analytics card from the query's result. | – | `query.add-to-analytics` |
| Add to Library Sidebar | Adds the saved query, when it lists photos, as a row in the Library sidebar. | – | `query.library-sidebar` |
| Show Database | Opens the Database page, with the database's size, its tables and the cleanup tools. | – | `query.database` |
| Show History | Lists every statement you ran, with its error and its timing. | – | `query.history` |
| Show Columns | Shows the selected table's columns in the Schema list. | – | `query.show-columns` |
| Show Rows | Shows the first 100 rows of the selected table. | – | `query.show-rows` |
| Open as Query | Opens the rows on view as a query you can change and run. | – | `query.open-rows-as-query` |
| Edit Results | Lets you change the values of your own tables in the result grid until you turn it off. | – | `query.edit-results` |
| Include Hidden Photos | Reads the photos hidden in Apple Photos or in Protos too, until you quit or they lock again. | – | `query.include-hidden` |
| Reset to Default | Puts back the shipped version of a query you edited. | – | `query.reset-to-default` |
| Keep My Edit | Keeps your edit of a shipped query after an update changed its default. | – | `query.keep-my-edit` |

## Run menu commands

These are the commands in the Run menu of the Protos menu bar.

| Command | What it does | Shortcut | Action id |
|---|---|---|---|
| Show Run Report | Opens the report of the run under review. | – | `image.show-run-report` |
| Show Run Settings | Shows the settings the run under review used. | – | `image.show-run-settings` |
| Show Comparison Report | Opens the report of the comparison open in the Library. | – | `image.show-comparison-report` |
| Run… | Opens the Run dialog for the selected recipe, where you choose the photos, the model and the settings. | – | `run.run` |
| Run Selected Recipe | Runs the selected recipe at once, with the settings the Run dialog would start with. | – | `run.run-now` |
| Open Recipe | Opens the selected recipe's page in AI Studio. | – | `run.open-recipe` |
| Run AI Recipe | Runs a recipe you choose on the selected photos, after its dialog. | – | `run.run-ai-recipe` |
| Show Latest Report | Opens the report of the selected recipe's latest run in AI Studio. | – | `run.show-latest-report` |
| Show AI Album | Opens the recipe's AI Album in the Library. | – | `run.show-ai-album` |
| Show Recipe in AI Studio | Opens the page in AI Studio of the selected AI Album's recipe. | – | `run.show-recipe` |
| Benchmark Models… | Opens the sheet where you choose downloaded models to time on 12 of your photos. | – | `run.benchmark-models` |
| Measure Memory and GPU Speed | Measures your Mac's memory and GPU speed, so time estimates fit your Mac. | – | `run.measure-hardware` |
| Benchmark This Mac… | Opens Settings ▸ Benchmark, where you time the embedding recipes on your Mac; it starts no run. | – | `run.benchmark-mac` |
| Fine-Tune… | Asks you questions about your photos so the problem's model fits your library better. | – | `run.fine-tune` |
| Update Suggestions | Learns from your new answers in the open fix and works out its suggestions again. | – | `run.update-suggestions` |
| Train Camera Look | Trains Camera Look on the cameras you have named, so it can suggest a camera for other photos. | – | `run.train-camera-look` |
| Read Text Direction | Reads which way the text in each photo runs, to find rotated photos. | – | `run.read-text-direction` |
| Check Face Direction | Checks which way the faces in each photo point, to find rotated photos. | – | `run.check-face-direction` |
| Pause Queue | Pauses every task in the queue except exports and Run When Idle runs, or resumes them. | – | `run.pause-all` |
| Pause Task | Pauses the selected task; it keeps its place in the queue. | – | `run.pause-task` |
| Resume Paused Tasks | Resumes every paused task. | – | `run.resume-paused` |
| Stop All Tasks… | Stops every task in the queue, after you confirm. | – | `run.stop-all` |
| Move to Top | Moves the selected task to the top of the queue. | ⌥⇧⌘↑ | `run.move-top` |
| Move Up | Moves the selected task one place up the queue. | ⌥⌘↑ | `run.move-up` |
| Move Down | Moves the selected task one place down the queue. | ⌥⌘↓ | `run.move-down` |
| Move to Bottom | Moves the selected task to the bottom of the queue. | ⌥⇧⌘↓ | `run.move-bottom` |
| Show Runs | Shows both runs of a comparison, or only the left or the right one. | – | `view.run-compare-show` |
| Agreement | Shows only the photos on which the two runs agree to the level you choose. | – | `view.run-compare-agreement` |
| Most Disagreement First | Puts the photos where the two runs disagree most at the top, or returns to the usual order. | – | `view.most-disagreement-first` |
| Swap | Swaps the left and right runs in a comparison. | – | `view.swap-runs` |

## Window menu commands

These are the commands in the Window menu of the Protos menu bar.

| Command | What it does | Shortcut | Action id |
|---|---|---|---|
| Background Tasks | Opens the Background Tasks window, which lists the tasks that are running, waiting or done. | ⌘9 | `window.background-tasks` |
| Console | Opens the Console, which shows what the app is doing and its errors. | ⌥⌘9 | `window.console` |
| Photos Sync | Opens the Photos Sync window, which shows the changes waiting to be written to Apple Photos and the writes already made. | – | `window.photos-sync` |
| Show Running Tasks | Opens Background Tasks with the running tasks selected, or a failed one you have not seen. | – | `window.show-running-tasks` |

## Help menu commands

These are the commands in the Help menu of the Protos menu bar.

| Command | What it does | Shortcut | Action id |
|---|---|---|---|
| Copy Context for AI | Copies what a chat assistant needs to know to write SQL for your library. | – | `query.copy-help-prompt` |
| About This Row | Shows the description of the selected Library sidebar row, or the profile of the selected column in Data Studio. | – | `help.about-row` |
| Protos Help | Opens the Protos help website in your browser. | ⌘? | `help.help` |
| Keyboard Shortcuts | Lists every keyboard shortcut in the app. | – | `help.keyboard-shortcuts` |
| Feature Tour | Shows the feature slides from the first time you opened Protos again. | – | `help.feature-tour` |
| About Protos & Privacy | Opens the window on what Protos reads, stores and sends. | – | `help.privacy` |
| Command-Line Tool | Opens the help page for the protos command-line tool; the App Store version does not have this command. | – | `help.cli` |
| Contact Support… | Opens a new email to support with the versions of Protos and macOS filled in. | – | `help.contact-support` |
| Send Feedback… | Opens a sheet to tell support what happened, with a screenshot and the parts of a diagnostic report you choose, then starts an email to support with them attached. | – | `help.send-feedback` |
| Create Diagnostic Report… | Makes a report on the app and your Mac that you can send with a support request. | – | `help.diagnostic-report` |

## Tool menu commands

These are the commands in the Tool menu of the Protos menu bar.

| Command | What it does | Shortcut | Action id |
|---|---|---|---|
| Hide Rated Photos | Hides or shows the photos that already have a rating, in Assign Ratings. | – | `tool.hide-rated` |
| Hide Tagged Photos | Hides or shows the photos that already have a tag, in Assign Tags. | – | `tool.hide-tagged` |
| Show Suggestions | Shows or hides the suggestion chips on the photos in a tool. | – | `tool.show-suggestions` |
| Show Remaining Photos | Shows the tool's list of photos left to answer. | – | `tool.show-remaining` |
| Show Suggested Photos | Shows the photos with a suggested place, in No Location. | – | `tool.show-suggested` |
| Show Skipped Photos | Shows the photos you skipped in the tool. | – | `tool.show-skipped` |
| Unskip All Photos | Brings every skipped photo back into the tool's list. | – | `tool.restore-all-skipped` |
| Restore Declined Suggestions | Brings back the places you declined in No Location, or the selected declined faces in Suggested Names. | – | `tool.restore-rejected-suggestions` |
| Rename Person… | Renames the person whose page is open, or the person suggested for the selected face. | – | `tool.rename-person` |
| Show All People | Goes back from one person to all people, in Unnamed Faces. | – | `tool.show-all-people` |
| Show Person Page | Opens the page of the person you chose, in Unnamed Faces. | – | `tool.show-person-page` |
| Reset Kept Boxes | Puts the chosen person's pinned face slots back to the default. | – | `tool.reset-slots` |
| Ranking | Chooses which of your rankings Rank in Pairs works on. | – | `tool.ranking` |
| New Place… | Adds a new slot to the tool's answer bar, such as a new place in No Location. | – | `tool.new-slot` |
| New Map | Adds a map slot in No Location. | – | `tool.new-map` |
| Open Box | Shows the photos in the slot you choose. | – | `tool.open-box` |
| Restart Progress | Starts the tool's progress count over; photos you set aside with Maybe come back. | – | `tool.restart-progress` |
| Reset Tool | Resets the tool's filters and Check control, brings back skipped photos and restarts the count. | – | `tool.reset` |
| Tag Group | Chooses which tag group Assign Tags uses. | – | `tool.tag-group` |
| New Tag Group… | Opens the sheet where you make a new tag group. | – | `tool.new-tag-group` |
| Edit Tag Group… | Opens the sheet where you change the current tag group. | – | `tool.edit-tag-group` |
| Delete Tag Group… | Deletes the current tag group, after asking; the default group cannot be deleted. | – | `tool.delete-tag-group` |
| Assign Location | Answers the selected photos with the slot you choose, or Not Applicable. | – | `image.tag` |
| Revert to Photos' Date | Takes back the dates you gave the selected photos, back to their date in Apple Photos. | – | `tool.revert-date` |
| Set Date… | Opens a sheet to give the selected photos an exact date or span. | – | `tool.set-date` |
| Name Face | Names the selected faces as the person you choose, or marks them Stranger or Not a Face. | – | `image.name-faces` |
| Approve Suggestion | Approves the suggestion for the selected photos. | – | `tool.accept-suggestion` |
| Decline Suggestion | Declines the suggestion for the selected photos. | – | `tool.reject-suggestion` |
| Skip Photo | Skips the selected photos and moves on. | – | `tool.skip` |
| Unskip Photo | Brings the selected skipped photos back into the list. | – | `tool.restore-skipped` |
| Make Keeper | Keeps only the selected copy of a Duplicates group: the others are marked to delete. | – | `tool.make-keeper` |
| Approve Group | Keeps the group's keeper and marks the other copies for deletion, except locked ones, ones you said are not duplicates and an edited copy you have not decided on. | – | `tool.approve-group` |
| Not Duplicates | Answers that the photos in the group, or the pair you are comparing, are not copies of each other. | – | `tool.not-duplicates` |
| Keep | Marks the selected copy in a Duplicates group to keep, or clears that. | – | `tool.mark-keep` |
| Delete | Marks the selected copy in a Duplicates group to delete, or clears that. | – | `tool.mark-delete` |
| Not a Duplicate | Marks the selected photo in a Duplicates group as no copy of the others, or clears that. | – | `tool.mark-not-duplicate` |
| Auto Mark | Marks every copy you have not decided in the Duplicates groups shown, by your keeper rules, except groups with an edited copy or a larger still beside a Live Photo. | – | `tool.auto-mark` |
| Clear Marks | Takes every mark in the Duplicates groups shown off again. | – | `tool.clear-marks` |
| Delete Marked | Marks the copies you chose in Duplicates for deletion and keeps the rest; Write Changes moves them to Recently Deleted. | – | `tool.delete-marked` |
| Keep Left | Keeps the left copy of the pair being compared in Duplicates; the right one is marked for deletion when the group is done. | – | `tool.keep-left` |
| Keep Right | Keeps the right copy of the pair being compared in Duplicates; the left one is marked for deletion when the group is done. | – | `tool.keep-right` |
| Overlay Copies | Lays the copies of a group on top of each other, in Groups and in Compare in Pairs, then switches between them. | – | `tool.overlay-copies` |
| Keep Suggested Copy | Keeps the copy Protos suggests in the pair being compared in Duplicates. | – | `tool.keep-suggested-copy` |
| Keep Both | Keeps every copy in a Duplicates group or pair that has an edited copy; the title says Keep All past two. | – | `tool.keep-both` |
| Skip Group | Skips the group, to come back to it later. | – | `tool.skip-group` |
| Keeper Rules… | Opens the sheet where you choose keepers in many Duplicates groups at once, by a list of rules. | – | `tool.apply-rules` |
| Match | Matches the imported photo to the candidate you chose. | – | `tool.match` |
| Copy to All | Gives the imported data to every candidate, when they are all exact copies. | – | `tool.copy-match-to-all` |
| None of These | Answers that none of the candidates is the imported photo. | – | `tool.no-match` |
| Skip | Skips the imported photo, to match it later. | – | `tool.skip-match` |
| Left Is Better | Picks the left photo of the pair in Rank in Pairs. | – | `tool.left-better` |
| Right Is Better | Picks the right photo of the pair in Rank in Pairs. | – | `tool.right-better` |
| Both Equal | Answers that both photos of the pair are equal, in Rank in Pairs. | – | `tool.both-equal` |
| Skip Pair | Skips the pair in Rank in Pairs. | – | `tool.skip-pair` |
