# udemy-github-actions-the-complete-guide

- My Repo: https://github.com/nbonbon/udemy-github-actions-the-complete-guide
- Course Repo: https://github.com/academind/github-actions-course-resources/tree/main/Code
- Course Videos: https://v2x.udemy.com/course/github-actions-the-complete-guide
- Github Docs: https://docs.github.com/en/actions/get-started/quickstart

## Structure
The course videos create new repos for each section or example. I did not want to do that. So I instead have the workflows changing their working directory when needed to run commands against the right sub projects that are contained in their own directories.

# Notes

action - An application that performs a frequently repeated task (typically complex)
command - A (typically simple) shell command that is defined by you

You can view the SBOM (SW bill of material /  what is installed on the runner image) by visiting this: https://github.com/actions/runner-images/releases#release-ubuntu26/20261012.163

NOTE: By Default jobs run in parallel and on different runners

## Section 4
- Filter Pattern Cheatsheet: https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#filter-pattern-cheat-sheet
- By default pull requests based on forks do NOT trigger a workflow
  - Since anyone can fork a repo this keep people from starting workflows maliciously
  - You have to as a repo owner approve the run
- Can include certain keywords to skip a workflow in a commit message
  - https://docs.github.com/en/actions/how-tos/manage-workflow-runs/skip-workflow-runs
 
# Section 6
- Default GitHub environmental variables: https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-variables#default-environment-variables
- Environments can be used to define secrets (only in paid private repos or public repos)
  - Can then define the same secret in multiple environments (Dev, Test, Staging, etc)
  - Can limit which branches can use what environments in the environments GUI
- Special Conditional Functions 
  - https://docs.github.com/en/actions/reference/workflows-and-actions/expressions#status-check-functions
  - failure()
    - > Returns true when any previous step of a job fails. If you have a chain of dependent jobs, failure() returns true if any ancestor job fails.
- continue-on-error
  -  Will look like a successful task in the job (even when failing)
- inputs context object
  - https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#inputs-context
  - Allows you to pass in parameters to reuable workflows

# Section 9: Custom Actions
- Why?
  - Simplify workflow steps
  - Reuse action in multiple workflows / jobs
  - No existing public actions that do it how you need (more customizable)
  - Share it with other people
- Types of Custom Actions
  - Javascript
    - Define actions in JavaScript file (Can use Node packages)
  - Docker
    - Containerized action. Create Dockerfile, Create with any language. 
  - Composite
    - Combine multple workflow steps into one single actions
    - Allows for reusing share steps
- Javascript actions
  - Run `npm init -y` inside the `.github\workflows\actions\deploy-s3-javascript` dir
  - Now can install depedencies needed in the scripts
  - `npm install @actions/core @actions/github @actions/exec`
  - node_modules must be committed because a custom actions must contain all it's dependencies and won't pull them down
  - Runner errors were thrown with using common JS import styles in main.js. Switched to ES modules
- Docker Actions
  - boto3 is the aws package for python
  - For every input that is specified in action.yml github actions specifies an env var with 'INPUT_<input name in all caps>'

# Section 10: Security & Permissions
- So if you are using user generated values like the title of an issue, it's strongly recommended that you first store them in an environment variable, before using those values anywhere in the commands you are executing.
  - Or use actions
- See 'using actions securely' image
- permissions at least limit the scope of what an action can do, so should be considered.
- secrets.GITHUB_TOKEN is automatically added by github
  - Only valid while jobs are running
  - Gets the permissions that are set on the job
- Github default setting are very permissive
  - Recommended to change this default to the restricted default
    - Which basically allow code to be checked out and metadata to be read and that is it, whereas the default everything is read/write
- By default there is a setting that is enabled that allows GitHub actions to create and approve pull requests
  - May want to consider disabling this
- You can limit actiosn
  - Allow all
  - Allow only local
  - Allow by user
- Third Part Permissions & OpenID Connect
  - Open ID Connect allows us to dynamically get permissions to do specific things
  - https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws
    - Add github as IAM provider in AWS
    - Assign role to provider in AWS
    - Create / Define permissions of that role
- More On GitHub Actions Security
  - In addition to the concepts covered in this module, you should absolutely also explore the security guides by GitHub itself:
    - General overview & important concepts: https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions
    - More on Secrets: https://docs.github.com/en/actions/security-guides/encrypted-secrets
    - Using GITHUB_TOKEN: https://docs.github.com/en/actions/security-guides/automatic-token-authentication
    - Advanced - Preventing Fork Pull Requests Attacks: https://securitylab.github.com/research/github-actions-preventing-pwn-requests/
    - Security Hardening with OpenID Connect: https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect