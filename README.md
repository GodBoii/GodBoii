<picture>
  <source media="(max-width: 767px)" srcset="./art/field-atlas-pocket.svg">
  <img width="100%" src="./art/field-atlas.svg" alt="Inside the agent loop: an exploded drawing of a browser window, its tool board and an event trace.">
</picture>

# Prajwal Ghadge

I’m an AI systems developer in Navi Mumbai. I like being able to see what an agent actually did: which file it opened, what a tool returned, where it clicked.

[Portfolio](https://godboy.dpdns.org/) · [Résumé](https://godboy.dpdns.org/resume.html) · [LinkedIn](https://www.linkedin.com/in/prajwal-ghadge-44a1a1242/)

## Three ways into my work

### 01 · Aetheria AI

Give the workspace a document and a question. Research the answer, follow the tool activity as it happens, and turn the material into a slide deck or a website.

[Open the web app](https://aetheriaai.website/) · [Read the web client source](https://github.com/GodBoii/Aetheria-ai-website) · [Desktop and Android downloads](https://aetheriaai.online/download)

### 02 · MTPX

A Python SDK and CLI for the part between model replies. One tool can use the result of another; your application can follow both calls as a stream of events.

[Explore the runtime](https://github.com/GodBoii/Model-Tool-protocol-) · [Install from PyPI](https://pypi.org/project/mtpx/)

### 03 · browser-use-control

I split this browser controller out of Aetheria’s desktop client. It drives a local Chromium window from Node.js or Electron. The preview shows the pointer and screenshots, so you can replay a run rather than guess what happened.

[Explore the controller](https://github.com/GodBoii/browser-computer-use-control) · [Package on npm](https://www.npmjs.com/package/browser-use-control)

## Away from the agent loop

- **[PCA](https://github.com/GodBoii/Polymathic-Cognitive-Architecture-PCA-) · Reading experiment.** A reader trained from scratch looks for answers in offline Wikipedia articles. Its [lab notes](https://github.com/GodBoii/Polymathic-Cognitive-Architecture-PCA-/blob/main/research/native_qa.md) show where it finds evidence and where it falls short.
- **[BEST](https://github.com/GodBoii/Best) · Depot scheduling.** Assign drivers and conductors to bus duties offline. IndexedDB keeps the schedule in the browser; the depot can print it on A4.
- **[CCP](https://github.com/GodBoii/Cross-communication-protocol) · Device pairing.** The .NET Windows and Kotlin Android clients pair a PC and phone to send files directly over the local network.
- **[Seatly](https://github.com/GodBoii/Ticket-booking-3D-deisgn) · Interface study.** Pick a seat inside a 3D train or venue. It’s a local reservation sandbox, not a real booking service.
- **[Aetheria Jelly](https://github.com/GodBoii/aetheria-jelly) · Motion study.** Grab and drag a soft-bodied star in a Three.js portfolio.

## A fix in four cells

In an Asciimatics text field, `ab界` is three characters but takes up four terminal cells. Typing it into a four-cell field pushed the cursor out of sight. My [merged fix](https://github.com/peterbrittain/asciimatics/pull/418) scrolls the text just enough to keep the cursor visible.

<picture>
  <source media="(max-width: 767px)" srcset="./art/four-cells-pocket.svg">
  <img width="720" src="./art/four-cells.svg" alt="Before: a, b, and the double-width 界 fill the field; the cursor sits outside. After: a scrolls off, leaving b, 界, and a visible cursor in the fourth cell.">
</picture>

Two other fixes that landed upstream:

- **[GPUABI](https://github.com/skelf-labs/gpuabi/pull/57):** cancelling a CPU mock stream now emits a final entry, so its reader knows the stream is over.
- **[Wayback Gap Detector](https://github.com/nabikita3974/wayback-gap-detector/pull/177):** check how much space files occupy on disk, not just their byte lengths, before replacing earlier results.

[Browse my merged pull requests](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AGodBoii+-user%3AGodBoii&type=pullrequests) · [Browse my own repositories](https://github.com/GodBoii?tab=repositories&type=source)

<details>
  <summary>From the archive: the moonlit skyline</summary>
  <p>The ASCII portrait from the previous edition of this profile.</p>
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./dusk.png">
    <img width="100%" src="./dusk.svg" alt="Prajwal’s ASCII portrait against a moonlit skyline.">
  </picture>
</details>
