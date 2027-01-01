# Dates

> Fix photos that have no real date or a date that cannot be right: the No Date and Wrong Date problems and their fixes.

Applies to Protos 1.0.

Dates covers two Data Quality problems: photos with no real date, and photos whose date cannot be right. They are the **Data Quality ▸ No Date** and **Data Quality ▸ Wrong Date** rows in the Library sidebar. Protos suggests dates for the photos where it finds something to go on. A date fix suggests a range of dates, and the range narrows as more fixes agree.

*Picture: The tool for impossible dates: photos whose date cannot be right, with the date Protos suggests for each.*

Approving a date saves it in Protos and adds it to **Changes to Write**. Apple Photos keeps its own date until you write the changes. See [Write Changes to Apple Photos](write-back.md). For how Approve, Decline and Best Guess work, see [How Data Quality Works](data-quality.md).

## No Date

**Data Quality ▸ No Date** lists photos with only a placeholder date, such as 1 Jan 1970 or 1 Jan 2001. Such a photo sorts under 1970 or 2001 instead of the year it was taken. Sidebar search also finds the row as Assign Dates or Date Unknown.

1. Select **No Date**.
2. Give each photo a date in one of these ways:
   - Drag the photos onto the decade, year or day they belong to in the date browser at the bottom, or press 1 to 5 to pick one of the browser's cells.
   - For an exact span, choose **Tool ▸ Assign Date ▸ Set Date…**.
   - For photos whose date cannot be known, click the **Date Unknown** answer button.

