# Three-minute example walkthrough

Use the [public photo-booth example](https://gongjiaxuan.github.io/prototypes/phrasetray/?example=booth), or run the repository locally as described in the [README](../README.md). These steps use constructed story material and do not require an API key.

| Step | Action | What to look for |
|---|---|---|
| 1. Open | Choose **Try the example without an API key**. | The workspace opens with six example moments. The status identifies simulated AI suggestions. |
| 2. Inspect | In **Compose**, select **Both laughing.** | The selected-moment area shows its text and chosen photo detail. The original photograph remains available in Remember. |
| 3. Pair | Choose **Pair with…**, select the wallet moment, choose **Together**, then **Save**. | The pair is recorded as a telling choice. “Same occasion?” and the private note can remain unanswered. |
| 4. Tell | Use the pair's **Tell these two** control. | The listener-facing view opens with the first of the two moments. The second remains unrevealed. |
| 5. Continue | Choose **Show next**, then **Finish**. | The wallet detail appears only on the next step. Finishing returns to the workspace. |
| 6. Reopen | Choose **Save on this device**. Reload, then enter the example mode again. | The saved story reopens with its moments and pairing retained. This depends on using the same browser and not clearing its storage. |

For a second path, edit a moment's wording, save the change and reopen the saved story through **More → Saved stories**. The change should remain available. Deleting a saved story removes its local copy.

## Things to vary

- Use **Remember** to add your own short phrase rather than accepting a photo-word suggestion.
- In **Compose**, move a moment earlier or later and undo a removal.
- In **Tell**, choose **Photo first** or **Words first** and inspect the separate reveal controls.
- Open **More → Larger text** and inspect the same content at the larger text size.

## Live AI is a separate path

The example's AI actions use preset or locally assembled responses. To inspect actual model suggestions, connect your own OpenAI API key. An API request may send selected content to OpenAI and incur usage charges; see [implementation notes](IMPLEMENTATION.md). You can then review and edit the returned wording through the same interaction.
