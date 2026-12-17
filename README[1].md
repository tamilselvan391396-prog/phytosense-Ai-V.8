# PhytoSense Pro — Crop Intelligence Workspace

This is a portable, static redesign of the PhytoSense prototype. It can be opened from a static host such as Render, GitHub Pages, Netlify, or any basic web server.

## Included

- Responsive field dashboard with plant-photo and insect-audio flows.
- Browser-side pretrained MobileNetV2 inference through TensorFlow.js.
- Drag-and-drop image upload, demo image, crop context, confidence, field-readiness score, and explainable next steps.
- Local audio recording/upload flow with local signal summary.
- Exportable plain-text field report.
- No user image is uploaded by the app during visual inference; the model runs in the browser after its CDN assets load.

## Run locally

Because the pretrained model is loaded by the browser, use a local web server instead of opening `index.html` directly. For example:

```bash
npx serve .
```

Then open the local URL shown by the server.

## Model note

The included MobileNetV2 model is pretrained on ImageNet and is used for general visual pattern screening. It is not a crop-disease diagnostic model. For production agronomy, replace the `mobilenet.load()` adapter in `app.js` with a validated crop/disease model and retain the confirmation disclaimer.

## Deploy

Set the service to a static site with the project root as the publish directory. No build command is required.
