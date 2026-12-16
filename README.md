# Hosting a Static Website on AWS EC2 using GitHub Actions (CI/CD) 7

## Project Overview

This project demonstrates how to host a static website on an AWS EC2 Ubuntu Server using Nginx and automate website deployment through GitHub Actions.

Whenever changes are committed to the `main` branch of the GitHub repository, GitHub Actions automatically triggers the deployment workflow, connects to the EC2 instance using SSH, and transfers the updated website files using `rsync`.

This eliminates the need for manual file transfers and enables Continuous Integration and Continuous Deployment (CI/CD).

## Architecture

```text
Developer
   |
   | Push / Commit Code
   v
GitHub Repository
   |
   | Trigger Workflow
   v
GitHub Actions Runner
   |
   | Checkout Repository
   | SSH Authentication
   | rsync File Transfer
   |
   v
AWS EC2 Ubuntu Server
   |
   | /var/www/html/
   v
Nginx Web Server
   |
   | HTTP (Port 80)
   v
User Browser
```

## Technologies Used

- **AWS EC2:** Cloud-based virtual server.
- **Ubuntu Server:** Operating system for the EC2 instance.
- **Nginx:** Web server used to host the static website.
- **GitHub:** Source code management and repository hosting.
- **GitHub Actions:** CI/CD automation.
- **SSH:** Secure connection between GitHub Actions and EC2.
- **Rsync:** Synchronization and transfer of website files.
- **HTML:** Website structure.
- **CSS:** Website styling.
- **JavaScript:** Website functionality.

## Project Structure

```text
aws-ec2-static-website/
│
├── index.html
├── style.css
├── script.js
│
└── .github/
    └── workflows/
        └── deploy.yml
```

## Step 1: Launch AWS EC2 Instance

1. Open the AWS Management Console.
2. Navigate to EC2 and launch a new instance.
3. Select Ubuntu Server 24.04 LTS.
4. Choose an appropriate instance type.
5. Create or select an SSH key pair.
6. Configure the Security Group.

### Security Group Inbound Rules

| Type | Port | Source |
|---|---|---|
| SSH | 22 | My IP / Trusted deployment source |
| HTTP | 80 | 0.0.0.0/0 |

Launch the EC2 instance and note its public IPv4 address.

## Step 2: Connect to EC2 and Install Nginx

Connect to the Ubuntu server:

```bash
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

Update the system:

```bash
sudo apt update
sudo apt upgrade -y
```

Install Nginx:

```bash
sudo apt install nginx -y
```

Start and enable Nginx:

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

Verify the service:

```bash
sudo systemctl status nginx
```

Open the EC2 public IP in a browser to verify the default Nginx welcome page.

## Step 3: Configure Website Directory Permissions

Nginx uses `/var/www/html/` as its default website directory.

Allow the Ubuntu user to deploy files into this directory:

```bash
sudo chown -R ubuntu:ubuntu /var/www/html
sudo chmod -R 755 /var/www/html
```

Verify directory permissions:

```bash
ls -ld /var/www/html
```

## Step 4: Create the GitHub Repository

Create a GitHub repository named:

`aws-ec2-static-website`

Add the following website files:

- `index.html`
- `style.css`
- `script.js`

Create the GitHub Actions workflow directory:

`.github/workflows/`

Inside it, create:

`deploy.yml`

## Step 5: Configure GitHub Secrets

GitHub Actions needs SSH authentication to connect to the EC2 instance.

Navigate to:

**GitHub Repository → Settings → Secrets and variables → Actions → New repository secret**

Create the following secrets:

| Secret Name | Value |
|---|---|
| EC2_HOST | EC2 Public IPv4 Address |
| EC2_SSH_KEY | Complete EC2 Private Key Contents |

These secrets allow the workflow to connect to EC2 without exposing credentials in the repository.

Never commit your private SSH key to GitHub.

## Step 6: Configure GitHub Actions Workflow

Create the file:

`.github/workflows/deploy.yml`

Add the following configuration:

```yaml
name: Deploy Static Website to AWS EC2

on:
  push:
    branches:
      - main

  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup SSH
        uses: webfactory/ssh-agent@v0.9.0
        with:
          ssh-private-key: ${{ secrets.EC2_SSH_KEY }}

      - name: Deploy Website to EC2
        env:
          EC2_HOST: ${{ secrets.EC2_HOST }}
        run: |
          mkdir -p ~/.ssh
          ssh-keyscan -H "$EC2_HOST" >> ~/.ssh/known_hosts

          rsync -avz --delete \
            --exclude='.git/' \
            --exclude='.github/' \
            -e "ssh" \
            ./ ubuntu@"$EC2_HOST":/var/www/html/

      - name: Deployment Successful
        run: echo "Website deployed successfully!"
