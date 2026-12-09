# CI/CD Automation for Azure Databricks using Declarative Automation Bundles

## Project Overview

This project demonstrates an automated CI/CD workflow for deploying Azure Databricks resources using **Databricks Declarative Automation Bundles (DABs)**, GitHub, and GitHub Actions.

The objective was to understand how data engineering code and Databricks resources can be validated, packaged, and deployed through an automated workflow rather than relying entirely on manual deployment.

The project includes a Databricks Job, a Lakeflow Declarative Pipeline, Python packaging, unit testing, and secure authentication using an Azure Service Principal.

## Technology Stack

- **Cloud Platform:** Microsoft Azure
- **Data Platform:** Azure Databricks
- **Deployment Framework:** Databricks Declarative Automation Bundles (DABs)
- **CI/CD:** GitHub Actions
- **Version Control:** Git and GitHub
- **Programming:** Python
- **Testing:** pytest
- **Packaging:** Python wheel
- **Authentication:** Azure Service Principal
- **Deployment Tool:** Databricks CLI

## Architecture and Workflow

The project follows this deployment flow:

```text
Developer Code
      |
      v
 GitHub Repository
      |
      v
 GitHub Actions
      |
      v
 Install Dependencies
      |
      v
 Build Python Wheel
      |
      v
 Run Unit Tests
      |
      v
 Databricks Bundle Validation
      |
      v
 Authenticate using Azure Service Principal
      |
      v
 Deploy Bundle to Databricks TEST
      |
      v
 Databricks Job and Lakeflow Pipeline
```

## Key Implementation Details

### 1. Declarative Automation Bundles

- Configured `databricks.yml` to define the bundle, variables, deployment targets, and resource configuration.
- Managed Databricks Jobs and Lakeflow Declarative Pipelines as bundle resources.
- Used environment-specific variables and target configurations to support deployment flexibility.

### 2. Python Packaging and Unit Testing

- Built the Python project as a distributable wheel.
- Implemented unit tests using `pytest`.
- Measured test coverage to assess code quality and test completeness.

### 3. GitHub Actions CI/CD

- Configured GitHub Actions workflows to automate the deployment process.
- Installed the required Python dependencies and Databricks CLI.
- Built the Python wheel as part of the workflow.
- Executed Databricks bundle validation before deployment.
- Automated deployment to the Databricks TEST target.

### 4. Secure Authentication

- Configured Azure Service Principal authentication for automated deployments.
- Stored authentication credentials as GitHub Environment secrets.
- Used GitHub Environment variables for Databricks workspace configuration.
- Avoided hardcoding credentials in the project source code.

## Successful Deployment

The GitHub Actions deployment workflow successfully deployed the bundle to the Databricks TEST environment.

The deployment included:

- Python wheel artifact upload.
- Databricks bundle file upload.
- Creation of the Databricks Job resource.
- Creation of the Lakeflow Declarative Pipeline resource.

## Key Learnings

Through this hands-on implementation, I gained practical experience in:

- Managing Databricks resources through configuration-as-code.
- Understanding the role of Git and GitHub in source control.
- Automating validation and deployment using GitHub Actions.
- Building and packaging Python applications as wheels.
- Implementing unit testing and test coverage using pytest.
- Configuring secure, non-interactive authentication with Azure Service Principals.
- Understanding the distinction between bundle validation, deployment, and execution.
- Managing environment-specific configurations through deployment targets.

## Repository Structure

```text
Repository/
│
├── .github/
│   └── workflows/
│       └── CI-CD workflow files
│
├── dab_project/
│   ├── databricks.yml
│   ├── pyproject.toml
│   ├── resources/
│   ├── src/
│   ├── tests/
│   └── Python project files
│
├── dab Data/
├── .gitignore
└── README.md
```

## Conclusion

This project helped me understand how CI/CD practices can be applied to Azure Databricks projects. It strengthened my understanding of source control, automated testing, Python packaging, secure authentication, bundle validation, and deployment automation.

The key takeaway was learning how to move beyond developing data engineering code and build a repeatable process for delivering it through an automated CI/CD workflow.
