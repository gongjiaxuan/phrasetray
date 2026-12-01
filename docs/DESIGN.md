# Design decisions and visible evidence

**Design question:** How can a storytelling interface offer language-model assistance while keeping choices about meaning, sequence and disclosure with the storyteller?

Jiaxuan Gong developed the research framing, UI/UX design and prototype implementation. PhraseTray extends an earlier Story Workspace into Remember, Compose and Tell. The screens below are captures of the working interface with a constructed photo-booth story, not participant data or results from a user study.

## 1. Selecting material does not settle its significance

![Remember shows a photograph, a detail selected within it and words that can be added to the account.](screenshots/remember.webp)

A storyteller can select a close-up, use the whole photo or start with words. The chosen region remains associated with the source picture. Optional photo words are presented as candidate material. A detected object is not automatically used to establish a person's identity, relationships, occasion or feelings.

Implemented in [`materials.js`](../materials.js), [`moments.js`](../moments.js) and the photo-word request in [`openai.js`](../openai.js).

## 2. Pairing is a telling choice that can be revised

![Compose shows individual moments with their text, pictures and selected-moment controls.](screenshots/compose.webp)

The constructed story includes “Both laughing” and “Mum kept the third photo in the clear pocket of her wallet.” Pairing them records a choice to tell them together. It does not require the storyteller to explain their relationship or say that they happened on one occasion. These decisions can remain open, and pairing can be undone. Wording suggestions are reviewed separately from arranging the moments.

Implemented in [`relations.js`](../relations.js), [`moments.js`](../moments.js) and [`suggestions.js`](../suggestions.js).

## 3. Preparing a story and revealing it are separate interactions

![Tell displays the first selected moment with a Show next control.](screenshots/tell.webp)

The listener view presents a moment on the same device. The teller decides when the next moment appears and can choose whether pictures, words or a recording come first. The interaction makes the telling sequence inspectable without treating every prepared detail as something that must be displayed immediately.

Implemented in [`moments.js`](../moments.js), [`studio-v3.js`](../studio-v3.js) and [`telling.js`](../telling.js).

## What remains to investigate

The prototype has not yet been evaluated with adults with aphasia or their communication partners. A next study would examine how storytellers and their chosen partners select material, correct suggestions, retain intended meaning and control disclosure. Those observations would inform subsequent design changes.
