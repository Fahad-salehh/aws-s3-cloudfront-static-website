# Static Website on Private S3 + CloudFront (OAC)

## What I Built
As my second hands-on project while preparing for the **AWS Solutions Architect Associate (SAA-C03)** exam, I hosted a static HTML website in a **private Amazon S3 bucket** (with **Block All Public Access** turned on) and delivered it globally over **HTTPS** through **Amazon CloudFront** using **Origin Access Control (OAC)**.

## Architecture
![Architecture Diagram](architecture.png)

## Services Used
- **Amazon S3:** Private bucket (`us-east-1`) storing [website/index.html](website/index.html) with all public access blocked.
- **Amazon CloudFront:** Content Delivery Network (CDN) caching and serving the website from global edge locations over HTTPS.
- **Origin Access Control (OAC) + S3 Bucket Policy:** Allows **only** my specific CloudFront distribution (`AWS:SourceArn`) to read objects from the private S3 bucket.

## Steps I Followed
1. Created a private S3 bucket (`demo-cloudfront-fahad-v99`) keeping **Block all public access = On**, and uploaded [index.html](website/index.html).
2. Tested the direct S3 Object URL in the browser and confirmed it returned **`AccessDenied`**.
3. Created a **CloudFront Distribution** pointing to the S3 bucket origin and created an **Origin Access Control (OAC)** setting so CloudFront signs every request sent to S3.
4. Copied the generated **S3 Bucket Policy** from CloudFront and saved it under the S3 bucket's **Permissions** tab (`Principal: cloudfront.amazonaws.com` restricted by `AWS:SourceArn`).
5. Opened the CloudFront domain (`d3jhb055c8qpd3.cloudfront.net/index.html`) over HTTPS and verified the website loaded properly while direct S3 access stayed blocked.
6. Disabled and deleted the CloudFront distribution and emptied/deleted the S3 bucket after testing.

## What I Learned
- Why using **S3 + CloudFront with OAC** is much more secure than enabling old S3 Static Website Hosting on a public bucket.
- How **Block Public Access** and an **S3 Bucket Policy** work together: public internet requests get `AccessDenied`, while authenticated requests from CloudFront (`AWS:SourceArn`) are allowed.
- If I want the root CloudFront domain (`https://dxxxx.cloudfront.net`) to open `index.html` automatically without typing `/index.html` at the end, I need to set **Default root object = `index.html`** in the CloudFront distribution settings.

---

## Screenshots

### 1. Private S3 Bucket (`Block all public access: On`) & Uploaded File
![S3 Block Public Access](screenshots/01-s3-block-public-access.png)
![S3 Object Overview](screenshots/02-s3-object-overview.png)

### 2. Direct S3 URL Blocked (`AccessDenied`)
Opening the S3 Object URL directly in the browser is denied because the bucket is private:

![Direct S3 Access Denied](screenshots/03-direct-s3-access-denied.png)

### 3. CloudFront Distribution & OAC S3 Bucket Policy
![CloudFront Distribution](screenshots/04-cloudfront-distribution.png)
![S3 Bucket Policy OAC](screenshots/05-s3-bucket-policy-oac.png)

### 4. Website Working Live Through CloudFront (`HTTPS`)
![CloudFront Live Website](screenshots/06-cloudfront-https-live.png)
