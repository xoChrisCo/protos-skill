# Model Speed on This Mac

> See which models fit your Mac, how fast they will run, and how to time them on your own photos.

Applies to Protos 1.0.

Protos estimates how long a model will take on your Mac before you run it, and replaces the estimate with a measurement once the model has run. Both are in **What This Mac Can Run**, on **AI Studio ▸ This Mac**. Whether a model fits depends on your Mac's memory; how long a run takes depends on its speed. Look at this section before you download a big model or start a long run.

*Picture: AI Studio's This Mac page: this Mac's memory and storage, and What This Mac Can Run, with the largest model that fits and the ones that do not.*

Protos has three ways to measure your Mac. Most people need none of them, because the estimates are enough:

| Tool | What it times | How long it takes |
|---|---|---|
| [Measure](#measure-your-macs-memory-and-gpu) | Your Mac's memory and GPU speed | A few seconds |
| [Benchmark Models](#time-your-models) | The models you downloaded, on 12 of your photos | About 1 to 3 minutes a model |
| [Benchmark This Mac](#time-the-embedding-steps) | The embedding recipes, on up to 96 photos or faces | Shown on the page |

## See what fits

**What This Mac Can Run** lists:

| Item | What it shows |
|---|---|
| **Memory for a Model** | How much memory macOS lets one model use on your Mac, out of the Mac's total, and the chip. |
| **Memory and GPU Speed** | A measurement of your Mac, or "Not measured". |
| **Largest That Fits** | The biggest recipe model that fits, as a link to its card, with the memory it needs. |
| **Tight Fit** and **Does Not Fit** | The models that barely fit or do not fit, with links. |
| **Measured** | How many downloaded models have been timed on your Mac, and when the last one was. |

A model that does not fit stays in the list. When you try to download one, Protos warns you first. See [Models](models.md).

## What happens when a model does not fit

Every built-in recipe and the AI Helpers run on a Mac with 8 GB of memory. When a recipe's own model needs more memory than your Mac has, the recipe uses a smaller model that fits, and prefers one you have already downloaded. The smallest is Qwen3-VL 4B. The **Model** column in **AI Studio ▸ Recipes** names the model the recipe will use, and its tooltip names the model that was too big. A model you chose yourself is never swapped; if it does not fit, the run says so.

## Estimated and measured speeds

Until a model has run on your Mac, its speed is an estimate, tagged "inferred". Protos takes the model's time on a reference Mac, named on the page, and scales it to your Mac. After a run or a benchmark, the numbers show the real time and are tagged "measured". Every run adds to the measurements. The footer of the section says "Estimated until a model has run on this Mac."

Estimates appear in the Run dialog and in Show Info on a model's card. A model's card says "No data yet" until the model has run on 5 or more photos or you benchmark it.

## Measure your Mac's memory and GPU

1. Open **AI Studio ▸ This Mac**.
2. In **What This Mac Can Run**, click **Measure** next to **Memory and GPU Speed**, or choose **Run ▸ Measure Memory and GPU Speed**. After a few seconds, the result shows the figures and the day they were measured.

After a measurement the button reads **Measure Again**, and after a failure **Try Again**. A result marked "measured before an update" is out of date, so measure again. You do not need this measurement once models have run.

## Time your models

**Benchmark Models** runs a model on 12 of your photos, once for each kind of recipe: Score, Classify, Describe, and a question on metadata alone. Nothing leaves your Mac.

1. Choose **Run ▸ Benchmark Models…**, or click **Benchmark Models…** in **What This Mac Can Run**. Both open **This Mac**, and both are dimmed until a model is downloaded.
2. Select the models to time. The sheet selects the ones not measured yet, and **All Models** selects every one that can be timed. A model that does not fit, or has not passed its check on this Mac, is dimmed and says so.
3. Check the estimate under the list: about 1 to 3 minutes for each model, plus a few seconds to measure the Mac first.
4. Click **Benchmark**. The benchmark runs in Background Tasks.

The benchmark runs alone. If other tasks are running, the button reads **Add to Queue**, and the benchmark waits for them. While the benchmark runs, the button reads **Show Benchmark Task**, which opens Background Tasks (⌘9). The sheet blocks the run, with a reason, when Low Power Mode is on or the Mac is running hot. On battery, the results say so.

## Time the embedding steps

Embedding recipes have their own estimates, set in **Settings ▸ Benchmark**. To open it, choose **Run ▸ Benchmark This Mac…**; the command does not start a run.

| Item | What it does |
|---|---|
| **Scale Estimates By** | **Your Benchmark** uses a timing of your Mac on your photos. **Estimated** uses the memory and GPU measurement. |
| **Run Benchmark** | Times each embedding recipe and size on up to 96 photos or faces. The page gives the time it takes on your Mac. For timings you can trust, plug your Mac in and close other apps first. |
| Result | A multiple of the reference Mac's time, for example "2.0× as long". **Each Recipe and Size** opens the individual timings. |
| **Run Again** | Repeats the benchmark. If other apps were busy while it ran, the timing may be longer than it should be; Protos then marks it "not in use" and leaves it out of the estimates. |

You can close Settings while the benchmark runs. See [Embed and Match](embeddings.md) for the recipes.
