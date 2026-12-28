# Tutorial 21: GitHub Actions

**Student Name:** Muhammad Afif Wahdi Bin Mazlan  
**Matric Number:** 308396

## Objective

By the end of this tutorial, students should be able to:

1. Explain the difference between workflow, job, and step.
2. Create a simple GitHub Actions workflow.
3. Observe how jobs run in parallel and steps run sequentially.
4. Modify the workflow to add a job dependency.

## Repository Information

- **Repository Name:** github-actions-lab
- **Platform:** GitHub
- **Automation Tool:** GitHub Actions
- **Workflow File:** `.github/workflows/lab-actions.yml`

**GitHub Repository:** https://github.com/eddwsbdi/github-actions-lab

## Part A: Repository Setup

Created a public GitHub repository named `github-actions-lab` and added the `.github/workflows/` directory.

## Part B: Create Your First Workflow

Created a GitHub Actions workflow named `Workflow vs Job vs Step Lab`.

The initial workflow contains two jobs:

- **Job One:** Contains two sequential steps.
- **Job Two:** Contains one step.

Both jobs can run independently and in parallel.

## Part C: Observe the Execution

The workflow was triggered automatically after pushing changes to the repository.

Observed that:

- Both jobs can execute in parallel.
- Steps within each job execute sequentially.
- Each job runs on an Ubuntu virtual machine.

## Part D: Add Job Dependency

Modified `job-two` by adding:

```yaml
needs: job-one
```

This establishes a dependency between the two jobs.

## Part E: Compare Results

After adding the dependency:

- Job One executes first.
- Job Two waits until Job One finishes successfully.
- The workflow executes according to the defined job dependency.

## Conclusion

This tutorial provided practical experience with GitHub Actions and automated workflows. It demonstrated the differences between workflows, jobs, and steps, as well as how job dependencies control execution order.

## Screenshots
<img width="1470" height="956" alt="Screenshot 2026-12-29 at 1 58 08 AM" src="https://github.com/user-attachments/assets/ef435b86-fc3b-4a82-9a8b-9e01eea4a538" />

<img width="1470" height="956" alt="Screenshot 2026-12-29 at 1 58 38 AM" src="https://github.com/user-attachments/assets/e591b9cd-cc74-401c-b649-3a98b119a326" />

<img width="1470" height="956" alt="Screenshot 2026-12-29 at 2 00 30 AM" src="https://github.com/user-attachments/assets/7bf20a0c-fc64-4a00-bb2f-517bb353643a" />

<img width="1470" height="956" alt="Screenshot 2026-12-29 at 2 00 39 AM" src="https://github.com/user-attachments/assets/c8b82918-14f2-48bf-8d41-03ebd8eadfd5" />

<img width="1470" height="956" alt="Screenshot 2026-12-29 at 2 03 46 AM" src="https://github.com/user-attachments/assets/8defeabc-117b-4c94-878b-14386ae28bfc" />

<img width="1470" height="956" alt="Screenshot 2026-12-29 at 2 03 51 AM" src="https://github.com/user-attachments/assets/cdfd14fb-73aa-4a0e-a48f-7e097656dc7a" />

<img width="1470" height="956" alt="Screenshot 2026-12-29 at 2 11 46 AM" src="https://github.com/user-attachments/assets/89a89c37-6417-484b-bba1-45020bca3185" />
