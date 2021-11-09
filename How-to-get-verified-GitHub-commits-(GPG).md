### Requirements
- Install [Git](https://git-scm.com/downloads)
- Install [Gpg4win](https://gpg4win.org/download.html) _(or from [GnuPG binary releases](https://www.gnupg.org/download))_ **[This step is no more required]**

***

### Process

<details>
    <summary><b>Get your GPG key</b></summary>

1. Open Git Bash _(installed with Git)_
2. Get current GPG keys `gpg --list-secret-keys --keyid-format LONG`
3. If there is a key, go to next step, or Generate a new key:
    1. Generate key: `gpg --full-generate-key`
    2. press Enter to accept the default **RSA and RSA**.
    3. Enter **4096 bits**, when asked for key size.
    4. Choose the key validity. Press Enter for the **default validity (key won't expire)**
    5. Verify that your selections are correct.
    6. Enter your [verified](https://docs.github.com/en/github/getting-started-with-github/verifying-your-email-address#verifying-your-email-address) user ID.
    7. Type a secure **passphrase** _(leave empty if you don't want to set a passphrase)_.
</details>


<details>
    <summary><b>Get the ASCII armor format key</b></summary>

1. Get a list of all your keys `gpg --list-secret-keys --keyid-format LONG`
2. Copy the GPG key ID you'd like to use. In below example, GPG key ID is `3AA5C34371567BD2`
    > sec   4096R/`3AA5C34371567BD2` 2016-03-10 [expires: 2017-03-10]
3. Get the ASCII armor format key `gpg --armor --export key_copied_in_above_step`
4. Copy your GPG key _(will be pasted in next step)_
    > beginning with -----BEGIN PGP PUBLIC KEY BLOCK----- and ending with -----END PGP PUBLIC KEY BLOCK-----
</details>


<details>
    <summary><b>Adding GPG key to GitHub account</b></summary>

1. Go to [SSH and GPG keys settings](https://github.com/settings/keys) in your GitHub account.
2. Click **New GPG key**
3. In the _"Key"_ field, paste the **ASCII format GPG key** _(copied in previous step)_
4. Click **Add GPG key** and enter your GitHub password to confirm.
</details>


<details>
    <summary><b>Telling Git about your signing key</b></summary>

To sign commits locally, you need to inform Git that there's a GPG key you'd like to use.
1. Open Git Bash.
2. Get GPG keys: `gpg --list-secret-keys --keyid-format LONG`
3. From the list of GPG keys, copy the **GPG key** ID you'd like to use. In this example, the GPG key ID is `3AA5C34371567BD2`:
    > sec   4096R/`3AA5C34371567BD2` 2016-03-10 [expires: 2017-03-10]
4. Set your GPG signing key in Git: `git config --global user.signingkey your_copied_gpg_key`
</details>


***

### Additional process
<details>
    <summary><b>Signing Commits</b></summary>

Configure your Git client to sign commits
- Open terminal and Configure signing commits by default:
    - for all repos: `git config --global commit.gpgsign true`
    - for a single repo: `git config commit.gpgsign true`
- Just a single commit: `git commit -S -m your commit message` while making a commit
</details>


<details>
    <summary><b>VS Code settings <em>(optional)</em></b></summary>

Setup your VS Code for signing commits
1. Open VS code settings (UI)
2. Search for **Enable commit signing** (git.enableCommitSigning)
3. Enable it.
</details>


<details>
    <summary><b>Change/Remove passphrase <em>(optional)</em></b></summary>

1. Open Git Bash
2. Get a list of all your keys: `gpg --list-secret-keys --keyid-format LONG`
3. Copy the GPG **key ID** you'd like to use. In below example, GPG key ID is `3AA5C34371567BD2`:
    > sec   4096R/`3AA5C34371567BD2` 2016-03-10 [expires: 2017-03-10]
4. Edit key using: `gpg --edit-key your_copied_key_id`
5. Type `passwd` at `gpg>` prompt to change the passphrase.
    > - You need to supply old passphrase to unlock the secret key
    > - Finally, enter the new passphrase. **Note:** _Leave Blank if you want to remove passphrase_.
6. Type `save` at `gpg>` prompt to save all the changes.
</details>