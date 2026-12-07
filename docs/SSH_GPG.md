# SSH and GPG

**SSH** (Secure Shell) lets you log into another computer over the network and run commands on it, with everything encrypted along the way. Git uses it too, to talk to GitHub and GitLab without passwords.

**GPG** (GNU Privacy Guard) is a free implementation of the OpenPGP standard. You use it to encrypt files, and to sign things, like Git commits, so that others can check they really came from you.

Both are built on the same idea, a **key pair**:

- The **private key** stays on your computer. Never share it, never upload it anywhere, never paste it into a chat. Anyone who has it can pretend to be you.
- The **public key** is safe to hand out. You give it to servers, to GitHub, or to people you work with.

The two are mathematically linked. A server that knows your public key can check that you hold the matching private key, without the private key ever leaving your machine.

## SSH

### Do you already have a key?

Keys live in the `.ssh` folder in your home directory: `~/.ssh` on Linux and macOS, `C:\Users\<you>\.ssh` on Windows. This works in every shell, PowerShell included:

```shell
ls ~/.ssh
```

Look for a pair of files such as `id_ed25519` and `id_ed25519.pub`, or `id_rsa` and `id_rsa.pub`. The `.pub` file is the public key; the one without an extension is the private key. If you already have a pair, you can reuse it. If not, create one.

### Create a key

```shell
ssh-keygen -t ed25519 -C "john@doe.net"
```

- `-t ed25519` picks the type of key. Ed25519 is modern, short and fast, and it's what GitHub recommends. If you need to connect to a very old server that doesn't support it, use `-t rsa -b 4096` instead.
- `-C` adds a comment to the end of the public key, to help you recognize it later. Your email address is the usual choice, but any text works.

`ssh-keygen` then asks two things:

