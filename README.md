# Node.js App Runner Deployment Workflow

This project is a boilerplate for deploying a Node.js application to **AWS App Runner** using **GitHub Actions**. It supports **source code deployment** (no Dockerfile required) and **horizontal autoscaling**.

## Features

- **Automated Deployment**: Pushes to the `main` branch automatically deploy to AWS App Runner.
- **Source Code Deployment**: Uses the App Runner Node.js runtime (no Docker image build required).
- **Horizontal Autoscaling**: Configuration managed via `autoscaling.json`.
- **Secure Secrets Management**: Environment variables like `DB_URL` are injected securely via GitHub Secrets.

## Prerequisites

1.  **AWS Account**: You need an active AWS account.
2.  **AWS App Runner Service**: Create an App Runner service manually once to establish the initial resource.
    - Go to AWS Console -> App Runner -> Create Service.
    - Source: Source Code Repository.
    - Connect your GitHub account and select this repository.
    - Configure settings (Runtime: Node.js 18, Build: `npm install`, Start: `node index.js`, Port: 3000).
    - **Important**: Note the **Service Name** and **ARN**.
3.  **GitHub Secrets**: Configure the following secrets in your repository (`Settings -> Secrets and variables -> Actions`):

    | Secret Name | Description |
    | :--- | :--- |
    | `AWS_ACCESS_KEY_ID` | Your AWS IAM Access Key. |
    | `AWS_SECRET_ACCESS_KEY` | Your AWS IAM Secret Key. |
    | `APP_RUNNER_CONNECTION_ARN` | The ARN of the App Runner Connection to GitHub (found in App Runner Console -> Connections). |
    | `REPO_URL` | The full URL of this repository (e.g., `https://github.com/username/repo`). |
    | `DB_URL` | Your database connection string (will be injected as an env var). |
    | `APP_RUNNER_ACCESS_ROLE_ARN` | (Optional) If you need a specific instance role. |

## Configuration

### Autoscaling
Horizontal scaling is defined in `autoscaling.json`. The workflow updates the App Runner configuration on every deploy.

```json
{
  "MaxConcurrency": 100, // Max requests per instance before scaling out
  "MaxSize": 10,         // Max number of instances
  "MinSize": 1           // Min number of instances
}
```

### Environment Variables
Environment variables are managed in the GitHub Actions workflow (`.github/workflows/deploy.yml`) under the `aws apprunner update-service` command.
To add more variables:
1.  Add the secret to GitHub.
2.  Update the `RuntimeEnvironmentVariables` section in the workflow file:
    ```yaml
    RuntimeEnvironmentVariables={DB_URL="${{ secrets.DB_URL }}",NEW_VAR="${{ secrets.NEW_VAR }}"}
    ```

## Local Development

1.  Install dependencies:
    ```bash
    npm install
    ```
2.  Set up environment variables:
    ```bash
    cp .env.example .env
    # Edit .env with your local values
    ```
3.  Start the server:
    ```bash
    node index.js
    ```

## Project Structure

- `.github/workflows/deploy.yml`: The CI/CD pipeline definition.
- `autoscaling.json`: Configuration for AWS App Runner autoscaling.
- `index.js`: Entry point for the Node.js application.
