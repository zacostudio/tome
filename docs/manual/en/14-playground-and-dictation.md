# Playground and dictation

This chapter covers the Playground, where you run short pieces of code right away, and dictation, which turns speech into text.

## Playground

The Playground is a place to run code snippets right away. Next to each line, the value of that line is shown. You can use several languages.

### Opening it

Click **Playground** on the right rail. The **Playground** opens in the right sidebar and shows the list of snippets. If there are none, **No snippets yet** appears.

- Create a snippet with **+** (**New snippet**).
- Click a snippet to open it in a tab. Each snippet opens in its own tab.
- Rename a snippet with **Rename** in the context menu. If you leave the name empty, the first line of the code becomes the name.
- **Delete** asks for confirmation before deleting. Deleted snippets cannot be restored.

### Running a snippet

![A JavaScript snippet with values shown for each line](../images/playground/playground-snippet.png)

1. Choose a language in **Language**.
2. Write the code.
3. Run it. How depends on the language.
   - Languages that run directly (such as JavaScript and Python) run by themselves a moment after you stop typing. The hint shows **Runs when you stop typing · ⌘↵**.
   - Languages that need compiling run when you press `⌘Enter`. The hint shows **Run with ⌘↵**.
4. To stop, click **Stop** or press `Esc`.

The result appears in the **Output** area. If there is no output, **No output** appears. The status shows as **Running…**, **Finished**, an exit code such as "Exit code 1", **Compile failed** or **Stopped at the time limit**.

A single run can take up to 60 seconds. Up to 1 MB of output is received.

### Printing values

Add one of these comments to a line to see its value.

| Language | Comment |
| --- | --- |
| JavaScript, TypeScript | `//?` or `/*?*/` |
| Python | `#?` |

You can also use logpoints. Press `F9` on a line to turn a logpoint on or off. The value of a line with a logpoint is printed in the output area. Press `⌘⇧F9` to remove all logpoints.

### Web View

JavaScript and TypeScript snippets have a **Web View** button. Click it to bundle the code for the browser and show it in a separate window. Use it to try out React, canvas and SVG drawings. Web View needs bun.

### Packages

For languages where a package installer was found, you can use the **Packages** area. Enter a name in **Package to install** and click **Install**.

### Environment variables

Values you put in **Environment variables** in the sidebar are read by every snippet when it runs. Read them with `process.env` in JavaScript and `os.environ` in Python.

1. Click **Add variable**.
2. Enter a name and a value.
3. For values others must not see, turn on **Secret**. Secret values are shown only when you click **Show value**.

![Playground environment variables](../images/playground/playground-env.png)

### Before using the Playground

- A tool to run the language must be on your computer. For example, JavaScript and TypeScript need one of bun, node or deno, and Python needs Python.
- Languages without a runner are marked "(not installed)" in the list. If you choose one, a message says there is no runner. Install the tool, then click **Detect again**.

## Dictation

Dictation turns speech heard through the microphone into text. You can summarize the dictated text with AI.

Dictation is available only on macOS. On Windows, its icon and settings are not shown.

### Opening it

Click **Dictation** on the right rail. The dictation list opens in the right sidebar. If there are none, **No dictations yet** appears.

- Create a new dictation with **+** (**New dictation**).
- Click a dictation to open it in a tab.
- An item that is being recorded gets a **Recording** dot.
- Delete with **Delete** in the context menu. It asks for confirmation, and deleted dictations cannot be restored.

### Dictating

1. Choose a microphone in **Input device**. Choosing **System default** uses the microphone set in macOS.
2. Click **Start dictation**. **Preparing…** appears for a moment.
3. Speak. While it listens, **Listening…** is shown and the microphone input level moves.
4. The dictated text builds up in the tab. When the **Recognition engine** is Whisper, speakers are written separately as "Speaker 1", "Speaker 2" and so on.
5. When you are done, click **Stop**.

Only one dictation can run at a time. If another dictation is in progress, **Another dictation is recording** appears.

If it cannot start, **Could not start dictation. Check the microphone permission and the input device.** appears. In that case, check the macOS microphone permission and the input device you chose.

### Summarizing

Summarize the dictated text with AI in the **Summary** area of the dictation tab.

1. Choose a template in **Summary template**. **Meeting minutes (built-in)** is there by default.
2. Click **Summarize**. While it runs, you can stop it with **Cancel**.
3. To summarize again, click **Summarize again**.

If it cannot summarize, "Could not summarize" appears with the reason.

### Sending to a note

Click **Send to note** to create a note from the dictation and open it. Depending on **Send to note** in [Settings](16-settings.md#dictation), the note gets the summary and the dictated text together, or only the summary. After sending, **Sent to a note** appears.

### Dictation settings

Change the recognition engine, language, microphone processing, translation and summary templates in [Settings > Dictation](16-settings.md#dictation).

![Dictation settings](../images/playground/dictation-settings.png)

[Back to contents](README.md)
