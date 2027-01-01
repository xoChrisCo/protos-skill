# People and Faces

> Find photos of a person, browse faces, read a face's details and set the dates a person was alive so Protos can flag photos that cannot be right.

Applies to Protos 1.0.

People and Faces covers the people Apple Photos finds in your pictures. Apple Photos finds the faces and groups them into people, and Protos reads those people, faces and names. They are in the **People** section of the sidebar, in **View ▸ as Faces** and in **Settings ▸ People**. You can filter by person, browse faces and set birth and death dates.

**Names you give faces stay in Protos; they don't sync to Apple Photos.** Apple Photos lets no other app write its People. Instead, when you write changes, Protos fills an album for each named person in the **People** folder inside the **Protos** folder in Apple Photos; see [What Protos cannot write](write-back-reference.md#what-protos-cannot-write).

*Picture: The People page of Analytics: the people in the library, each with how many photos they are in and the years they appear.*

To put names to faces that nobody has named, see [Unnamed Faces](faces.md).

## Show photos of one person

1. Choose **Filter ▸ Filter by Person…** (⌃⌘P). The Filter Builder opens with a People line and a list of people.
2. Pick a person from the list and click **Apply**. The grid shows that person's photos.

The sidebar also lists people under **People ▸ Named Person**, each with a face. It lists 20, your favorites in Apple Photos first and then the people with the most photos, and **All N People…** at the end opens the list of people.

To see photos with two people together, ⌘-click a second person. A person filter combines with every other filter. For example, add two people, then the Framing and All Eyes Open rows, to find well-framed photos of both with their eyes open.

In Unnamed Faces and on a person's page in Analytics, **Go ▸ Previous Person** (⌥⌘←) and **Next Person** (⌥⌘→) step through people.

Typing a name in the toolbar search suggests the person. To add the person filter, choose the suggestion. See [Search](search.md).

A person who exists only in Protos shows "You" after the name in Unnamed Faces and in the person list of Analytics. If you mark a face as a stranger, Protos removes that face from its person in Protos. Apple Photos keeps its own grouping.

## Filter by the faces in a photo

The **People** section of the sidebar has rows that filter by the faces in a photo: how many there are, what they show and how old they look. Most of these rows count only faces that Apple Photos recognized as people, not hidden faces or small faces in the background. **Smiling** counts any face, **No Faces** uses Apple Photos' own face count, **People in Frame** is Apple Photos' mark and **Pets** counts dogs and cats.

