# Background Tasks

> Watch, pause, stop and reorder the work Protos does in the background, and see how the queue decides what runs.

Applies to Protos 1.0.

A background task is work Protos does while you keep using the app: running a recipe, downloading a model, updating from Apple Photos, exporting photos or preparing pages. The Background Tasks window lists these tasks. For the log of what the app does, line by line, see [Console](console.md).

*Picture: The Background Tasks window: what is running now, what waits in the queue, the idle tasks, and the tasks that finished.*

## Open the Background Tasks window

Choose **Window ▸ Background Tasks** (⌘9). You can also do one of these:

- Click the task indicator in the toolbar while it shows a pause symbol or an orange mark. See [Check tasks from the toolbar](#check-tasks-from-the-toolbar).
- Click the running-task part of the status bar.
- Choose **Window ▸ Show Running Tasks**.

Each library window has its own queue. The Background Tasks window shows the queue of the window in front.

## Read the task list

The list on the left has these parts:

| Part | What it holds |
|---|---|
| Now Running | One row that always shows the task running now. When that task ends and another starts, the row and its detail show the new task. |
| Running | The tasks running now. |
| Queue | Tasks that are waiting. Protos starts them from the top, but a task that can't start yet lets one below it go first. While the queue is paused, its first row says so. |
| Paused | Tasks you paused one by one. Shown while there is one. |
| Idle Tasks | What [**Run When Idle**](recipes.md#the-recipes-table) works on. These tasks start when your Mac is on power and has had no keyboard, mouse or trackpad input for 3 minutes. To start them without the 3-minute wait, turn on **Run Now**. Your Mac must still be on power. The switch stays on until you turn it off or quit. A task that is running is under Running. |
| Finished | Tasks that finished, were stopped or failed, newest first. They stay listed after you quit. |

Each row shows the task's name and a line such as "312 of 1 204 faces · 2.1 faces/s · 9 min left". To see a task's detail, click its row: progress, speed, the time left, facts about the task and its log.

If a task seems stuck, read its line. "Waits for Resume Queue" means that the queue is paused. "Paused at" on a recipe run means that the queue or that run is paused. "Waiting for the other tasks to finish" means that it starts by itself after them. When a model has spent 30 seconds on a photo, the run's detail says "still working" or "No response for" and the time. Protos restarts a silent model by itself, unless **Stop waiting** is **Never** in [Settings ▸ Background Tasks](settings.md#background-tasks).

If a recipe run says "Waiting for free disk space", less than 1 GB is free on the disk that holds your library's database. The run goes on by itself once 2 GB is free.

A failed task shows its error. To start it again, select it and click **Try Again** at the bottom of its detail. The button is dimmed for a task that failed before you last quit Protos. A failed recipe run offers **Retry** in its detail instead. A finished recipe run offers **Show Report**. Other tasks offer a next step, such as **Show in Library** or **Show in Settings**.

When a task you started finishes or fails while Protos is not in front, macOS shows one notification, if you allow notifications.

## Pause, resume, stop and reorder tasks

### Pause, resume or stop one task

Do one of these:

- In a running, queued or paused row, click its pause (or play) button or its stop button. The button acts on that row only.
- Select one task or several (click, ⌘-click, ⇧-click or ⌘A), then click **Pause**, **Resume** or **Stop** in the detail, or right-click for the same choices. **Run ▸ Pause Task** does the same.

A task you pause keeps its place in the order, and the next task starts. **Run ▸ Resume Paused Tasks** resumes all paused tasks.

**Stop** ends that task only. Protos asks first when a run of a recipe that asks a model has already done some work, when you stop a running update, **Compact Database** or a move of the models, and always when you stop two or more tasks. What a recipe run finished stays in its run. If the recipe asks a model, you can resume the run from the Finished list. To carry on any other recipe, run it again with **Only New** (**Only Unchecked** for Rotation Check).

### Change the order

To move a task, drag its row, or choose **Move to Top** (⌥⇧⌘↑), **Move Up** (⌥⌘↑), **Move Down** (⌥⌘↓) or **Move to Bottom** (⌥⇧⌘↓). These items are also in the Run menu.

### Pause or stop the whole queue

The toolbar has **Pause Queue** or **Resume Queue**, **Stop All** and **Clear Finished**. **Pause Queue** holds tasks except exports, **Run When Idle** turns and an update from Apple Photos that you asked for. A running task that cannot pause keeps running. A run you start yourself still runs. The menu bar has **Run ▸ Pause Queue** and **Run ▸ Stop All Tasks…**. To clear one finished row, choose **Remove from List**.

## How the queue decides what runs

A run you start yourself goes to the top and starts at once. That includes **Run** in the Run dialog, **Retry** on a failed recipe run and **Run All Steps**. If as many tasks are running as the **Run at once** setting allows, the running task lowest in the list gives way and goes back to waiting in the Queue. It is not paused: it starts again automatically at its place in the list when a task ends, and a recipe run carries on from the photos it already did. Only a task that can pause gives way. While Pause Queue is on, your run still starts, and a notice says the rest waits until you resume the queue. Tasks that the app starts on its own join the bottom of the Queue.

Other tasks start from the top of the Queue. Tasks of different kinds can run at the same time; tasks of the same kind follow each other, except that recipe runs go up to **Run at once**. Two kinds of task differ:

- **Update from Apple Photos** goes to the top of the Queue when you ask for it, but waits until nothing else runs, and nothing behind it starts until it ends. You cannot pause it.
- An export starts as soon as you ask for it, alongside recipe runs, even while they are paused. It waits only while Update from Apple Photos, an import, Compact Database or a benchmark is running, and its notice names that task.

How many tasks run at once, how often a failed answer is tried again and whether the Mac stays awake are set in [Settings ▸ Background Tasks](settings.md#background-tasks).

## <a id="restart-a-run-that-failed-because-the-model-changed"></a>When a run's model changes

A recipe run keeps its place when a model is checked again or the app is updated while the run is paused, stopped or failed. When you resume it, the run carries on if the model is the same and what answers has not changed. Its report then has a **Model Check** line that says the run went on after a new check or an update.

When the model itself was updated, Protos goes on by itself with a new run on the model you have now. The answers so far stay with the first run, and the new run asks about the remaining photos. A notice gives the reason, for example "Continued as Run 4: the model was updated".

A run on a model server stops when the server's model changed. It shows as failed, with an error that reads "<model> changed in <server>. Start a new run to use the model as it is now.", with both names filled in. Its detail offers **Start New Run…** in place of **Retry**. To start a new run:

1. Select the failed run in the Finished list.
2. Click **Start New Run…**. The old run ends and keeps the answers it already made, and the Run dialog opens for the same recipe or model.
3. Choose your settings and click **Run**. The new run starts.

## Check tasks from the toolbar

The task indicator sits at the leading end of the toolbar, before the sidebar button. It appears only when it has something to show:

| Indicator | What it means |
|---|---|
| A ring | Fills as tasks run. A spinner shows instead when no running task has a total. |
| A pause symbol | Pause Queue holds the tasks, or a task is paused. Click it to open Background Tasks. |
| A clock | Tasks wait their turn. Click it to open Background Tasks. |
| An orange mark | A failure you have not seen yet. Click it to open Background Tasks. |

While tasks run, click the ring to open a popover. Each task has a line with its name and percentage, a bar and a stop button. The stop button stops that task at once, without asking. If it was a run of a recipe that asks a model, you can resume it from the Finished list. Other tasks have to be started again.

## Read the status bar

The status bar at the bottom of the window names the running task, or a count such as "3 tasks running". Click it to open Background Tasks. It also counts prepared results that are out of date; see [Refresh results that are out of date](#refresh-results-that-are-out-of-date).

## Prepare Library

**File ▸ Prepare Library** gets the Analytics pages and Data Quality results ready in the background, so they open without waiting. It is one low-priority task that you can pause, and it starts only when no other task is running. It also queues itself after each update from Apple Photos. To redo every stage, hold ⌥ in the File menu and choose **Prepare Library Again**.

**Settings ▸ Background Tasks ▸ Prepare** chooses when this work happens: **While you use Protos**, **When the Mac is idle and on power** (the default) or **Only when you ask**. Protos must be open for automatic work to run. See [Settings](settings.md#background-tasks).

**Prepare Library** is dimmed while the library opens, during an update, while it runs, and when everything is up to date.

## Refresh results that are out of date

Data Quality results go out of date when your photos or library change. To refresh one, see [Refresh results that are out of date](data-quality.md#refresh-results-that-are-out-of-date).

The status bar shows how many results are out of date, for example "12 results out of date". Click it for a list grouped by Data Quality and Faces, each with its "As of" caption. To open a result, click its row. **Prepare Library** at the bottom of the list brings them all up to date.

## Related pages

- [Settings](settings.md#background-tasks) sets the queue.
- [Updating from Apple Photos](updating.md) runs as a task.
- [Console](console.md) logs what the tasks do.
- [Keyboard Shortcuts](shortcuts.md) lists ⌘9.
