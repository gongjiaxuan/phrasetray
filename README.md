# PhraseTray

A storytelling prototype for adults with aphasia. Choose photos and words, arrange them into moments, and decide what a listener sees next. AI wording assistance is optional.

![Photo and text moments in the Compose workspace.](docs/screenshots/compose.webp)

[Try the example](https://gongjiaxuan.github.io/prototypes/phrasetray/?example=booth) · [Project page](https://gongjiaxuan.github.io/projects/phrasetray.html) · [Video](https://gongjiaxuan.github.io/projects/phrasetray.html#walkthrough)

The example uses a fictional photo-booth story. Evaluation with adults with aphasia and their chosen partners is a next step.

## Try it

Choose **Try the example without an API key** to open the prepared story.

- **Remember:** select a photo detail or add your own words.
- **Compose:** edit and reorder moments. Select two moments to tell together.
- **Tell:** show one moment, then choose **Show next** when ready.

The listener view runs on the same device. **Save on this device** keeps the story in this browser. The [walkthrough](docs/WALKTHROUGH.md) follows the photo-booth example through pairing, telling and reopening a saved story.

## Run locally

With Python 3 installed:

```sh
git clone https://github.com/gongjiaxuan/phrasetray.git
cd phrasetray
python -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000/?example=booth. There is no build step. Microphone recording requires localhost or HTTPS and browser permission.

## AI connection

The example uses prepared responses and makes no model requests. For live assistance, enter your own OpenAI API key and choose **Open workspace**. Selected text or images are sent directly to OpenAI using your account's credits. The key stays in the active tab and is excluded from saved stories.

See the [implementation notes](docs/IMPLEMENTATION.md) for API actions and storage, and the [design notes](docs/DESIGN.md) for the interface decisions.

## Credits

Designed and developed by Jiaxuan Gong. Fluent Emoji assets retain their [MIT licence](Fluent-Emoji-LICENSE.txt); this repository does not currently provide a general licence for the source code.