A photo leaves the list when it has a date. To let Protos suggest dates, open one of the fixes under No Date: **Best Guess**, **File Dates** or **Photos Before and After**. Four more clues also count in Best Guess. See [Date clues that only Best Guess uses](#date-clues-that-only-best-guess-uses).

### Best Guess

**Best Guess** combines the date ranges from the fixes and clues. Where ranges overlap it keeps the part they share; where they disagree, the best supported range wins, with lower confidence. The more often you approved a fix's suggestions, the more that fix counts. Until two fixes have answers, its row shows a question mark.

### File Dates

**File Dates** suggests the day written in the original file name, such as PXL_20230725_104851, IMG-20230901-WA0015 or "Screenshot 2023-07-25 at 10.48.51", a Unix time in the name, or the date a video file was made. It also gives Best Guess a latest possible date: the day the photo was added to Apple Photos. File Dates is a fix under both No Date and Wrong Date.

### Photos Before and After

**Photos Before and After** looks at the two dated photos before and after the photo from the same import, and the two before and after it in the camera's own numbering (IMG_0041, IMG_0042). The photo must fall between them. The wider that range, the less sure the fix is.

### Date clues that only Best Guess uses

Four more date clues run in the background and count in Best Guess. They have no row in the sidebar, so you cannot open them.

- **Printed Date** reads dates in the text Photos found in the picture, such as a camera's date stamp, a receipt or a newspaper. It suggests the 30 days from the latest date it finds, and tells Best Guess the photo is no earlier than that date. A date such as 03/04/2005 can mean March 4 or April 3, so Protos suggests both months, unless another date in the same picture shows which order it uses. It ignores printed dates later than the day the photo was added to Apple Photos, because the photo already existed then.
- **Ages and Life Dates** takes the age Protos estimates for each named face and the person's birth date, and gives the span of years in which the photo was taken. It needs birth dates, which you add in **Settings ▸ People**. Several faces in one photo narrow the span.
- **Era** learns from your own camera photos what each year looked like, and suggests a span of one, three or five years. It only knows the years your camera photos cover. Run **Embed Photos** first. See [Embed and Match](embeddings.md).
- **Season and Time of Day** narrows another clue's range using the season the picture shows, for example from a year to the winter months in it. Under Wrong Date, a photo that no other fix has dated gets the matching seasons nearest before and after its current date. It needs **Embed Photos** to have run.

## Wrong Date

**Data Quality ▸ Wrong Date** lists photos that have a date, but one that cannot be right. Sidebar search also finds the row as Future Date, Outside Life Dates, Age Mismatch or Impossible Dates.

The Check control in the Filter Bar splits the row by cause:

| Check | Photos it shows |
|---|---|
| All | Every photo in Wrong Date that you have not answered |
| Future | Dated after today |
| Too Fast | Photos you marked Wrong Date in Wrong Location: they are farther from the same person's photos before and after than a plane could fly in the time between |
| From File | The date came from the file or the import, not the camera, and another record shows a date more than a month away |
| Life Dates | Dated before a person was born or after they died |
| Clues | Two or more clues each say the date is off by more than a month, in the same direction |

A check is dimmed when what it needs has not run, and its tooltip says what to run. A photo still in No Date is left out of Wrong Date. A face's estimated age alone does not put a photo here, because the estimate is often off. To compare estimated ages with real ages, open **Analytics ▸ Person ▸ Estimated Age**.

1. Select a fix under **Wrong Date**. On the **Wrong Date** row itself you can set dates, but not approve or decline.
2. Answer each photo in one of these ways:
   - To replace the date with the suggestion, click **Approve**, or press Y. **Edit ▸ Undo** restores the old date.
   - To see the next suggestion, click **Decline**, or press N.
   - To use another date, drop the photo on the date browser, or press 1 to 5.
   - If the date is correct, click the **Date Is Right** answer button.

Photos you answered leave the list. To see the photos marked with an answer button, right-click the button and choose **Open "Date Is Right"**, or the item with that button's name.

### Too Fast

The **Too Fast** check comes from Wrong Location. A photo that is farther from the same person's photos before or after it than a plane could fly in the time between them can have a wrong date as well as a wrong place. To list it here, mark it **Wrong Date** in [Wrong Location](locations.md#wrong-location).

*Picture: The Wrong Location problem: photos of the same person taken too far apart for the time between them, with the buttons for what is wrong, such as the date, the location or the person.*

### Best Guess, File Dates and Photos Before and After

Wrong Date has the same **Best Guess**, **File Dates** and **Photos Before and After** fixes as No Date. Here they list only photos in Wrong Date, and only ranges that do not include the photo's current day. Approving one replaces the photo's date. Best Guess also weighs the four clues in [Date clues that only Best Guess uses](#date-clues-that-only-best-guess-uses).

### Life Dates

The Life Dates check and the Ages and Life Dates clue need birth and death dates, which you set in **Settings ▸ People**. See [Set a person's birth and death dates](people.md#set-a-persons-birth-and-death-dates).

To list the photos dated before Born or after Died, choose **Show Photos Outside Life Dates** in the **⋯** menu in **Settings ▸ People**.

### Camera Clock

**Camera Clock** finds a camera, other than a phone, whose clock was off for a whole import (all the photos you brought in together). It matches that camera's photos to phone photos that look nearly the same and were taken within two days. If most pairs agree on one shift of 15 minutes or more, it suggests that shift for every photo of the import. It leaves out a photo whose date no longer matches the date in its file, because someone or something has already changed it. A reason reads like "Nikon Z6's clock ran 45 min behind for 240 photos".

Approving or declining one photo covers all the photos that camera has in the import. Hidden photos, photos a Global Filter leaves out and photos you gave a date are not changed. Approve sets each photo's date to its corrected minute, in one undo step named "Shift Clock for 240 Photos".

### Photo of a Photo

**Photo of a Photo** finds pictures of an old print, a framed photo or a screen. Such a picture has the date of the copy, not of the original scene, so the date checks would keep flagging it. The fix is **Data Quality ▸ Wrong Date ▸ Photo of a Photo**.

1. Select **Photo of a Photo** under Wrong Date. Until **Embed Photos** has run, the row shows an empty circle.
2. Read the chip, for example "Photo of a Photo 31 %". To see the reason, point at the chip, for example "looks more like a copied picture than 97 % of your photos".
3. Answer each photo:
   - To mark it as a picture of a picture, click **Approve**, or press Y. The bar's **Photo of a Photo** answer button, or the 6 key, does the same. The date stays, and the date checks stop.
   - If the photo is not a copy, click **Decline**, or press N.

Protos first guesses from the picture itself. After you answer 20 photos, at least 3 of them copies and 3 not, your answers set how sure it is. With 50 or more photos from a scanner, it also learns what your scanner's photos look like, and uses whichever is higher: the guess from the picture or the match with your scans. Once you put a fine-tuned version in use, that version decides instead.

To refit the model on your own answers, right-click **Wrong Date** and choose **Fine-Tune Photo of a Photo…**.

### Wrong Face

**Wrong Face** finds faces in Wrong Date's photos named as someone who wasn't born yet, or had already died, when the photo was taken, or who looks far younger or older than that person would be. It compares the face with each named person's best faces and suggests the closest other person whose life dates fit the date. Approve gives the face that name, and the photo's date stays. See [Unnamed Faces](faces.md) and [People and Faces](people.md).
