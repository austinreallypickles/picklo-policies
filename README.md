# Picklo Policies

Public hosting for Picklo's legal documents (privacy policy, terms & conditions).

These HTML files are linked from the in-app paywall (RevenueCat) and elsewhere.
The source-of-truth is in the (private) Picklo repo at `policies/`. To update:

1. Edit policies in the Picklo repo, regenerate via `bash scripts/build_policy_html.sh`.
2. Copy the resulting `policies/*.html` files into this repo.
3. `git add . && git commit -m "update policies" && git push`.

GitHub Pages serves these from the `main` branch at:

- https://austinreallypickles.github.io/picklo-policies/privacy_policy.html
- https://austinreallypickles.github.io/picklo-policies/terms_and_conditions.html
