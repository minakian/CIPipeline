# GitLab CI/CD Setup Guide for Maven Java Applications

## 1. Overview

### 1.1 Purpose

This guide provides step-by-step instructions for setting up GitLab CI/CD pipelines for Maven-based Java applications. It is designed for developers who need to configure their repositories to use our organization's shared CI/CD pipeline templates.

By following this guide, you will learn how to:
- Configure the necessary files in your repository to enable automated builds, tests, and deployments
- Leverage pre-written, reusable pipeline configurations through GitLab's `include` feature
- Set up Maven-specific configuration files (ci_settings.xml and settings.xml) for CI/CD environments
- Understand how the pipeline stages work together to deliver your application

This guide assumes you have a Maven Java application and want to implement continuous integration and continuous deployment without writing pipeline configurations from scratch. All pipeline logic is maintained centrally in shared templates—you only need to configure a few files specific to your project.

### 1.2 Prerequisites

Before you begin setting up CI/CD for your repository, ensure you have the following:

**Access & Permissions:**
- GitLab account with access to your organization's GitLab instance
- Developer or Maintainer role on the repository you're configuring
- Access to the shared CI/CD templates repository (read permissions minimum)
- Credentials for artifact repositories (if applicable)

**Technical Requirements:**
- A Maven-based Java application with a valid `pom.xml`
- Git installed locally for committing configuration files
- Basic understanding of Maven build lifecycle (compile, test, package, deploy)
- Familiarity with YAML syntax (for editing .gitlab-ci.yml)
- Basic understanding of XML (for Maven settings files)

**Knowledge:**
- Understanding of your application's build requirements
- Knowledge of which Maven profiles (if any) your application uses
- Awareness of any external dependencies or internal artifact repositories your project requires

**Optional but Helpful:**
- Access to GitLab CI/CD variable settings (for configuring secrets)
- Understanding of your organization's deployment environments
- Familiarity with Docker (if custom build images are needed)

### 1.3 Architecture Overview

Our CI/CD pipeline architecture uses a centralized, reusable approach that simplifies pipeline management across multiple repositories.

**How It Works:**

1. **Shared Pipeline Templates**: All pipeline logic (stages, build steps, test execution) is maintained in a central GitLab project. The actual pipeline stages are defined in the included files, so you don't need to specify or manage them in your repository. This ensures consistency across all Maven Java applications and makes updates easier to roll out organization-wide.

2. **Include Mechanism**: Your repository's `.gitlab-ci.yml` file uses GitLab's `include` directive to reference the shared pipeline templates. This means you don't need to write or maintain complex pipeline code—you simply configure a few variables specific to your project and let the shared templates handle the rest.

3. **Maven Configuration**: The pipeline uses Maven settings files to configure repository access and authentication:
   - `ci_settings.xml`: Used during CI/CD execution to configure Maven behavior, repository access, and authentication credentials
   - `settings.xml`: In most cases, this is identical to `ci_settings.xml` (both serve the same purpose for CI/CD; the naming may vary based on organizational conventions or historical reasons)

4. **Pipeline Triggers**: The pipeline automatically runs when:
   - Code is pushed to the default branch (typically `main` or `master`)
   - Changes are pushed to a branch that has an open merge request
   - Code is pushed to any non-default branch

5. **Pipeline Flow**: When triggered, the pipeline:
   - Pulls the shared pipeline configuration from the include files
   - Sets up the Maven build environment using Docker images
   - Executes the stages defined in the shared templates (build, test, package, etc.)
   - Stores build artifacts in the GitLab repository's artifact storage for download and review

6. **Build Environment**: The pipeline uses pre-configured Docker images for Maven builds, eliminating the need for individual projects to create or maintain their own build images.

**Key Benefits:**
- **Consistency**: All projects use the same proven pipeline structure
- **Maintainability**: Pipeline improvements are made once in the shared templates and benefit all projects
- **Simplicity**: You only configure what's unique to your project (variables and Maven settings)
- **Automatic Execution**: Pipelines run automatically on commits, ensuring continuous integration
- **Standardization**: Ensures best practices are followed across the organization

**Current Scope**: This pipeline currently handles build, test, and package stages. Artifacts are stored with the repository for manual deployment or further processing. Automated deployment stages are not currently included but may be added in the future.

---

## 2. Repository Structure

### 2.1 Required Files

The following files must be present in your repository root to enable GitLab CI/CD:

**`.gitlab-ci.yml`**
- The main CI/CD configuration file for your repository
- Contains the `include` statement that references the shared pipeline templates
- Defines project-specific variables and any custom configuration overrides
- Must be located in the repository root
- Written in YAML format

