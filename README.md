# CI/CD Pipeline for Creating and Storing an AWS Lambda Layer

An automated pipeline that pulls code from **GitHub**, builds a **Lambda Layer** with **AWS CodeBuild**, packages it as a **ZIP file**, and stores it in **Amazon S3**. Every push to `main` re-runs the whole process with no manual steps.

**Region used:** Asia Pacific (Mumbai) `ap-south-1`

## Architecture

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[AWS CodePipeline]
    C --> D[Source Stage<br/>pull code from GitHub]
    D --> E[AWS CodeBuild<br/>install libraries, create ZIP]
    E --> F[Amazon S3 Bucket<br/>layers/lambda-layer.zip]
    F --> G[Deployment ready:<br/>use as AWS Lambda Layer]
```

## AWS services used

| Service | Purpose |
|---|---|
| GitHub | Source code repository |
| AWS CodePipeline | Orchestrates the workflow and triggers it on every push |
| AWS CodeBuild | Installs libraries and creates the ZIP |
| Amazon S3 | Stores the ZIP artifact (versioning enabled) |
| AWS IAM | Permissions between services |
| AWS Lambda | Used at the end to prove the layer works |

## Repository files

| File | What it does |
|---|---|
| `requirements.txt` | List of Python libraries to include in the layer |
| `buildspec.yml` | Instructions CodeBuild follows to build and upload the ZIP |

`requirements.txt`
```
requests
six
```

`buildspec.yml`
```yaml
version: 0.2

phases:
  install:
    runtime-versions:
      python: 3.12
  build:
    commands:
      - mkdir -p python
      - 'pip install -r requirements.txt -t python/ --platform manylinux2014_x86_64 --only-binary=:all:'
      - zip -r lambda-layer.zip python
      - aws s3 cp lambda-layer.zip s3://$BUCKET_NAME/layers/lambda-layer.zip

artifacts:
  files:
    - lambda-layer.zip
```

Lambda Layers must keep libraries inside a folder named `python/`, which is why the build installs into `python/` before zipping.

---

## Step 1: Source code in GitHub

Created a public repository `lambda-layer-pipeline` and uploaded `buildspec.yml` and `requirements.txt` to the `main` branch. The repository is the single source of truth that the pipeline watches.

![GitHub repository with README, buildspec.yml and requirements.txt](images/01-github-repo.jpg)
*GitHub repository with README, buildspec.yml and requirements.txt*


## Step 2: Create the S3 bucket

The bucket stores the finished ZIP. Settings used: general purpose bucket in Mumbai, all public access blocked, versioning enabled so older ZIPs are kept.

![Bucket name and region](images/02-s3-bucket-name.jpg)
*Bucket name and region*

![ACLs disabled and Block all public access on](images/03-s3-block-public-access.jpg)
*ACLs disabled and Block all public access on*

![Bucket versioning enabled](images/04-s3-versioning.jpg)
*Bucket versioning enabled*

![Bucket created (empty for now)](images/05-s3-bucket-created.jpg)
*Bucket created (empty for now)*


## Step 3: Create the CodeBuild project

CodeBuild is the worker that follows `buildspec.yml`. Settings: source GitHub (public repository), managed image Amazon Linux `standard:5.0`, new service role, buildspec from the repo, no artifacts, CloudWatch logs on, and an environment variable `BUCKET_NAME` with the bucket name.

![Project name `lambda-layer-build`](images/06-codebuild-project-name.jpg)
*Project name `lambda-layer-build`*

![Source: GitHub public repository URL](images/08-codebuild-source.jpg)
*Source: GitHub public repository URL*

![Environment: on-demand EC2, managed image](images/09-codebuild-environment.jpg)
*Environment: on-demand EC2, managed image*

![Image set to amazonlinux-x86_64-standard:5.0](images/15-codebuild-image-5-0.jpg)
*Image set to amazonlinux-x86_64-standard:5.0*

![Environment variable BUCKET_NAME](images/14-codebuild-environment-variable.jpg)
*Environment variable BUCKET_NAME*

![Artifacts: no artifacts. Logs: CloudWatch](images/12-codebuild-artifacts-logs.jpg)
*Artifacts: no artifacts. Logs: CloudWatch*

![Project created](images/16-codebuild-project-created.jpg)
*Project created*


## Step 4: Give CodeBuild permission to write to S3 (IAM)

CodeBuild's service role had no permission to upload to the bucket, so an inline policy `lambda-layer-s3-upload` was added. It allows only `s3:PutObject` on the `layers/` folder of this one bucket (least privilege).

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::lambda-layer-artifacts-sukitha-3119/layers/*"
    }
  ]
}
```

