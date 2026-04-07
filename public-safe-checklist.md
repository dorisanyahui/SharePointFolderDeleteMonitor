# SharePoint Folder Delete Monitor Public-Safe Checklist

Use this before publishing any version of the original solution to GitHub.

## Do not publish directly

Do not upload the original `SharePointSiteScan_1_0_0_1.zip` file to a public repository.

The package contains private organization details, including:

- SharePoint site URLs
- SharePoint list identifiers
- support email addresses
- tenant-specific Microsoft Graph usage
- Azure Key Vault secret references
- internal folder paths and monitoring targets

## Minimum cleanup actions

Before publishing anything derived from this project:

1. Remove the raw export package from the public repo.
2. Replace real SharePoint URLs, list IDs, folder paths, and email addresses with placeholders.
3. Blur screenshots that show site names, folder paths, or internal locations.
4. Describe the monitoring logic without exposing production identifiers.
5. Review any screenshots or CSV examples for private document names or paths.

## Safe replacement examples

Use replacements like these in docs and diagrams:

- `https://tenant.sharepoint.com/sites/ProtectedSites`
- `library-id-placeholder`
- `/Shared Documents/Protected Folder`
- `support-team@example.com`
- `tenant-id-placeholder`

## Safe portfolio materials

These are usually good to publish:

- rewritten README content
- architecture diagrams
- redacted screenshots
- sample monitoring workflow explanations
- sanitized CSV examples

## Best public framing

Instead of exposing the original configuration, describe the project like this:

> Built a Power Automate monitoring solution that registers protected SharePoint folders, validates them through Microsoft Graph on a schedule, updates status in SharePoint, and alerts support teams when missing folders or access errors are detected.