- **People in Frame**, **One Face**, **Two Faces**, **Group Photo** and **No Faces**.
- **Smiling**, **All Smiling**, **All Eyes Open** and **All Faces Sharp**.
- **Looking at the Camera**, **Looking Away**, **Glasses** and **Sunglasses**.
- **Estimated Age**, which is Protos's own estimate and appears once the Estimated Age recipe has read a face.
- The age groups **Babies**, **Children**, **Young Adults**, **Adults** and **Older Adults**, as Apple Photos sees each face.
- **Smile**, **Crying Face** and **Silly Face**, which rank photos by what a face shows. They need the Expressions recipes. See [Smile](recipes-embedding.md#smile).
- **Largest Face**, **Other People in Frame**, **No Other People in Frame** and **Pets**.

Rows about a single face open sorted by **Best Match First**, so photos with a large matching face come first.

## Browse faces instead of photos

1. Choose **View ▸ as Faces** (⌃⌘4). The Library shows each face as a crop, for the photos your sidebar and Filter Bar choose.
2. Click a face to select its photo.
3. To open the photo with that face ringed, double-click the face or press Return. In the opened photo, the arrow keys step face by face.

The subtitle says how many faces there are, for example "4 210 faces in 2 980 photos". Dogs' and cats' faces show when you choose the **Pets** row. Faces you marked Not a Face are left out. To sort by face quality or face size, use **View ▸ Sort By**.

In the Faces layout, rows such as **Smiling** apply to each face on its own, not to the whole photo. A person's name and **Smiling** together show that person's smiling faces.

## Show face names and details

In the viewer, choose **View ▸ Photo Overlays ▸ Show Face Names** to put a circle on each face, with a name on each person you or Apple Photos named. Very small faces get neither, and both hide when you zoom to 400 % or more.

Info lists each face in the photo as a round crop. Click a crop to open its panel under the row, with its details, Estimated Age and any face recipes you ran. The circle shows on the photo while the panel is open.

## Set a person's birth and death dates

**Settings ▸ People** lists the people who have a name, with their photo counts, a **Born** date and a **Died** date. Pets and hidden people are not listed. A date is a year, a year and month, or a full date.

1. Open **Settings ▸ People**.
2. Right-click a person and choose **Edit Born** or **Edit Died**.
3. Type the birth date.
4. Optional: press Tab to go on to **Died**, and type the date of death. Protos flags the person's photos that fall outside those dates.

The **Show** pop-up in the pane filters the list: **All People**, **With Life Dates**, **With Photos Outside** and **Without Life Dates**. The **Has Birth Date** row in the sidebar's People section lists the photos of everyone you gave a birth date.

### Photos outside a person's life dates

Once dates are set, Protos flags a photo of that person if it was taken before they were born or after the day they died. The photo shows under **Data Quality ▸ Wrong Date ▸ Life Dates**, and Info shows an orange line such as "Dated before Anna was born (1 Jan 2010)". Protos skips placeholder dates, such as 1 Jan 1970 or 1 Jan 2001, and dates before 1900.

An orange count in the **Outside Life** column of **Settings ▸ People** opens that person's flagged photos in the Library.

A flagged photo has either the wrong date or the wrong person:

- If the date is wrong, correct it. See [Wrong Date](dates.md#wrong-date).
- If the person is wrong, the [Wrong Face](dates.md#wrong-face) fix suggests another person.
- If the date is right, click the **Date Is Right** answer button.

## Write person albums to Apple Photos

Apple Photos has no way to take face names from another app, so Protos cannot write a name onto a face. Instead, **Write Changes** keeps an album for each named person in Apple Photos, in the **People** folder inside the **Protos** folder. This is on by default.

A person album holds the photos where the person is named in Apple Photos, or named or approved in Protos. A face with only a suggested name is not included. A face you declined for the person, or marked Stranger or Not a Face, leaves its photo out. Hidden photos, photos in Recently Deleted and photos dated before the person's birth date are left out too. Photos found by **Sensitive Photos** or **Identity Documents** wait unless you include them; see [Sensitive photos in albums](write-back.md#sensitive-photos-in-albums).

1. Name or approve the faces in Protos. The first face you name or approve also starts an album for everyone named in Apple Photos, and a notice says how many photos wait. **Edit ▸ Undo** takes them all back.
2. Choose **File ▸ Write Changes to Apple Photos…**.
3. Check the **Person Albums** group in the review. It shows the albums each photo goes into, for example In “Anna”.
4. Click **Write N Changes**. Apple Photos then has one album per person.

In **Settings ▸ People**, the **Albums in Apple Photos** switch turns person albums off, and the **Album** column keeps or drops one person. The next time you write changes, Protos deletes the albums you turned off from Apple Photos. Their photos stay. If you delete a person's album in Apple Photos, Protos turns that person's album off and does not make it again. If you delete the whole People folder in Apple Photos, the **Albums in Apple Photos** switch turns off. If you delete a person album, its photos stay in your library. Protos never touches your own albums.

Person albums go one way, from Protos to Apple Photos: changes you make to them in Apple Photos are left alone and do not come back to Protos. When you rename a person in Protos, the next write renames their album.

For everything Protos writes as an album because Apple Photos cannot take it, see [Albums that stand in for what Apple Photos cannot take](write-back-reference.md#albums-that-stand-in-for-what-photos-cannot-take).