**`settings.xml`**
- Maven settings file used during CI/CD pipeline execution
- Configures Maven repository locations, authentication credentials, and profiles
- Contains server configurations for accessing internal artifact repositories
- Uses GitLab CI/CD variables for sensitive information (passwords, tokens)
- Must be located in the repository root (or path specified in the pipeline)
- Written in XML format

**`pom.xml`**
- Your project's Maven Project Object Model file
- Should already exist in your Maven Java application
- Defines project dependencies, build plugins, and project metadata
- Ensure it's properly configured with correct groupId, artifactId, and version
- The CI/CD pipeline will use this file to build your application

**Optional Files:**

**`.gitignore`**
- While not required for CI/CD, it's recommended to ensure you're not committing:
  - Maven target directories (`target/`)
  - IDE-specific files
  - Local settings or credentials

### 2.2 Directory Layout

Your repository should have the following structure at minimum:

```
your-maven-project/
├── .gitlab-ci.yml          # GitLab CI/CD configuration
├── settings.xml            # Maven settings for CI/CD
├── pom.xml                 # Maven project configuration
├── .gitignore             # Git ignore rules (recommended)
├── README.md              # Project documentation (recommended)
└── src/                   # Source code directory
    ├── main/
    │   ├── java/          # Java source files
    │   └── resources/     # Application resources
    └── test/
        ├── java/          # Test source files
        └── resources/     # Test resources
```

**Key Points:**

- **`.gitlab-ci.yml`** and **`settings.xml`** must be in the repository root for the pipeline to find them
- The **`pom.xml`** file should also be in the repository root (standard Maven convention)
- The **`src/`** directory structure follows standard Maven project layout
- Additional directories (docs, scripts, etc.) can be added as needed for your project

**Multi-Module Projects:**

If you have a multi-module Maven project, your structure might look like:

```
your-maven-project/
├── .gitlab-ci.yml
├── settings.xml
├── pom.xml                # Parent POM
├── module-1/
│   ├── pom.xml
│   └── src/
├── module-2/
│   ├── pom.xml
│   └── src/
└── module-3/
    ├── pom.xml
    └── src/
```

The CI/CD configuration files (`.gitlab-ci.yml` and `settings.xml`) should still be in the root directory.

---

## 3. Configuration Files Setup

### 3.1 Top-Level .gitlab-ci.yml

#### 3.1.1 File Location
<!-- Where to create this file -->

#### 3.1.2 Basic Structure
```yaml
# Include shared pipeline configuration
include:
  - project: 'your-group/your-shared-ci-project'
    ref: main
    file: 'path/to/shared-pipeline.yml'

# Variables specific to your project
variables:
  # Add your project-specific variables here

# Stages (if customization needed beyond includes)
stages:
  # List stages

```

#### 3.1.3 Required Include Statement
<!-- Specify the exact include statement to use -->

#### 3.1.4 Project-Specific Variables
<!-- List variables that teams need to configure:
- MAVEN_OPTS
- Project naming variables
- Environment-specific settings
- Artifact settings
-->

#### 3.1.5 Common Customizations
<!-- Examples of when/how to override included stages -->

---

### 3.2 settings.xml Configuration

#### 3.2.1 File Location
Create the `settings.xml` file in the **root directory** of your repository, at the same level as your `.gitlab-ci.yml` and `pom.xml` files.

#### 3.2.2 Purpose
The `settings.xml` file configures Maven's behavior during CI/CD pipeline execution. It serves several critical functions:

- **Repository Configuration**: Defines where Maven should download dependencies and where to publish artifacts
- **Authentication**: Provides credentials for accessing internal artifact repositories (using GitLab CI/CD variables for security)
- **Mirror Configuration**: Can redirect repository requests to internal mirrors for faster builds and security
- **Profile Activation**: Enables specific Maven profiles during the CI/CD build process
- **Plugin Configuration**: Sets global plugin configurations that apply across all builds

This file is specifically used during the CI/CD pipeline execution and is referenced by the shared pipeline configuration when running Maven commands.

