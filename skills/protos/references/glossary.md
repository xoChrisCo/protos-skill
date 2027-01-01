# Glossary

> The meaning of Protos's terms and of Apple's quality scores.

Applies to Protos 1.0.

This glossary defines Protos's terms and the quality scores Apple Photos computes for every picture.

## Protos terms

- **AI Album**: What a recipe finds when you run it. Most recipes have one AI Album. A recipe not run yet shows Not Run Yet and a Run button.
- **AI Helper**: The purple wand beside a field that writes a SQL query, a set of filters or a Global Filter condition for you from a description.
- **Best Guess**: The suggestion a problem shows first when two or more of its fixes have answers. It combines those fixes' answers, weighted by how reliable each fix is.
- **Confidence**: How sure a fix is about a suggestion, shown from 1 to 99 %, with 100 % only for an answer you gave yourself.
- **Database**: The file, ending in `.protos`, that holds one Photos library's imported metadata, most of your settings and your saved queries. It is a package that holds library.db, the SQLite file that Data Studio reads.
- **Embedding**: A list of numbers that Protos works out for a photo, a face or a phrase. Similar things get similar numbers, so Protos can search and match by meaning.
- **Enrichment**: A fixed step whose results other parts of the app read, such as fingerprints or video media info. You run an enrichment the way you run a recipe, but it asks no question.
- **Filter Bar**: The strip under the toolbar in the Library and Analytics that shows the filters now narrowing the photos and lets you add, edit and clear them.
- **Fix**: One way of finding the answer to a problem, such as Photos Before and After for No Location, shown indented under the problem.
- **Global Filter**: A condition in Settings ▸ General that leaves the photos that do not match it out of the whole app.
- **Imported metadata**: Protos's own copy of what Apple Photos knows about your pictures, without the pictures. It is imported when you first open a library and refreshed by File ▸ Update from Apple Photos.
- **Library**: The tab of the main window, opened with ⌘1, where you browse, search and filter photos; it is not your Apple Photos library. Protos changes nothing in Apple Photos until you write changes; see [Write Changes](write-back.md).
- **Measure**: The name scripts and SQL use for one of Apple's quality scores (an Apple Photos Quality in the sidebar), such as `aesthetics` (Overall Aesthetics) or `sharpness` (Subject Sharpness).
- **Not Applicable**: The answer for a photo that a question or a tool should not judge, such as a screenshot. In AI Albums it groups last.
- **Problem**: A kind of gap or mistake that Data Quality looks for, such as No Location or Rotated, shown as a row in the Data Quality group.
- **Protos's weights**: The trained part of a model that ships with Protos. Your answers train your own copy on your Mac and never change it. See [Fine-Tune](fine-tune.md).
- **Recipe**: A saved way of asking a model about your photos, such as scoring, classifying or describing them, which you run from AI Studio.
- **Row**: A line in the Library sidebar that lists the photos matching one condition, such as a score range, a camera or a Data Quality problem.
- **Run**: One pass of a recipe over a set of photos, with one model and one set of settings. AI Studio ▸ Runs lists them. See [Runs and Comparisons](runs.md).
- **Step**: One of the named points on a Score recipe's scale, such as 0 Everyday snapshot or 9 A milestone. A score can be shown as steps, as 0 to 100 or as a percent.
- **Suggested Keeper**: The copy that Protos suggests you keep in a group of duplicates. It has a crown.
- **Tool**: A review screen in the Library where you answer photos, often by dropping them in the slots at the bottom, such as Cull or a Data Quality fix.
- **Trained AI Album**: An AI Album that learns from an album of yours whose photos share a look, and finds more photos like them. See [Trained AI Albums](ai-albums.md#trained-ai-albums).
- **WAL**: Write-ahead log, the mode in which SQLite writes changes to a log file (library.db-wal) beside library.db before merging them into it. It lets the Library read while AI Studio writes. See [The two extra files beside library.db](database.md#the-two-extra-files-beside-librarydb).

## Apple's quality scores

Apple Photos computes these scores and does not show them. Protos copies them into the `photo` table, so the Column is also the name to use in SQL. Better means which end of the scale is the good one. The Values are as Protos shows them and SQL stores them. Many run from 0 to 100, and some go below 0.

| Score | What it measures | Column | Better | Values |
|---|---|---|---|---|
| Overall Aesthetics | How pleasing Apple's model finds the photo overall | `aesthetics` | Higher | Scores run from 0 to 100. Many photos share exactly 50, which makes the one tall bar. |
| Curation | Apple's curation score. Apple doesn't document it; by its name, how likely Apple Photos is to feature the photo | `curation` | Higher | Scores run from 0 to 100. Photos that share exactly 0 or 50 make the two tall bars. |
| Iconic | How much it looks like the defining shot of a moment | `iconic` | Higher | Graded photos run from 0 to 100. A score of exactly −1 or −2 sits below that range. |
| Composition | How well the frame is arranged | `composition` | Higher | Scores run from about −100 to 100. |
| Lighting | How good the light on the scene is | `lighting` | Higher | Scores run from about −100 to 100. |
| Interesting Subject | How interesting the main subject is | `subject` | Higher | Scores run from about −100 to 100. |
| Subject Choice | How well chosen the subject is | `subject_choice` | Higher | Scores run from about −100 to 100. |
| Framing | How well the subject sits in the frame | `framing` | Higher | Scores run from about −100 to 100. |
| Subject Sharpness | How sharp the main subject is | `sharpness` | Higher | Scores run from 0 to about 90. Most photos score below 20, so a high score stands out. |
| Lively Color | How vivid the colors are | `lively_colour` | Higher | Scores run from about −70 to 70. Most photos sit close to 0. |
| Color Harmony | How well the colors go together | `colour_harmony` | Higher | Scores run from just below 0 to about 50. Most photos sit close to 0. |
| Background Blur | How pleasingly the background is blurred | `background_blur` | Higher | Scores run from about −100 to 100. A high score means a softly blurred background. |
| Perspective | How good the viewpoint and angle are | `perspective` | Higher | Scores run from about −60 to 85. |
| Symmetry | How symmetrical the picture is | `symmetry` | Higher | Scores run from 0 to about 90. Nearly every photo scores close to 0, so a high score is rare. |
| Patterns | How strongly repeating patterns feature | `patterns` | Higher | Scores run from 0 to 100, and higher means stronger patterns. Most photos score close to 0. |
| Reflections | How strongly reflections feature | `reflections` | Higher | Scores run from about −20 to 70, and higher means stronger reflections. Most photos sit close to 0. |
| Post-Processing | Apple's post-processing score; higher is better | `post_processing` | Higher | Scores run from about −90 to 60. Apple does not say what it measures; most photos sit close to 0. |
| Camera Tilt | How level the camera was; 0 is best | `camera_tilt` | Closer to 0 | Scores run from about −30 to 10; the closer to 0, the more level. Most photos sit just below 0. |
| Noise | How free of noise the photo is; 0 is best | `noise` | Higher | Scores run from −100 to 0, where 0 is no visible noise. Most photos sit just below 0. |
| Failed Shot | How far from a failed shot; 0 is best | `failed_shot` | Higher | Scores run from −100 to 0, where 0 is furthest from a failed shot. Almost every photo sits just below 0, so the few further left are the ones to check. |
| Intrusive Object | How free of intrusive objects; 0 is best | `intrusive_object` | Higher | Scores run from −100 to 0, where 0 is nothing in the way. Most photos sit just below 0. |
| Low Light | How dark the scene is; lower is better | `low_light` | Lower | Scores run from 0 to 100, and a high score is a dark scene. Most photos score close to 0. |
| Immersiveness | How much the photo draws you into the scene | `immersiveness` | Higher | Scores run from 0 to 100. Nearly every photo scores close to 0, so a high score is rare. |
| Action | How much action the photo shows | `activity` | Higher | Scores run from 0 to 100, and higher means more action. Most photos sit at exactly 50; only a few score above it. |
| Wallpaper Suitability | How well it would work as a wallpaper | `wallpaper` | Higher | Scores run from 0 to about 90. Many photos share exactly 50, which makes the one tall bar. |
