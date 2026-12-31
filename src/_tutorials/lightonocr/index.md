---
title: Building an OCR Application with LightOnOCR
logo: lighton
category: ai
permalink: /tutorials/lightonocr
modified_at: 2026-12-31
kind: demo
---

**[LightOnOCR]** is an open-source family of vision-language models designed to convert documents into text. Unlike traditional OCR engines, LightOnOCR can also interpret complex document structures, such as tables and multi-column layouts.

In this tutorial, we use LightOnOCR to build a small PDF-to-text application featuring a Python backend and a minimal HTML/JavaScript frontend. We separate the frontend from the OCR tasks so that each workload can be scaled independently.

## Understanding the Architecture

OCR inference can take much longer than a typical HTTP request. Instead of making the web server wait until the model has extracted the text, the application delegates inference to a worker.

The application consists of three components:

- A `web` process running FastAPI. It serves the frontend, accepts PDF uploads, creates OCR jobs and returns their status.
- A [Scalingo for Caching] addon. It shares the job queue, temporary PDF data and OCR results between the web and worker containers.
- A `worker` process running [RQ]. It loads the LightOnOCR model once at startup and processes the PDF.

The following sequence takes place when a user uploads a document:

1. The client sends a PDF to `POST /ocr`. The web process validates the file, stores it temporarily in Redis and enqueues a job.
2. The worker retrieves the job from the queue, reads the PDF from Redis and renders the first page as an image. It then extracts the text using LightOnOCR.
3. The worker stores the result in Redis and deletes the uploaded PDF. The client periodically queries `GET /jobs/{id}` until the job finishes or fails.

## Planning your Deployment

LightOnOCR-3 is available in several sizes (0.8B, 1B and 4B), where B stands for billion parameters. Larger models can provide better OCR accuracy but require more memory and computing resources. This demo uses the 0.8B model on CPU.

We recommend starting with one M container for the web process and one 3XL container for the worker process.

- Vertical scaling will help the worker with memory-intensive inference.
- Horizontal scaling will increase OCR throughput by processing multiple documents concurrently.

Refer to the [Scaling] page for more information.

## Deploying the Application

### Using the Command Line

1. Clone the repository:

   ```bash
   git clone --sparse https://github.com/Scalingo/scalingo-labs
   cd scalingo-labs
   git sparse-checkout set lightonocr
   cd lightonocr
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

3. Provision a Scalingo for Caching addon:

   ```bash
   scalingo --app my-lightonocr addons-add redis redis-starter-256
   ```

   Both processes automatically use the `SCALINGO_REDIS_URL` environment variable provided by the addon.

4. Deploy to Scalingo:

   ```bash
   git push scalingo main
   ```

   Scalingo detects the Python environment, installs the dependencies declared by the project, and discovers the process types from the Procfile.

5. Start the dedicated worker and size the web process:

   ```bash
   scalingo --app my-lightonocr scale web:1:M worker:1:3XL
   ```

## Testing the Deployment

Since the model is downloaded the first time the worker starts, query the `/health` endpoint to check the model status:

```bash
curl https://my-lightonocr.osc-fr1.scalingo.io/health
```

Once the application is ready, the response should look like this:

```json
{"ok":true,"model":"lightonai/LightOnOCR-3-0.8B","status":"ready","ready":true,"accepting_jobs":true}
```

The OCR endpoint can also be tested directly with `curl`. For example, if the PDF file is in the current directory of your computer:

```bash
curl --request POST https://my-lightonocr.osc-fr1.scalingo.io/ocr \
  --form "file=@sample.pdf"
```

The endpoint returns HTTP 202 immediately, with a response similar to the following (where `JOB_ID` represents the generated job identifier):

```json
{"job_id":"JOB_ID","status":"queued","status_url":"/jobs/JOB_ID"}
```

Replace `JOB_ID` with the returned identifier and query the status endpoint:

```bash
curl https://my-lightonocr.osc-fr1.scalingo.io/jobs/JOB_ID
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
  `bfloat16` reduces model weight memory usage compared to `float32`.
  `float32` offers higher numerical precision, but uses more memory.\\
  Defaults to `bfloat16`.


*[OCR]: Optical Character Recognition
[LightOnOCR]: https://github.com/lightonai/LightOnOCR
[RQ]: https://python-rq.org/
[Scalingo for Caching]: {% post_url database/redis/2000-01-01-start %}
[procfile]: {% post_url platform/app/2000-01-01-procfile %}
[Scaling]: {% post_url platform/app/scaling/2000-01-01-scaling %}
[Scaling]: {% post_url platform/app/scaling/2000-01-01-scaling %}