#### 3.2.3 Template
```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                              http://maven.apache.org/xsd/settings-1.0.0.xsd">
    
    <!-- Server authentication configurations -->
    <servers>
        <server>
            <id>internal-releases</id>
            <username>${env.REPO_USERNAME}</username>
            <password>${env.REPO_PASSWORD}</password>
        </server>
        <server>
            <id>internal-snapshots</id>
            <username>${env.REPO_USERNAME}</username>
            <password>${env.REPO_PASSWORD}</password>
        </server>
    </servers>
    
    <!-- Mirror configurations (optional) -->
    <mirrors>
        <!-- Example: Mirror Maven Central through internal repository -->
        <!--
        <mirror>
            <id>internal-mirror</id>
            <name>Internal Repository Mirror</name>
            <url>https://your-internal-repo.company.com/maven-public</url>
            <mirrorOf>central</mirrorOf>
        </mirror>
        -->
    </mirrors>
    
    <!-- CI-specific profiles -->
    <profiles>
        <profile>
            <id>ci-profile</id>
            <repositories>
                <repository>
                    <id>internal-releases</id>
                    <name>Internal Release Repository</name>
                    <url>https://your-internal-repo.company.com/maven-releases</url>
                    <releases>
                        <enabled>true</enabled>
                    </releases>
                    <snapshots>
                        <enabled>false</enabled>
                    </snapshots>
                </repository>
                <repository>
                    <id>internal-snapshots</id>
                    <name>Internal Snapshot Repository</name>
                    <url>https://your-internal-repo.company.com/maven-snapshots</url>
                    <releases>
                        <enabled>false</enabled>
                    </releases>
                    <snapshots>
                        <enabled>true</enabled>
                    </snapshots>
                </repository>
            </repositories>
            <pluginRepositories>
                <pluginRepository>
                    <id>internal-releases</id>
                    <name>Internal Plugin Repository</name>
                    <url>https://your-internal-repo.company.com/maven-releases</url>
                </pluginRepository>
            </pluginRepositories>
        </profile>
    </profiles>
    
    <!-- Active profiles list -->
    <activeProfiles>
        <activeProfile>ci-profile</activeProfile>
    </activeProfiles>
    
</settings>
```

#### 3.2.4 Required Sections

**Servers Section:**
- Configure authentication for each repository that requires credentials
- The `<id>` must match the repository ID defined in your `pom.xml` or in the `<repositories>` section
- **CRITICAL**: Never hardcode passwords - always use GitLab CI/CD variables with `${env.VARIABLE_NAME}` syntax
- Common variable names: `REPO_USERNAME`, `REPO_PASSWORD`, `REPO_TOKEN`

**Repositories Section (within profiles):**
- Define all Maven repositories your project needs to access
- Separate repositories for releases and snapshots is a best practice
- The `<id>` must match the server ID if authentication is required
- Set `<enabled>` appropriately for releases vs. snapshots

**Profiles Section:**
- Create a CI-specific profile that contains all repository and plugin repository configurations
- This keeps CI settings organized and separate from any profiles defined in your `pom.xml`
- Can include additional Maven settings specific to CI builds

**Active Profiles:**
- Lists which profiles should be automatically activated during the build
- Typically includes your CI profile to ensure repositories are configured

#### 3.2.5 Variable References

GitLab CI/CD variables can be referenced in `settings.xml` using the syntax: `${env.VARIABLE_NAME}`

**Common patterns:**

```xml
<!-- Using environment variables for credentials -->
<username>${env.MAVEN_REPO_USER}</username>
<password>${env.MAVEN_REPO_PASS}</password>

<!-- Using tokens instead of username/password -->
<username>${env.CI_JOB_TOKEN}</username>
<password>${env.CI_JOB_TOKEN}</password>
```

**Where to define these variables:**
1. **GitLab Project Settings**: Settings → CI/CD → Variables (project-specific)
2. **GitLab Group Settings**: For variables shared across multiple projects
3. **Shared Pipeline**: Some variables may already be defined in the shared CI/CD templates

**Security best practices:**
- Mark sensitive variables as "Masked" in GitLab to prevent them from appearing in logs
- Mark variables as "Protected" if they should only be available on protected branches
- Never commit actual credentials to the repository

---

### 3.3 settings.xml Configuration

#### 3.3.1 File Location
<!-- Where to create this file (if different from ci_settings.xml) -->

#### 3.3.2 Purpose
<!-- Explain the difference between settings.xml and ci_settings.xml -->

#### 3.3.3 Template
```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                              http://maven.apache.org/xsd/settings-1.0.0.xsd">
    
    <!-- Add your Maven settings here -->
    
</settings>
```

#### 3.3.4 Configuration Details
<!-- Specific settings needed -->

---

## 4. Step-by-Step Setup Instructions

### 4.1 Step 1: Create .gitlab-ci.yml
<!-- Detailed instructions -->
1. Navigate to the root of your repository
2. Create a new file named `.gitlab-ci.yml`
3. Copy the template from section 3.1.2
4. Update the include statement (see section 3.1.3)
5. Configure project-specific variables (see section 3.1.4)

### 4.2 Step 2: Configure ci_settings.xml
<!-- Detailed instructions -->
1. Create `ci_settings.xml` in the repository root
2. Copy the template from section 3.2.3
3. Configure the following sections:
   - Servers
   - Mirrors
   - Profiles