1. **Where to save the key.** Press Enter to accept the default, `~/.ssh/id_ed25519`. Type a different name if you want separate keys for different things (see [Several GitHub accounts on one machine](#several-github-accounts-on-one-machine)).
2. **A passphrase.** This encrypts the private key file on disk, so a stolen copy is useless without it. I'd recommend setting one: with the SSH agent (below) you only type it once per session, not every time you connect. You can leave it empty, and the key works straight away, but then anyone who gets hold of the file gets your access too.

You end up with two files: `id_ed25519` (private) and `id_ed25519.pub` (public).

> **"UNPROTECTED PRIVATE KEY FILE"?** On Linux and macOS, SSH refuses to use a private key that other users on the machine could read. `ssh-keygen` sets this up correctly, so it mostly comes up with keys you've copied or downloaded, like a cloud provider's `.pem` file. Fix it with `chmod 600 path/to/the-key`.

### Add the public key to GitHub

Copy the **public** key (the `.pub` file) to the clipboard:

```powershell
Get-Content $HOME\.ssh\id_ed25519.pub | Set-Clipboard    # Windows (PowerShell)
```

```shell
pbcopy < ~/.ssh/id_ed25519.pub    # macOS
cat ~/.ssh/id_ed25519.pub         # Linux: print it, then copy it from the terminal
```

Then, on GitHub, click your avatar and go to **Settings → SSH and GPG keys → New SSH key**. Give it a title that tells you which machine it's from (I use the computer's name), leave the key type on *Authentication Key*, paste the key, and click **Add SSH key**. GitLab has the same thing in your user settings, under *SSH Keys*.

### Test the connection

```shell
ssh -T git@github.com
```

The first time you connect, SSH asks you something like this:

```text
The authenticity of host 'github.com' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

SSH has never talked to this server before, so it wants you to confirm it's really GitHub and not someone pretending to be. Compare the fingerprint with [GitHub's published fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) and type `yes`. SSH saves it in `~/.ssh/known_hosts` and won't ask again, unless the server's key changes one day. Take that warning seriously if you ever see it.

If everything works, you'll see:

```text
Hi your-username! You've successfully authenticated, but GitHub does not provide shell access.
```

You can now clone with SSH addresses (`git@github.com:...`), or switch an existing repository over with `git remote set-url` (see [Remotes](Git.md#remotes) on the Git page).

If it doesn't work, `ssh -vT git@github.com` prints every step of the connection, including which keys it tried. GitHub's [Testing your SSH connection](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection) page covers the common errors.

### The SSH agent: type your passphrase only once

The agent is a small background program that keeps your unlocked keys in memory. Add a key to it once, and SSH stops asking for the passphrase until you log out.

**On Linux and macOS**, most desktops start an agent for you. If `ssh-add` complains *Could not open a connection to your authentication agent*, start one in the current shell, then add your key:

```shell
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

**On Windows**, OpenSSH comes built into Windows 10 and 11, and the agent runs as a Windows service. It's disabled by default. Turn it on once, from a PowerShell window opened **as Administrator**:

```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
```

`Automatic` makes it start by itself at every boot. Then, from a normal PowerShell window, add your key:

```powershell
ssh-add $HOME\.ssh\id_ed25519
```

The Windows agent even remembers your keys after a reboot. If `ssh-add` fails with *Error connecting to agent: No such file or directory*, the service isn't running: check it with `Get-Service ssh-agent`.

To see which keys the agent currently holds, on any system:

```shell
ssh-add -l
```

> **Git on Windows brings its own SSH.** Git for Windows ships with its own copy of `ssh`, which doesn't talk to the Windows agent. The result is that Git keeps asking for your passphrase even though you've added the key. The fix is to tell Git to use the SSH that comes with Windows instead.

```powershell
git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"
```

### Logging into servers

```shell
ssh user@server.example.com
ssh -p 2222 user@server.example.com               # the server listens on a non-standard port
ssh -i ~/.ssh/my-key.pem user@server.example.com  # use a specific key
```

To log in with your key instead of a password, the server needs your public key in its `~/.ssh/authorized_keys` file. From Linux or macOS, one command does it:

```shell
ssh-copy-id user@server.example.com
```

Windows doesn't have `ssh-copy-id`, but this PowerShell line does the same job (for a Linux server):

```powershell
Get-Content $HOME\.ssh\id_ed25519.pub | ssh user@server.example.com "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

It asks for your password one last time; after that, the key takes over.

### Shortcuts in ~/.ssh/config

Typing user names, ports and key paths every time gets old fast. The file `~/.ssh/config` (no file extension) lets you give each server a short name and remember its settings:

```text
Host myserver
    HostName server.example.com
    User john
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
```

Now `ssh myserver` is enough. The same short name also works with `scp`, `rsync` and Git.

If the file doesn't exist yet, just create it, for example with `nvim ~/.ssh/config`. On Windows it lives at `C:\Users\<you>\.ssh\config`. If you create it with Notepad, make sure it doesn't quietly save it as `config.txt`.

### Port forwarding (SSH tunnels)

Say a server runs Jupyter on port 8888, but only accepts connections from itself. A tunnel makes that port reachable from your own machine, through the encrypted SSH connection:

```shell
ssh -L 8888:localhost:8888 user@server.example.com
```

While this connection is open, opening `http://localhost:8888` on your computer reaches port 8888 on the server. [This visual guide to SSH tunnels](https://robotmoon.com/ssh-tunnels/) explains all the variations, with diagrams.

### Several GitHub accounts on one machine

Say you have a personal GitHub account and a work one. GitHub works out which account you are from the key you connect with, and a key can only be attached to one account. So you need one key per account, plus a way to tell SSH which key to use when. The same approach works for any number of accounts, and for GitLab too.

**1. Create one key per account**, giving each its own file name with `-f`:

```shell
ssh-keygen -t ed25519 -C "personal@example.com" -f $HOME/.ssh/github-personal
ssh-keygen -t ed25519 -C "work@example.com" -f $HOME/.ssh/github-work
```

(`$HOME` works in both PowerShell and Linux shells.)

**2. Add each public key to its own account**: `github-personal.pub` on your personal account, `github-work.pub` on the work one, as described in [Add the public key to GitHub](#add-the-public-key-to-github).

**3. Add both keys to the agent:**

```shell
ssh-add $HOME/.ssh/github-personal
ssh-add $HOME/.ssh/github-work
```

**4. Give each account its own host name** in `~/.ssh/config`:

```text
# Personal account
Host github.com-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/github-personal
    IdentitiesOnly yes

# Work account
Host github.com-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/github-work
    IdentitiesOnly yes
```

`Host` is the nickname you'll type, and `HostName` is the real server. So `github.com-work` means "connect to github.com, as the user `git`, with the work key". `IdentitiesOnly yes` matters: without it, SSH also offers every other key in the agent, and GitHub logs you in as whichever account matches first, which might be the wrong one.

Test each one; GitHub should greet you with the right user name:

```shell
ssh -T git@github.com-personal
ssh -T git@github.com-work
```

**5. Use the nickname in repository addresses**, in place of `github.com`:

```shell
git clone git@github.com-work:work-username/project.git

# or, for a repository you already have:
git remote set-url origin git@github.com-work:work-username/project.git
```

**6. Commit as the right person.** SSH decides which account you *push* as, but the name and email recorded in each commit come from Git's settings. In every repository that belongs to the other account, set them without `--global`, so they apply to that repository only:

```shell
git config user.name "John Doe"
git config user.email "work@example.com"
```

If you keep all your work repositories in one folder, Git can do this for you. Add this to `~/.gitconfig`:

```ini
[includeIf "gitdir:~/work/"]
    path = ~/.gitconfig-work
```

and put the work identity in `~/.gitconfig-work`:

```ini
[user]
    email = work@example.com
```

Every repository inside `~/work/` now uses the work email automatically. On Windows, use `gitdir/i:` instead of `gitdir:`, so the folder name matches regardless of upper and lower case.

## GPG

GPG has two everyday uses: signing your Git commits, and encrypting files.

Signing matters because Git lets anyone write any name and email into a commit. A signed commit proves it was made by whoever holds your key, and GitHub shows a green **Verified** badge next to it.

On Linux, GPG is almost certainly installed already (on Arch, `pacman` itself depends on it). On Windows, Git for Windows includes a copy inside Git Bash, and [Gpg4win](https://www.gpg4win.org/) gives you a standalone version.

This page covers setting GPG up and signing commits. For the small everyday things, like locking a file with a password, sending something private to a friend, checking a download or keeping your passwords, see [GPG in everyday use](GPG_everyday.md).

### Create a key

```shell
gpg --full-generate-key
```

GPG asks a few questions:

- **Kind of key:** accept the default.
- **Expiration:** one or two years is a good choice. An expiry date is a safety net in case you ever lose the key, and you can extend it whenever you like, even after it has expired.
- **Name and email:** use the same email as in your Git configuration, and make sure it's a verified email on your GitHub account. Otherwise GitHub can't match your signatures to you.
- **Passphrase:** protects the private key, just like with SSH.

The keys are stored in `~/.gnupg`.

### Find your key ID

```shell
gpg --list-secret-keys --keyid-format=long
```

```text
sec   ed25519/3AA5C34371567BD2 2026-12-07 [SC] [expires: 2028-12-06]
      1C7E2E9F8B6A4D3C5E0F12343AA5C34371567BD2
uid                 [ultimate] John Doe <john@doe.net>
ssb   cv25519/42B317FD4BA89E7A 2026-12-07 [E]
```

Your key ID is the part after the slash on the `sec` line: `3AA5C34371567BD2` in this example.

### Sign your commits

Export your **public** key:

```shell
gpg --armor --export 3AA5C34371567BD2
```

`--armor` prints the key as text instead of binary. Copy everything from `-----BEGIN PGP PUBLIC KEY BLOCK-----` to `-----END PGP PUBLIC KEY BLOCK-----` (both lines included), and on GitHub go to **Settings → SSH and GPG keys → New GPG key** and paste it in.

Then tell Git which key to use, and to sign every commit automatically:

```shell
git config --global user.signingkey 3AA5C34371567BD2
git config --global commit.gpgsign true
```

To check that it worked, make a commit and look at its signature:

```shell
git log --show-signature -1
```

### If signing fails

When committing fails with *error: gpg failed to sign the data*, first test GPG on its own, without Git in the way:

```shell
echo test | gpg --clearsign
```

**On Linux**, the usual cause is that GPG can't find a terminal to ask you for the passphrase. Add this line to your `~/.bashrc` or `~/.zshrc`, then open a new terminal:

```shell
export GPG_TTY=$(tty)
```

**On Windows**, Git may be using a different GPG from the one that has your key (Git Bash's copy instead of Gpg4win's, or the other way round). Run `where.exe gpg` to find the one you used to create the key, and point Git at it with `git config --global gpg.program "<that path>"`.

### An alternative: sign commits with your SSH key

Since Git 2.34, you can sign commits with the SSH key you already have and skip GPG altogether:

```shell
git config --global gpg.format ssh
git config --global user.signingkey $HOME/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

Then add the same public key to GitHub a second time, this time choosing *Signing Key* as the key type.

### Encrypting files

Encrypting files, for yourself or for someone else, has its own page with plenty of examples: [GPG in everyday use](GPG_everyday.md).

### Back up your key

If you lose `~/.gnupg` (after reinstalling the system, say), your key is gone with it. Export the private key and keep the file somewhere safe and offline, like a password manager or a USB stick in a drawer. Never in a Git repository.

```shell
gpg --armor --output private-key.asc --export-secret-keys 3AA5C34371567BD2
```

(`--output` rather than `> private-key.asc`, because Windows PowerShell changes the encoding of redirected output, and GPG may then refuse to import the file.)

To restore it on a new machine:

```shell
gpg --import private-key.asc
```

## References

- [GitHub: Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
- [GitHub: Managing commit signature verification](https://docs.github.com/en/authentication/managing-commit-signature-verification)
- [GitLab: Use SSH keys to communicate with GitLab](https://docs.gitlab.com/ee/ssh/)
- [Multiple GitHub accounts on one machine (gist)](https://gist.github.com/rahularity/86da20fe3858e6b311de068201d279e3)
- [ssh-add: "Error connecting to agent: No such file or directory"](https://unix.stackexchange.com/questions/464574/ssh-add-returns-with-error-connecting-to-agent-no-such-file-or-directory/475853#475853)
- [SSH tunnels, explained visually](https://robotmoon.com/ssh-tunnels/)
