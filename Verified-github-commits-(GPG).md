
## Requirement
- Install **Gpg4win** from https://www.gnupg.org/download/  [GnuPG binary releases]
- Install **Git** from https://git-scm.com/downloads


## Process
### Checking for existing GPG keys
- Open Git Bash _(installed with Git)_
- `gpg --list-secret-keys --keyid-format LONG`
- Check the output to see if you have a GPG key pair.
    - If there are no GPG key pairs, then [generate a new key](https://github.com/hussain5416/Guides-repo/wiki/Verified-github-commits-(GPG)#generate-a-new-key-account-must-be-verified).
    - If there's an existing GPG key pair, then [add your key to your GitHub account](https://github.com/hussain5416/Guides-repo/wiki/Verified-github-commits-(GPG)#adding-gpg-key-to-github-account).

### Generate a new key (account must be [verified](https://docs.github.com/en/github/getting-started-with-github/verifying-your-email-address#verifying-your-email-address))
- Open Git Bash.
- `gpg --full-generate-key`
- press Enter to accept the default RSA and RSA.
- Enter 4096 bits, when asked for key size.
- Choose the key validity. Press Enter for the default validity (key won't expire)
- Verify that your selections are correct.
- Enter your [verified](https://docs.github.com/en/github/getting-started-with-github/verifying-your-email-address#verifying-your-email-address) user ID.
- Type a secure passphrase.
- Get a list of all your keys: `gpg --list-secret-keys --keyid-format LONG`
- From the list of GPG keys, copy the GPG key ID you'd like to use. In this example, the GPG key ID is `3AA5C34371567BD2`:

`$ gpg --list-secret-keys --keyid-format LONG`
`/Users/hubot/.gnupg/secring.gpg`
`------------------------------------`
`sec   4096R/3AA5C34371567BD2 2016-03-10 [expires: 2017-03-10]`
`uid                          Hubot `
`ssb   4096R/42B317FD4BA89E7A 2016-03-10`

- Get the ASCII armor format key `gpg --armor --export key_copied_in_above_step`
- Copy your GPG key _(beginning with -----BEGIN PGP PUBLIC KEY BLOCK----- and ending with -----END PGP PUBLIC KEY BLOCK-----)_
- Add the GPG key to your GitHub account.

### Adding GPG key to GitHub account
- On Github.com, Go to your account settings
- Choose [SSH and GPG keys](https://github.com/settings/keys)
- Click **New GPG key**
- In the "Key" field, paste the GPG key you copied _(beginning with -----BEGIN PGP PUBLIC KEY BLOCK----- and ending with -----END PGP PUBLIC KEY BLOCK-----)_
- Click **Add GPG key**.
- To confirm the action, enter your GitHub password.

### Telling Git about your signing key
To sign commits locally, you need to inform Git that there's a GPG key you'd like to use.
- Open Git Bash.
- Get GPG keys: `gpg --list-secret-keys --keyid-format LONG`
- From the list of GPG keys, copy the GPG key ID you'd like to use. In this example, the GPG key ID is `3AA5C34371567BD2`:
`gpg --list-secret-keys --keyid-format LONG`
`/Users/hubot/.gnupg/secring.gpg`
`------------------------------------`
`sec   4096R/3AA5C34371567BD2 2016-03-10 [expires: 2017-03-10]`
`uid                          Hubot `
`ssb   4096R/42B317FD4BA89E7A 2016-03-10`
- Set your GPG key in Git: `git config --global user.signingkey your_copied_key`

## Signing Commits