4. Save the file

### 4.3 Step 3: Configure settings.xml
<!-- Detailed instructions -->
1. Create `settings.xml` in the repository root (or appropriate location)
2. Copy the template from section 3.3.3
3. Configure required settings
4. Save the file

### 4.4 Step 4: Commit and Push
```bash
git add .gitlab-ci.yml ci_settings.xml settings.xml
git commit -m "Add GitLab CI/CD configuration"
git push origin <your-branch>
```

### 4.5 Step 5: Verify Pipeline
<!-- Instructions for checking if the pipeline runs correctly -->
1. Navigate to CI/CD → Pipelines in GitLab
2. Find your pipeline run
3. Check each stage for success
4. Review logs if any failures occur

---

## 5. Pipeline Stages Explanation

### 5.1 Included Stages Overview
<!-- Brief description of each stage that comes from the include -->

**Stage 1: Build**
- Purpose:
- What it does:
- Artifacts produced:

**Stage 2: Test**
- Purpose:
- What it does:
- Reports generated:

**Stage 3: Package**
- Purpose:
- What it does:
- Artifacts produced:

**Stage 4: Deploy**
- Purpose:
- What it does:
- Environments:

### 5.2 Stage Execution Order
<!-- Flowchart or list showing the order -->

---

## 6. Common Variables Reference

### 6.1 Pre-defined Variables from Include
<!-- List variables that are set by the included configuration -->

| Variable Name | Default Value | Purpose | Override? |
|--------------|---------------|---------|-----------|
| VARIABLE_1 | value | description | Yes/No |
| VARIABLE_2 | value | description | Yes/No |

### 6.2 Required Project Variables
<!-- Variables that MUST be set in each project -->

| Variable Name | Example Value | Purpose | Where to Set |
|--------------|---------------|---------|--------------|
| VARIABLE_1 | example | description | .gitlab-ci.yml |
| VARIABLE_2 | example | description | GitLab UI |

### 6.3 Optional Variables
<!-- Variables that CAN be set to customize behavior -->

---

## 7. Maven Configuration Details

### 7.1 Dependency Management
<!-- How dependencies are resolved in CI -->

### 7.2 Repository Configuration
<!-- Internal/external repositories being used -->

### 7.3 Build Profiles
<!-- Available Maven profiles and when to use them -->

---

## 8. Troubleshooting

### 8.1 Pipeline Fails to Start
**Symptom:** 
**Possible Causes:**
- Cause 1
- Cause 2
**Solutions:**
- Solution 1
- Solution 2

### 8.2 Build Stage Failures
**Symptom:**
**Possible Causes:**
**Solutions:**

### 8.3 Test Stage Failures
**Symptom:**
**Possible Causes:**
**Solutions:**

### 8.4 Dependency Resolution Issues
**Symptom:**
**Possible Causes:**
**Solutions:**

### 8.5 Authentication Errors
**Symptom:**
**Possible Causes:**
**Solutions:**

---

## 9. Best Practices

### 9.1 Version Control
- Don't commit credentials
- Use GitLab CI/CD variables for secrets
- Keep Maven settings files in version control (without secrets)

### 9.2 Pipeline Optimization
- Cache Maven dependencies
- Use appropriate Maven lifecycle phases
- Optimize Docker image usage

### 9.3 Testing
- Run tests locally before pushing
- Use feature branches for testing pipeline changes
- Monitor pipeline execution times

---

## 10. Advanced Configuration

### 10.1 Custom Stages
<!-- When and how to add custom stages beyond the includes -->

### 10.2 Conditional Execution
<!-- Using rules to control when jobs run -->

### 10.3 Multi-Module Projects
<!-- Special considerations for multi-module Maven projects -->

### 10.4 Environment-Specific Deployments
<!-- Configuring different deployment targets -->

---

## 11. Resources and Support

### 11.1 Internal Resources
- Shared CI/CD project: [link]
- Internal documentation: [link]
- Support channel: [link]

### 11.2 External Resources
- GitLab CI/CD Documentation
- Maven Documentation
- Relevant internal wikis or confluence pages

### 11.3 Getting Help
<!-- Who to contact for different types of issues -->

---

## 12. Appendix

### 12.1 Complete .gitlab-ci.yml Example
<!-- Full working example -->

### 12.2 Complete ci_settings.xml Example
<!-- Full working example -->

### 12.3 Complete settings.xml Example
<!-- Full working example -->

### 12.4 Glossary
<!-- Define terms used throughout the document -->

### 12.5 Changelog
<!-- Track updates to this guide -->

| Date | Version | Changes | Author |
|------|---------|---------|--------|
| | 1.0 | Initial version | |
