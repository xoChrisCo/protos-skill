# Models

> Download the models that run recipes, search and AI Helpers on your Mac, see what fits, and connect Ollama or LM Studio.

Applies to Protos 1.0.

Models are the files that do the work behind recipes, search, faces and AI Helpers. **AI Studio ▸ Models** lists them, shows how much disk and memory they take, and downloads them. You need a model to run a recipe or to search by meaning. A model runs on your Mac: you download it once, over the internet, and then it reads your photos on your Mac. The exception is a model server that you connect yourself; see [Use a model you already have in Ollama or LM Studio](#use-a-model-you-already-have-in-ollama-or-lm-studio).

*Picture: AI Studio's Models list: the models Protos can run, with their size and whether each is downloaded.*

The list of models changes between versions, so this page names kinds of models, not a fixed list. **AI Studio ▸ Models** always shows the models of your version.

## Find your models

Choose **Go ▸ AI Studio** (⌘3). In the sidebar, **Models** opens into **Embedding Models**, **Vision and Language Models** and **Built In**, and each of these opens into its models. A group with no models is left out. **Models** and each group show a count.

| Group | What its models do |
|---|---|
| **Embedding Models** | Read photos, faces and words and give each a set of numbers, so Protos can tell what looks or means alike. Search and "more like this" use them. |
| **Vision and Language Models** | Read a photo or its metadata and answer a recipe in words. They include vision models, text models and a model server's models. |
| **Built In** | Part of macOS. Their **Size** reads "Built in", and there is nothing to download. |

To see a table of models, click **Models** or one group. To sort, click a column heading. The columns are:

| Column | What it shows |
|---|---|
| **Model** and **Kind** | The model's name and kind. |
| **Size** | The download in GB, and a bar against the largest download in the catalog. A built-in model has no bar. |
| **On This Mac** | For example Downloaded, Not downloaded, Queued, Downloading, Paused, Download failed, Built in or On the model server. |
| **Fits This Mac** | Whether the model fits in the memory your Mac lets a model use. A model that does not fit stays in the table. |
| **Used By** | The recipes that run on the model. |

Above the table, **Show** switches between **All Models** and **Downloaded**, and **Search Models** filters by name, kind and group. The Models page shows only the table; a group's page also has an introduction above it.

To open a model's page, click the model in the sidebar, or double-click its row. The page shows the model's card, with its **Download** button or its **⋯** menu, and its facts.

## See memory, storage and fit

**AI Studio ▸ This Mac** is the row after **Models**. Its page has four sections:

| Section | What it shows |
|---|---|
| **Memory** | The memory available now, out of your Mac's total, with **In Memory** and **Unload All**, which frees every loaded model. A model in use is freed when its run ends. |
| **Storage** | The disk and what the models take of it, with **Downloaded**, the count of downloaded models. **Manage in Settings…** opens **Settings ▸ Models**. |
| **What This Mac Can Run** | Which models fit and how fast they will be. See [Model Speed on This Mac](model-speed.md). |
| **Model Server** | Shown once you connect a server or Protos finds one running. |

## Download a model

1. Open the model's page: double-click its row in **AI Studio ▸ Models**.
2. Click **Download** on the card. The card shows the download's progress.
3. When the download ends, Protos checks the model on its own. The check shows as **Checking <Model>…**, and when it passes the card reads **Downloaded**.

While the model downloads, **Pause** keeps what has arrived, and **Resume** carries on. The round **Stop** button asks first, because it deletes the part that arrived.

A download never leaves less than 2 GB free. If queued downloads need more room than is free, the **Storage** section of **This Mac** says how much more. If a model needs more memory than your Mac lets a model use, Protos asks first: the alert is titled "Does Not Fit This Mac" and offers **Download Anyway**.

The program that runs the models is part of Protos itself, so a model needs only its download. The check after the download confirms that the model loads and answers on this Mac. If it fails, the message reads "<Model> didn't pass its check on this Mac". Choose **Check Again** in the card's **⋯** menu, or **Try Again** where the message appears.

If LM Studio or the Hugging Face cache on your Mac already holds the model, you can use those files instead of downloading it. Choose **Use a Copy You Already Have…** in the card's **⋯** menu, then the model's folder. The copy must be complete and the same version that Protos uses. The files stay where they are, and the menu shows **Stop Using** in place of **Delete…**. To look for several models at once, choose **Find Models in a Folder…** in **Settings ▸ Models**.

## The main button on a model's card

The main button on a downloaded model's card depends on the model:

- The search model (SigLIP 2) comes in sizes. Larger sizes match finer detail but take longer to embed your photos. A size shows **Use for Search…**, **Switching** with a percent, or **In Use**. See [Choose the size search uses](embeddings.md#choose-the-size-search-uses).
- Other models that recipes run on have no main button. Start a run from the recipe's own page.

Recipes pick a model in their Run dialog. See [Recipes](recipes.md).

In the Run dialog, a model you have not downloaded shows "Needs <Model>, a one-time ~N GB download" and the default button reads **Download and Run**. The **Options** disclosure holds the other settings, and the model choice when the recipe's recommended model is chosen.

## Load, verify or delete a model

A downloaded model's card has a **⋯** menu with these items:

| Item | What it does |
|---|---|
| **Show in Finder** | Shows the model's files. |
| **Load**, **Unload** | Keeps the model in memory, or frees it. **Unload All** on the **This Mac** page does this for every model at once. |
| **Check Again** | Checks that the model loads and answers on this Mac. Dimmed while a check is running or a task uses the model. |
| **Verify Files** | Checks that the files are complete. |
| **Download Again…** | Downloads the model again. |
| **Delete…** | Frees the disk. You can download the model again later. |

**Delete…** is dimmed for the search model size your library uses now. To delete it, switch search to another size first.

**Settings ▸ Models** has the same housekeeping for every model in one place: a **Weights** block (the model files) with the Models folder, and a **Downloaded Models** list with a **Load** setting for each model that decides when it loads automatically. **Verify All** and **Delete All Models…** are in the **⋯** menu under the list. It also holds the AI Helpers model. See [AI Helpers](ai-helpers.md).

## Read a model's facts

A model's page lists its facts, and the info button on its card opens the same facts in a sheet: **About**, **Identity**, **Architecture**, **Needs** (disk, memory and whether it fits your Mac), the speed measured on your Mac, the recipes that use the model and where it runs. **Copy as JSON** copies every value.

## Use a model you already have in Ollama or LM Studio

You can run recipes on models that Ollama, LM Studio or another local model server already holds, so you do not download them again.

1. Open **Settings ▸ Integrations** and find **Model Server** under Services.
2. Type the server's address, for example `http://localhost:11434/v1` for Ollama. LM Studio uses port 1234. To use a server on another computer, also turn on **Allow a server on another computer**, which appears under the address, and confirm.
3. Click **Connect**. If a server is running on your Mac, a button named **Use** and the server's name fills the address in for you.
4. If the server asks for a key, add an **API Key**. The field appears once you connect to a server on another computer, or to a server on your Mac that asks for a key. The key is kept in your keychain and sent only to that address.

The server's models then appear in **AI Studio ▸ Models** under **Vision and Language Models**, with the server's name. Their cards read, for example, "In Ollama", or **Not Running** when the server is down. The server keeps the model, so there is nothing to download, delete or verify. The ⋯ menu offers **Load**, **Unload** and **Manage in Settings…**.

To forget the server, click **Disconnect**. The server's models leave AI Studio.

### What a model server receives

Recipes you run on a server's model send it their photos and metadata. A server on your Mac keeps them on your Mac. A server on another computer receives the photos you run recipes on. By default, an address on another computer does not connect. If you turn **Allow a server on another computer** off again, that server's models show **On Another Computer** and cannot run.

Score and Classify recipes need the model to say how sure it is. A server that cannot do that can run Describe recipes only.
