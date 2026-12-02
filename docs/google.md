# Connect Google Contacts

The sync with Google Contacts needs an OAuth client of a Google Cloud project of your own: the page sends each user to Google's consent page, and the sync function reads and writes their contacts through the People API. The setup is once per installation; then each user connects their own Google account on the page.

You need:

- the installation deployed on its own domain (`domain_name`, such as `contacts.example.com`): Google takes a redirect only to a domain you own;
- a Google account for the project (any Gmail account will do; it does not have to be one that syncs).

In this guide the page is at `https://contacts.example.com`, its Route 53 zone is `example.com` and `name` is `contacts`: put yours in their place.

## 1. Create a project

Open <https://console.cloud.google.com>, accept the terms if asked, and choose the project menu at the top → **New project**. Name it, such as `Contacts`; Google makes the project ID from the name. If the form asks for a **Billing account**, pick yours: the People API costs nothing. Choose **Create**, and make sure the new project is the one picked in the menu.

![New Project with the name Contacts](images/google/01-new-project.png)

## 2. Turn on the People API

Open **APIs & Services → Library**, search for `People API`, open it and choose **Enable**.

![People API in the API Library, with Enable](images/google/02-people-api.png)

## 3. Set up the consent page

Open **Google Auth Platform** (type it in the search bar) and choose **Get started**:

1. **App information**: the app name the users see on the consent page, such as `Contacts`, and a support email.
2. **Audience**: **External**. (Internal is only for a Google Workspace organization.)
3. **Contact information**: your email.
4. **Finish**: accept the user data policy and choose **Create**.

Then open **Branding** and fill in the links to the pages the module publishes, and the domain:

| Field | Value |
| --- | --- |
| Application home page | `https://contacts.example.com` |
| Application privacy policy link | `https://contacts.example.com/privacy.html` |
| Application terms of service link | `https://contacts.example.com/terms.html` |
| Authorized domains | `example.com` |

Choose **Save**. A logo is optional; with one, Google wants the app verified before it shows the logo.

![Branding with the links and the authorized domain](images/google/03-branding.png)

## 4. Publish the app

Open **Audience** and choose **Publish app** under **Publishing status**, then **Confirm**: the status becomes **In production**, and the button turns into **Back to testing**.

![Audience of a published app: In production, External, the user cap](images/google/04-audience.png)

Do not leave the app in **Testing**: there Google ends every sign-in after seven days, and the sync stops with "sign in again" once a week.

You do not have to send the app to Google for verification. Until it is verified, the consent page warns that Google has not verified the app, and at most 100 users can connect (see [Limitations](../README.md#limitations)). It is your own app: each user goes on with **Advanced → Go to Contacts (unsafe)**. **Data access** can stay empty: the page asks for its scope (`…/auth/contacts`) itself.

## 5. Create the OAuth client

Open **Clients → Create client** and fill in:

| Field | Value |
| --- | --- |
| Application type | **Web application** |
| Name | such as `Contacts` |
| Authorized JavaScript origins | none |
| Authorized redirect URIs | `https://contacts.example.com/api/oauth/google` |

The redirect URI is the address of the page with `/api/oauth/google`, exactly: `https`, no slash at the end. Its domain goes into the authorized domains of step 3 by itself. Choose **Create**.

![The web application client with its redirect URI](images/google/05-client.png)

Google shows the **Client ID** and the **Client secret**. The secret is shown only now: choose **Download JSON**, or copy both into a password manager. If it is lost, add a new secret to the client and delete the old one.

## 6. Give them to the installation

The client id is not a secret: put it into the call of the module.

```hcl
module "contacts" {
  # …
  google_client_id = "1234567890-abc….apps.googleusercontent.com"
}
```

The client secret goes into the SSM parameter `/<name>/google-client-secret`, in the region of the installation, by hand, so it is never in the code or in the Terraform state:

```bash
aws ssm put-parameter \
  --name /contacts/google-client-secret \
  --type SecureString \
  --value 'GOCSPX-…' \
  --region eu-central-1
```

Add `--overwrite` to replace a secret that is there. Then run `terraform apply`: it makes the sync function, its schedule and the route of the redirect.

## 7. Connect a Google account on the page

Sign in to the page and open **Settings → Sync → Google → Connect Google**.

Choose the Google account whose contacts to sync. While the app is not verified, Google warns about it: choose **Advanced**, then **Go to Contacts (unsafe)**.

Tick **See, edit, download and permanently delete your contacts** and choose **Continue**. Without that tick the page answers that Google did not give access to the contacts.

Back on the page, Google shows as connected and the first sync starts; the sync log at the bottom of Settings → Sync shows what it changes. The next syncs run every `google_sync_minutes` (5).

![Google and iCloud connected in Settings → Sync](images/google/06-connected.png)

## When it does not work

| What you see | What to do |
| --- | --- |
| The page says Google is not set up | `google_client_id` is empty, or `terraform apply` has not run since it was set |
| Google answers `redirect_uri_mismatch` | The redirect URI of the client is not exactly `https://<domain_name>/api/oauth/google` |
| Google answers `invalid_client` | The secret in SSM is not the secret of that client, or has a space at either end |
| The sync asks to sign in again every week | The app is still in **Testing**: publish it (step 4) and connect again |
| Google answers `access_denied` before the consent page | The app is in **Testing** and the account is not one of its test users: publish it |

To disconnect, choose **Disconnect** on the page; the contacts stay both here and in Google. To take the access back from Google's side too: <https://myaccount.google.com/permissions> → the app → **Delete all connections**.
