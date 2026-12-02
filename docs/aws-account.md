# Create an AWS account

An AWS account holds everything the module makes. It costs nothing to open; an installation for a handful of users costs cents a month (see [Cost](../README.md#cost)). You need an email address that no other AWS account uses, a phone and a bank card.

## 1. Start the sign-up

Open <https://aws.amazon.com> and choose **Create account**.

![The AWS home page with Create account](images/aws-account/01-home.png)

AWS offers two ways to sign up:

- **Sign up for AWS** (the new one, with an email, Google, GitHub, Apple or Amazon login): the account is made with preconfigured defaults, owned by an AWS Builder ID instead of a root user. AWS picks the region from your contact information, only a subset of the services is available, and IAM users work only from the command line.
- **Sign up with advanced features**: a classic account with a root user, every service and every region.

This module needs CloudFront in `us-east-1` and the rest of it in a region you pick, and the guide that follows uses an IAM user: choose **Continue with advanced features** at the bottom of the page.

![Sign up for AWS, with Continue with advanced features at the bottom](images/aws-account/02-sign-up.png)

Enter the **Root user email address** and an **AWS account name** (such as `contacts`; it can be changed later), then **Verify email address**. AWS mails a code: enter it and choose **Verify**.

![Sign up for AWS (advanced): the root user email address and the account name](images/aws-account/03-advanced.png)

## 2. Set the root password

Choose a long password of its own for the root user and keep it in a password manager. The root user can do anything in the account, close it included: it is for the setup and emergencies, not for every day.

## 3. Choose a plan

New accounts get credits (USD 100, and up to 100 more for trying services) and can choose between two plans:

- **Free plan**: no charges at all, for up to six months. The account closes when the time or the credits run out, unless it is upgraded to the paid plan before.
- **Paid plan**: the same credits, and the account keeps running after them; you pay for what is used past the free allowances.

An installation of this module is meant to run for years: choose the **Paid plan**, or the free plan and upgrade it before it ends (**Billing and Cost Management → Upgrade plan**).

## 4. Contact information

Choose **Personal – for your own projects**, fill in your name, phone and address, and accept the customer agreement.

## 5. Billing information

Enter the bank card. AWS may hold a small amount (about $1) to check it and gives it back. The card may ask you to confirm the payment in the app of your bank.

## 6. Confirm your identity

Choose **Text message (SMS)** or **Voice call**, enter the phone number and the characters of the picture, then the code AWS sends.

## 7. Choose a support plan

Choose **Basic support – Free** and **Complete sign up**.

The account is usually ready in a few minutes; AWS mails you when it is. Until then, some services may answer that the account is not activated yet.

## 8. Sign in and protect the root user

Open <https://console.aws.amazon.com>, choose **Root user**, and sign in with the email and the password.

Turn on multi-factor authentication for the root user right away: the account menu at the top right → **Security credentials** → **Multi-factor authentication (MFA)** → **Assign MFA device**. A passkey or an authenticator app (such as 1Password, Google Authenticator or the Passwords app of Apple) will do.

Do not create access keys for the root user. Terraform gets a user of its own: see [Create an IAM user for Terraform](iam-user.md).

## 9. Set a budget alert

A budget mails you when the month costs more than you expect, so a mistake costs dollars and not hundreds. Open **Billing and Cost Management → Budgets → Create budget**, keep **Use a template (simplified)**, choose the template **Monthly cost budget**, then enter an amount (such as `5` USD) and the email addresses to tell. AWS mails each new address a link to confirm it: budget alerts reach only confirmed addresses.

![The Monthly cost budget template](images/aws-account/04-budget.png)

## 10. Pick a region

The region is where the address book lives: pick one near you, such as `eu-central-1` (Frankfurt). The region menu at the top right of the console only changes what the console shows; Terraform takes the region from the `provider "aws"` block (see [`examples/production/main.tf`](../examples/production/main.tf)). CloudFront and its certificate are always in `us-east-1`, whatever the region.

![The region menu of the console](images/aws-account/05-region.png)

Next: [Install Terraform and the AWS CLI](terraform.md).
