# Search

> Find photos by words, by keywords a model wrote, by what they look like, by a landmark's name and by text printed in the picture.

Applies to Protos 1.0.

Search finds photos by words. After a one-time setup, it also finds them by meaning. The search field is at the end of the Library toolbar; to jump into it, press ⌘F (**Edit ▸ Find ▸ Find…**). Search narrows the grid like a filter, and other filters can stay on. Searching runs on your Mac, and your photos are not uploaded.

*Picture: The Library after a search for beach: the Filter Bar shows the search and how many photos it found, and the grid shows them.*

## Search by words

Type two or more characters. Protos looks in:

- Apple Photos' own search index: scene labels, people, places and text it read in pictures;
- titles, captions and keywords, starting with the words you typed;
- the original file name, from three characters on, anywhere in the name. "IMG_03" finds IMG_0333.jpg.

Each word matches the start of a word. "birth" finds "birthday", but "day" does not.

Protos leaves out common words such as "the", "on" and "with", so "dog on the beach" searches for "dog" and "beach". To search for an exact phrase, put it in quotation marks. Protos then looks for those words together, in that order.

A search finds the photos that match every word. The words must match in the same kind of text: a photo with one word only among its labels and the other only in your caption is not found. To find photos that match any of the words, choose **Match Any Word** under **Filter ▸ Search By**; photos with more of the words come first. To go back, choose **Match Every Word** there. When few photos match every word, a line under the grid offers **Match Any Word** with the number of photos it finds.

The results are sorted by how well each photo matches, with **Most Relevant First**. A search for a landmark is sorted **Nearest First** instead. These sorts apply only while you search. When you clear the search, your earlier sort comes back.

The search shows in the Filter Bar, where a click on it opens a menu of search settings. To edit the text, type in the search field.

Suggestions drop down as you type: filters, people, landmarks and keywords. Choosing a person, filter or keyword adds it as a filter. If the filter still needs a value, the Filter Builder opens so that you can enter it. Choosing a landmark searches for its name, and choosing a recent search runs it again. To search for the text you typed instead, press Return. When the field is empty, the suggestions start with your recent searches.

## Search by meaning

Search by meaning finds a beach photo for "beach" even when the photo has no caption, keyword or label that says beach. It compares your words with what each photo shows.

Search by meaning needs a one-time setup, which downloads a search model and then reads each photo once, on your Mac, in the background. If you left **Search by Meaning** selected when you first opened the library, Protos has started it. Otherwise:

1. Search for a word that finds nothing. The grid offers **Set Up Search by Meaning…**, and its tooltip gives the size of the model.
2. Click **Set Up Search by Meaning…**, then click **Run** in the dialog, or **Add to Queue** while other tasks are running. Protos downloads the model and starts the **Embed Photos** task.
3. Wait for **Embed Photos** to finish in Background Tasks. While it runs, search by meaning covers the photos read so far, and a line says how many: "Searched N of M photos by meaning".

You can also run **Embed Photos** from **AI Studio ▸ Recipes**. See [Embed and Match](embeddings.md).

With search by meaning on, each photo found gets a confidence:

- The **Meaning** slider, in the search's part of the Filter Bar, sets how sure Protos must be of a photo it finds by meaning. It starts at 50 %. Photos that match your words stay at every setting. By meaning alone, a search finds at most the 2 000 closest photos.
- **Filter ▸ Search Confidence** has the shortcuts **Any Confidence**, **50 % or More**, **70 % or More** and **90 % or More**.
- Info's **Search Match** line says why a photo is in the result, for example "Very likely, matches "dog" and looks like "dog"". The levels are Very likely (90 % and up), Likely (70 to 90), Possible (50 to 70) and Unlikely.

A photo found by an Apple Photos word is always at least 50 %, so the default setting never hides one.

## Make keywords for better search

The **Make keywords for better search** recipe in AI Studio writes a caption and 30 to 60 keywords for each photo, so search finds photos by more words. See [Make keywords for better search](recipes-describe.md#make-keywords-for-better-search).

The keywords include specific names such as "golden retriever", and broader words above them such as "dog", "pet" and "animal", so a search for "animal" finds the photo. They also include synonyms like "couch" for "sofa", activities, counts like "group of five", and the setting and style.

The recipe takes about 2 seconds a photo on an M5 Max, so 10 000 photos take about 6 hours. On a smaller chip it can take several times longer. It runs in the background, and search uses the keywords finished so far.

Info's **Search Keywords** section lists a photo's keywords by kind. To search for a keyword, click it. A photo found only by a keyword says so in Search Match, for example "has the search keyword 'golden retriever'".

## Search with synonyms and narrower words

With **Filter ▸ Include Synonyms and Narrower Words** on, a broad word also finds the photos labeled with narrower ones: "nature" also finds forest, beach and plant. Protos adds these words from its own list of broad words, such as nature, animals, pets, food and drinks, and the Filter Bar lists the first of them in the search. The extra words match labels, AI tags, your tags and keywords, never the titles and captions you wrote. They can also match words in the captions Apple Photos makes, in speech, and in text it has read in a picture.

This is on by default, for every search in the app. To turn it off, choose **Filter ▸ Include Synonyms and Narrower Words**, and choose it again to turn it back on.

## Search near a landmark

Type the name of a landmark or an area of interest, or choose it from the suggestions. Protos finds the photos Apple Photos tagged with it, and every photo with a location within a set distance of it. **Filter ▸ Search Within** sets the distance: Inside Its Area, 200 m, 500 m, 1 km, 5 km or Text Match Only. The default is 500 m. With imperial units the distances read 500 ft, 1 500 ft, 1 mi and 3 mi.

A landmark is an area of interest from Apple Photos. Protos places each landmark where your photos tagged with it were taken, not at the landmark's true center, and gives each photo within 500 m of a landmark's edge the nearest one. So a search for the Eiffel Tower also finds photos from the gardens outside, which Apple Photos files under another name. Every place with the landmark's name counts, so "Terminal" finds three airports.

While a landmark search runs, you can sort by **Nearest First**, and Info shows a "Distance to" line with the landmark's name.

## Search for text in a picture

Apple Photos reads text in pictures, such as a whiteboard, a sign or a receipt. Searching for a word in that text finds the photo.

Info's **Text** section lists the lines Apple Photos read. With the photo open in the viewer, point at a line in Info, and Protos outlines it on the picture. To outline every line, choose **View ▸ Photo Overlays ▸ Show Text Outlines**. To copy the text, use **Copy Text** in the Command Palette (⌘K).

Apple Photos has read the text in only part of a library. The **Read Text** recipe in AI Studio writes out the text in a picture, with its headings, lists and tables, for you to read and copy in Info. Search does not look in that text. See [Read Text](recipes-describe.md#read-text).

## Search with words and filters together

**Advanced Search** combines a search for words with filters. Choose **Edit ▸ Find ▸ Advanced Search…** (⇧⌘F). A sheet opens with a words field above the Filter Builder. Click **Search** (⌘↩). The matches open as a temporary album, ranked by the words. To keep the album, save it. See [Temporary Albums](albums.md#temporary-albums).

## Clear your search history

Protos keeps the searches you type, on your Mac only, so it can offer recent searches. To remove them, choose **Edit ▸ Find ▸ Clear Search History…**. **Settings ▸ Search ▸ Keep Search History** sets how long Protos keeps them: Forever, For a Year, For a Month or Never. See [Settings reference](reference-settings.md).
