---
title: Building an OCR Application with LightOnOCR
logo: lighton
category: ai
permalink: /tutorials/lightonocr
modified_at: 2026-12-21
kind: demo
---

**[LightOnOCR]** is an open-source family of vision-language models designed to convert documents into text. Unlike traditional OCR engines, LightOnOCR can also interpret complex document structures, such as tables and multi-column layouts.

In this tutorial, we use LightOnOCR to create a small PDF-to-text application featuring a Python backend and a minimal HTML/JavaScript frontend.

## Planning your Deployment

- LightOnOCR-3 is available in several sizes (0.8B, 1B and 4B), where B stands for billion parameters. Larger models can provide better OCR accuracy but generally require more memory and computing resources.
- We recommend starting with a 3XL container. Vertical scaling adjusts the resources available for OCR inference, while horizontal scaling distributes OCR workloads across multiple containers. Refer to the [Scaling] page for more information.

## Deploying the Application

### Using the Command Line

1. Clone the repository:

   ```bash
   git clone --sparse https://github.com/Scalingo/scalingo-labs
   cd scalingo-labs
   git sparse-checkout set lightonocr
   cd lightonocr
   ```

2. Create the application on Scalingo:

   ```bash
   scalingo create my-lightonocr
   ```

   The Scalingo command line automatically detects the Git repository and
   adds a Git remote pointing to Scalingo:

   ```bash
   git remote -v

   origin   https://github.com/Scalingo/scalingo-labs (fetch)
   origin   https://github.com/Scalingo/scalingo-labs (push)
   scalingo git@ssh.osc-fr1.scalingo.com:my-lightonocr.git (fetch)
   scalingo git@ssh.osc-fr1.scalingo.com:my-lightonocr.git (push)
   ```

3. Scale the application to a single 3XL container:

   ```bash
   scalingo --app my-lightonocr scale web:1:3XL
   ```

4. Deploy to Scalingo:

   ```bash
   git push scalingo main
   ```

   Scalingo detects the Python environment, installs the dependencies declared by the project, and starts the application using the [Procfile].

## Testing the Deployment

Since the model is downloaded the first time the container starts, query the `/health` endpoint to check the model status:

```bash
curl https://my-lightonocr.osc-fr1.scalingo.io/health
```

The output should look like this:

```bash
{"ok":true,"model":"lightonai/LightOnOCR-3-0.8B","status":"ready","ready":true}
```

Check that the status field is set to ready before opening the application in a browser and testing it from the HTML interface.

The OCR endpoint can also be tested directly with `curl`. For example, if the PDF file is in the current directory of your computer:

```bash
curl --request POST https://my-lightonocr.osc-fr1.scalingo.io/ocr \
  --form "file=@sample.pdf"
```

In this demo, inference runs asynchronously. The backend renders the PDF's first page into an image, runs inference using LightOnOCR, and returns a JSON response containing the extracted text.

## Customizing

### Environment

`MAX_IMAGE_EDGE`
: Maximum length of the rendered page's longest edge, in pixels.\\
  Increase this value if the OCR accuracy is insufficient.
  Higher resolutions may increase memory consumption and inference time.\\
  Defaults to `1024`.

`MODEL_DTYPE`
: Numerical precision used for inference.\\
  `bfloat16` reduces memory usage by storing model weights
  using half the bits of `float32` and can speed up inference.
  `float32` offers higher numerical precision.\\
  Defaults to `bfloat16`.

*[OCR]: Optical Character Recognition
[LightOnOCR]: https://github.com/lightonai/LightOnOCR
[procfile]: {% post_url platform/app/2000-01-01-procfile %}
[Scaling]: {% post_url platform/app/scaling/2000-01-01-scaling %}
