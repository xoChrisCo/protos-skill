# What Protos Writes to Apple Photos

> Which changes Protos can write to Apple Photos, which it cannot, and the albums it keeps in their place.

Applies to Protos 1.0.

This page lists what **File ▸ Write Changes to Apple Photos…** can send to Apple Photos, what it cannot, and the albums Protos keeps in the **Protos** folder in Apple Photos in their place. For how to make, review and write changes, see [Write Changes to Apple Photos](write-back.md).

## What Protos can write to Apple Photos

Protos can write these changes to the System Photo Library. Titles, captions and keywords go through Apple Photos itself.

- A favorite, from **Image ▸ Add to Favorites** (.).
- Hiding a photo, from **Image ▸ Hide Photo** (⌘L).
- Keywords, from **Image ▸ Add Keywords…** (⌥⌘K).
- A title or caption you type in Info, or a caption you save in [Captions](curating.md). **Image ▸ Edit Title and Caption…** opens Info on the Title.
- A title, caption, date or favorite chosen when you merge duplicates.
- A move to Recently Deleted, from **Image ▸ Move N Photos to Recently Deleted** or **Image ▸ Move N Marked Photos to Recently Deleted**. A deleted photo goes to Recently Deleted in Apple Photos, and Protos never deletes it for good.
- A rotation you gave a photo in Protos. A video's rotation goes as an album instead; see [Albums that stand in for what Apple Photos cannot take](#albums-that-stand-in-for-what-photos-cannot-take).
- An album for each named person, in the **People** folder inside the **Protos** folder in Apple Photos, in place of face names.
- A place you gave a photo, in **Data Quality ▸ No Location**, with **Image ▸ Location ▸ Paste Location**, or by approving a location fix.
- A date you gave a photo, in **Data Quality ▸ No Date** or by approving a date fix. A date known only to the month, year or decade is written as the middle of it at noon, in the photo's own time zone: 2001 becomes July 2, 2001, and the 1980s become January 1, 1985.
- A star rating, as the photo's star rating in Apple Photos. See [Star ratings](#star-ratings).
- Tags from **Assign Tags**, as keywords, if you turn the setting on. See [Assign Tags as keywords](#assign-tags-as-keywords).
- Photos added to or removed from an album that came from Apple Photos.
- A new name or a new place for an album, Smart Album or folder that came from Apple Photos.
- An album you made in Protos, with its folders, once you choose **Add to Apple Photos…** for it. The write creates it in Apple Photos.

### Star ratings

A rating is saved in Protos at once and waits in **Changes to Write**. When you write changes, it becomes the photo's star rating in Apple Photos.

### Assign Tags as keywords

Protos writes the tags you give or take away in **Assign Tags** as keywords once you turn on **Also write Assign Tags as keywords** in **Settings ▸ General ▸ Write Changes ▸ Keywords**. The setting is off at first, and it covers tags from the moment you turn it on.

- The keyword is the tag's text as its slot in Assign Tags shows it.
- When you take a tag away, Protos removes its keyword only if Protos wrote it. A keyword you added in Apple Photos yourself stays.
- Once Protos has written a keyword, the keywords in Apple Photos decide. If you take the keyword away in Apple Photos, the tag goes from Protos after the next **File ▸ Update from Apple Photos**.

## What Protos cannot write

Apple Photos gives other apps no way to write some of what Protos knows. Where an album can carry the information, Protos writes an album instead, in a folder named Protos at the top of Apple Photos' albums. Everything else stays in Protos.

| What | Written to Apple Photos? | Album that stands in |
|---|---|---|
| Face names, and which face belongs to which person | No. Apple Photos lets no other app write its People. | Each named person's album in the **People** folder inside the **Protos** folder |
| A video's rotation | No, not as an edit. Photos are rotated as an edit. | **Videos to Rotate Right**, **Videos to Rotate 180°** or **Videos to Rotate Left** in the Protos folder |
| Face regions | No | None |
| A Smart Album | Its name and place only. Apple Photos lets no other app make or fill one, so the rule stays in Protos. | None. Duplicate it as an album, then choose **Add to Apple Photos…**. |
| An AI Album | No | None. Duplicate it as an album, then choose **Add to Apple Photos…**. |
| An album you made in Protos | Only once you choose **Add to Apple Photos…** for it | None needed |
| An empty folder of yours | No, only a folder that holds something written | None |
| Place names | No; Apple Photos works them out from the place, which is written | None |
| Data Quality corrections with no field in Apple Photos, such as camera kind, white balance and estimated age | No | None |
| Protos's own analysis: scores, text read from photos, embeddings, rankings and review answers | No | None |
| Duplicate groups, Similar Shots groups, trips and rankings | No | None |
| Changes to photos in shared albums | No. Apple Photos doesn't let other apps change those photos. See [Photos in shared albums](write-back.md#photos-in-shared-albums). | None |
| Edits to the pixels other than a rotation | No | None |
| A library other than the System Photo Library | No | None |

### <a id="albums-that-stand-in-for-what-photos-cannot-take"></a>Albums that stand in for what Apple Photos cannot take

Protos fills these albums when you write changes:

- A person's album, in the **People** folder inside the **Protos** folder: one album for each person you named. See [Write person albums to Apple Photos](people.md#write-person-albums-to-apple-photos).
- **Videos to Rotate Right**, **Videos to Rotate 180°** and **Videos to Rotate Left**, in the **Protos** folder: a video you turned in Protos goes into the album for the turn it needs. Turn it in Photos with **Image ▸ Rotate Right** or **Rotate Left** (twice for 180°). The review line's tooltip says so. If you delete one of these albums, the next write that needs it makes it again.
