# Unnamed Faces

> Put names to faces that no one has named yet, with suggestions from the faces you named before.

Applies to Protos 1.0.

Unnamed Faces shows a grid of face crops for people no one has named yet, so you can put names to them. It is the **Data Quality ▸ Unnamed Faces** row in the Library sidebar. Named faces let you search and filter by person. Faces and their groupings come from Apple Photos.

**Names you give faces stay in Protos; they don't sync to Apple Photos.** Apple Photos lets no other app write its People. Instead, when you write changes, Protos fills an album for each named person in the **People** folder inside the **Protos** folder in Apple Photos; see [What Protos cannot write](write-back-reference.md#what-protos-cannot-write).

*Picture: The tool for naming faces: faces that have no name yet, with the name Protos suggests for each.*

For how Approve, Decline and Best Guess work, see [How Data Quality Works](data-quality.md).

## Unnamed Faces

**Data Quality ▸ Unnamed Faces** lists faces with no name from Apple Photos and none from you. Sidebar search also finds the row as Name Faces or Face with No Name.

1. Select **Unnamed Faces**.
2. Name each face in one of these ways:
   - Drag faces onto a person in the bar, or select faces and press that person's number key.
   - For passers-by and others you will not name, click the **Stranger** answer button. The faces leave the list.
   - For something that is not a face, choose **Tool ▸ Name Face ▸ Not a Face**.

**View ▸ Group By** offers Suggested Name, Similar Faces, Day and None. Similar Faces are groups of two or more faces that Apple Photos found, headed by the years of their photos.

All the fixes under Unnamed Faces show their faces in the same Suggested Names grid.

### Name a face with Best Guess

While one face is selected, the bar's Best Guess answer buttons hold up to three people from the fixes, surest first, each with its percentage, and then people you use most. To give a person to faces, drop the faces on that person's answer button, or press its number key. **⋯ ▸ Best Guesses** sets how many of these answer buttons show.

### Suggested Names

**Suggested Names** compares each unnamed face with the faces you named and offers up to three people, surest first. The percentage shows how often Protos was right on your own named faces: Protos hid each name you gave, in turn, and counted how often the fix guessed the name again.

1. Select **Suggested Names**.
2. Read the chip on each face, for example "Ben 92 %".
3. Answer each face in one of these ways:
   - If the name is right, click **Approve**, or press Y.
   - If the name is wrong, click **Decline**, or press N.
   - To give another person, press that person's number key.

When you click **Update Suggestions**, a decline also applies to similar faces in photos taken within three hours. A declined name is not suggested again for that face. The face stays where it is, and its chip changes at once to the next best person. When no other person is left, the chip reads "No Other Name" and the face is listed under Declined. To decline a suggestion for one face, or to restore a declined one, right-click the face.

Only **Stranger** and **Not a Face** take a face out of every fix.

### Who They're With

**Who They're With** looks at the names on faces in photos taken within three hours. If many of those photos name one person, or name people that person is often photographed with, Protos suggests that person. Nobody already named in the face's own photo is offered. The chip reads like "Ben 92 %", and its info button gives the reason, such as "named in 3 of 5 photos around it" or "with Kari in 14 photos".

### Same Event

**Same Event** matches the clothing of an unnamed person to people you named in other photos from the same twelve hours. The chip's reason reads "same clothes as Ben, same day". It needs **Embed Full Body** (a recipe in **AI Studio ▸ Recipes**) to have run on your photos, and until then the row shows an empty circle. A decline also reaches faces in the same clothes.

### Face Not Visible

**Face Not Visible** suggests who a person is when Apple Photos saw their body but not their face, for example someone turned away. It matches the clothes against people you named whose face was seen, and it is surer when that person was named close in time. It also needs Embed Full Body. A name you approve here stays in Protos too; Apple Photos' People never gets it.

### Ruled Out by Dates

**Ruled Out by Dates** lists names that the other fixes would have suggested, but that a person's life dates rule out: the photo was taken before the person was born or after the day they died. The chip reads "Not Ben", with the reason "born 2016, photo 2012".

- **Approve** (or Y) rules the name out for that face in every fix.
- **Decline** (or N) says the dates are wrong here, and the name becomes possible again.

Neither answer carries over to other faces. The row needs life dates. To add them, see [Set a person's birth and death dates](people.md#set-a-persons-birth-and-death-dates). With nothing ruled out, the grid offers **Add Life Dates…**.
