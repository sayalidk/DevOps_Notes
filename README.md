.# DevOps_Notes
Explain CICD process or deployment process in your organization?

Remember these seven keywords: Commit → Trigger → Build → Test → Deploy → Validate → Rollback.
1. Code Commit – Developer pushes code.
2. Trigger – Jenkins starts automatically.
3. Build – Jenkins builds the code.
4. Testing – Tests and quality checks run.
5. Deployment – Application gets deployed.
6. Validation – Check application and infrastructure health.
7. Rollback – Restore the previous stable version if something goes wrong.


Step 1: Code Commit
- Developers write the code and push it to GitHub.
- They raise a pull request for code review and approval.

Step 2: Pipeline Trigger
- Once the code is merged into the required branch, Jenkins automatically triggers the pipeline through a webhook.

Step 3: Build
- Jenkins pulls the latest code from GitHub and starts the build process.
- If the build fails, we check Jenkins console logs and coordinate with developers.

Step 4: Testing
- Jenkins executes unit tests and quality checks.
- If all tests pass, it moves to deployment.

Step 5: Deployment
- After the required approval, the application is deployed to the target environment, such as Dev, QA, or Production.
- As Cloud Operations, we support and monitor the deployment.

Step 6: Post-Deployment Validation
- We check application availability, server health, and application logs.
- We monitor the environment using Grafana, Datadog, and CloudWatch.

Step 7: Rollback
- If deployment fails or causes issues, we coordinate with the respective teams and roll back to the previous stable version.
