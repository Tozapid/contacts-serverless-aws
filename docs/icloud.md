# Connect iCloud Contacts

Apple has no API for contacts other than the CardDAV server of iCloud, so the sync signs in there with the Apple ID and an **app-specific password**. Nothing is needed in Apple's developer portal or in AWS besides one input of the module; each user connects their own Apple ID on the page.

## 1. Turn on the sync in the module

```hcl
module "contacts" {
  # …
  icloud_enabled = true
}
```

Run `terraform apply`: it makes the sync function and its schedule (every `icloud_sync_minutes`, 5).

## 2. Check that the Apple ID has two-factor authentication

App-specific passwords need two-factor authentication on the Apple ID. Every Apple ID made in recent years has it. To check: open <https://account.apple.com>, sign in, and look at **Sign-In and Security → Two-Factor Authentication**.

## 3. Create an app-specific password

On <https://account.apple.com>, open **Sign-In and Security → App-Specific Passwords**.

Choose **Generate an app-specific password** (or **+**), enter a label you will recognise later, such as `Contacts`, and choose **Create**. Apple may ask for the password of the Apple ID again.

Apple shows the password once, as `abcd-efgh-ijkl-mnop`. Copy it; it is not needed again after the next step.

An app-specific password opens the contacts, and also the mail and the calendars, of the Apple ID, as any CardDAV or IMAP client needs. The installation keeps it as an SSM SecureString of your AWS account, never in the table. Revoke it on the same page when you stop the sync.

## 4. Connect iCloud on the page

Sign in to the page and open **Settings → Sync → iCloud**. Enter the **Apple ID** (its email) and the **app-specific password**, and choose **Connect iCloud**.

iCloud shows as connected and the first sync starts; the sync log at the bottom of Settings → Sync shows what it changes.

![iCloud connected in Settings → Sync](images/icloud/01-connected.png)

## 5. Do not sync the same book twice on a device

The contacts now reach every iPhone, iPad and Mac signed in to that Apple ID with **Contacts** turned on in iCloud. If such a device also has the CardDAV account of this address book (set up from Settings → Sync), every contact shows twice: remove one of the two.

- **iPhone and iPad**: Settings → Apps → Contacts → Contacts Accounts → the CardDAV account → Delete Account.
- **Mac**: Contacts → Settings → Accounts → the CardDAV account → the minus button.

## When it does not work

| What you see | What to do |
| --- | --- |
| The page says the sync with iCloud is turned off | `icloud_enabled` is not `true`, or `terraform apply` has not run since |
| iCloud did not accept the Apple ID or the app-specific password | Use the email of the Apple ID and an app-specific password, not the password of the Apple ID; make a new one if it was revoked |
| The sync stopped and a mail says the sign-in is lost | The app-specific password was revoked, or the password of the Apple ID was changed (which revokes them all): make a new one and connect again |
| iCloud did not answer | iCloud was down for a moment; the next sync tries again |

To disconnect, choose **Disconnect** on the page; the contacts stay both here and in iCloud. Then revoke the app-specific password on <https://account.apple.com>.
