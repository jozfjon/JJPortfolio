# How to Publish Your Portfolio to GitHub

## Prerequisites
1.  **GitHub Account**: Make sure you have an account at [github.com](https://github.com/).
2.  **Git Installed**: You already have git installed locally.

## Step 1: Create a Repository on GitHub
1.  Go to [GitHub.com](https://github.com/) and log in.
2.  Click the **+** icon in the top right and select **New repository**.
3.  **Repository name**: `my-ai-portfolio` (or whatever you like).
4.  **Description**: "My AI learning journey and portfolio."
5.  **Public/Private**: Choose **Public** to share it with the world.
6.  **Initialize this repository with**: DO NOT check any of these boxes (we already have files locally).
7.  Click **Create repository**.

## Step 2: Connect Local Folder to GitHub
1.  Copy the URL of your new repository (e.g., `https://github.com/yourusername/my-ai-portfolio.git`).
2.  Open your terminal in this folder (`c:/Users/jozfj/OneDrive/Desktop/MS Backup July 2025/github-portfolio`).
3.  Run the following commands:
    ```bash
    git remote add origin <PASTE_YOUR_URL_HERE>
    git branch -M main
    git add .
    git commit -m "Initial portfolio setup"
    git push -u origin main
    ```

## Step 3: updating Your Portfolio
Whenever you add a new project, blog post, or document:

1.  **Add changes**:
    ```bash
    git add .
    ```
2.  **Commit changes**:
    ```bash
    git commit -m "Added a new blog post about AI"
    ```
3.  **Push to GitHub**:
    ```bash
    git push
    ```

## Folder Structure Guide
-   **projects/**: Put your code here. Each project can have its own subfolder.
-   **documents/**: Copy `templates/prd-template.md` to `documents/my-new-project-prd.md` and fill it out.
-   **vibe-coding/**: Small scripts, throwaway code, fun experiments.
-   **blog/**: Write your thoughts in markdown here.
-   **ai-learning/**: Keep your notes and cheat sheets here.
