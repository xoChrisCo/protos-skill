# Menu Actions on the Command Line

> Almost every Protos menu item as a command of the protos command-line tool.

Applies to Protos 1.0.

Every menu item of Protos is a command, named by the two parts of its id: `protos view zoom-in`, or the id whole (`protos view.zoom-in`). The first part is not always the menu the item is in (the Image and Filter menus' items start with `view`), and where a command of the tool's own takes those words first (`edit`, `query`, `help`), only the id whole works: the table gives each one's spelling. It does what choosing the menu item does, on the front window's current state: the selection (set it with `select`), the open photo, the tab. It acts only when the item is enabled now; `protos actions --enabled` lists those, with their titles as the menu shows them. An action marked *value* takes one value, one of those `protos choices ID` lists now (a sort, a rating, an album). One whose result is *text* prints the text it copied; one whose result is *photo ids* prints the uuids it selected.

## Protos menu

| command | menu item | value | result | writes |
|---|---|---|---|---|
| `protos app about` | Protos ▸ About Protos |  |  |  |
| `protos app settings` | Protos ▸ Settings… |  |  |  |
| `protos app unlock` | Protos ▸ Unlock Protos… |  |  |  |

## File menu

| command | menu item | value | result | writes |
|---|---|---|---|---|
| `protos file new-album` | File ▸ New Album… |  |  | yes |
| `protos file new-smart-album` | File ▸ New Smart Album… |  |  | yes |
| `protos file edit-smart-album` | File ▸ Edit Smart Album… |  |  | yes |
| `protos file new-ai-album` | File ▸ New AI Album… |  |  | yes |
| `protos file new-folder` | File ▸ New Folder |  |  | yes |
| `protos file train-ai-album` | File ▸ Train AI Album from Album |  | job | yes |
| `protos file retrain-ai-album` | File ▸ Train AI Album Again |  | job | yes |
| `protos file new-query` | File ▸ New Query |  |  | yes |
| `protos file rename-album` | File ▸ Rename Album |  |  | yes |
| `protos file duplicate-album` | File ▸ Duplicate Album |  |  | yes |
| `protos file duplicate-as-album` | File ▸ Duplicate as Album |  |  | yes |
| `protos file rename-photos-folder VALUE` | File ▸ Rename Apple Photos Folder | value |  | yes |
| `protos file move-to-folder VALUE` | File ▸ Move to Folder | value |  | yes |
| `protos file add-to-photos` | File ▸ Add Album to Apple Photos… |  |  | yes |
| `protos file new-photos-album` | File ▸ New Album in Apple Photos… |  |  | yes |
| `protos file open-session` | File ▸ Open Protos Database… |  |  |  |
| `protos file open-sample` | File ▸ Open Sample Library |  |  |  |
| `protos file open-library` | File ▸ Open Apple Photos Library… |  |  |  |
| `protos file close-session` | File ▸ Close Database |  |  |  |
| `protos file show-session` | File ▸ Show Database in Finder |  |  |  |
| `protos file close` | File ▸ Close |  |  |  |
| `protos file save` | File ▸ Save Query |  |  | yes |
| `protos file save-album` | File ▸ Save Album… |  |  | yes |
| `protos file revert-album` | File ▸ Revert Album |  |  | yes |
| `protos file save-as-new` | File ▸ Save as New Query… |  |  | yes |
| `protos file save-changes` | File ▸ Save Changes |  |  | yes |
| `protos file save-console-log` | File ▸ Export Log… |  | file |  |
| `protos file update-from-photos` | File ▸ Update from Apple Photos |  | job | yes |
| `protos file prepare` | File ▸ Prepare Library |  | job | yes |
| `protos file prepare-again` | File ▸ Prepare Library Again |  | job | yes |
| `protos file write-to-photos` | File ▸ Write Changes to Apple Photos… |  |  | yes |
| `protos file changes-written` | File ▸ Changes Written to Apple Photos |  |  |  |
| `protos file import` | File ▸ Import… |  |  | yes |
| `protos file import-data` | File ▸ Import Protos Data… |  |  | yes |
| `protos file import-location-history` | File ▸ Import Location History… |  | job | yes |
| `protos file import-table` | File ▸ Import Table… |  |  | yes |
| `protos file new-table-from-clipboard` | File ▸ Import from Clipboard… |  |  | yes |
| `protos file show-in-all-photos` | File ▸ Show in All Photos |  |  |  |
| `protos file show-burst` | File ▸ Show All Photos in Burst |  |  |  |
| `protos file show-in-apple-photos` | File ▸ Show in Apple Photos |  |  |  |
| `protos file show-in-album VALUE` | File ▸ Show in Album | value |  |  |
| `protos file share VALUE` | File ▸ Share | value |  |  |
| `protos file export-page` | File ▸ Export Page Data… |  | file |  |
| `protos file export-page-cards` | File ▸ Export Page Cards… |  | file |  |
| `protos file export-all-cards` | File ▸ Export All Analytics Cards… |  | file |  |
| `protos file create-report` | File ▸ Create Report… |  |  |  |
| `protos file export-photos` | File ▸ Export Photos… |  |  |  |
| `protos file export-originals` | File ▸ Export Unmodified Originals… |  |  |  |
| `protos file update-export` | File ▸ Update Export… |  |  |  |
| `protos file export-data` | File ▸ Export Protos Data… |  |  |  |
| `protos file export` | File ▸ Export… |  | file |  |
| `protos view set-camera-kind-phone` | File ▸ Phone |  |  | yes |
| `protos view set-camera-kind-mirrorless` | File ▸ Mirrorless Camera |  |  | yes |
| `protos view set-camera-kind-dslr` | File ▸ DSLR |  |  | yes |
| `protos view set-camera-kind-compact` | File ▸ Compact Camera |  |  | yes |
| `protos view set-camera-kind-video` | File ▸ Video Camera |  |  | yes |
| `protos view set-camera-kind-action` | File ▸ Action or 360 Camera |  |  | yes |
| `protos view set-camera-kind-glasses` | File ▸ Smart Glasses |  |  | yes |
| `protos view set-camera-kind-drone` | File ▸ Drone |  |  | yes |
| `protos view set-camera-kind-scanner` | File ▸ Scanner |  |  | yes |
| `protos view set-camera-kind-tablet` | File ▸ Tablet or Computer |  |  | yes |
| `protos view use-automatic-camera-kind` | File ▸ Use Automatic Kind |  |  | yes |
| `protos file open-recent VALUE` | File ▸ Open Recent | value |  |  |
| `protos file clear-recent` | File ▸ Clear Menu |  |  |  |
| `protos query.revert-to VALUE` | File ▸ Revert To | value |  | yes |
| `protos query.rename` | File ▸ Rename… |  |  | yes |
| `protos query.duplicate` | File ▸ Duplicate |  |  | yes |
| `protos file library-info` | File ▸ Library Info |  |  |  |

## Edit menu

| command | menu item | value | result | writes |
|---|---|---|---|---|
| `protos edit.delete-album` | Edit ▸ Delete Album |  |  | yes |
| `protos edit.deselect-all` | Edit ▸ Deselect All |  |  |  |
| `protos edit.select-group` | Edit ▸ Select Group |  |  |  |
| `protos edit.select-next-group` | Edit ▸ Select Next Group |  |  |  |
| `protos edit.select-previous-group` | Edit ▸ Select Previous Group |  |  |  |
| `protos edit.select-screenshots` | Edit ▸ Select Screenshots |  | photo ids |  |
| `protos edit.copy-pixel-colour` | Edit ▸ Copy Pixel Color |  | text |  |
| `protos edit.copy-filename` | Edit ▸ Copy Filename |  | text |  |
| `protos edit.copy-photo-id` | Edit ▸ Copy Photo ID |  | text |  |
| `protos edit.copy-metadata` | Edit ▸ Copy Metadata as JSON |  | text |  |
| `protos edit.copy-metadata-options` | Edit ▸ Copy Metadata with Options… |  |  |  |
| `protos edit.copy-with-headers` | Edit ▸ Copy with Headers |  | text |  |
| `protos edit.copy-as-csv` | Edit ▸ CSV |  | text |  |
| `protos edit.copy-as-json` | Edit ▸ JSON |  | text |  |
| `protos edit.copy-as-sql` | Edit ▸ SQL |  | text |  |
| `protos edit.set-empty-text` | Edit ▸ Set to Empty Text |  |  | yes |
| `protos edit.fill-down` | Edit ▸ Fill Down |  |  | yes |
| `protos edit.fill-right` | Edit ▸ Fill Right |  |  | yes |
| `protos edit.select-row` | Edit ▸ Select Row |  |  |  |
| `protos edit.select-column` | Edit ▸ Select Column |  |  |  |
| `protos edit.find` | Edit ▸ Find… |  |  |  |
| `protos edit.advanced-search` | Edit ▸ Advanced Search… |  |  |  |
| `protos edit.find-next` | Edit ▸ Find Next |  |  |  |
| `protos edit.find-previous` | Edit ▸ Find Previous |  |  |  |
| `protos edit.use-selection-for-find` | Edit ▸ Use Selection for Find |  |  |  |
| `protos edit.clear-search-history` | Edit ▸ Clear Search History… |  |  | yes |
| `protos edit.clear-console` | Edit ▸ Clear Console |  |  |  |
| `protos image copy-text` | Edit ▸ Copy Text |  | text |  |
| `protos query.delete-table` | Edit ▸ Delete Table… |  |  | yes |
| `protos query.delete` | Edit ▸ Delete… |  |  | yes |

## View menu

| command | menu item | value | result | writes |
|---|---|---|---|---|
| `protos view info` | View ▸ Show Info |  |  |  |
| `protos view filter-bar` | View ▸ Show Filter Bar |  |  |  |
| `protos view step-bar` | View ▸ Hide Answer Bar |  |  |  |
| `protos view status-bar` | View ▸ Show Status Bar |  |  |  |
| `protos view editor` | View ▸ Hide Editor |  |  |  |
| `protos view zoom-in` | View ▸ Zoom In |  |  |  |
| `protos view zoom-out` | View ▸ Zoom Out |  |  |  |
| `protos view zoom-to-fit` | View ▸ Default Size |  |  |  |
| `protos view actual-size` | View ▸ Actual Size |  |  |  |
| `protos view pixel-grid` | View ▸ Pixel Grid |  |  |  |
| `protos view move-left` | View ▸ Left |  |  |  |
| `protos view move-right` | View ▸ Right |  |  |  |
| `protos view move-up` | View ▸ Up |  |  |  |
| `protos view move-down` | View ▸ Down |  |  |  |
| `protos view text-bigger` | View ▸ Make Text Bigger |  |  |  |
| `protos view text-smaller` | View ▸ Make Text Smaller |  |  |  |
| `protos view text-normal` | View ▸ Make Text Normal Size |  |  |  |
| `protos view compare-photos` | View ▸ Compare Photos |  |  |  |
| `protos view swap-photos` | View ▸ Swap Photos |  |  |  |
| `protos view compare-top-photo` | View ▸ Show Photo Below |  |  |  |
| `protos view compare-mode VALUE` | View ▸ Compare | value |  |  |
| `protos view compare-details` | View ▸ Compare Details |  |  |  |
| `protos view remove-from-comparison VALUE` | View ▸ Remove from Comparison | value |  |  |
| `protos view measure-histograms` | View ▸ Show Measure Histograms |  |  |  |
| `protos view only-show-differences` | View ▸ Only Show Differences |  |  |  |
| `protos view as-years` | View ▸ as Years |  |  |  |
| `protos view as-months` | View ▸ as Months |  |  |  |
| `protos view as-grid` | View ▸ as Grid |  |  |  |
| `protos view as-one-photo` | View ▸ as One Photo |  |  |  |
| `protos view as-one-group` | View ▸ as One Group |  |  |  |
| `protos view as-faces` | View ▸ as Faces |  |  |  |
| `protos view as-map` | View ▸ as Map |  |  |  |
| `protos view aspect-ratio-grid` | View ▸ Aspect Ratio Grid |  |  |  |
| `protos view advanced-sort` | View ▸ Advanced Sort… |  |  |  |
| `protos view manage-saved-sorts` | View ▸ Manage Saved Sorts… |  |  |  |
| `protos view reset-sort` | View ▸ Reset Sort |  |  |  |
| `protos view full-histogram` | View ▸ Show Full Histogram |  |  |  |
| `protos view refresh` | View ▸ Refresh Suggestions |  |  | yes |
| `protos view pin-quality` | View ▸ Pin or Unpin Row |  |  | yes |
| `protos view move-row-up` | View ▸ Move Row Up |  |  | yes |
| `protos view move-row-down` | View ▸ Move Row Down |  |  | yes |
| `protos view face-names` | View ▸ Show Face Names |  |  |  |
| `protos view text-outlines` | View ▸ Show Text Outlines |  |  |  |
| `protos view crop-boxes` | View ▸ Show Crop Boxes |  |  |  |
| `protos view age-confidence` | View ▸ Show Age Confidence |  |  |  |
| `protos view age-difference` | View ▸ Show Age Difference |  |  |  |
| `protos view thumbnail-statistics` | View ▸ Show Thumbnail Statistics |  |  |  |
| `protos view pause-console` | View ▸ Pause Console |  |  |  |
| `protos view jump-to-latest` | View ▸ Jump to Latest |  |  |  |
| `protos view collapse-group` | View ▸ Collapse Group |  |  |  |
| `protos view expand-group` | View ▸ Expand Group |  |  |  |
| `protos view collapse-all-groups` | View ▸ Collapse All Groups |  |  |  |
| `protos view expand-all-groups` | View ▸ Expand All Groups |  |  |  |
| `protos view overlay-alignment VALUE` | View ▸ Overlay Alignment | value |  |  |
| `protos view map-style VALUE` | View ▸ Map Style | value |  |  |
| `protos view sort VALUE` | View ▸ Sort | value |  |  |
| `protos view saved-sort VALUE` | View ▸ Saved Sorts | value |  |  |
| `protos view delete-saved-sort VALUE` | View ▸ Delete Saved Sort | value |  |  |
| `protos view rank-by VALUE` | View ▸ Rank By | value |  |  |
| `protos view group-by VALUE` | View ▸ Group By | value |  |  |
| `protos view recipe-columns VALUE` | View ▸ Columns | value |  |  |
| `protos view exclude-colors` | View ▸ Exclude Colors… |  |  |  |
| `protos view sidebar` | View ▸ Hide Sidebar |  |  |  |
| `protos view search-sidebar` | View ▸ Search Sidebar |  |  |  |

## Image menu

| command | menu item | value | result | writes |
|---|---|---|---|---|
| `protos view approve-skipped` | Image ▸ Approve Skipped Photos |  |  |  |
| `protos view skipped VALUE` | Image ▸ Skipped | value |  |  |
| `protos view skip-direction VALUE` | Image ▸ Skip Direction | value |  |  |
| `protos image open-photo` | Image ▸ Open Photo |  |  |  |
| `protos image play-video` | Image ▸ Play Video |  |  |  |
| `protos image review-album` | Image ▸ Review AI Album |  |  |  |
| `protos image approve` | Image ▸ Approve |  |  | yes |
| `protos image decline` | Image ▸ Decline |  |  | yes |
| `protos image clear-answer` | Image ▸ Clear Answer |  |  | yes |
| `protos image remove-from-set` | Image ▸ Remove from Set |  |  | yes |
| `protos image make-album-cover` | Image ▸ Make Album Cover |  |  | yes |
| `protos image suggest-tags` | Image ▸ Suggest Tags… |  | job | yes |
| `protos image approve-all` | Image ▸ Approve All… |  |  | yes |
| `protos image decline-all` | Image ▸ Decline All… |  |  | yes |
| `protos image hide` | Image ▸ Hide Photo |  |  | yes |
| `protos image keep` | Image ▸ Keep |  |  | yes |
| `protos image mark-for-deletion` | Image ▸ Mark for Deletion |  |  | yes |
| `protos image rotate-left` | Image ▸ Rotate Left |  |  | yes |
| `protos image rotate-right` | Image ▸ Rotate Right |  |  | yes |
| `protos image rotate-180` | Image ▸ Rotate 180° |  |  | yes |
| `protos image mark-not-rotated` | Image ▸ Mark Not Rotated |  |  | yes |
| `protos image revert-rotation` | Image ▸ Revert to Photos' Rotation |  |  | yes |
| `protos image favourite` | Image ▸ Add to Favorites |  |  | yes |
| `protos image ignore-gem` | Image ▸ Ignore Gem |  |  | yes |
| `protos image edit-title-caption` | Image ▸ Edit Title and Caption… |  |  | yes |
| `protos image add-keywords` | Image ▸ Add Keywords… |  |  | yes |
| `protos image move-to-recently-deleted` | Image ▸ Move to Recently Deleted |  |  | yes |
| `protos image move-marked-to-recently-deleted` | Image ▸ Move Marked Photos to Recently Deleted |  |  | yes |
| `protos image revert-changes` | Image ▸ Discard Changes to Write |  |  | yes |
| `protos image move-to-class VALUE` | Image ▸ Move to Class | value |  | yes |
| `protos image add-activities` | Image ▸ Add Activities… |  |  | yes |
| `protos image remove-activity VALUE` | Image ▸ Remove Activity | value |  | yes |
| `protos image revert-activities` | Image ▸ Revert Activities to Guess |  |  | yes |
| `protos image add-to-album VALUE` | Image ▸ Add to Album | value |  | yes |
| `protos image add-to-last-album` | Image ▸ Add to Last Album |  |  | yes |
| `protos image remove-from-album VALUE` | Image ▸ Remove from Album | value |  | yes |
| `protos image rating VALUE` | Image ▸ Rating | value |  | yes |
| `protos image enrich VALUE` | Image ▸ Enrich All Photos | value | job | yes |
| `protos image review-clear-answer` | Image ▸ Clear Answer |  |  | yes |
| `protos image review-add-note` | Image ▸ Add Note |  |  |  |
| `protos image copy-location` | Image ▸ Copy Location |  |  |  |
| `protos image paste-location` | Image ▸ Paste Location |  |  | yes |
| `protos image revert-location` | Image ▸ Revert to Photos' Location |  |  | yes |

## Filter menu

| command | menu item | value | result | writes |
|---|---|---|---|---|
| `protos view choose-person` | Filter ▸ Filter by Person… |  |  |  |
| `protos view remove-subject` | Filter ▸ Remove Subject |  |  |  |
| `protos view compare-with-person` | Filter ▸ Compare With… |  |  |  |
| `protos view compare-same-period` | Filter ▸ Compare With Same Period Last Year |  |  |  |
| `protos view swap-people VALUE` | Filter ▸ Make Main | value |  |  |
| `protos view stop-comparing-people` | Filter ▸ Stop Comparing |  |  |  |
| `protos view update-album` | Filter ▸ Update Album from Filter |  |  | yes |
| `protos view edit-filters` | Filter ▸ Filter Builder… |  |  |  |
| `protos view search-filters` | Filter ▸ Search Filters and Fields… |  |  |  |
| `protos view ask-filters` | Filter ▸ Write Filters from a Description… |  |  |  |
| `protos view lock-filters` | Filter ▸ Lock Filters |  |  |  |
| `protos view leave-set` | Filter ▸ Leave Set |  |  |  |
| `protos view show-as-sql` | Filter ▸ Show as SQL |  |  |  |
| `protos view clear-filters` | Filter ▸ Clear Filters |  |  |  |
| `protos view show-all-photos` | Filter ▸ Show All Photos |  |  |  |
| `protos file ai-album-includes VALUE` | Filter ▸ AI Album Includes | value |  | yes |
| `protos file ai-album-learns-from VALUE` | Filter ▸ AI Album Learns From | value |  | yes |
| `protos view search-within VALUE` | Filter ▸ Search Within | value |  |  |
| `protos view search-expand` | Filter ▸ Include Synonyms and Narrower Words |  |  |  |
| `protos view search-by VALUE` | Filter ▸ Search By | value |  |  |
| `protos view search-confidence VALUE` | Filter ▸ Search Confidence | value |  |  |
| `protos view place-confidence VALUE` | Filter ▸ Suggestion Confidence | value |  |  |
| `protos view face-confidence-reset` | Filter ▸ Reset Confidence Range |  |  |  |
| `protos view person-appears VALUE` | Filter ▸ Person Appears | value |  |  |
| `protos view library-scope VALUE` | Filter ▸ Libraries | value |  |  |
| `protos view add-filter VALUE` | Filter ▸ Add Filter | value |  |  |
| `protos view remove-filter VALUE` | Filter ▸ Remove Filter | value |  |  |
| `protos view review-show VALUE` | Filter ▸ Show in Review | value |  |  |
| `protos view review-result VALUE` | Filter ▸ Review Result | value |  |  |
| `protos view minimum-confidence VALUE` | Filter ▸ Minimum Confidence | value |  |  |
| `protos view confidence-side VALUE` | Filter ▸ Show by Confidence | value |  |  |

## Go menu

| command | menu item | value | result | writes |
|---|---|---|---|---|
| `protos view command-palette` | Go ▸ Command Palette… |  |  |  |
| `protos view back` | Go ▸ Back |  |  |  |
| `protos view forward` | Go ▸ Forward |  |  |  |
| `protos view go-back-to VALUE` | Go ▸ Go Back To | value |  |  |
| `protos view go-forward-to VALUE` | Go ▸ Go Forward To | value |  |  |
| `protos view tab.library` | Go ▸ Library |  |  |  |
| `protos view tab.analytics` | Go ▸ Analytics |  |  |  |
| `protos view tab.ai-studio` | Go ▸ AI Studio |  |  |  |
| `protos view tab.data-studio` | Go ▸ Data Studio |  |  |  |
| `protos view previous-person` | Go ▸ Previous Person |  |  |  |
| `protos view next-person` | Go ▸ Next Person |  |  |  |
| `protos view show-album-in-analytics` | Go ▸ Show in Analytics |  |  |  |
| `protos view dashboard VALUE` | Go ▸ Analytics Page | value |  |  |
| `protos view mode VALUE` | Go ▸ Data Quality | value |  |  |
| `protos view curation VALUE` | Go ▸ Curation | value |  |  |
| `protos tool previous-group` | Go ▸ Previous Group |  |  |  |
| `protos tool next-group` | Go ▸ Next Group |  |  |  |
| `protos image previous-photo` | Go ▸ Previous Photo |  |  |  |
| `protos image next-photo` | Go ▸ Next Photo |  |  |  |

## Query menu

| command | menu item | value | result | writes |
|---|---|---|---|---|
| `protos query.run` | Query ▸ Run |  | job | yes |
| `protos query.stop` | Query ▸ Stop |  |  |  |
| `protos query.ask` | Query ▸ Write SQL from a Description… |  |  |  |
| `protos query.build` | Query ▸ Build Query… |  |  |  |
| `protos query.toggle-comment` | Query ▸ Toggle Comment |  |  |  |
| `protos query.show-in-library` | Query ▸ Show in Library |  |  |  |
| `protos query.add-to-analytics` | Query ▸ Add to Analytics… |  |  | yes |
| `protos query.library-sidebar` | Query ▸ Add to Library Sidebar |  |  | yes |
| `protos query.database` | Query ▸ Show Database |  |  |  |
| `protos query.history` | Query ▸ Show History |  |  |  |
| `protos query.show-columns` | Query ▸ Show Columns |  |  |  |
| `protos query.show-rows` | Query ▸ Show Rows |  |  |  |
| `protos query.open-rows-as-query` | Query ▸ Open as Query |  |  |  |
| `protos query.edit-results` | Query ▸ Edit Results |  |  |  |
| `protos query.include-hidden` | Query ▸ Include Hidden Photos |  |  |  |
| `protos query.reset-to-default` | Query ▸ Reset to Default |  |  | yes |
| `protos query.keep-my-edit` | Query ▸ Keep My Edit |  |  | yes |

## Run menu

| command | menu item | value | result | writes |
|---|---|---|---|---|
| `protos image show-run-report` | Run ▸ Show Run Report |  |  |  |
| `protos image show-run-settings` | Run ▸ Show Run Settings |  |  |  |
| `protos image show-comparison-report` | Run ▸ Show Comparison Report |  |  |  |
| `protos run run` | Run ▸ Run… |  | job | yes |
| `protos run run-now` | Run ▸ Run Selected Recipe |  | job | yes |
| `protos run open-recipe` | Run ▸ Open Recipe |  |  |  |
| `protos run run-ai-recipe VALUE` | Run ▸ Run AI Recipe | value | job | yes |
| `protos run show-latest-report` | Run ▸ Show Latest Report |  |  |  |
| `protos run show-ai-album` | Run ▸ Show AI Album |  |  |  |
| `protos run show-recipe` | Run ▸ Show Recipe in AI Studio |  |  |  |
| `protos run benchmark-models` | Run ▸ Benchmark Models… |  |  | yes |
| `protos run measure-hardware` | Run ▸ Measure Memory and GPU Speed |  |  | yes |
| `protos run benchmark-mac` | Run ▸ Benchmark This Mac… |  |  |  |
| `protos run fine-tune` | Run ▸ Fine-Tune… |  |  | yes |
| `protos run update-suggestions` | Run ▸ Update Suggestions |  |  | yes |
| `protos run train-camera-look` | Run ▸ Train Camera Look |  |  | yes |
| `protos run read-text-direction` | Run ▸ Read Text Direction |  |  | yes |
| `protos run check-face-direction` | Run ▸ Check Face Direction |  |  | yes |
| `protos run pause-all` | Run ▸ Pause Queue |  |  |  |
| `protos run pause-task` | Run ▸ Pause Task |  |  |  |
| `protos run resume-paused` | Run ▸ Resume Paused Tasks |  |  |  |
| `protos run stop-all` | Run ▸ Stop All Tasks… |  |  |  |
| `protos run move-top` | Run ▸ Move to Top |  |  |  |
| `protos run move-up` | Run ▸ Move Up |  |  |  |
| `protos run move-down` | Run ▸ Move Down |  |  |  |
| `protos run move-bottom` | Run ▸ Move to Bottom |  |  |  |
| `protos view run-compare-show VALUE` | Run ▸ Show Runs | value |  |  |
| `protos view run-compare-agreement VALUE` | Run ▸ Agreement | value |  |  |
| `protos view most-disagreement-first` | Run ▸ Most Disagreement First |  |  |  |
| `protos view swap-runs` | Run ▸ Swap |  |  |  |

## Window menu

| command | menu item | value | result | writes |
|---|---|---|---|---|
| `protos window background-tasks` | Window ▸ Background Tasks |  |  |  |
| `protos window console` | Window ▸ Console |  |  |  |
| `protos window photos-sync` | Window ▸ Photos Sync |  |  |  |
| `protos window show-running-tasks` | Window ▸ Show Running Tasks |  |  |  |

## Help menu

| command | menu item | value | result | writes |
|---|---|---|---|---|
| `protos query.copy-help-prompt` | Help ▸ Copy Context for AI |  | text |  |
| `protos help.about-row` | Help ▸ About This Row |  |  |  |
| `protos help.help` | Help ▸ Protos Help |  |  |  |
| `protos help.keyboard-shortcuts` | Help ▸ Keyboard Shortcuts |  |  |  |
| `protos help.feature-tour` | Help ▸ Feature Tour |  |  |  |
| `protos help.privacy` | Help ▸ About Protos & Privacy |  |  |  |
| `protos help.cli` | Help ▸ Command-Line Tool |  |  |  |
| `protos help.contact-support` | Help ▸ Contact Support… |  |  |  |
| `protos help.send-feedback` | Help ▸ Send Feedback… |  |  |  |
| `protos help.diagnostic-report` | Help ▸ Create Diagnostic Report… |  |  |  |

## Tool menu

| command | menu item | value | result | writes |
|---|---|---|---|---|
| `protos tool hide-rated` | Tool ▸ Hide Rated Photos |  |  |  |
| `protos tool hide-tagged` | Tool ▸ Hide Tagged Photos |  |  |  |
| `protos tool show-suggestions` | Tool ▸ Show Suggestions |  |  |  |
| `protos tool show-remaining` | Tool ▸ Show Remaining Photos |  |  |  |
| `protos tool show-suggested` | Tool ▸ Show Suggested Photos |  |  |  |
| `protos tool show-skipped` | Tool ▸ Show Skipped Photos |  |  |  |
| `protos tool restore-all-skipped` | Tool ▸ Unskip All Photos |  |  | yes |
| `protos tool restore-rejected-suggestions` | Tool ▸ Restore Declined Suggestions |  |  | yes |
| `protos tool rename-person` | Tool ▸ Rename Person… |  |  | yes |
| `protos tool show-all-people` | Tool ▸ Show All People |  |  |  |
| `protos tool show-person-page` | Tool ▸ Show Person Page |  |  |  |
| `protos tool reset-slots` | Tool ▸ Reset Kept Boxes |  |  | yes |
| `protos tool ranking VALUE` | Tool ▸ Ranking | value |  |  |
| `protos tool new-slot` | Tool ▸ New Place… |  |  | yes |
| `protos tool new-map` | Tool ▸ New Map |  |  | yes |
| `protos tool open-box VALUE` | Tool ▸ Open Box | value |  |  |
| `protos tool restart-progress` | Tool ▸ Restart Progress |  |  | yes |
| `protos tool reset` | Tool ▸ Reset Tool |  |  | yes |
| `protos tool tag-group VALUE` | Tool ▸ Tag Group | value |  |  |
| `protos tool new-tag-group` | Tool ▸ New Tag Group… |  |  | yes |
| `protos tool edit-tag-group` | Tool ▸ Edit Tag Group… |  |  | yes |
| `protos tool delete-tag-group` | Tool ▸ Delete Tag Group… |  |  | yes |
| `protos image tag VALUE` | Tool ▸ Assign Location | value |  | yes |
| `protos tool revert-date` | Tool ▸ Revert to Photos' Date |  |  | yes |
| `protos tool set-date` | Tool ▸ Set Date… |  |  | yes |
| `protos image name-faces VALUE` | Tool ▸ Name Face | value |  | yes |
| `protos tool accept-suggestion` | Tool ▸ Approve Suggestion |  |  | yes |
| `protos tool reject-suggestion` | Tool ▸ Decline Suggestion |  |  | yes |
| `protos tool skip` | Tool ▸ Skip Photo |  |  | yes |
| `protos tool restore-skipped` | Tool ▸ Unskip Photo |  |  | yes |
| `protos tool make-keeper` | Tool ▸ Make Keeper |  |  | yes |
| `protos tool approve-group` | Tool ▸ Approve Group |  |  | yes |
| `protos tool not-duplicates` | Tool ▸ Not Duplicates |  |  | yes |
| `protos tool mark-keep` | Tool ▸ Keep |  |  |  |
| `protos tool mark-delete` | Tool ▸ Delete |  |  |  |
| `protos tool mark-not-duplicate` | Tool ▸ Not a Duplicate |  |  |  |
| `protos tool auto-mark` | Tool ▸ Auto Mark |  |  |  |
| `protos tool clear-marks` | Tool ▸ Clear Marks |  |  |  |
| `protos tool delete-marked` | Tool ▸ Delete Marked |  |  | yes |
| `protos tool keep-left` | Tool ▸ Keep Left |  |  | yes |
| `protos tool keep-right` | Tool ▸ Keep Right |  |  | yes |
| `protos tool overlay-copies` | Tool ▸ Overlay Copies |  |  |  |
| `protos tool keep-suggested-copy` | Tool ▸ Keep Suggested Copy |  |  | yes |
| `protos tool keep-both` | Tool ▸ Keep Both |  |  | yes |
| `protos tool skip-group` | Tool ▸ Skip Group |  |  | yes |
| `protos tool apply-rules` | Tool ▸ Keeper Rules… |  |  | yes |
| `protos tool match` | Tool ▸ Match |  |  | yes |
| `protos tool copy-match-to-all` | Tool ▸ Copy to All |  |  | yes |
| `protos tool no-match` | Tool ▸ None of These |  |  | yes |
| `protos tool skip-match` | Tool ▸ Skip |  |  | yes |
| `protos tool left-better` | Tool ▸ Left Is Better |  |  | yes |
| `protos tool right-better` | Tool ▸ Right Is Better |  |  | yes |
| `protos tool both-equal` | Tool ▸ Both Equal |  |  | yes |
| `protos tool skip-pair` | Tool ▸ Skip Pair |  |  | yes |

**Context for an AI assistant**: [brief-cli.md](brief-cli.md)
