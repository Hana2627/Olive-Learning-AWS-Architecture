# S3 Static Website Hosting

## 1. Project Overview

The next stage of the Olive Learning project involves hosting a public-facing static website using Amazon S3 and connecting it to the existing domain through Route 53.

## 2. Architecture and Bucket Configuration

A new general purpose S3 bucket named `olivelearning.org` was created in the Production AWS account in the eu-north-1 (Stockholm) region.


<img width="947" height="299" alt="Screenshot 2026-12-31 at 09 47 25" src="https://github.com/user-attachments/assets/d94a13a5-801b-45c6-ac79-ce057bb0a9a5" />

The bucket name matches the domain name to support direct DNS routing through Route 53 to the S3 website endpoint.

The website bucket is separate from the private English and Maths content storage buckets in the General account. This separates publicly accessible website files from internal educational resources.

<img width="1133" height="409" alt="Screenshot 2026-12-31 at 10 48 52" src="https://github.com/user-attachments/assets/af9d8ee7-2cff-4b2f-acca-ad7f03e6ddf9" />

The original bucket was created in Stockholm (eu-north-1). I decided to use London (eu-west-2) for regional consistency with my existing Olive Learning S3 buckets. As the region of an existing S3 bucket cannot be changed, I deleted the empty bucket. However, AWS had not yet released the bucket name across its global namespace.

Rather than delaying the project, I created www.olivelearning.org in London to host the website. The root domain will be configured to redirect to this address once the original bucket name becomes available.

Eventually the olivelearning.org bucket name became available again and I created a public access bucket to redirect to www.olivelearning.org. 

<img width="1129" height="379" alt="Screenshot 2026-12-31 at 11 56 16" src="https://github.com/user-attachments/assets/67b9c394-1898-4a46-8c8a-6038d033ab59" />


### 2.1 Static Website Hosting

Static website hosting was enabled within the Properties tab of the S3 bucket. AWS generated a regional website endpoint through which the website can be accessed. I will configure public read permissions so anonymous users can retrieve the website files.

<img width="1174" height="364" alt="Screenshot 2026-12-31 at 10 58 09" src="https://github.com/user-attachments/assets/17e0465e-6952-497f-a9d6-87d6001666a2" />


## 3. Bucket Permissions

As this website will be accessible to the public, visitors need to be able to view its content without having to authenticate through AWS IAM. I will create a resource-based bucket policy using s3:GetObject to allow public read access. This will allow visitors to retrieve website files without giving them permission to upload, delete or list objects within the bucket.


<img width="1647" height="767" alt="Screenshot 2026-12-31 at 11 02 12" src="https://github.com/user-attachments/assets/0fbc1441-2128-4c71-abbf-0e2a26c2d305" />

## Website Deployment and Testing

I uploaded the HTML file and welcome image to the S3 bucket and accessed the website using the S3 website endpoint. I then tested the website in an incognito browser window to confirm that anonymous users could access the website without AWS authentication. The website loaded successfully, confirming that static website hosting and public read permissions were working as intended.


<img width="1664" height="385" alt="Screenshot 2026-12-31 at 12 01 43" src="https://github.com/user-attachments/assets/d998bb63-6da9-463a-a818-081836e6edba" />

<img width="3492" height="1986" alt="s3-website-anonymous-access" src="https://github.com/user-attachments/assets/9942cd37-ab2f-40de-8f9f-d91f95d9df06" />




