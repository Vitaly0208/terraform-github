# Terraform GitHub lab

Terraform manages a public GitHub repository, its main branch protection, a reviewer, and a webhook. The final configuration keeps the webhook inactive and declares the issues and pull_request events.

Use Terraform 1.6 or newer. The configuration pins the GitHub provider to 6.7.5 because 6.7.2 fails internal provider validation.

1. Copy the example with `cp terraform.tfvars.example terraform.tfvars` and replace the placeholders locally.
2. In Bash, set a short-lived personal access token with `read -r -s -p 'GitHub token: ' GITHUB_TOKEN`, then run `export GITHUB_TOKEN`. Use a classic token with `public_repo`. This lab also needed `read:org` for the provider's branch protection query.
3. Run `terraform init`, `terraform validate`, and `terraform plan -out=lab.tfplan`.
4. Inspect the plan with `terraform show lab.tfplan`. Apply the reviewed plan with `terraform apply lab.tfplan`.

For a fresh deployment, the lab repository name must be available. For existing infrastructure, use its original Terraform state or import the resources. Cloning this repository does not restore state.

Keep real variables, tokens, plans and state out of Git. After the lab, run `unset GITHUB_TOKEN` and revoke the lab token when it is no longer needed.
