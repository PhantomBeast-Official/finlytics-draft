# Security Policy

## 1. Supported versions

Finlytics is not in stable production release yet. Security fixes go to `test` first,
then `main` through the normal Pull Request flow. No old release line is supported
before `v1.0.0`.

## 2. Report a vulnerability

Do not open a public GitHub issue for a security problem.

1. Open the repository on GitHub.
2. Go to the **Security** tab.
3. Click **Report a vulnerability** to start a private security advisory.
4. If private reporting is not available, contact the owner
   [@PhantomBeast-Official](https://github.com/PhantomBeast-Official) through GitHub.

Useful details:

- affected endpoint, module, or document;
- steps to reproduce;
- impact and who can be affected;
- possible fix, if you have one;
- your contact for follow-up.

The owner aims to reply within 5 business days. Please give the owner time to fix
the problem before public disclosure.

## 3. Out of scope

- Reports that need physical access to the user's device.
- Attacks that need an already compromised password or session.
- Spam or social engineering that does not involve Finlytics code or data.
- Missing security headers without a proven impact (still welcome as normal issues).

## 4. Secrets

- Never commit tokens, passwords, private keys, or real `.env` files.
- Never paste secrets into a chat, issue, or Pull Request.
- If a secret leaks, revoke and rotate it first, then tell the owner.
- The security design and controls are in
  [docs/05-security-and-authentication.md](docs/05-security-and-authentication.md).
