# Fine-Tune

> Answer a few questions about your photos so a model fits your library, for Data Quality problems and for the Sensitive Photos and Old Prints recipes.

Applies to Protos 1.0.

Fine-Tune fits a model to your photos by asking you a few questions. You answer, and Protos tests the new version on answers it kept aside. On a Data Quality problem, Protos keeps the new version only if it does better than the one in use. On a Score recipe, it keeps it if it does at least as well as the version that ships with Protos. Your answers train your own copy on your Mac; they never change Protos's weights, the trained part that ships with Protos. Afterward, suggestions such as which duplicate to keep or which way a photo is turned fit your taste better.

Fine-Tune works in two places, under two names that do the same thing. On some Data Quality problems, the menu item is **Fine-Tune…**. On the Sensitive Photos and Old Prints recipes, the button on the recipe's page is **Train**.

## Fine-tune a Data Quality problem

Some Data Quality problems depend on answers only you know, such as which copy you would keep. These problems offer Fine-Tune:

- **Clutter**: **Kinds**, **Larger Copy** and **Delete Suggestion** (the model behind Low Resolution's **Suggested for Deletion**).
- **Duplicates**: **Suggested Keeper**.
- **Wrong Date**: **Photo of a Photo**.
- **Rotated**: **Text Direction** and **Face Direction**.

Fine-Tune needs at least 12 answers. If one kind of answer has fewer than 10 examples, the screen warns you, for example "Only 6 answers say Icon, Logo or Graphic: too few to learn icon, logo or graphics well yet". For **Rotated** and **Delete Suggestion**, the **Approve** and **Decline** answers you gave on the fixes count too; **Suggested Keeper** and the **Clutter** kinds count only **Approve**. An answer with a note counts for half, because you were unsure.

To fine-tune one of them:

1. In the Library's Data Quality section, open the problem or one of its fixes.
2. Choose **Run ▸ Fine-Tune…**, or right-click the problem's row and choose **Fine-Tune…**. For a problem with one model, the item names it, for example **Fine-Tune Suggested Keeper…**. For a problem with several models, right-click its row: the **Fine-Tune** submenu has an item for each. **Run ▸ Fine-Tune…** starts only the one it names.
3. Answer the question on each photo. Review Photos opens on the photos the model is least sure about, and each photo asks one question, such as "Which copy would you keep?" or "Which way is this photo turned?". For a photo that does not fit, use **Not Applicable** (**Not Duplicates** for Suggested Keeper).
4. Answer as many photos as you like. A session asks up to 40 questions, and stops early when more answers would not help. When it stops, a done screen shows the result.

### Read the result

When the new version did better, the done screen reads, for example, "Suggested Keeper Can Improve", and shows how often the old and the new version agree with your answers, measured on answers kept aside. To put the new version in use, click **Update Suggestions**; the title changes to "Suggested Keeper Fine-Tuned". With **Done**, nothing changes. "Kept the Current Version" means your answers did not improve the model, or there were too few to tell.

### Start from the purple dial

When the model is unsure about many of a problem's photos, a purple dial appears on the problem's row. To start Fine-Tune from there, click the dial. The dial shows on at most two problems at a time. While it shows, the row's menu also has **Don't Suggest Fine-Tuning**.

### Go back to the default version

To go back to the default version, right-click the problem's row and choose **Reset Fine-Tuning**. Your answers are kept. If Protos updates the default version that your version was built on, Protos stops using your version and offers Fine-Tune again.

### When Fine-Tune is dimmed

**Fine-Tune…** is dimmed when the problem is already being fine-tuned, or when no unsure photos are left. The **Run** menu item is also dimmed while Update from Apple Photos runs.

See [Data Quality](data-quality.md) for how the problems and their fixes work.

## Train a Score recipe on your answers

A Score recipe gives each photo a number. Two of them, Sensitive Photos and Old Prints, can learn from your answers, so you can teach them where you draw the line. Sensitive Photos scores how explicit a photo is, in steps from 0 to 8, which [Sensitive Photos](recipe-explicit.md) lists. Training reads embeddings (see [Embed and Match](embeddings.md)). On these recipes' pages in AI Studio, the **Train It on Your Answers** section has a button for your answers and a **Train** button.

Before you can train, embed your photos and run the recipe once, because Protos picks the questions from the recipe's scores. To train, you need 48 new answers since the last training, covering at least three steps with 5 photos each. Until then, the bar says what is missing.

1. On the recipe's page, click **Answer 48 Photos…** in the **Train It on Your Answers** section. A review opens with a round of 48 photos: the photos the model is least sure about and from the steps it gets wrong most, plus a few low scores. The bar reads, for example, "Fine-Tuning “Sensitive Photos”", with the round number and how many you answered.
2. Answer each photo: approve the score, move the photo to the step it belongs to, or set it to 0.
3. For 48 more photos, picked from your answers so far, click **Next Round**. When a round ends, its screen offers **Done**, **Next Round** and **Train**.
4. Click **Train** in the bar. Training runs in Background Tasks.

### Read the training result

Protos keeps the new version only if it does at least as well as Protos's weights on answers it has not seen. The **Train It on Your Answers** section says "Right within ±1 on answers it never saw", with the share before and after, and "Kept" or "Not kept" with the reason.

For a kept version, **How It Answers** then reads, for example, "Your Version 1 · N %, up from M %".

### Buttons on the recipe's page

After a recipe has a run, the header shows **Show AI Album**, **Run…** and the **⋯** menu. The answer button and **Train** are in the **Train It on Your Answers** section. Once you have enough new answers, the answer button reads **Answer More Photos…**, and **Train** (**Train Again** after the first training) is highlighted. The **Train It on Your Answers** section shows your new answers as a ring, and your answers per step, with the steps that have too few answers in orange. The buttons are dimmed with a reason, such as "Embed Photos first" or "Run it once first".

### Switch or delete a version

In the **Train It on Your Answers** section, open **Versions**. Its table lists each version with its date, its answers and a score on your photos. To put another version in use, click **Use This Version**; Protos then scores the last run's photos again. To delete a version of yours, right-click it.

Training changes only the scoring model. For Sensitive Photos, the child check stays on.

## Where fine-tuned models are stored

Fine-Tune saves each changed model in your Protos database, one set for each library. Protos does not ship, upload or share them. Resetting or deleting a version leaves your answers in place.
