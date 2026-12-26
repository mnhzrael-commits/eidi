Eidi collection website
=======================

Files:
- index.html: complete static website

Payment setup:
- UPI ID configured: brokeminhaz@yesfam
- The page creates a UPI payment QR for the selected amount.
- The payer must review and approve the payment in their own UPI app.
- This page does not process, verify, or store payments.

Deploy to Cloudflare Pages:
1. Create a GitHub repository.
2. Upload index.html to the repository root.
3. In Cloudflare Dashboard, open Workers & Pages -> Create -> Pages -> Connect to Git.
4. Select the repository.
5. Framework preset: None.
6. Build command: leave blank.
7. Build output directory: / (or leave as root, depending on dashboard UI).
8. Deploy.
9. Add your custom domain under the Pages project -> Custom domains.

Important:
- Test the QR with a small amount before sharing.
- Confirm the recipient UPI ID and payee details shown by the UPI app before approving.
- Keep the site HTTPS-enabled.
