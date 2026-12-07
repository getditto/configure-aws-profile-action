# Configure AWS Credential Profiles for GitHub Actions
This action uses the official `aws-actions/configure-aws-credentials@v2` action. This action only supports assuming roles via OIDC.

The official action is not sufficient for multiple account usage as it can only set one set of AWS environment variables at a time.

> The primary reason this action exists is to address using multiple profiles at the same time. Region defaults to `us-east-1`.

# Usage
```yaml
jobs:  
  test_new_action:
    runs-on: ubuntu-latest
    steps:
    - name: Checkout Repo
      uses: actions/checkout@v3

    - uses: getditto/configure-aws-profile-action@main
      with:
        role-arn: arn:aws:iam::<ACCOUNT_ID>:role/<ROLE_NAME>
        profile-name: test
        role-session-name: my-session-tag

    - uses: getditto/configure-aws-profile-action@main
      with:
        role-arn: arn:aws:iam::<ACCOUNT_ID>:role/<ROLE_NAME>
        profile-name: production
        region: us-east-2

    - run: aws s3 ls --profile test

    - run: aws s3 ls --profile production
```

# Inputs

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `role-arn` | yes | — | ARN of the role to assume (OIDC). |
| `profile-name` | yes | — | Name of the profile to create. |
| `region` | no | `us-east-1` | AWS region for the profile. |
| `role-session-name` | no | `GitHubActions` | Role session name. |
| `role-duration-seconds` | no | `3600` | Role session duration. |
| `isolate-credentials` | no | `false` | Write the profile to a job-local AWS config/credentials file instead of the runner's shared `~/.aws`, and export `AWS_CONFIG_FILE` / `AWS_SHARED_CREDENTIALS_FILE` for the rest of the job. On long-lived self-hosted runners, the shared files accumulate profiles whose STS sessions expire within hours; later jobs can then pick up dead credentials (DEVX-1941). With isolation, only this job's credentials are visible. Idempotent across multiple invocations in one job — all isolated profiles share the same files. |

