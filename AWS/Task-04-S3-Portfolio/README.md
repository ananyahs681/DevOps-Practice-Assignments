
# AWS Task 04 – Portfolio Website Hosting Using Amazon S3

## 1. Project Overview

This project demonstrates how to deploy a responsive static portfolio website using Amazon Simple Storage Service (Amazon S3).

The portfolio showcases professional experience, technical skills, software development projects, and hands-on AWS and DevOps assignments.

The website is hosted directly on Amazon S3 using its static website hosting feature, eliminating the need to provision and maintain an EC2 instance or a dedicated web server.

## 2. Assignment Reference

[Original AWS Task 4 Assignment](https://github.com/mohanDevOps-arch/Skill-Test-1/blob/AWS/Task4.md)

## 3. Objectives

- Create and configure an Amazon S3 bucket.
- Develop a responsive portfolio website using HTML and embedded CSS.
- Configure Amazon S3 static website hosting.
- Upload static website files to the S3 bucket.
- Configure public read-only access using a bucket policy.
- Implement a custom error page.
- Access and verify the deployed website using the S3 website endpoint.
- Document the complete implementation.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Amazon S3 | Static website storage and hosting |
| HTML5 | Website structure and content |
| CSS3 | Responsive styling and layout |
| AWS Management Console | AWS resource configuration |
| JSON | S3 bucket policy configuration |
| Git | Version control |
| GitHub | Source code and documentation |

## 5. Architecture

```text
                User / Web Browser
                        |
                   HTTP Request
                        |
                        v
              S3 Website Endpoint
                        |
                        v
          +-----------------------------+
          |       Amazon S3 Bucket      |
          |  ananyahs-portfolio-task4   |
          |                             |
          |  Static Website Hosting     |
          |  Public Read Bucket Policy  |
          |                             |
          |  +-----------------------+  |
          |  | index.html            |  |
          |  | HTML + Embedded CSS   |  |
          |  +-----------------------+  |
          |                             |
          |  +-----------------------+  |
          |  | error.html            |  |
          |  | Custom Error Page     |  |
          |  +-----------------------+  |
          +-----------------------------+
                        |
                   HTTP Response
                        |
                        v
                Portfolio Website
```

The browser sends an HTTP request to the S3 website endpoint. Amazon S3 retrieves and serves the requested static HTML document.

No EC2 instance, application server, database, or backend service is required.

## 6. AWS Resource Configuration

| Configuration | Value |
|---|---|
| AWS Service | Amazon S3 |
| Bucket Name | ananyahs-portfolio-task4 |
| AWS Region | Asia Pacific (Mumbai) |
| Region Code | ap-south-1 |
| Bucket Type | General Purpose |
| Storage Class | Standard |
| Object Ownership | Bucket owner enforced |
| ACLs | Disabled |
| Versioning | Disabled |
| Default Encryption | SSE-S3 |
| Static Website Hosting | Enabled |
| Hosting Type | Bucket Hosting |
| Index Document | index.html |
| Error Document | error.html |
| Public Access | Read-only through bucket policy |

## 7. Implementation Steps

### Step 1 – Create an S3 Bucket

1. Log in to the AWS Management Console.
2. Navigate to Amazon S3.
3. Select Create bucket.
4. Enter the bucket name `ananyahs-portfolio-task4`.
5. Select Asia Pacific (Mumbai) as the AWS Region.
6. Select General Purpose bucket type.
7. Keep ACLs disabled.
8. Initially keep Block Public Access enabled.
9. Configure default encryption using SSE-S3.
10. Create the bucket.

**Screenshot:**

![S3 Bucket Created](screenshots/01-s3-bucket-created.png)

### Step 2 – Enable Static Website Hosting

1. Open the newly created S3 bucket.
2. Navigate to the Properties tab.
3. Scroll down to Static website hosting.
4. Select Edit.
5. Enable static website hosting.
6. Select Host a static website.
7. Configure `index.html` as the index document.
8. Configure `error.html` as the error document.
9. Save the changes.

Amazon S3 generates a regional website endpoint after static website hosting is enabled.

**Screenshot:**

![Static Website Hosting](screenshots/02-static-website-hosting.png)

### Step 3 – Develop the Portfolio Website

The portfolio website was developed using HTML5 and CSS3.

CSS styling is embedded directly within the HTML document using the style element. This eliminates the need for an external stylesheet.

The website includes:

- Responsive navigation bar.
- Hero section with professional introduction.
- About Me section.
- Technical skills.
- Featured software development and DevOps projects.
- GitHub repository links.
- AWS cloud deployment information.
- Contact section.
- Custom error page.

The portfolio uses a responsive dark theme with blue and purple accents.

#### Source Files

- [Portfolio Website – index.html](index.html)
- [Custom Error Page – error.html](error.html)

The website was previewed locally in a browser before uploading it to Amazon S3.

### Step 4 – Upload Website Files

1. Open the S3 bucket.
2. Navigate to the Objects tab.
3. Select Upload.
4. Add the following files:

   - index.html
   - error.html

5. Upload both files to the root of the bucket.

Both HTML files are self-contained and do not require external CSS or JavaScript dependencies.

**Screenshot:**

![Website Files Uploaded](screenshots/03-website-files-uploaded.png)

### Step 5 – Configure Block Public Access

By default, Amazon S3 restricts public access to protect stored objects.

Since this project requires a publicly accessible website, the bucket-level Block Public Access settings were modified to permit public access through a bucket policy while continuing to block ACL-based public access.

| Block Public Access Setting | Status |
|---|---|
| Block public access through new ACLs | Enabled |
| Block public access through any ACLs | Enabled |
| Block public access through new public bucket policies | Disabled |
| Block public and cross-account access through public bucket policies | Disabled |

Only the portfolio bucket was configured for public website access.

**Screenshot:**

![Block Public Access Configuration](screenshots/04-block-public-access.png)

### Step 6 – Configure the S3 Bucket Policy

A bucket policy was configured to allow anonymous users to retrieve static website objects.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::ananyahs-portfolio-task4/*"
        }
    ]
}
```

#### Bucket Policy Explanation

| Policy Element | Description |
|---|---|
| Version | IAM policy language version |
| Sid | Statement identifier |
| Effect | Allows the specified action |
| Principal | Any user, including anonymous visitors |
| Action | Allows retrieval of S3 objects |
| Resource | Objects within the portfolio bucket |

The policy grants public read access to objects without granting permission to upload, modify, delete, or list bucket contents.

Only public website content should be stored in this bucket.

**Screenshot:**

![S3 Bucket Policy](screenshots/05-bucket-policy.png)

### Step 7 – Access the Deployed Website

The portfolio website was accessed using the S3 static website endpoint.

**Website Endpoint:**

http://ananyahs-portfolio-task4.s3-website.ap-south-1.amazonaws.com

The portfolio loaded successfully through the S3 website endpoint.

#### Portfolio Homepage

![Portfolio Homepage](screenshots/06-portfolio-homepage.png)

#### About Me and Technical Skills

![About Me and Technical Skills](screenshots/07-portfolio-about-skills.png)

#### Featured Projects

![Featured Projects](screenshots/08-portfolio-projects.png)

#### Cloud Deployment and Contact

![Cloud Deployment and Contact](screenshots/09-portfolio-deployment-contact.png)

### Step 8 – Verify the Custom Error Page

A custom error document was configured to provide a user-friendly response when a requested object does not exist.

The error page includes:

- Page not found message.
- Custom CSS styling.
- Navigation link to return to the homepage.

**Test URL:**

http://ananyahs-portfolio-task4.s3-website.ap-south-1.amazonaws.com/nonexistent.html

**Screenshot:**

![Custom Error Page](screenshots/10-custom-error-page.png)

## 8. Website Verification

| Test Case | Expected Result |
|---|---|
| S3 website endpoint | Portfolio homepage loads |
| Navigation links | Navigate to corresponding sections |
| Portfolio content | Professional information is displayed |
| Project links | Open corresponding GitHub repositories |
| Nonexistent page | Custom error document is displayed |
| Anonymous access | Website objects can be retrieved |
| Public write access | Not granted by the bucket policy |

## 9. Project Directory Structure

```text
Task-04-S3-Portfolio/
├── README.md
├── index.html
├── error.html
└── screenshots/
    ├── 01-s3-bucket-created.png
    ├── 02-static-website-hosting.png
    ├── 03-website-files-uploaded.png
    ├── 04-block-public-access.png
    ├── 05-bucket-policy.png
    ├── 06-portfolio-homepage.png
    ├── 07-portfolio-about-skills.png
    ├── 08-portfolio-projects.png
    ├── 09-portfolio-deployment-contact.png
    └── 10-custom-error-page.png
```

## 10. Security Considerations

- Public access is restricted to object retrieval through the bucket policy.
- ACL-based public access remains blocked.
- Default server-side encryption is enabled using SSE-S3.
- No confidential information or AWS credentials are stored in the website bucket.
- S3 website endpoints support HTTP rather than HTTPS directly.
- For production deployments, Amazon CloudFront with a private S3 origin, Origin Access Control, and HTTPS can provide a more secure architecture.

## 11. Cost Considerations

Amazon S3 static website hosting eliminates the need for a continuously running EC2 instance.

Potential charges include:

- S3 object storage.
- GET and PUT requests.
- Data transfer to internet users.

AWS Free Tier benefits or available credits may offset eligible charges.

Unused resources should be removed when they are no longer required.

## 12. Key Learnings

- Creating and managing Amazon S3 buckets.
- Understanding object storage and static website hosting.
- Configuring index and error documents.
- Understanding Block Public Access settings.
- Implementing JSON-based bucket policies.
- Understanding anonymous read-only access.
- Developing self-contained static website files.
- Deploying websites without provisioning web servers.
- Understanding the limitations of S3 website endpoints.
- Documenting AWS deployments using Git and GitHub.

## 13. Result

Successfully deployed a responsive portfolio website using Amazon S3 static website hosting.

The implementation demonstrates static website deployment, S3 bucket configuration, public read-only permissions, embedded CSS styling, and custom error document configuration.

The deployed website is accessible through the regional S3 website endpoint while the source code and implementation documentation are maintained in GitHub.

The website endpoint remains available while the bucket, website hosting configuration, and public read permissions are maintained.

---

**Author:** Ananya H S

**Assignment:** AWS Task 04 – S3 Static Website Hosting

**Status:** Completed
