# AWS URL Shortener

A serverless URL shortener built with **AWS Lambda**, **API Gateway**, and **S3**. This project allows users to shorten long URLs and access them via a custom short link.

---

## Architecture

- **Frontend:** Static HTML/JS hosted on S3  
- **API:** HTTP API Gateway connected to Lambda  
- **Storage:** S3 bucket for storing URL mappings  
- **Redirects:** S3 static website hosting for URL redirection  

---

## Prerequisites

- AWS account with appropriate permissions  
- Basic knowledge of AWS services (S3, Lambda, API Gateway)  
- Text editor for code modifications  

---

## Setup Instructions

### 1. Create S3 Buckets

You will need **two S3 buckets**.

#### Bucket A – URL Storage (The Database)

1. Go to **S3 → Create bucket**
2. Bucket name: `url-shortener-data-37950`  
   > Must be globally unique (add random numbers)
3. Region: Choose closest to you (e.g. `us-east-1`)
4. **Block Public Access settings**
   - Uncheck **Block all public access**
   - Check the acknowledgment box
5. Click **Create bucket**

#### Bucket B – Frontend

1. Create another bucket: `url-shortener-frontend-37950`
2.  Uncheck **Block all public access**

---

### 2. Configure Static Website Hosting

Do this for **both buckets**:

1. Go to **S3 Console**
2. Select your bucket
3. Go to **Properties → Static website hosting**
4. Enable and set:
   - **Index document:** `index.html`
   - **Error document:** `error.html`

---

### 3. Deploy Lambda Function

1. Go to **Lambda → Create function**
2. Settings:
   - **Function name:** `url-shortener-backend`
   - **Runtime:** Python 3.14
   - **Architecture:** x86_64
3. Click **Create function**

#### Configure Environment Variables

1. Open the function
2. **Configuration tab → Environment variables → Edit**
3. Add:
   ```text
   BUCKET_NAME = url-shortener-data-37950
   BASE_URL = http://url-shortener-data-37950.s3-website-us-east-1.amazonaws.com

4. Save changes

#### Add the Code

* Replace the function code with the contents of `lambda_function.py`
* Click **Deploy**

#### Add Necessary Permissions

1. In Lambda, open **Configuration → Permissions**
2. Click the **Execution Role**
![Execution role](images/url1.png)
3. On the IAM page:
![IAM](images/url2.png)
   * Click **Add permissions → Attach policies**
   * Attach **AmazonS3FullAccess**

---

### 4. Create API Gateway

Use **HTTP API** (cheaper and simpler CORS).

1. Go to **API Gateway → Create API**
2. Click **Build** under **HTTP API**
3. Add integration:

   * **Integration type:** Lambda
   * **Lambda function:** `url-shortener-backend`
   * **Version:** 2.0 (latest)
4. Click **Create**

#### Create Routes

Create the following routes:

**Route 1 – Create URL**

* Method: `POST`
* Resource path: `/shorten`
* Integration target: Lambda

**Route 2 – Get Stats**

* Method: `GET`
* Resource path: `/stats`
* Integration target: Lambda

**Route 3 – CORS Preflight (Important)**

* Method: `OPTIONS`
* Resource path: `/{proxy+}`
* Integration target: Lambda

#### Configure CORS

* **Access-Control-Allow-Origin:** `*`
* **Access-Control-Allow-Methods:** `GET, POST, OPTIONS`
* **Access-Control-Allow-Headers:** `Content-Type`

Click **Create**

#### Get API Endpoint

Copy the **Invoke URL**, e.g.:

```text
https://abcdef123.execute-api.us-east-1.amazonaws.com
```

You’ll need this for the frontend.

---

### 5. Deploy Frontend to S3

1. Go to **S3 → url-shortener-frontend-37950**
2. Click **Upload → Add files**
3. Upload `index.html`

#### Make It Public

1. Go to **Permissions → Bucket Policy**
2. Paste (replace bucket name):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::url-shortener-frontend-37950/*"
    }
  ]
}
```

#### Set Content-Type (Important)

1. Go to **Objects → index.html**
2. **Properties → Metadata**
3. Ensure:

   ```text
   Content-Type: text/html
   ```

---

### 6. Fix S3 Redirect Bucket Policy

Your URL storage bucket must also be public:

1. Go to **S3 → url-shortener-data-12345 → Permissions**
2. Paste:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowPublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::url-shortener-data-37950/*"
    }
  ]
}
```

---

## Usage

### Shorten a URL

```bash
curl -X POST \
  https://your-api-id.execute-api.us-east-1.amazonaws.com/shorten \
  -H "Content-Type: application/json" \
  -d '{"url":"https://www.example.com"}'
```

**Response:**

```json
{
  "shortUrl": "http://bucket.s3-website-us-east-1.amazonaws.com/abc123",
  "shortCode": "abc123",
  "originalUrl": "https://www.example.com"
}
```

---

### Access Short URL

Visit the returned `shortUrl` in your browser to be redirected.

---

## Frontend Interface

1. Open your S3 static website URL
2. Enter a long URL
3. Click **Shorten**
4. Copy the generated short URL

Here is a photo of how the frontend is
![Frontend](images/url3.png)

---

## Custom Domain Setup (Optional)

For URLs like `https://go.yourdomain.com/abc123`:

1. Purchase a domain (Route 53 or another registrar)
2. Create a **CloudFront distribution** pointing to your S3 bucket
3. Configure DNS records to point to CloudFront

---

## Troubleshooting

### Common Issues

* **Failed to fetch:** Check CORS configuration in API Gateway
* **Redirect not working:** Ensure S3 static website hosting is enabled
* **Empty bucket:** Check Lambda execution role permissions
* **Access Denied on short link:**

  * Verify bucket policy
  * Ensure **Block Public Access** is disabled

### Debugging Steps

* Check **CloudWatch logs** for Lambda errors
* Verify API Gateway CORS settings
* Inspect S3 object metadata

---

## Cleanup

To avoid ongoing charges:

```bash
# Delete S3 bucket
aws s3 rb s3://your-bucket-name --force

# Delete Lambda function
aws lambda delete-function --function-name url-shortener-backend

# Delete API Gateway
aws apigateway delete-api --api-id your-api-id
```

