# Codebase Ingestion & Query API

This API allows you to:

1. Ingest a codebase from a ZIP file.
2. Ingest a codebase from a Git repository.
3. Ask questions about an ingested project.

---

## Base URL

```text
http://localhost:5678/webhook-test
```

---

# 1. Ingest Codebase from ZIP

Uploads a ZIP archive containing a source code repository.

## Endpoint

```http
POST /ingest-codebase?sourceType=zip
```

## Request

### cURL

```bash
curl --location 'http://localhost:5678/webhook-test/ingest-codebase?sourceType=zip' \
--header 'Content-Type: application/zip' \
--form 'zipFile=@"/C:/Users/pca112/Downloads/react-ecom-main.zip"'
```

### Form Data

| Field   | Type | Required | Description                         |
| ------- | ---- | -------- | ----------------------------------- |
| zipFile | File | Yes      | ZIP file containing the source code |

## Success Response

```json
{
  "success": true,
  "projectId": "57cb31e8-75e1-4615-8458-77f5f600393b",
  "message": "Codebase ingested successfully"
}
```

---

# 2. Ingest Codebase from Git Repository

Imports source code directly from a Git repository.

## Endpoint

```http
POST /ingest-codebase?sourceType=git
```

## Request

### cURL

```bash
curl --location 'http://localhost:5678/webhook-test/ingest-codebase?sourceType=git' \
--header 'Content-Type: application/json' \
--data '{
  "repoUrl": "https://github.com/bhargavbhalala189/privateRepo.git",
  "githubToken": "YOUR_GITHUB_PERSONAL_ACCESS_TOKEN"
}'
```

### Request Body

```json
{
  "repoUrl": "https://github.com/username/repository.git",
  "githubToken": "YOUR_GITHUB_PERSONAL_ACCESS_TOKEN"
}
```

### Parameters

| Field       | Type   | Required  | Description                                           |
| ----------- | ------ | --------- | ----------------------------------------------------- |
| repoUrl     | String | Yes       | Git repository URL                                    |
| githubToken | String | Optional* | GitHub Personal Access Token for private repositories |

> *Required only when accessing a private repository.

## Success Response

```json
{
  "success": true,
  "projectId": "57cb31e8-75e1-4615-8458-77f5f600393b",
  "message": "Repository ingested successfully"
}
```

---

# 3. Ask Questions About a Project

Query the ingested codebase using natural language.

## Endpoint

```http
POST /ask
```

## Request

### cURL

```bash
curl --location 'http://localhost:5678/webhook-test/ask' \
--header 'Content-Type: application/json' \
--data '{
  "projectId": "57cb31e8-75e1-4615-8458-77f5f600393b",
  "question": "How shopping working?"
}'
```

### Request Body

```json
{
  "projectId": "57cb31e8-75e1-4615-8458-77f5f600393b",
  "question": "How shopping working?"
}
```

### Parameters

| Field     | Type   | Required | Description                                  |
| --------- | ------ | -------- | -------------------------------------------- |
| projectId | UUID   | Yes      | Project identifier returned during ingestion |
| question  | String | Yes      | Natural language question about the codebase |

## Example Questions

```text
How does authentication work?

Explain the shopping flow.

Where is the cart functionality implemented?

How is payment processing handled?

What APIs are used in this project?

Show the product listing workflow.
```

## Success Response

```json
{
  "success": true,
  "answer": "The shopping flow starts from the ProductList component..."
}
```

---

# Typical Workflow

## Step 1: Ingest a Repository

Choose one of:

### ZIP Upload

```bash
POST /ingest-codebase?sourceType=zip
```

### Git Repository

```bash
POST /ingest-codebase?sourceType=git
```

Save the returned:

```json
{
  "projectId": "57cb31e8-75e1-4615-8458-77f5f600393b"
}
```

---

## Step 2: Ask Questions

```bash
POST /ask
```

```json
{
  "projectId": "57cb31e8-75e1-4615-8458-77f5f600393b",
  "question": "How shopping working?"
}
```

---

# Error Responses

## Invalid Request

```json
{
  "success": false,
  "message": "Missing required fields"
}
```

## Project Not Found

```json
{
  "success": false,
  "message": "Project not found"
}
```

## Repository Access Failed

```json
{
  "success": false,
  "message": "Unable to clone repository"
}
```

## ZIP Processing Failed

```json
{
  "success": false,
  "message": "Invalid ZIP file"
}
```

---

# Security Notes

* Never commit GitHub Personal Access Tokens to source control.
* Use environment variables or secret managers to store tokens.
* Grant the minimum required permissions to GitHub tokens.
* Rotate tokens periodically.

---

# Example End-to-End Flow

```bash
# 1. Ingest Repository
curl --location 'http://localhost:5678/webhook-test/ingest-codebase?sourceType=git' \
--header 'Content-Type: application/json' \
--data '{
  "repoUrl": "https://github.com/example/project.git",
  "githubToken": "YOUR_TOKEN"
}'
```

Response:

```json
{
  "projectId": "57cb31e8-75e1-4615-8458-77f5f600393b"
}
```

```bash
# 2. Ask Question
curl --location 'http://localhost:5678/webhook-test/ask' \
--header 'Content-Type: application/json' \
--data '{
  "projectId": "57cb31e8-75e1-4615-8458-77f5f600393b",
  "question": "How shopping working?"
}'
```

Response:

```json
{
  "answer": "The shopping functionality is implemented using..."
}
```
