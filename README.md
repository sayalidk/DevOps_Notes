.# DevOps_Notes
Explain CICD process or deployment process in your organization?

Answer:

"In my previous organization, we used Jenkins for CI/CD automation, integrated with Git for source code management.

The deployment process involved the development, QA, and Cloud Operations teams.

Our process generally followed these steps:

Step 1: Code commit

Developers make code changes and push them to the Git repository.

They raise a pull request for code review and approval.

Step 2: Jenkins pipeline trigger

- Once the code is merged into the required branch, Jenkins triggers the pipeline automatically through a webhook or configured trigger.

Step 3: Build process

Jenkins pulls the latest code from Git.

It executes the configured build steps.

If any build failure occurs, we check Jenkins console logs and coordinate with developers.

Step 4: Testing

The pipeline executes configured unit tests and other quality checks.

If everything passes, it proceeds to the next stage.

Step 5: Deployment

After the required approvals, the deployment is performed to the target environment, such as development, QA, or production.

As part of Cloud Operations, I supported deployment activities and monitored the application and infrastructure during deployment.

Step 6: Post-deployment validation

We verify application availability, server health, application logs, and monitoring dashboards.

We use tools like Grafana, Datadog, and CloudWatch to monitor the environment.

Step 7: Rollback

- If deployment fails or causes application issues, we coordinate with the respective teams to roll back to the previous stable version.
