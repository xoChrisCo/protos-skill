# AI Helpers

> Describe what you want in plain words, and a language model on your Mac writes the SQL or the filters for you.

Applies to Protos 1.0.

An AI Helper writes something for you from a description. It is the purple wand beside the field it writes, in Data Studio's SQL editor, the Filter Builder and the Global Filter setting, and at the end of the Filter Bar in the Library and Analytics. Use it when you know what you want to find but not how to write the SQL or set the filters. It can write a SQL query, a set of filters or a Global Filter condition. A language model on your Mac does the writing.

*Picture: Data Studio's SQL editor with the purple wand beside it clicked: the popover asks for a description, here “Pepper at the beach, sharpest first”, and has a Write SQL button.*

In Data Studio, the Filter Builder and the Global Filter setting, the helper only fills the field. In the Filter Bar, it applies the filters at once, and Undo puts the old ones back.

## Where to find an AI Helper

| Place | Wand title | Button | What you do next |
|---|---|---|---|
| Data Studio's SQL editor | Write SQL from a question | Write SQL | Click **Run** to run the query. |
| Filter Builder | Write Filters from a Description | Write Filters | Click **Apply**. |
| Filter Bar | Write Filters | Write Filters | The filters apply at once. |
| **Settings ▸ General ▸ Global Filter**, beside the Condition field | Write the Condition | Write SQL | Click **Apply**. |

Two menu items open the wand without the mouse: **Filter ▸ Write Filters from a Description…** and **Query ▸ Write SQL from a Description…**. Both use ⇧⌘L.

## Write from a description

1. Click the wand, or press ⇧⌘L.
2. In the popover, describe what you want in the **Question** field. For example "my dog at the beach in 2023, sharpest first" for a query, or "only photos taken after 2000" for a Global Filter.
3. Check the **Model** pop-up. It starts as **Best Available**.
4. Press Return, or click the write button.
5. Watch the status line. It shows the phases while the model works, and the popover closes when the write is done. It stays open with a line such as "Written by Qwen3.8 27B in 41 s, after 1 retry" when there was a retry, another model took over or no photos match.

To start a new line in the **Question** box, press Shift-Return.

To stop a write, press Esc. The field stays as it was.

If a model cannot answer, the write button is dimmed and says why. With no downloaded model, the reason reads "No language model on this Mac". Download one in [Models](models.md), or use Apple's built-in model where your Mac has one.

## Keep the condition you have

In the Global Filter's helper, if you put SQL in your description, in backticks or a fenced block, the helper keeps it as your current condition and adds what you ask for with AND. It also keeps the condition already in the field, or SQL you pasted as plain text, and combines it with the answer by AND, unless your words replace it. For example, "`year > 1994` and funnier than 80" keeps `year > 1994` and adds a test on `photo.funny`. In Data Studio, a write replaces the text of an unsaved query.

## When a recipe has not scored your library

If your description names an AI score, and that recipe has not run on this library, the filter and Global Filter helpers do not retry. They say "Sensitive Photos hasn't scored this library yet. Run it in AI Studio, then ask again." (with the recipe's own name). Run the recipe in AI Studio, then ask again.

## What happens when an answer fails

The helper checks every answer before it fills the field. Each helper has its own check, such as a SQL query that has to run. When a check fails, or the answer cannot be read, the helper sends the model what went wrong and asks again. The status line reads "Fixing an error (1 of 3)…".

The helper retries as many times as the **Retry** setting allows. If it still fails, the line says so, for example "This SQL still doesn't run after 3 retries", and gives the error.

If the Best Available model fails to load, the helper tries the next usable one and says which "couldn't load".

## Choose the model and the retries

Open **Settings ▸ Models** and find **AI Helpers**:

- **Model** is the model every helper writes with. **Best Available** picks the most capable language model that runs on your Mac, and the pop-up shows which model that is now. A model that cannot run shows dimmed with the reason, such as "Does Not Fit".
- **Retry** is how many times a failed answer goes back to the model, from 0 to 5. 0 turns retries off. The default is 3.

Each helper's own **Model** pop-up changes the same choice, so a model you pick there is used by every helper. Both settings are listed in [Settings Options](reference-settings.md).

## Use a chatbot instead

The wand's **⋯** menu has two ways to use another tool:

- **Copy Context for AI** copies a prompt with everything a chatbot such as ChatGPT needs to write the same thing. It sends nothing anywhere; the text stays on your clipboard until you paste it.
- **Paste Answer from AI** takes the chatbot's reply from the clipboard, checks it and puts it in the field. In the Filter Bar, the pasted filters apply at once.

If you use Claude, the Protos skill gives it the whole help, the database schema and the command-line reference. Claude can then answer how-to questions with the app's own labels and write SQL for Data Studio and conditions for the Filter Builder. The skill is free and works only with Claude; ChatGPT and other chatbots keep using **Copy Context for AI**. Get it at [protos.photos/ai](https://protos.photos/ai.md#skill).

The same menu has **Undo**, with the button's word, such as **Undo Write SQL**, which puts back what the field held before the helper wrote, in the filter and Global Filter wands. In Data Studio, use **Edit ▸ Undo** (⌘Z). **AI Helper Settings…** in that menu opens **Settings ▸ Models**.
