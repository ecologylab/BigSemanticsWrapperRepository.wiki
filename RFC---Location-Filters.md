# Use Case 1: Cleaning URLs to Canonical Forms

This has to happen after downloading, since redirection can append tracking parameters to the original URL.

# Use Case 2: Rewriting URLs to a Different Page (of the Same Metadata)

For example, rewrite a dynamic page URL to the one for the static page, which may be easier to extract.
This has to happen before downloading.

# Proposed Format

A majority of cases we have right now is for Use Case 1, but we do have cases for Use Case 2. The proposal is:
