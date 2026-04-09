# Guide: Full-Stack Deployment with AWS and Load Balancer

This guide explains how to build a harder, production-style CI/CD pipeline for a full-stack application using GitHub Actions and AWS.

For better conceptual understanding of CI/CD, pipelines, and GitHub Actions, refer to [ci-cd-pipelines.md](https://github.com/amansekhon888/CI-CD-Pipeline/blob/bf7281a69ddee4909097a1729210c0060689831a/ci-cd-pipelines.md).

For Docker understanding before moving into cloud deployment, refer to:
[https://github.com/amansekhon888/dockerize-react](https://github.com/amansekhon888/dockerize-react)

This version is designed for a hard-level experiment and includes:

- a React frontend
- a Node.js + Express backend
- GitHub Actions for CI/CD
- AWS for hosting
- a load balancer for backend traffic distribution

This guide is written in a self-contained, student-friendly way.

---

## 1. Aim of the Experiment

The goal of this experiment is to automate the deployment of a full-stack application where:

- the React frontend is hosted on AWS S3
- frontend content is served through CloudFront
- the Express backend runs on AWS EC2
- backend traffic is distributed using an Application Load Balancer
- GitHub Actions performs CI and CD automatically

This setup is closer to a real production deployment.

---

## 2. System Architecture

```text
Users
  |
  +--> CloudFront
         |
         +--> S3 bucket for React frontend
         |
         +--> /api requests to Application Load Balancer
                          |
                          +--> EC2 instance 1 running Express
                          +--> EC2 instance 2 running Express
```

### How the architecture works

- users access the application through CloudFront
- static frontend files are served from S3
- API requests are forwarded to the Application Load Balancer
- the load balancer distributes requests across multiple EC2 instances
- GitHub Actions deploys changes automatically

---

## 3. Technologies Used

This experiment uses:

- GitHub
- GitHub Actions
- React
- Node.js
- Express
- Docker optionally
- AWS S3
- AWS CloudFront
- AWS EC2
- AWS Application Load Balancer
- AWS Systems Manager or Elastic Beanstalk

---

## 4. Deployment Options

You can implement this hard experiment in two ways:

### Option A: Elastic Beanstalk

Use Elastic Beanstalk when:

- you want easier deployment
- you want AWS to manage instances, scaling, and load balancing
- you want simpler configuration

### Option B: EC2 + ALB

Use EC2 + Application Load Balancer when:

- you want full control over servers
- you want to understand infrastructure more deeply
- you want to learn real backend deployment and traffic distribution

This guide mainly explains the EC2 + ALB method, then shows how Elastic Beanstalk fits as an alternative.

---

## 5. Prerequisites

Before starting, make sure you have:

- an AWS account: [https://aws.amazon.com/](https://aws.amazon.com/)
- a GitHub repository
- a React app inside `client/`
- a Node.js + Express app inside `server/`
- separate `package.json` files for frontend and backend
- an IAM user or IAM role with deployment permissions

---

## 6. Recommended Project Structure

```text
project-root/
|-- client/
|   |-- package.json
|   |-- src/
|   |-- public/
|
|-- server/
|   |-- package.json
|   |-- server.js
|
|-- .github/
|   |-- workflows/
|       |-- ci.yml
|       |-- cd.yml
```

---

## 7. Step 1: Add Required npm Scripts

### Example `client/package.json`

```json
{
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test --watchAll=false"
  }
}
```

### Example `server/package.json`

```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "test": "node --test"
  }
}
```

---

## 8. Step 2: Create the CI Workflow

Create the file:

```text
.github/workflows/ci.yml
```

Use this workflow:

```yaml
name: CI Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  frontend:
    name: Frontend CI
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: client

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
          cache-dependency-path: client/package-lock.json

      - name: Install dependencies
        run: npm ci

      - name: Run frontend tests
        run: npm test -- --watchAll=false

      - name: Build frontend
        run: npm run build

  backend:
    name: Backend CI
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: server

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
          cache-dependency-path: server/package-lock.json

      - name: Install dependencies
        run: npm ci

      - name: Run backend tests
        run: npm test
```

This workflow ensures that only validated code moves to deployment.

---

## 9. Step 3: Create the Frontend Infrastructure

### 9.1 Create an S3 Bucket

1. open AWS S3: [https://aws.amazon.com/s3/](https://aws.amazon.com/s3/)
2. create a new bucket
3. use a globally unique bucket name
4. keep versioning enabled if possible
5. use this bucket to store the React production build

### 9.2 Create a CloudFront Distribution

1. open AWS CloudFront: [https://aws.amazon.com/cloudfront/](https://aws.amazon.com/cloudfront/)
2. create a distribution
3. set the S3 bucket as the origin
4. set the default root object to `index.html`
5. if using React Router, redirect `403` and `404` to `/index.html`

This allows the frontend to load properly even with client-side routing.

---

## 10. Step 4: Create the Backend Infrastructure with EC2 + ALB

### 10.1 Launch EC2 Instances

Launch at least two EC2 instances.

Recommended setup:

- use Ubuntu or Amazon Linux
- install Node.js
- install Git
- install PM2
- place both instances in the same VPC

### Example setup commands for Ubuntu

```bash
sudo apt update
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs git
sudo npm install -g pm2
```

### 10.2 Create an Application Load Balancer

1. open EC2 dashboard: [https://aws.amazon.com/ec2/](https://aws.amazon.com/ec2/)
2. go to `Load Balancers`
3. create an `Application Load Balancer`
4. choose `internet-facing`
5. attach it to public subnets
6. add listeners for `HTTP 80`
7. add `HTTPS 443` if SSL is configured

### 10.3 Create a Target Group

1. create a target group of type `Instances`
2. choose protocol `HTTP`
3. choose application port such as `3000` or `5000`
4. configure health check path as `/health`
5. register both EC2 instances

### 10.4 Add a Health Route in Express

In your Express server:

```js
app.get('/health', (req, res) => {
  res.status(200).json({ status: 'ok' });
});
```

This route helps the load balancer verify that each backend instance is healthy.

---

## 11. Step 5: Configure Security Groups

### Security group for ALB

- allow inbound `80` from the internet
- allow inbound `443` from the internet if HTTPS is used

### Security group for EC2

- allow inbound application port only from the ALB security group
- allow SSH only from your trusted IP if needed

This improves security and prevents direct public access to the backend app.

---

## 12. Step 6: Prepare EC2 for Deployment

On each EC2 instance:

```bash
mkdir -p /var/www/app
cd /var/www/app
git clone https://github.com/your-username/your-repo.git .
cd server
npm install
pm2 start server.js --name server
pm2 save
pm2 startup
```

Also make sure:

- SSM Agent is installed and running
- the EC2 instance has an IAM role for Systems Manager

Using AWS Systems Manager is safer than direct SSH-based deployment.

---

## 13. Step 7: Add GitHub Secrets

In your GitHub repository, open:

`Settings > Secrets and variables > Actions`

Add these secrets:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_REGION`
- `S3_BUCKET_NAME`
- `CLOUDFRONT_DISTRIBUTION_ID`
- `EC2_INSTANCE_ID_1`
- `EC2_INSTANCE_ID_2`

You may also add app-specific secrets such as:

- `JWT_SECRET`
- `MONGO_URI`
- database credentials

---

## 14. Step 8: Create the CD Workflow for AWS

Create the file:

```text
.github/workflows/cd.yml
```

Use this workflow:

```yaml
name: CD Pipeline AWS

on:
  push:
    branches:
      - main

jobs:
  deploy-frontend:
    name: Deploy Frontend to S3 and CloudFront
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: client

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
          cache-dependency-path: client/package-lock.json

      - name: Install frontend dependencies
        run: npm ci

      - name: Build frontend
        run: npm run build

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}

      - name: Upload build to S3
        run: aws s3 sync build/ s3://${{ secrets.S3_BUCKET_NAME }} --delete

      - name: Invalidate CloudFront cache
        run: aws cloudfront create-invalidation --distribution-id ${{ secrets.CLOUDFRONT_DISTRIBUTION_ID }} --paths "/*"

  deploy-backend:
    name: Deploy Backend to EC2
    runs-on: ubuntu-latest
    needs: deploy-frontend

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}

      - name: Deploy to EC2 instance 1 using SSM
        run: |
          aws ssm send-command \
            --instance-ids "${{ secrets.EC2_INSTANCE_ID_1 }}" \
            --document-name "AWS-RunShellScript" \
            --comment "Deploy Node backend" \
            --parameters 'commands=[
              "cd /var/www/app/server",
              "git pull origin main",
              "npm ci",
              "pm2 restart server || pm2 start server.js --name server"
            ]'

      - name: Deploy to EC2 instance 2 using SSM
        run: |
          aws ssm send-command \
            --instance-ids "${{ secrets.EC2_INSTANCE_ID_2 }}" \
            --document-name "AWS-RunShellScript" \
            --comment "Deploy Node backend" \
            --parameters 'commands=[
              "cd /var/www/app/server",
              "git pull origin main",
              "npm ci",
              "pm2 restart server || pm2 start server.js --name server"
            ]'
```

---

## 15. Step 9: Zero-Downtime Deployment Idea

To reduce downtime:

1. deploy to one EC2 instance first
2. wait for health checks to pass
3. deploy to the second instance
4. let the ALB continue routing traffic to healthy instances

This is safer than restarting all servers at the same time.

---

## 16. Step 10: Branch Protection

In GitHub:

1. open `Settings`
2. open `Branches`
3. add a rule for `main`
4. require pull requests before merging
5. require CI checks to pass

This helps ensure that production deployments only happen from tested code.

---

## 17. Step 11: End-to-End Testing

After setup:

1. push code to a feature branch
2. open a pull request
3. confirm that the CI workflow passes
4. merge the pull request into `main`
5. confirm that the CD workflow runs
6. verify frontend files are updated in S3
7. verify CloudFront serves the latest frontend
8. verify the backend responds correctly through the ALB

---

## 18. Elastic Beanstalk Alternative

If you want a simpler AWS option, you can deploy the backend with Elastic Beanstalk instead of managing EC2 instances manually.

### Why use Elastic Beanstalk

- easier configuration
- built-in deployment support
- can manage scaling and load balancing
- less manual server setup

### Basic Elastic Beanstalk flow

1. create an Elastic Beanstalk application
2. create an environment for the Node.js backend
3. connect the backend code repository
4. deploy new application versions through GitHub Actions or AWS CLI

This is a good option when you want AWS hosting with less infrastructure management.

Elastic Beanstalk reference:
[https://aws.amazon.com/elasticbeanstalk/](https://aws.amazon.com/elasticbeanstalk/)

---

## 19. Advantages of This Setup

This hard experiment provides:

- automated CI and deployment
- cloud hosting for frontend and backend
- scalable frontend delivery through CloudFront
- multiple backend instances for reliability
- load balancing for traffic distribution
- production-style deployment understanding

---

## 20. Viva Questions

Here are some likely viva questions:

1. Why is CloudFront used with S3?
2. What is the role of the Application Load Balancer?
3. Why do we use multiple EC2 instances?
4. What is the purpose of the `/health` route?
5. Why is SSM preferred over SSH for deployment?
6. What is the difference between Elastic Beanstalk and EC2 deployment?
7. What is the benefit of separating CI and CD workflows?

---

## 21. Conclusion

In this experiment, you created a harder CI/CD setup for a full-stack application using GitHub Actions and AWS.

You learned how to:

- validate code automatically with CI
- deploy a React frontend using S3 and CloudFront
- deploy an Express backend on EC2
- distribute traffic using an Application Load Balancer
- manage deployment in a production-style cloud setup

This experiment is a strong example of real-world full-stack CI/CD and cloud deployment practice.

For theory revision, read [ci-cd-pipelines.md](./ci-cd-pipelines.md).
For Docker background, see [https://github.com/amansekhon888/dockerize-react](https://github.com/amansekhon888/dockerize-react).