![Policy attached to the CodeBuild service role](images/17-iam-s3-upload-policy.jpg)
*Policy attached to the CodeBuild service role*


## Step 5: First manual build (test before automating)

Before building the pipeline, the build was run by hand to confirm it works. The first attempt failed (see Challenges). After the fix it succeeded.

![First build started](images/18-first-build-started.jpg)
*First build started*

![Build succeeded after fixing buildspec.yml](images/20-build-succeeded.jpg)
*Build succeeded after fixing buildspec.yml*

![S3 now has a layers/ folder](images/21-s3-layers-folder.jpg)
*S3 now has a layers/ folder*

![lambda-layer.zip created (1.1 MB)](images/22-s3-lambda-layer-zip.jpg)
*lambda-layer.zip created (1.1 MB)*


## Step 6: Create the CodePipeline

The pipeline has two stages: **Source** (GitHub via GitHub App, branch `main`) and **Build** (CodeBuild project `lambda-layer-build`). Test and deploy stages were skipped because the build already uploads the ZIP to S3.

![Source provider: GitHub (via GitHub App)](images/25-select-github-app-provider.jpg)
*Source provider: GitHub (via GitHub App)*

![Creating the connection `github-connection`](images/26-create-github-connection.jpg)
*Creating the connection `github-connection`*

![Connection selected](images/27-connection-selected.jpg)
*Connection selected*

![Pipeline created and running](images/28-pipeline-created.jpg)
*Pipeline created and running*

![Source and Build both succeeded](images/29-pipeline-first-run-green.jpg)
*Source and Build both succeeded*


## Step 7: Prove the automation (push triggers the pipeline)

Added `six` to `requirements.txt` and committed it. The pipeline started on its own, rebuilt the ZIP, and S3 now holds the newer, larger file (1.1 MB to 1.2 MB). Older versions are kept because of bucket versioning.

![Pipeline triggered automatically by the commit "Update requirements.txt"](images/30-pipeline-auto-trigger-green.jpg)
*Pipeline triggered automatically by the commit "Update requirements.txt"*

![Buckets: our artifact bucket plus the one CodePipeline created for its own use](images/31-s3-buckets-list.jpg)
*Buckets: our artifact bucket plus the one CodePipeline created for its own use*

![Updated lambda-layer.zip (1.2 MB, 02:57)](images/32-s3-updated-zip.jpg)
*Updated lambda-layer.zip (1.2 MB, 02:57)*


## Step 8: Use the ZIP as a Lambda Layer (verification)

Created a layer from the ZIP in S3 (Python 3.12, x86_64), attached it to a test function, and ran code that imports `requests` and `six`. These libraries exist only because of the layer.

![Layer version 2, python3.12, x86_64](images/38-layer-version-2-python312.jpg)
*Layer version 2, python3.12, x86_64*

![Test function `layer-test` created (Python 3.12)](images/39-lambda-function-created.jpg)
*Test function `layer-test` created (Python 3.12)*

![Layer attached to the function](images/40-layer-attached-to-function.jpg)
*Layer attached to the function*

![Test code deployed](images/42-code-deployed.jpg)
*Test code deployed*

![Test result: Status Succeeded, "Layer works!", requests 2.34.2](images/43-test-result-layer-works.jpg)
*Test result: Status Succeeded, "Layer works!", requests 2.34.2*

Test code:

```python
import requests
import six

def lambda_handler(event, context):
    return {
        "message": "Layer works!",
        "requests": requests.__version__,
        "six": six.__version__
    }
```


---

## Challenges faced and how they were fixed

### 1. Environment variable saved as a Tag
`BUCKET_NAME` was first added under **Tags**, which are only labels and cannot be read by the build.
**Fix:** removed the tag and added it under **Environment variables**.