```

## Step 7: Understand the Deployment Process

### 1. Checkout Repository

```yaml
uses: actions/checkout@v4
```

Downloads the GitHub repository code into the GitHub Actions runner.

### 2. SSH Authentication

```yaml
uses: webfactory/ssh-agent@v0.9.0
```

Loads the EC2 private key from GitHub Secrets into the SSH agent.

### 3. SSH Host Verification

```bash
ssh-keyscan -H "$EC2_HOST" >> ~/.ssh/known_hosts
```

Adds the EC2 SSH host key to the runner's known hosts. In production, verify its fingerprint independently.

### 4. File Deployment Using Rsync

```bash
rsync -avz --delete \
  --exclude='.git/' \
  --exclude='.github/' \
  -e "ssh" \
  ./ ubuntu@"$EC2_HOST":/var/www/html/
```

**Explanation:**

- `rsync`: Synchronizes website files.
- `-a`: Archive mode.
- `-v`: Verbose output.
- `-z`: Compresses transferred data.
- `--delete`: Removes destination files not present in the source.
- `--exclude`: Excludes specified directories.
- `-e "ssh"`: Transfers files over SSH.
- `./`: Current GitHub Actions runner working directory.
- `ubuntu@`: EC2 SSH username.
- `$EC2_HOST`: EC2 public IP address.
- `/var/www/html/`: Destination directory on EC2.

This command performs the actual transfer of website files from the GitHub Actions runner to the EC2 instance.

## Step 8: Test Automatic Deployment

1. Open the GitHub repository.
2. Edit `index.html`.
3. Change the website heading or content.
4. Commit the changes to the `main` branch.
5. Navigate to the Actions tab.
6. Verify that the deployment workflow completes successfully.
7. Open the EC2 public IP in your browser.

The updated website should appear automatically without manually copying files to the server.

## Step 9: Verify Deployment on EC2

Connect to EC2:

```bash
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

Check deployed files:

```bash
ls -l /var/www/html/
```

Verify Nginx:

```bash
sudo systemctl status nginx
```

Test Nginx configuration:

```bash
sudo nginx -t
```

Verify the website response:

```bash
curl http://localhost
```

## Troubleshooting

| Issue | Possible Solution |
|---|---|
| SSH Connection Failed | Verify EC2 host IP and SSH key |
| Permission Denied | Check ownership of `/var/www/html/` |
| Website Not Opening | Check Security Group port 80 |
| Nginx Not Running | Restart Nginx |
| GitHub Actions Not Triggering | Verify workflow path and branch |
| Rsync Deployment Failed | Verify SSH access and directory permissions |
| Old Website Content | Hard refresh browser using Ctrl + F5 |

## Key Concepts Learned

- AWS EC2 instance provisioning.
- Ubuntu Server administration.
- Nginx installation and configuration.
- Static website hosting.
- GitHub repository management.
- GitHub Actions workflow automation.
- SSH authentication using private keys.
- GitHub Actions Secrets.
- Rsync-based file synchronization.
- Continuous Integration and Continuous Deployment (CI/CD).

## Deployment Architecture: Important Concepts

**GitHub:** Stores the website source code.

**GitHub Actions:** Automatically executes the deployment workflow.

**GitHub Actions Runner:** Checks out the repository and executes deployment commands.

**SSH:** Provides secure communication between the runner and EC2.

**Rsync:** Transfers website files from the runner to EC2.

**AWS EC2:** Hosts the website files.

**Nginx:** Serves the website to users over HTTP.

## Future Improvements

- Configure a custom domain name.
- Enable HTTPS using Let's Encrypt SSL.
- Implement deployment rollback.
- Use AWS Systems Manager or a self-hosted runner to avoid exposing SSH publicly.
- Add automated testing before deployment.
- Implement monitoring and logging.

---

**Project Status:** Successfully Implemented

**Project Type:** Hands-on DevOps / Cloud / CI/CD Project

**Deployment Platform:** AWS EC2 Ubuntu Server

**Automation:** GitHub Actions

**Web Server:** Nginx

**Deployment Method:** Rsync over SSH
