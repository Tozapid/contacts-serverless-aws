# Install Terraform and the AWS CLI

The module needs **Terraform 1.10 or newer** (the S3 backend locks the state with a lock file in the bucket). The **AWS CLI** keeps the access key of Terraform and puts the Google client secret into SSM. Python is not needed: Terraform zips the functions itself.

## macOS

With [Homebrew](https://brew.sh):

```bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
brew install awscli
```

Take a newer Terraform later with `brew upgrade hashicorp/tap/terraform`.

## Windows

In PowerShell or the Terminal app:

```powershell
winget install --id Hashicorp.Terraform -e
winget install --id Amazon.AWSCLI -e
```

Open a new terminal window afterwards, so that it finds the new programs.

## Linux (Debian, Ubuntu)

Terraform from the repository of HashiCorp:

```bash
sudo apt-get update && sudo apt-get install -y gnupg curl lsb-release
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" \
  | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt-get update && sudo apt-get install -y terraform
```

The AWS CLI version 2 from AWS (on an ARM machine, `aarch64` instead of `x86_64`):

```bash
curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip awscliv2.zip && sudo ./aws/install
```

Other distributions: see [Install Terraform](https://developer.hashicorp.com/terraform/install) and [Install the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).

## Check

```bash
terraform version
aws --version
```

`terraform version` has to print `v1.10.0` or newer, and `aws --version` `aws-cli/2.…`:

```text
Terraform v1.17.2
on darwin_arm64

aws-cli/2.40.2 Python/3.15.2 Darwin/25.6.0 source/arm64
```

## An editor (optional)

[Visual Studio Code](https://code.visualstudio.com) with the extension **HashiCorp Terraform** colours and checks `.tf` files and completes the inputs of the module.

Next: [Create an IAM user for Terraform](iam-user.md).
