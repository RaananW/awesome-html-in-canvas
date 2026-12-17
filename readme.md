# Awesome HTML-in-Canvas [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Browser API proposal for drawing live, interactive DOM content into 2D, WebGL and WebGPU canvases, with Chrome and Edge shipping it without flags from version 157.

Maintained by Raanan Weber, who also maintains Underglass and an HTML-in-Canvas polyfill; entries are listed on their merits.

## Contents

- [Specification and browser status](#specification-and-browser-status)
- [Official documentation](#official-documentation)
- [Engine integrations](#engine-integrations)
- [UI frameworks and components](#ui-frameworks-and-components)
- [Polyfills and fallbacks](#polyfills-and-fallbacks)
- [Tools](#tools)
- [Articles and tutorials](#articles-and-tutorials)
- [Talks and videos](#talks-and-videos)
- [Demos](#demos)
- [Community](#community)

## Specification and browser status

- [Blink-dev Developer Testing Thread](https://groups.google.com/a/chromium.org/g/Blink-dev/c/LYJyOdLbOfY) - Chromium announcement that the drawElement API was ready for developer testing.
- [Chrome Platform Status](https://chromestatus.com/feature/5172548013916160) - Chrome's feature entry, with milestones and standards positions.
- [Chromium Issue Tracker Hotlist](https://issues.chromium.org/hotlists/6783002) - Chromium bugs and feature requests for the API.
- [HTML-in-Canvas Specification](https://wicg.github.io/html-in-canvas/) - Draft specification for the canvas attributes, paint event and drawing methods.
- [WICG Examples](https://github.com/WICG/html-in-canvas/tree/main/Examples) - Example pages for 2D, WebGL and WebGPU in the proposal repository.
- [WICG HTML-in-Canvas Repository](https://github.com/WICG/html-in-canvas) - Explainer, issues and discussion for the proposal.

## Official documentation

- [Chrome Blog Announcement](https://developer.chrome.com/blog/html-in-canvas) - Chrome 157 release post covering the 2D, WebGL and WebGPU APIs.
- [Chrome Documentation](https://developer.chrome.com/docs/web-platform/html-in-canvas) - Overview of the API on Chrome for Developers.
- [Chrome Origin Trial Announcement](https://developer.chrome.com/blog/html-in-canvas-origin-trial) - Introduction of the origin trial for the API.
- [Chrome Origin Trial Updates](https://developer.chrome.com/blog/html-in-canvas-ot-changes) - Changes made to the API during the origin trial.
- [Community Demos by Chrome](https://github.com/GoogleChromeLabs/css-web-ui-demos/blob/main/html-in-canvas/awesome-html-in-canvas.md) - List of ecosystem demos and framework support, maintained by Chrome DevRel.
- [Export HTML Content from Canvas](https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/export-html-media-from-canvas) - Modern Web Guidance for exporting drawn HTML as images and video.
- [Expose Canvas Content to Browser Features](https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/expose-canvas-content-to-browser-features) - Modern Web Guidance for keeping canvas content accessible and searchable.
- [HTML in 2D Canvas](https://developer.chrome.com/docs/web-platform/html-in-canvas/2d) - Guide to drawElementImage in a 2D canvas.
- [HTML in WebGL Canvas](https://developer.chrome.com/docs/web-platform/html-in-canvas/webgl) - Guide to uploading HTML elements as WebGL textures.
- [HTML in WebGPU Canvas](https://developer.chrome.com/docs/web-platform/html-in-canvas/webgpu) - Guide to copying HTML elements into WebGPU textures.
- [HTML-in-Canvas Technical Concepts](https://developer.chrome.com/docs/web-platform/html-in-canvas/concepts) - Explanation of drawable elements, paint events, geometry and fallbacks.
- [html-in-canvas.dev](https://html-in-canvas.dev/) - Community documentation site with guides, library notes and demos.
- [Interactive Content in 3D Scenes](https://developer.chrome.com/docs/modern-web-guidance/guides/visual-design/interactive-content-in-3d-scenes) - Modern Web Guidance for placing interactive HTML in a 3D scene.

## Engine integrations

- [Babylon.js](https://doc.babylonjs.com/features/featuresDeepDive/materials/using/htmlTexture/) - HtmlTexture turns a live HTML element into a texture on WebGL2 or WebGPU.
- [Babylon Lite](https://doc.babylonjs.com/lite/typedoc/functions/createHtmlTexture) - The createHtmlTexture function creates a texture from a live HTML element.
- [luma.gl](https://luma.gl/docs/api-guide/gpu/html-in-canvas) - Experimental HTMLTexture that copies a DOM subtree into a GPU texture.
- [PixiJS](https://pixijs.download/release/docs/rendering.HTMLSource.html) - HTMLSource texture source that draws an HTML element through a sprite.
- [PlayCanvas](https://developer.playcanvas.com/user-manual/graphics/advanced-rendering/html-in-canvas/) - Texture source that accepts an HTML element on WebGL2 and WebGPU.
- [Three.js](https://threejs.org/docs/pages/HTMLTexture.html) - HTMLTexture creates a texture from an HTML element.

## UI frameworks and components

- [CanvasUI](https://canvasui.dev/docs) - Component library that applies WebGL shaders to real, interactive HTML.
- [gpucanvas](https://github.com/berkantay/gpucanvas) - Infinite canvas that draws thousands of live DOM nodes on the GPU, with an editor layer.
- [hic-liquid-glass](https://github.com/JohnDeved/hic-liquid-glass) - Liquid glass UI components built on HTML-in-Canvas.
- [hic-pageflip](https://github.com/bramus/hic-pageflip) - Custom element for a flipbook with page-turn effects.
- [Liquid DOM](https://github.com/AndrewPrifer/liquid-dom) - Liquid glass rendering in WebGPU with live DOM content, with React bindings.
- [Liquid Glass](https://github.com/robinWongM/liquid-glass) - Glass-style UI components rendered with WebGPU and HTML-in-Canvas.
- [Prism](https://github.com/synthesiseng/prism) - Runtime that manages HTML surfaces inside canvas applications.
- [Underglass](https://github.com/RaananW/underglass) - React and Vue adapters that present an app's existing controls through WebGPU while keeping them interactive.

## Polyfills and fallbacks

- [html-in-canvas-polyfill by Giuseppe Scotto Lavina](https://github.com/GiuseppeScottoLavina/html-in-canvas-polyfill) - Polyfill for drawable elements, drawElementImage and the paint event in Firefox and Safari.
- [html-in-canvas-polyfill by Raanan Weber](https://github.com/RaananW/html-in-canvas-polyfill) - Engine-agnostic polyfill for drawElementImage, paint events and ElementImage.
- [three-html-render](https://github.com/repalash/three-html-render) - Polyfill with Three.js integration for rendering live HTML as 2D, WebGL and WebGPU textures.

## Tools

- [@types/dom-html-in-canvas](https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/dom-html-in-canvas) - TypeScript definitions for the HTML-in-Canvas APIs.
- [html_gpu_render](https://github.com/Kemerd/html_gpu_render) - Renders an HTML page or canvas animation to frames through WebGPU.
- [HyperFrames](https://hyperframes.heygen.com/guides/html-in-canvas) - Guide to using HTML-in-Canvas in HTML-based video compositions.
- [Remotion](https://www.remotion.dev/docs/html-in-canvas) - Documentation for the HtmlInCanvas component in programmatic video.
- [try-html-in-canvas](https://github.com/tomasferrerasdev/try-html-in-canvas) - Chrome extension that renders the current page through a WebGL fragment shader.

## Articles and tutorials

- [Canvas UI Puts WebGL Shaders over Real, Interactive HTML](https://flaviocopes.com/canvas-ui/) - Overview of the CanvasUI library and the API behind it.
- [Exploring the HTML-in-Canvas Proposal](https://tympanus.net/codrops/2026/05/13/exploring-the-html-in-canvas-proposal) - Codrops article with practical demos of the proposal.
- [HTML in Canvas](https://mattrothenberg.com/notes/html-in-canvas/) - Notes on building demos with the API.
- [HTML-in-Canvas API](https://dev.to/rajeshkr/html-in-canvas-api-1i1o) - Walkthrough of setup, 2D, WebGL, WebGPU and DOM position syncing.
- [HTML-in-Canvas API: Draw DOM Elements on Canvas](https://maximov.by/html-in-canvas-guide.html) - Guide to the drawing methods and the paint event.
- [HTML-in-Canvas API: Rendering Live DOM Elements as Canvas Textures](https://betterstack.com/community/guides/scaling-nodejs/html-in-canvas-api/) - Better Stack guide to textures from live DOM elements.
- [HTML-in-Canvas API: What Problems Does It Solve?](https://ics.media/en/entry/260825/) - ICS MEDIA article with step-by-step demos of repainting and the paint event.
- [HTML-in-Canvas: The Proposal That Finally Bridges the DOM and Pixel Worlds](https://www.equero.dev/posts/html-in-canvas-wicg-proposal-drawelementimage/) - Explanation of drawElementImage compared with the foreignObject workaround.
- [Render HTML to Canvas: html2canvas vs the Native drawElementImage API](https://html-in-canvas.dev/render-html-to-canvas/) - Migration guide from html2canvas to the native API.
- [The Web Is Fun Again: First Experiments with HTML in Canvas](https://master.dev/blog/the-web-is-fun-again-first-experiments-with-html-in-canvas/) - Tutorial for a minimal WebGL pipeline that feeds HTML into a shader.

## Talks and videos

- [HTML-in-Canvas Overview](https://www.youtube.com/watch?v=mB0eWkWubuk) - Chrome video introduction to the API.

## Demos

- [Compiz Web](https://compiz-web.vercel.app/) - Shader-driven page transitions on live HTML.
- [Curved Markup](https://random-stuff.jakearchibald.com/apps/curved-markup/) - Selectable text on a curved VHS-style screen.
- [Glass Effect WebGPU](https://github.com/jeantimex/glass-effect-webgpu) - Liquid glass refraction over live DOM backgrounds in WebGPU.
- [HTML Cloth](https://arrival.space/htmlcanvas) - Form on a hanging cloth inside a game.
- [HTML Light Demo](https://jinruozai.github.io/HTML-Light-Demo/) - Interactive lighting on HTML content with Three.js.
- [html-in-canvas-cracks](https://github.com/felixturner/html-in-canvas-cracks) - Real HTML page rendered through a WebGPU pipeline that cracks and shatters.
- [html-in-canvas.dev Demos](https://html-in-canvas.dev/demos/) - Collection of demos covering shaders, forms, text, export and workers.
- [HTML in Canvas Demo](https://html-in-canvas.vittoretrivi.dev/) - Shader filters, page curl, CRT screen and vanishing input on live HTML.
- [Lemmings in HTML-in-Canvas](https://github.com/VorticonCmdr/lemmings) - Lemmings reconstruction where each lemming is a DOM element.
- [Liquid DOM Showcase](https://liquid-dom-showcase.vercel.app/) - Live DOM content inside shape-morphing WebGPU glass.
- [PixiJS HTML Laser](https://pixijs-html-in-canvas.vercel.app) - Landing page that shatters and heals over time in PixiJS.
- [Quest Signal](https://vav-labs.com/case-studies/quest-signal/) - Godot scene with interactive DOM panels as world-space WebGL textures.
- [Underglass Gallery](https://underglass.dev/) - Gallery of HTML controls presented through WebGPU.
- [Editable Canvas](https://yaxin9luo.github.io/?lang=en) - Personal website that renders live HTML as WebGL layers visitors can pull apart and paint on.

## Community

- [Babylon.js Forum Discussion](https://forum.babylonjs.com/t/what-does-the-emergence-of-html-in-canvas-mean-what-impact-does-it-have-on-babylonjs/63270) - Thread on what HTML-in-Canvas means for Babylon.js.
- [Hacker News Discussion](https://news.ycombinator.com/item?id=48201222) - Thread on Chrome's list of HTML-in-Canvas demos.
- [WICG HTML-in-Canvas Issues](https://github.com/WICG/html-in-canvas/issues) - Feedback and design discussion for the proposal.

## Contributing

Contributions are welcome. See the [contribution guidelines](contributing.md).
