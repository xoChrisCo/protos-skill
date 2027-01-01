# Scores and Colors

> The Library sidebar's score rows: the Apple Photos Qualities, the colors Protos measures and White Balance, and how to narrow any score to a range.

Applies to Protos 1.0.

The score rows of the Library sidebar measure each photo: **Apple Photos Qualities** holds the scores Apple Photos computes, and **Colors** holds the measures Protos computes from the pixels. Both are sections of the sidebar in the **Library** tab. You narrow most of these rows to a range of values, and the grid shows only the photos inside it. For the rest of the sidebar, see [The Sidebar](sidebar.md).

## Use a score row

### Narrow a score to a range

*Picture: A score row open in the Library sidebar: its histogram of the library's photos, with handles to keep only a range of scores.*

A score row, such as Overall Aesthetics or ISO, filters by a range of values. When you click a score row, these open under it:

- A line gives the range in words, such as "From 63 to 100".
- A histogram shows how the whole library spreads over the score. Bars inside the range are colored.
- A slider with two handles sets the range.

To set a range, drag across the histogram, drag the handles, or click a bar to take its range. To go back to the full range, double-click, or click **Reset Range** (the arrow button).

On a yes-or-no score from an AI run, the **⋯** menu by the histogram offers **Flagged**, **Not Flagged** and **Full Range**. On Hue, the menu lists color bands, from Reds to Pinks.

To hide the histogram, click the selected row again. The range stays applied while the histogram is hidden, and a "Show Histogram" row under the score row brings it back.

A plain click on a score row also sorts the grid by that score, highest first, and starts at the top. **Low Light**, **Blurry** and **Badly Exposed** start with the lowest, hue rows start at red, and **White Balance** starts with the photos farthest from neutral. To choose another order, use **View ▸ Sort By**. See [Sort the grid](sorting.md#sort-the-grid).

### Open the full histogram

To see a score's histogram at full size, click the expand button by its histogram, or choose **View ▸ Sidebar Row ▸ Show Full Histogram**. A sheet opens for that score, and you can resize it.

- The top of the sheet says how many photos are measured and how to read the score.
- **Bins** sets the number of bars: 12, 24, 48, 96, 192 or 384.
- To change the range, type in the from and to fields, click **Reset Range**, or ⌥-click a bar. An ⌥-click moves the nearer edge of the range to that bar.
- When you point at a bar, the sheet shows its photos, lowest first.

To keep the new range, click **Done** or press Return. To put the range back as it was when you opened the sheet, click **Cancel** or press Esc.

For one photo, Info shows each score with a marker on the library's histogram and "Higher than N % of the library". See [Info](browsing.md#read-a-photos-info).

## <a id="apple-photos-qualities"></a>Apple Photos Qualities

Apple Photos computes 32 measures for every picture, and 25 of them show as **Apple Photos Qualities**:

*Picture: The full histogram sheet for one score: every bucket of the library's photos, with From and To to set the range exactly.*

Overall Aesthetics, Curation, Iconic, Composition, Lighting, Interesting Subject, Subject Choice, Framing, Subject Sharpness, Lively Color, Color Harmony, Background Blur, Perspective, Symmetry, Patterns, Reflections, Post-Processing, Camera Tilt, Noise, Failed Shot, Intrusive Object, Low Light, Immersiveness, Action and Wallpaper Suitability.

You can narrow each of these rows to a range. See [Narrow a score to a range](#narrow-a-score-to-a-range).

The section also holds **Blurry**, **Badly Exposed** and **Timing**, three more of the 32 measures, and **Closed Eyes**. To find photos that are blurry or out of focus, click **Blurry**. When you click Blurry or Badly Exposed, the grid shows every photo, worst first.

Apple does not document what most of the scores mean, and the names are Apple's. To learn what a score means, look at its histogram, which shows how your library spreads over the score, and sort by the score to see its highest and lowest photos. Info shows the same scores for one photo, and where that photo stands in the library.

When you point at the section header, a ⋯ button appears. Its **Sort By** orders the rows by Name or Photo Count, and **Reset All Ranges** puts every range back to its full span.

## <a id="colors"></a>Colors

**Colors** holds measures that Protos computes from the pixels: Brightness, Hue, Saturation, Warmth, White Balance, Colorfulness, Dominant Color Hue, Dominant Color Saturation, Dominant Color Brightness, Red Channel, Green Channel, Blue Channel and Dominant Colors. The Dominant Color rows and the three channels measure the color that covers most of the photo. Protos computes them on your Mac, in the background, from small copies of your photos, and sends nothing anywhere.

Until the first measuring run finishes, the rows are dimmed and their tooltips say "measuring colors", and the status bar shows "Measuring Colors" with a count. Later runs add new photos while you work.

You can narrow every row except **Dominant Colors** to a range. See [Narrow a score to a range](#narrow-a-score-to-a-range).

**Dominant Colors** opens a grid of swatches instead. Click the colors you want. The **Covering** pop-up menu sets how much of the photo your colors must fill together: Any Amount, At Least a Third, At Least Half or At Least Three Quarters. A photo that splits more evenly between your colors sorts higher.

### <a id="white-balance"></a>White Balance

**White Balance** is a row in **Colors**, after Warmth. It shows how far the light in each photo leans from neutral gray, measured on the photo's near-gray areas. Warmth measures the color of the whole photo, while White Balance reads only those near-gray areas. A warm reading is not a fault: a sunset or candlelight reads warm because the light was warm.

Protos measures every photo from its pixels on your Mac, without a model. A background task named "Measure White Balance" takes minutes for a whole library, and then keeps up with new and edited photos.

The row has two histograms. **Temperature** runs from cooler to warmer, −30 to +30. **Tint** runs from greener to more magenta, −20 to +20. 0 is neutral and has a line in the middle. Photos past either end share one end bar, such as "+30 or More", so a photo can measure more than +30.

To find photos that lean one way:

1. Click **White Balance** in **Library ▸ Colors**. The two histograms open under the row.
2. Drag a range on either histogram, or click bars. The grid narrows on both scales at once, and the Filter Bar names each narrowed scale, such as "Temperature +10 to +30 · Tint −5 to +5".

For a ready-made range, open the **⋯** menu by either histogram. The menus offer these ranges:

| Scale | Ranges |
|---|---|
| Temperature | **Warmer · +10 or More**, **Cooler · −10 or Less**, **Near Neutral · −5 to +5**, **Full Range** |
| Tint | **More Magenta · +5 or More**, **Greener · −5 or Less**, **Near Neutral · −3 to +3**, **Full Range** |

The row's Sort menu offers **Farthest from Neutral First** (the default), **Closest to Neutral First**, **Warmest First**, **Coolest First**, **Most Magenta First** and **Greenest First**.

Info shows one photo's reading as "White Balance  Temperature +18 · Tint −4". A photo with no near-gray area shows "No neutral area: the scene's own color". Info says "Likely a color cast" only when Temperature is +55 or more, or −55 or less, on a photo that has a near-gray area.

Screenshots, documents, drawings and black and white photos show "Not Applicable". Protos leaves them out of the scales and the count. To see them, click the **Not Applicable** button by the histograms, which shows their number.

Before any photo is measured, Protos shows "White Balance Not Measured Yet" with a **Measure Now** button. While some photos are still unmeasured, the grid's footer says how many, and offers **Measure the Rest** when the task is waiting or paused.
