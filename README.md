# django-file-processing-pipeline

Example of a **file processing pipeline** built with Django, Celery, and S3-compatible storage.  
The project demonstrates how to handle large, chunked file uploads, offload heavy work to Celery tasks, validate and parse data asynchronously, save results, and expose an API for tracking processing progress.

---

## Goals

This repository is meant to showcase:

- Handling **large file uploads** without blocking the web process
- Using **chunked uploads** and external object storage (S3-compatible)
- Building an **async processing pipeline** with Celery
- Validating and parsing uploaded files in background tasks
- Storing **results** and **job metadata** in a database
- Exposing a **progress / status API** for clients (frontend, other services)

It is designed as a portfolio-ready example rather than a full product.

---

## Tech stack

- **Web framework:** Django
- **Async tasks:** Celery
- **Storage:** S3-compatible storage (e.g. MinIO, AWS S3, DO Spaces)
- **Database:** PostgreSQL (or SQLite for local dev)
- **Containerization:** Docker & docker-compose
- **API:** Django REST Framework (optional but recommended)

---

## Features

### 1. Chunked file upload

- Endpoint(s) for **chunked/multipart** upload, for example:
  - Initialize upload: `POST /api/uploads/init/`
  - Upload chunk: `POST /api/uploads/<upload_id>/chunk/`
  - Complete upload: `POST /api/uploads/<upload_id>/complete/`
- File chunks are streamed and assembled directly into **S3-compatible storage**.
- Minimal memory usage in the Django process:
  - No loading the entire file into RAM.
  - Large files can be handled safely.

### 2. File validation

- Once the upload is marked as completed:
  - Celery task starts **validation**:
    - File type (MIME, extension)
    - Size checks (max limit)
    - Optional structure checks (e.g. CSV header, JSON schema)
- Validation errors are stored in the database as part of the job log.
- If validation fails:
  - Job status is set to `failed`.
  - Errors are exposed via the job detail API.

### 3. Asynchronous parsing (Celery tasks)

- Parsing is done in **Celery tasks**:
  - The file is read directly from S3-compatible storage.
  - For text-based formats (CSV/JSON), parsing may be done in **chunks**.
- Possible patterns:
  - One task for validation → tasks for per-chunk parsing → aggregation task
  - Or a single task that reads and processes in streaming fashion
- Tasks update job progress:
  - Processed chunks / total chunks
  - Processed records / total records

### 4. Saving results

- Parsed and validated data is saved into database models, for example:
  - `ProcessedRecord` (or domain-specific models)
  - `FileProcessingResult` with aggregated stats
- Optionally:
  - Save transformed files or exports back to S3 (e.g. cleaned CSV, JSON).

### 5. Progress & status API

- API endpoints to track the status of each job:
  - `GET /api/jobs/` – list of file processing jobs
  - `GET /api/jobs/<job_id>/` – detailed status:
    - `status`: pending / validating / processing / completed / failed
    - `progress`: 0–100%
    - `processed_chunks`, `total_chunks`
    - `processed_records`, `total_records`
    - `errors`: list/summary of validation or parsing errors
- Clients (SPA/frontend/other services) can poll these endpoints or use WebSockets (optional) for live updates.

---

## Architecture & Components

### Models (`pipeline_app/models.py`)

Example models:

- `FileUpload`
  - `id`
  - `original_filename`
  - `storage_key` (S3 object key)
  - `size`
  - `created_at`

- `ProcessingJob`
  - `id`
  - `file` (ForeignKey to `FileUpload`)
  - `status` (`pending`, `validating`, `processing`, `completed`, `failed`)
  - `progress` (0–100 as integer/decimal)
  - `processed_records`
  - `total_records`
  - `started_at`
  - `finished_at`
  - `error_message` (optional high-level error summary)

- `ProcessingLog`
  - `job` (ForeignKey to `ProcessingJob`)
  - `level` (`INFO`, `WARNING`, `ERROR`)
  - `message`
  - `created_at`

- `ProcessedRecord` (or domain-specific model)
  - Fields for parsed data, e.g.:
    - `job` (ForeignKey)
    - `data` (JSONField) or typed columns

### Tasks (`pipeline_app/tasks.py`)

- `start_validation(job_id)`
  - Basic file checks
  - If valid → queue `start_parsing(job_id)`
  - If invalid → set job status to `failed`

- `start_parsing(job_id)`
  - Read file from S3
  - Parse in chunks
  - Save parsed records
  - Update job progress
  - On success: set status to `completed`
  - On error: set status to `failed`, log error

### Views / API (`pipeline_app/api.py` or `views.py`)

- Upload API (chunked):
  - `UploadInitView`
  - `UploadChunkView`
  - `UploadCompleteView` → create `ProcessingJob` and schedule validation task

- Job API:
  - `ProcessingJobListView`
  - `ProcessingJobDetailView`

(Implemented with DRF for convenience.)

### Storage configuration

- S3-compatible storage configured using environment variables:
  - `S3_ENDPOINT_URL`
  - `S3_ACCESS_KEY`
  - `S3_SECRET_KEY`
  - `S3_BUCKET_NAME`

You can use **MinIO** locally via Docker for development.

---

## Typical flow

1. **Client starts upload**
   - `POST /api/uploads/init/`
   - Server creates `FileUpload` and returns `upload_id`.

2. **Client sends chunks**
   - Repeated `POST /api/uploads/<upload_id>/chunk/` with chunk data / indexes.
   - Server streams chunks to S3-compatible storage.

3. **Client completes upload**
   - `POST /api/uploads/<upload_id>/complete/`
   - Server:
     - Finalizes the file in storage
     - Creates `ProcessingJob`
     - Enqueues `start_validation(job_id)` Celery task

4. **Validation & parsing**
   - Celery validates the file, updates job status → `validating` → `processing`.
   - Parsing tasks read file from S3, parse & save records, update progress.
   - On success: job status → `completed`.
   - On error: job status → `failed` + error logs.

5. **Client polls job status**
   - `GET /api/jobs/<job_id>/`
   - See current `status`, `progress`, and any `errors`.

6. **Client fetches results**
   - Optionally, `GET /api/jobs/<job_id>/results/` (or a filtered `ProcessedRecord` API).

---

## Getting started (local)

> Adjust names and paths to your actual project structure.

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/django-file-processing-pipeline.git
cd django-file-processing-pipeline
