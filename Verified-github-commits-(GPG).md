## Requirements
- Install [Gpg4win](https://www.gnupg.org/download) _(GnuPG binary releases)_
- Install [Git](https://git-scm.com/downloads)

***

## Process
### Checking for existing GPG keys
- Open Git Bash _(installed with Git)_
- Get current GPG keys `gpg --list-secret-keys --keyid-format LONG`
    - If there's no GPG key:  [generate a new key](https://github.com/hussain5416/Guides-repo/wiki/Verified-github-commits-(GPG)#generate-a-new-key-account-must-be-verified).
    - If there's an existing GPG key:  [add your key to your GitHub account](https://github.com/hussain5416/Guides-repo/wiki/Verified-github-commits-(GPG)#adding-gpg-key-to-github-account).

### Generate a new key
- Open Git Bash.
- Generate key: `gpg --full-generate-key`
- press Enter to accept the default **RSA and RSA**.
- Enter **4096 bits**, when asked for key size.
- Choose the key validity. Press Enter for the **default validity (key won't expire)**
- Verify that your selections are correct.
- Enter your [verified](https://docs.github.com/en/github/getting-started-with-github/verifying-your-email-address#verifying-your-email-address) user ID.
- Type a secure **passphrase**.

### Get the ASCII armor format key
- Get a list of all your keys: `gpg --list-secret-keys --keyid-format LONG`
- Copy the GPG key ID you'd like to use. In below example, GPG key ID is `3AA5C34371567BD2`:
    > sec   4096R/`3AA5C34371567BD2` 2016-03-10 [expires: 2017-03-10]
- Get the ASCII armor format key `gpg --armor --export key_copied_in_above_step`
- Copy your GPG key
    > beginning with -----BEGIN PGP PUBLIC KEY BLOCK----- and ending with -----END PGP PUBLIC KEY BLOCK-----
- [Add the GPG key to your GitHub account](https://github.com/hussain5416/Guides-repo/wiki/Verified-github-commits-%28GPG%29/_edit#adding-gpg-key-to-github-account).

### Adding GPG key to GitHub account
- On Github.com, Go to your account settings
- Choose [SSH and GPG keys](https://github.com/settings/keys)
- Click **New GPG key**
- In the "Key" field, paste the GPG key you copied [in this step](https://github.com/hussain5416/Guides-repo/wiki/Verified-github-commits-(GPG)#get-the-ascii-armor-format-key)
    > beginning with -----BEGIN PGP PUBLIC KEY BLOCK----- and ending with -----END PGP PUBLIC KEY BLOCK-----
- Click **Add GPG key**.
- To confirm the action, enter your GitHub password.

### Telling Git about your signing key
To sign commits locally, you need to inform Git that there's a GPG key you'd like to use.
- Open Git Bash.
- Get GPG keys: `gpg --list-secret-keys --keyid-format LONG`
- From the list of GPG keys, copy the GPG key ID you'd like to use. In this example, the GPG key ID is `3AA5C34371567BD2`:
    > sec   4096R/`3AA5C34371567BD2` 2016-03-10 [expires: 2017-03-10]

***

### Signing Commits
Configure your Git client to sign commits
- Open terminal and Configure signing commits by default:
    - for all repos: `git config --global commit.gpgsign true`
    - for a single repo: `git config commit.gpgsign true`
- Just a single commit: `git commit -S -m your commit message` while making a commit

### VS Code settings (optional)
Setup your VS Code for signing commits
- Open VS code settings (UI)
- Search for **Enable commit signing** (git.enableCommitSigning)
- Enable it.