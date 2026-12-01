# Implementation notes

PhraseTray is a static HTML/CSS/JavaScript application. It runs in a browser, with direct optional API requests and no application-operated backend. The script order in [`index.html`](../index.html) establishes shared state and functions across the files.

## Story state and local persistence

The interface represents a story as individual moments. A moment can refer to an image and a crop region, contain words and hold a short voice recording. Pairing records are stored separately from the moments. Selecting “Together” concerns how to tell two moments; the interface separately lets the storyteller record whether they happened on the same occasion, whether one reminds them of the other, or leave these questions open.

[`telling.js`](../telling.js) writes the current story under the `phrasetray.story.v6.` local-storage prefix. The saved object includes moments, pairing records, words, images, selected feelings, wording state, title, presentation choice and an update time. It does not include the API key. The application can read earlier storage versions on the same browser.

Once a story has been saved, later changes update that local copy. Unsaved new stories prompt before switching away through the interface. A storage failure leaves the current story open and reports that saving failed. Local storage is specific to the browser and site origin: a story saved on localhost will not appear on the public website or another device.

## AI requests

The current client in [`openai.js`](../openai.js) targets `https://api.openai.com/v1/`. Text and photo-word requests use the Responses API with `store: false` and a JSON-schema response format. The code checks response status, refusal/incomplete responses and required output fields before offering the result. These checks constrain response structure; they do not prove that the suggested content is correct or appropriate.

| Requested action | Content submitted | Proposed result |
|---|---|---|
| Find photo words | The chosen image and an instruction asking for visible details. | Up to four short photo-word suggestions. |
| Help phrase a moment | The moment's supplied text. | Up to two alternative phrasings, when returned. |
| Suggest story wording | The supplied outline, selected material and contextual wording state. | Proposed passages aligned with the supplied sections. |
| Ask about a pair | The two captions. | One of four optional prompts: try together, try separate, ask about the occasion, or no prompt. |
| Illustrate my words | The chosen words as scene elements. | An image-generation response used as a memory cue. |

Prompt instructions ask the model to preserve personal facts and uncertainty, avoid invented feelings or relationships and treat pairing as a reversible editorial choice. The interface keeps the storyteller's review and editing decisions explicit. Prompt instructions do not guarantee faithful output.

The key is held in the active tab's API-client state, not in the saved-story object. Disconnecting AI clears that state and cancels pending requests. Selecting an AI action sends the relevant content directly to OpenAI using the visitor's account. The host of the static site does not provide an API key or a proxy service.

## Example mode

The no-key path uses the client's `demoMode` branch. Photo-word and pairing actions return preset responses; wording actions reuse or join the supplied material. Image generation is unavailable in this mode. This makes the interaction inspectable without a service account while keeping the difference from a live-model session visible.

## Presentation and voice

The listener-facing view displays selected moments on the same device. It can begin with images, words or a user recording, and reveal another part separately. It does not publish a story, create a remote link or synchronise it to another device.

[`voice-clip.js`](../voice-clip.js) requests the microphone only after the user chooses **Record**, captures up to 20 seconds and attaches the resulting recording to an edited moment. Speech playback uses browser facilities. Availability depends on browser and device capabilities.

## Current release and next steps

The prototype has not yet been evaluated with adults with aphasia or their communication partners. A next study would examine how people select material, revise wording and control the listener's view. The current release saves stories in the browser, and its API endpoint and models are selected in the source.
