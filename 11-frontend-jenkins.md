# 11 — Jenkins Pipeline for the Frontend

Add `NEXT_PUBLIC_*` build-time variables as Jenkins credentials, create a pipeline job, and add the Jenkinsfile to the website repository.

---

## 11.1 Add Jenkins Credentials for Build Args

`NEXT_PUBLIC_*` values are baked into the JS bundle at build time by the Next.js compiler. Store them as **Secret Text** credentials in Jenkins so they never appear in the Jenkinsfile or git history.

Go to **Jenkins → Manage Jenkins → Credentials → System → Global credentials → Add Credentials** for each variable your app needs:

| Kind | ID | Secret value |
|------|----|--------------|
| Secret text | `WEB_NEXT_PUBLIC_API_URL` | `<YOUR_API_URL>` |
| Secret text | `WEB_NEXT_PUBLIC_APP_ENV` | `production` |
| Secret text | `WEB_NEXT_PUBLIC_<VARIABLE_NAME>` | `<YOUR_VALUE>` |

> The naming convention `WEB_NEXT_PUBLIC_*` distinguishes frontend build args from other Jenkins credentials. Add one entry per `NEXT_PUBLIC_*` variable declared in your Dockerfile.

The `GITHUB_TOKEN` credential from guide 03 is reused — no new GitHub credential is needed.

---

## 11.2 Create the Pipeline Job

1. Jenkins → **New Item**.
2. Name: `<APP_NAME>-web`.
3. Type: **Pipeline**.
4. Click **OK**.

Under **Pipeline**:

| Field | Value |
|-------|-------|
| Definition | Pipeline script from SCM |
| SCM | Git |
| Repository URL | `https://github.com/<YOUR_GITHUB_ORG>/<APP_NAME>-web.git` |
| Credentials | `github-credentials` (from guide 03) |
| Branch Specifier | `*/main` |
| Script Path | `Jenkinsfile` |

Click **Save**.

---

## 11.3 Add the Jenkinsfile to the Website Repository

Place this `Jenkinsfile` at the root of the website repository. The `withCredentials` block maps each Jenkins credential to a shell variable, which is then passed as a `--build-arg` to Docker. Extend the block with all your `NEXT_PUBLIC_*` variables.

```groovy
pipeline {
    agent any

    environment {
        GITHUB_ORG  = '<YOUR_GITHUB_ORG>'
        IMAGE_NAME  = '<APP_NAME>-web'
        REGISTRY    = "ghcr.io/${GITHUB_ORG}/${IMAGE_NAME}"
        INFRA_REPO  = '<APP_NAME>-infra'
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

                    withCredentials([
                        string(credentialsId: 'GITHUB_TOKEN',               variable: 'GH_TOKEN'),
                        string(credentialsId: 'WEB_NEXT_PUBLIC_API_URL',    variable: 'V_API_URL'),
                        string(credentialsId: 'WEB_NEXT_PUBLIC_APP_ENV',    variable: 'V_APP_ENV')
                        // Add a line for each additional NEXT_PUBLIC_* credential
                    ]) {
                        sh """
                            echo \$GH_TOKEN | docker login ghcr.io -u ${GITHUB_ORG} --password-stdin

                            docker build \\
                              --build-arg NEXT_PUBLIC_API_URL="\$V_API_URL" \\
                              --build-arg NEXT_PUBLIC_APP_ENV="\$V_APP_ENV" \\
                              -t ${REGISTRY}:${imageTag} \\
                              -t ${REGISTRY}:latest \\
                              .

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

> Secret values are automatically masked as `****` in Jenkins build logs.

---

## 11.4 Add the GitHub Webhook

In the website GitHub repository → **Settings → Webhooks → Add webhook**:

| Field | Value |
|-------|-------|
| Payload URL | `https://jenkins.<YOUR_DOMAIN>/github-webhook/` |
| Content type | `application/json` |
| Events | Just the push event |

In the Jenkins `<APP_NAME>-web` job → **Configure → Build Triggers**:

- Check **GitHub hook trigger for GITScm polling**.

Click **Save**.

---

## 11.5 Trigger the First Build

Push a commit (the Dockerfile and Jenkinsfile from guide 10 are sufficient). The console output should show:

1. Code checkout.
2. GHCR login.
3. `docker build` with all build args (values masked as `****`).
4. Push of `ghcr.io/<YOUR_GITHUB_ORG>/<APP_NAME>-web:<build-number>` and `:latest`.
5. Clone of the infra repo and patch of `apps/<APP_NAME>-web/deployment.yaml`.
6. Push of the updated infra manifest.

The first build takes longer (full `npm install` + Next.js compile). Subsequent builds are faster due to Docker layer caching.

---

> **Continue with `12-frontend-manifests.md`.**
