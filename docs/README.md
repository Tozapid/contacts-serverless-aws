# Setup guides

Step-by-step guides, with screenshots, for everything an installation of your own needs before and after `terraform apply`. Follow them in this order:

1. [Create an AWS account](aws-account.md): the account, a safe root user and a budget alert.
2. [Install Terraform and the AWS CLI](terraform.md) on macOS, Windows or Linux.
3. [Create an IAM user for Terraform](iam-user.md): the user, its access key, a CLI profile and the bucket of the Terraform state.
4. Deploy the module: [Use the module](../README.md#use-the-module) and [From a workstation](../README.md#from-a-workstation) in the README.
5. [Connect Google Contacts](google.md): a Google Cloud project, its OAuth client, the secret in SSM and the connection on the page.
6. [Connect iCloud Contacts](icloud.md): an app-specific password of the Apple ID and the connection on the page.

Google and iCloud are optional and independent of each other: leave out the one you do not use.

The consoles of AWS, Google and Apple change their look now and then. Every step names the way to the screen in text (such as **IAM → Users → Create user**) as well, so a step can be followed when a screenshot is out of date.