![Mistake: BUCKET_NAME entered as a tag](images/07-codebuild-env-var-in-tags-mistake.jpg)
*Mistake: BUCKET_NAME entered as a tag*

![Tag removed](images/13-codebuild-tag-removed.jpg)
*Tag removed*

### 2. "Build command should not be empty"
The buildspec option defaulted to *Insert build commands*.
**Fix:** selected **Use a buildspec file** so CodeBuild reads `buildspec.yml` from the repo.

![Error: build command should not be empty](images/11-codebuild-empty-build-command-error.jpg)
*Error: build command should not be empty*

### 3. Different image version
The image defaulted to `standard:6.0`, but the setup was planned for `standard:5.0`.
**Fix:** changed it to `aws/codebuild/amazonlinux-x86_64-standard:5.0`.

![Default image was 6.0](images/10-codebuild-image-6-0-default.jpg)
*Default image was 6.0*

### 4. First build failed: YAML error
The `pip install` line contains `:all:`, and the trailing colon made YAML read the line as a key instead of a command (`YAML_FILE_ERROR ... Expected Commands[1] to be of string type`).
**Fix:** wrapped the whole command in single quotes in `buildspec.yml`.

![Build log showing the YAML_FILE_ERROR](images/19-build-failed-yaml-error.jpg)
*Build log showing the YAML_FILE_ERROR*

### 5. "Connection isn't in Available status" in CodePipeline
The connection name was typed into the box, but no real GitHub connection existed yet.
**Fix:** used **Connect to GitHub**, installed the AWS GitHub App on the repository, and clicked **Connect**. The connection then appeared as a valid ARN.

![Source stage before the connection existed](images/23-pipeline-source-github-app.jpg)
*Source stage before the connection existed*

![Error: connection not in Available status](images/24-connection-not-available-error.jpg)
*Error: connection not in Available status*

### 6. Lambda layer: "You must select an S3 object"
The Lambda console needs an **S3 URI** (`s3://bucket/key`), but an `https://` link had been pasted.
**Fix:** used the `s3://` form, or the **Browse S3** button.

![Red error with the https link](images/34-layer-s3-uri-error.jpg)
*Red error with the https link*

![Choosing the ZIP with Browse S3](images/37-browse-s3-for-zip.jpg)
*Choosing the ZIP with Browse S3*

### 7. Layer created with the wrong runtime (Python 3.15)
The runtime field defaulted to Python 3.15, but the libraries were built for 3.12, so the layer would not show up for a 3.12 function.
**Fix:** created **layer version 2** with Python 3.12 selected.

![Runtime showing Python 3.15](images/35-layer-wrong-runtime.jpg)
*Runtime showing Python 3.15*

![Layer version 1 with python3.15](images/36-layer-version-1.jpg)
*Layer version 1 with python3.15*

### 8. Typo in the test code
`__version__` needs **two underscores** on each side; the first attempt had one, which would raise an error.
**Fix:** corrected lines 7 and 8 and redeployed.

![Code with the single-underscore typo](images/41-code-typo.jpg)
*Code with the single-underscore typo*

---

## Results

- Pushing to GitHub starts CodePipeline automatically.
- CodeBuild installs the libraries and creates `lambda-layer.zip`.
- The ZIP is stored in S3 at `layers/lambda-layer.zip`, with older versions kept by versioning.
- The ZIP works as a Lambda Layer: a Python 3.12 function imported `requests` and `six` from it.

## Possible improvements

- Add a deploy stage (for example CodeBuild or Lambda `publish-layer-version`) so the layer is published automatically.
- Pin library versions in `requirements.txt` for repeatable builds.
- Add a Python 3.13 or arm64 build target.

## Cleanup (to avoid charges)

After the demo, delete: the pipeline, CodeBuild project, Lambda function, layer versions, both S3 buckets (empty first), the GitHub connection, and the CloudWatch log groups.

![CloudWatch home (log groups can be deleted under Logs, Log Management)](images/44-cloudwatch-cleanup.jpg)
*CloudWatch home (log groups can be deleted under Logs, Log Management)*

## Cost note

CodeBuild includes 100 free build minutes a month and CodePipeline has a free monthly allowance. The builds here ran about a minute each, so this project should cost next to nothing.
