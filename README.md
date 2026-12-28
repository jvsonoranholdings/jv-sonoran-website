# JV Sonoran Holdings LLC

Public website for JV Sonoran Holdings LLC, a private holding company.

Contact: contact@jvsonoranholdings.com

## Pages

- `/` company homepage
- `/about/` about the company
- `/contact/` contact
- `/support/` WayLink support
- `/privacy` redirects to the published WayLink privacy policy at https://jvsonoranholdings.github.io/waylink/

## GitHub Pages

This repository is a static site for GitHub Pages, intended for the custom domain `jvsonoranholdings.com`.

1. Create a public repository named `jv-sonoran-website` under `jvsonoranholdings`. Do not use `jvsonoranholdings.github.io`, and do not change the existing `waylink` repository.
2. Push these files to the `main` branch.
3. In the repository, open Settings → Pages. Set the source to Deploy from a branch, `main`, `/ (root)`.
4. Under Custom domain, enter `jvsonoranholdings.com` and save. The `CNAME` file in this repository already contains that domain.
5. After the domain is saved on GitHub, add the DNS records at the registrar. Do not change mail records.

The default project address, before the custom domain is connected, is `https://jvsonoranholdings.github.io/jv-sonoran-website/`.
