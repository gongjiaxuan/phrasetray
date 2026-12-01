# PhraseTray

**Tell a personal story with photos and words.** PhraseTray is an interactive research prototype by Jiaxuan Gong for adults with aphasia. It explores how language-model assistance can support wording while the storyteller chooses the meaning, sequence and disclosure of a personal account.

[Project and design case study](https://gongjiaxuan.github.io/projects/phrasetray.html) · [Watch the screen walkthrough](https://gongjiaxuan.github.io/projects/phrasetray.html#walkthrough) · [Try the photo-booth example](https://gongjiaxuan.github.io/prototypes/phrasetray/?example=booth) · [Three-minute walkthrough](docs/WALKTHROUGH.md)

![The Compose workspace shows separate photo and text moments that can be edited, ordered and paired.](docs/screenshots/compose.webp)

The screenshot uses constructed demonstration material. The prototype is in development; it has not yet been evaluated with adults with aphasia or their communication partners.

## The interaction

| Workspace | What the storyteller controls |
|---|---|
| **Remember** | Choose a photo detail, use the whole picture or begin with words. Optional photo-word suggestions remain separate from personal facts. |
| **Compose** | Edit and reorder moments, review proposed wording, and decide whether two moments should be told together. Pairing can be undone. |
| **Tell** | Choose what appears first, reveal the next part when ready and revisit earlier moments in a listener-facing view on the same device. |

The interface supports text, photographs, optional short voice recordings and browser read-aloud. A listener view does not send the story to a remote person or synchronise it across devices.

## Run locally

The application uses HTML, CSS and JavaScript. **No package installation or build step is needed.** With Python 3 installed:

```sh
git clone https://github.com/gongjiaxuan/phrasetray.git
cd phrasetray
python -m http.server 8000 --bind 127.0.0.1
```

Open **http://127.0.0.1:8000/?example=booth** in a current desktop browser. Serve through HTTP rather than opening `index.html` directly. Microphone recording needs localhost or HTTPS, browser permission and `MediaRecorder` support. Stop the local server with `Ctrl+C`.

### Explore without a key

Choose **Try the example without an API key**. The supplied photo-booth story opens as editable moments. AI actions use preset or locally assembled responses, letting you explore selection, arrangement and reveal without contacting OpenAI.

Follow the [three-minute walkthrough](docs/WALKTHROUGH.md) to pair two moments, control their reveal and reopen a saved story.

### Connect live AI assistance

Enter your own OpenAI API key and choose **Open workspace**. Requests go directly from your browser to OpenAI using your account's credits. The current client uses the Responses API for text and photo-word suggestions; it also contains an optional image-generation action. Service access, model availability and usage charges depend on your account.

AI assistance is requested by an explicit action. Suggestions can be reviewed and edited before use. The key stays in the active tab and is excluded from saved stories. This browser release connects to OpenAI; it does not expose a configurable provider or a DeepSeek connection.

## Implementation and data flow

```mermaid
flowchart LR
    A[Photos and words chosen by the storyteller] --> B[Editable story moments]
    B --> C[Review wording and arrange moments]
    C --> D[Listener view on this device]
    C <-->|Save and reopen| E[Browser local storage]
    B -->|Explicit AI action with selected content| F[OpenAI API]
    F -->|Proposed words or phrasing| C
```

| Code | Responsibility |
|---|---|
| [`index.html`](index.html) and CSS files | Interface structure, dialogs, responsive layout and larger-text presentation. |
| [`materials.js`](materials.js), [`moments.js`](moments.js) | Example material, photo-detail selection, moment editing, ordering and listener presentation. |
| [`relations.js`](relations.js) | Reversible pairing and the storyteller's separate decisions about relationships between moments. |
| [`narrative.js`](narrative.js), [`suggestions.js`](suggestions.js) | Story wording, review and application of suggested passages. |
| [`openai.js`](openai.js) | Direct API requests, structured-response checks, cancellation, error messages and the preset example mode. |
| [`telling.js`](telling.js), [`voice-clip.js`](voice-clip.js) | Local story saving/reopening, read-aloud and optional microphone recordings. |
| [`workspace.js`](workspace.js), [`studio-v3.js`](studio-v3.js) | Workspace coordination, selected-moment inspection and view controls. |

Scripts run in the order declared in `index.html`; this is a static application rather than a bundled module build. For specific content sent by each AI action and the distinction between local and connected use, see [implementation notes](docs/IMPLEMENTATION.md).

## Current research status

I developed the research framing, UI/UX design and prototype implementation. The work extends an earlier Story Workspace into connected selection, composition and telling interactions.

The current release provides a working implementation with constructed examples. A next study would examine how adults with aphasia and their chosen partners select material, correct wording and decide what to reveal, then use those observations to refine the interface.

## Stories, keys and assets

- **Local saving:** “Save on this device” stores story content, pictures, pairing information and any attached recordings in this browser's local storage. It is not a cloud backup. Clearing browser data can remove saved stories; large media can exceed the browser's storage allowance.
- **Live requests:** selected story text or images are sent to OpenAI only when an AI action is requested. The application does not operate a separate server for storing stories or keys.
- **Shared computers:** delete saved stories through **More → Saved stories**, or clear the relevant browser storage when finished.
- **Assets:** the sample story and images are constructed demonstration materials. Fluent Emoji assets retain their accompanying [MIT attribution](Fluent-Emoji-LICENSE.txt). That asset licence does not grant a licence to the rest of the source code.

## Project documentation

- [Walkthrough with expected results](docs/WALKTHROUGH.md)
- [Implementation, AI actions and storage](docs/IMPLEMENTATION.md)
- [Design decisions and screenshot evidence](docs/DESIGN.md)
