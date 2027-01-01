# Classify Recipes That Ask a Vision Model

> What Visual Notes, Candid or Posed, Occasion, Indoor / Outdoor, Screenshot Kind, Horizon, Art and Subject or Bystander give you, and what to watch for.

Applies to Protos 1.0.

A Classify recipe puts each photo, or each face, in one of a few named classes, such as Indoors or Outdoors. The built-in Classify recipes are in **AI Studio ▸ Recipes**. Each one asks a vision model (a model that reads pictures) on your Mac, unless you connect a model server. See [Models](models.md).

## How a Classify recipe answers

Each photo gets the class that fits best, and Protos also keeps how likely every class was. You see the answers in the recipe's AI Album, in Info and in filters. Where a recipe does not apply to a photo, the answer is Not Applicable. To run a recipe, see [Run a recipe](recipes.md#run-a-recipe).

## Visual Notes

Visual Notes separates memories from notes taken with the camera: cabling, a serial plate, a parking level, a shelf tag, a whiteboard, a receipt or a document. Each photo is a Memory or a Visual Note. Use it to find the photos you can clear out.

In a test on 60 photos answered by hand, Visual Notes matched 97 %.

## Candid or Posed

Candid or Posed says how a photo of people was taken. The classes are Candid, Posed, Selfie and Group Portrait. It reads photos with people in them (the [query](shipped-queries.md) **Photos with People**). A photo with no people is Not Applicable.

Candid means people caught unaware or mid-action. Posed means one or two people posing for someone else's camera. Selfie means taken by someone in the photo. Group Portrait means a posed group.

In a test on 60 photos labeled by hand, Candid or Posed was right on about 82 %.

## Occasion

Occasion says what occasion a photo is from: Birthday, Wedding, Holiday, Christmas, Celebration, Concert or Event, Sport or Everyday. Holiday means a trip away from home, not a public holiday.

Occasion is the weakest of the built-in Classify recipes. It is wrong about half the time. For what people were doing, [Activities](recipes-describe.md#activities) works better.

## <a id="indoor-outdoor"></a>Indoor / Outdoor

Indoor / Outdoor says whether a photo was taken Indoors or Outdoors. Inside a building, a vehicle or any other enclosed space is Indoors, even when a window shows the outside. Screenshots and documents are Not Applicable.

## Screenshot Kind

Screenshot Kind sorts screenshots by what they show: Chat, Social Post, Map, Ticket or Pass, Order or Receipt, Code, Meme, Article, Settings or Other. It reads the photos Apple detected as screenshots (the query **Screenshots**).

The screenshots it calls Ticket or Pass feed Tickets & Passes, which reads only those. See [Tickets & Passes](recipes-describe.md#tickets-passes).

## Horizon

Horizon finds photos that are not level. The classes are Level, Slightly Tilted and Badly Tilted. The model judges from the horizon, the sea or a lake, and lines that should stand straight up: walls, doors, poles, trees and the edges of buildings. Close-ups, deliberately angled shots and photos turned on their side are Not Applicable.

## <a id="art"></a>Art

Art finds photos of artworks and sorts them by kind: Ceramics, Drawing, Embroidery and Textile, Painting, Sculpture, Street Art and Murals, or Other. Other holds the rest, such as a mosaic or stained glass. Run [**Embed Photos**](embeddings.md) first. Art runs on all photos, but asks the model only about those whose embedding reads as an artwork, a small share of a library, and those **Embed Photos** has not read yet. The rest are Not Applicable.

A photo with no artwork is Not Applicable, and so is a child's art, a poster, an advertisement, a plant pot or ordinary decor. A photo that [Kids' Art](recipes-describe.md#kids-art-and-keepsakes) says a child made stays out of Art's album, whichever of the two ran first.

## Subject or Bystander

Subject or Bystander says what part each named person plays in a photo: its Subject, a Companion of the subject, or a Bystander in the frame by chance. **Analytics ▸ Person ▸ Subject or Bystander** and **Library ▸ People ▸ Named Person ▸ As the Subject** use it.

For each named person, Protos draws a red box on their face and asks the model about that person. The model sees the whole photo with the red box, with nothing cropped or dimmed. Subject means the photo is of them, alone or as one of the people it is of. Companion means they are with the subject and in the picture, but not what it is of. Bystander means they are in the frame by chance. A photo counts as Subject when anyone in it is its subject, so group photos have several subjects.

A face is Not Applicable when the person in the red box cannot be made out. The recipe runs best on Qwen3.5 27B, which needs about 18 GB of memory. On a Mac that can't hold that model, Qwen3-VL 4B keeps nearly every subject, but finds a third of the bystanders instead of two thirds.

## <a id="in-sql"></a>Where the answers are stored

For each photo and run, a recipe stores one `ai_class` row per class, with that class's probability. A recipe about a face uses `ai_face_class` instead. `version_id` points to the run in `ai_version`.

Subject or Bystander also keeps `ai_face_role`: one row for each named face, with the newest run's `role` (NULL for Not Applicable). Analytics and the Library row read it.
