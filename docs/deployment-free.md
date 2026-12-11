# Free-tier deployment: Render + Supabase

This deployment uses a Render free Docker web service, Supabase PostgreSQL and Storage, and the project's existing Azure Communication Services (ACS) email resource. It does not create a Render database or store uploaded media on Render's ephemeral filesystem. ACS is billed separately according to the existing Azure account's pricing and usage.

## Free-tier limitations

- Render's free web service sleeps after 15 minutes without inbound traffic and has limited CPU and memory. The first request after sleep can be slow; OCR may be slower or exceed free-instance resources.
- Supabase Free currently includes 500 MB of database storage and 1 GB of file storage. Projects can pause after a week of inactivity. Limits and terms can change.
- Azure Communication Services email is not part of Render or Supabase's free tiers; check the existing Azure resource's pricing and billing.
- Free tiers do not provide production-grade availability or recovery guarantees. Confirm the providers' current terms, data location, backup plan, and organizational privacy approval before processing real student data.
- This blueprint runs the app as a public service. The storage bucket must be private; do not put S3 credentials or database URLs in source control or browser code.

## 1. Create Supabase resources

1. Create a Supabase project in a data region approved for this application.
2. In **Project Settings → Database**, select the **Session pooler** connection string and keep it available for Render. Supabase's direct database endpoint may not work from every host/network.
3. Create a **private** Storage bucket for profile pictures.
4. Enable the S3 protocol in Storage settings. Create an S3 access key pair and copy the endpoint and region shown there. These credentials have broad Storage access; use them only as server-side Render secrets.
5. Uploaded registration proofs are processed and deleted by the app. Do not configure a bucket or workflow to retain those documents.

## 2. Create the Render service

1. In Render, create a **Blueprint** from this repository and select the branch containing `render.yaml`.
2. Render reads the blueprint and generates `SECRET_KEY`. The app intentionally fails to start until the required database, storage, and Azure email values are configured.
3. In the web service's **Environment** settings, enter the following values. Treat passwords and keys as secrets:

   | Variable | Value |
   | --- | --- |
   | `DATABASE_URL` | Supabase Session pooler URL, with `sslmode=require` |
   | `AWS_STORAGE_BUCKET_NAME` | Name of the private profile-picture bucket |
   | `AWS_ACCESS_KEY_ID` | Supabase Storage S3 access key |
   | `AWS_SECRET_ACCESS_KEY` | Matching S3 secret |
   | `AWS_S3_ENDPOINT_URL` | Supabase S3 endpoint, e.g. `https://PROJECT_REF.storage.supabase.co/storage/v1/s3` |
   | `AWS_S3_REGION_NAME` | Region shown in Supabase S3 settings |
   | `AWS_DEFAULT_ACL` | Set to `none`; Supabase S3 does not support ACL headers |
   | `AZURE_EMAIL_CONNECTION_STRING` | Connection string for the existing ACS Email resource |
   | `AZURE_EMAIL_SENDER_ADDRESS` | Verified sender address from that ACS resource |
   | `DEFAULT_FROM_EMAIL` | Same ACS sender address |

   Keep the ACS connection string secret in Render; do not commit it or put it in a browser.

4. Deploy. The container runs database migrations and creates Django's database-cache table before starting Gunicorn.
5. After deployment, create a staff account using Django's `createsuperuser` management command through an authorized Render shell or one-off command. Do not put an admin password in this repository.
6. Test email confirmation, sign in, profile-picture upload, card display, and QR verification before inviting users.

## Notes

- Keep the Supabase bucket private. Django's S3 storage backend returns signed object URLs for the images displayed by the app; Supabase S3 credentials must remain server-side.
- `SITE_URL` can be set to the Render public URL if QR codes should always point at one canonical hostname. If unset, the current request hostname is used.
- Azure OpenAI and Google Wallet are optional and are not provisioned by this blueprint. Azure OpenAI usage can incur charges; without it, document classification uses the app's rule-based fallback.
- To move an existing production database, plan and test a separate migration with a verified backup. This blueprint starts with an empty Supabase database and does not copy data from DigitalOcean.
