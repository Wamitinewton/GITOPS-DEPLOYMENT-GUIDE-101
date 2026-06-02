# 03 — Jenkins Setup

Configure Jenkins with required plugins, credentials, a pipeline job, and a GitHub webhook.

---

## 3.1 Install Required Plugins

In Jenkins → **Manage Jenkins → Plugins → Available plugins**, search for and install:

- **Pipeline** (likely pre-installed)
- **Git** (likely pre-installed)
- **GitHub Integration Plugin**
- **Docker Pipeline**
- **Credentials Binding Plugin** (likely pre-installed)
- **Workspace Cleanup Plugin**

Restart Jenkins if prompted.

---

## 3.2 Create a GitHub Personal Access Token (PAT)

1. Go to GitHub → **Settings → Developer Settings → Personal Access Tokens → Tokens (classic)**.
2. Click **Generate new token (classic)**.
3. Give it a descriptive name (e.g., `ci-deploy`).
4. Select scopes:
   - `write:packages`
   - `read:packages`
   - `delete:packages`
   - `repo`
5. Click **Generate token** — copy the value immediately.

---

## 3.3 Add the PAT as a Jenkins Credential

1. Jenkins → **Manage Jenkins → Credentials → System → Global credentials (unrestricted) → Add Credentials**.
2. Fill in:

| Field | Value |
|-------|-------|
| Kind | Secret text |
| Secret | `<YOUR_GITHUB_PAT>` |
| ID | `GITHUB_TOKEN` |
| Description | GitHub PAT for GHCR and repo access |

3. Click **Create**.

---

## 3.4 Configure the GitHub Server in Jenkins

1. Jenkins → **Manage Jenkins → System**, scroll to **GitHub**.
2. Click **Add GitHub Server**.
3. Name: `GitHub`
4. API URL: `https://api.github.com`
5. Credentials: select the `GITHUB_TOKEN` credential.
6. Click **Test connection** — should say "Credentials verified".
7. Click **Save**.

---

## 3.5 Create the Pipeline Job

1. Jenkins → **New Item**.
2. Name: `<APP_NAME>` (replace with your application name).
3. Type: **Pipeline**.
4. Click **OK**.

Under the **Pipeline** section:

| Field | Value |
|-------|-------|
| Definition | Pipeline script from SCM |
| SCM | Git |
| Repository URL | `https://github.com/<YOUR_GITHUB_ORG>/<APP_NAME>.git` |
| Credentials | Add a **Username with password** credential: username = your GitHub username, password = your PAT. ID: `github-credentials` |
| Branch Specifier | `*/main` |
| Script Path | `Jenkinsfile` |

Click **Save**.

---

## 3.6 Add the Jenkinsfile to the Application Repository

Place this `Jenkinsfile` at the root of your application repository. It builds a Docker image, pushes it to GHCR, then updates the image tag in the GitOps infra repository so ArgoCD can roll it out.

```groovy
pipeline {
    agent any

    environment {
        GITHUB_ORG    = '<YOUR_GITHUB_ORG>'
        IMAGE_NAME    = '<APP_NAME>'
        REGISTRY      = "ghcr.io/${GITHUB_ORG}/${IMAGE_NAME}"
        INFRA_REPO    = '<APP_NAME>-infra'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Push Image') {
            steps {
                script {
                    def imageTag = "${env.BUILD_NUMBER}"
                    withCredentials([string(credentialsId: 'GITHUB_TOKEN', variable: 'GH_TOKEN')]) {
                        sh """
                            echo \$GH_TOKEN | docker login ghcr.io -u ${GITHUB_ORG} --password-stdin
                            docker build -t ${REGISTRY}:${imageTag} -t ${REGISTRY}:latest .
                            docker push ${REGISTRY}:${imageTag}
                            docker push ${REGISTRY}:latest
                        """
                    }
                    env.IMAGE_TAG = imageTag
                }
            }
        }

        stage('Update GitOps Repo') {
            steps {
                withCredentials([string(credentialsId: 'GITHUB_TOKEN', variable: 'GH_TOKEN')]) {
                    sh """
                        rm -rf ${INFRA_REPO}
                        git clone https://${GITHUB_ORG}:\$GH_TOKEN@github.com/${GITHUB_ORG}/${INFRA_REPO}.git ${INFRA_REPO}
                        cd ${INFRA_REPO}
                        sed -i 's|image: ghcr.io/${GITHUB_ORG}/${IMAGE_NAME}:.*|image: ghcr.io/${GITHUB_ORG}/${IMAGE_NAME}:${env.IMAGE_TAG}|' apps/${IMAGE_NAME}/deployment.yaml
                        git config user.email "jenkins@<YOUR_DOMAIN>"
                        git config user.name "Jenkins"
                        git add apps/${IMAGE_NAME}/deployment.yaml
                        git commit -m "ci: update ${IMAGE_NAME} image to build ${env.IMAGE_TAG}" || echo "No changes to commit"
                        git push
                    """
                }
            }
        }
    }

    post {
        always {
            sh 'docker image prune -f'
            cleanWs()
        }
    }
}
```

Commit and push this file to the `main` branch of your application repository.

---

## 3.7 Add the GitHub Webhook

In your GitHub application repository → **Settings → Webhooks → Add webhook**:

| Field | Value |
|-------|-------|
| Payload URL | `https://jenkins.<YOUR_DOMAIN>/github-webhook/` |
| Content type | `application/json` |
| Events | Just the push event |

Click **Add webhook**.

In the Jenkins pipeline job → **Configure → Build Triggers**:

- Check **GitHub hook trigger for GITScm polling**.

Click **Save**.

---

## 3.8 Verify the Webhook

Push a small commit to the `main` branch. Jenkins should start a build within a few seconds.

The console output should show:
1. Code checkout
2. Docker image built and pushed to `ghcr.io/<YOUR_GITHUB_ORG>/<APP_NAME>:<build-number>`
3. `apps/<APP_NAME>/deployment.yaml` in the infra repo updated with the new build number

---

> **Continue with `04-kubernetes-secrets.md`.**
