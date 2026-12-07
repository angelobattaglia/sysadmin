# GPG in everyday use

The [SSH and GPG](SSH_GPG.md#gpg) page covers setting GPG up and signing Git commits. This page collects the small, everyday things GPG is handy for: locking a file with a password, sending something private to a friend, checking that a download hasn't been tampered with, keeping your passwords.

The first two recipes need nothing but GPG itself. The others use your own key pair, so create one first if you haven't yet (see the [GPG section](SSH_GPG.md#gpg) of the other page).

## Quick reference

| I want to... | Command |
|--------------|---------|
| Lock a file with a password | `gpg -c file.txt` |
| Unlock it again | `gpg -o file.txt -d file.txt.gpg` |
| Encrypt a file only I can open | `gpg -e -r john@doe.net file.txt` |
| Encrypt a file for a friend | `gpg -e -r friend@example.com file.txt` |
| Prove a file came from me | `gpg --detach-sign --armor file.pdf` |
| Check a signature | `gpg --verify file.pdf.asc file.pdf` |
| Store my passwords | `pass` (see [below](#keep-your-passwords-with-pass)) |

The short options are just abbreviations: `-c` is `--symmetric`, `-e` is `--encrypt`, `-d` is `--decrypt`, `-r` is `--recipient`, `-o` is `--output` and `-a` is `--armor`.

> **Use `-o`, not `>`.** You'll often see `gpg -d file.gpg > file` in guides. That works on Linux, but Windows PowerShell changes the encoding of whatever you redirect with `>`, which corrupts binary files like PDFs and archives. `-o` writes the file directly and works everywhere.

## Lock a file with a password

This needs no keys at all. It's *symmetric* encryption: the same password locks and unlocks the file. It's ideal for a file you're keeping on a USB stick, or an archive you're sending to someone you can give the password to in person or over the phone.

```shell
gpg -c taxes-2026.pdf
```

GPG asks for a password twice and creates `taxes-2026.pdf.gpg`. The original file is left alone, so delete it if you only want to keep the encrypted copy.

To open it again:

```shell
gpg -o taxes-2026.pdf -d taxes-2026.pdf.gpg
```

> **Why didn't it ask for the password?** GPG's background helper, `gpg-agent`, remembers passwords and passphrases for ten minutes after you use them. That's convenient, but surprising the first time you see it. The file *is* encrypted; GPG just remembered the password. To make it forget right away, run `gpgconf --reload gpg-agent`.

## Encrypt a whole folder

GPG works on one file at a time, so pack the folder into a single archive first, then encrypt that:

```shell
tar -czf photos.tar.gz photos/
gpg -c photos.tar.gz
```

And to get it back:

```shell
gpg -o photos.tar.gz -d photos.tar.gz.gpg
tar -xzf photos.tar.gz
```

`tar` comes with Windows 10 and 11 as well, so this works there too. Remember to delete the unencrypted `photos.tar.gz` afterwards.

On Linux and macOS you can do it in one step, which also means the unencrypted archive never touches the disk:

```shell
tar -czf - photos/ | gpg -c -o photos.tar.gz.gpg
gpg -d photos.tar.gz.gpg | tar -xzf -
```

(Don't try the one-step version in Windows PowerShell: it mangles binary data passed through a pipe.)

## Encrypt files only you can open

Encrypting with your own key as the recipient means there's no separate password to remember for each file, only your key's passphrase. It's a good fit for backups you keep with a cloud storage provider: they only ever see scrambled data.

```shell
gpg -e -r john@doe.net backup.tar.gz
```

To decrypt, use `gpg -o backup.tar.gz -d backup.tar.gz.gpg` as before. GPG works out which key to use by itself.

> **No key, no files.** Without your private key and its passphrase, these files are gone for good, so make sure you've [backed up your key](SSH_GPG.md#back-up-your-key).

## Send something private to a friend

### Swap public keys

You need your friend's public key to encrypt something for them, and they need yours to reply. Export yours to a file and send it any way you like; it's public, so email or chat is fine:

```shell
gpg --armor --output john.asc --export john@doe.net
```

Import the one they sent you:

```shell
gpg --import friend.asc
```

Before trusting it, check that it really is theirs. Anyone could send you a key with your friend's name on it. Show its fingerprint and compare it with your friend over a different channel, like a phone call or in person:

```shell
gpg --fingerprint friend@example.com
```

Once you're sure, mark the key as checked by signing it locally (only on your machine; nothing is shared). This also stops GPG warning you that the key isn't certified every time you use it:

```shell
gpg --lsign-key friend@example.com
```

### Encrypt for them

```shell
gpg -e -r friend@example.com contract.pdf
```

Send them `contract.pdf.gpg` by any means you like: only their private key can open it. That includes you, though: once encrypted for your friend, you can't open it yourself. If you want to, add yourself as a second recipient: `gpg -e -r friend@example.com -r john@doe.net contract.pdf`.

To paste the result into an email or a chat instead of attaching a file, add `--armor` (`-a`). The output is then plain text, saved as `.asc` instead of `.gpg`:

```shell
gpg -e -a -r friend@example.com message.txt
```

### Quick messages without a file

You can also type the message straight into GPG:

```shell
gpg -e -a -r friend@example.com
```

Type the message, press Enter, then Ctrl+D to finish (Ctrl+Z and then Enter in a Windows terminal). GPG prints a block starting with `-----BEGIN PGP MESSAGE-----` that you can paste anywhere. To read a message like that, run `gpg -d`, paste the block, and press Ctrl+D the same way.

## Prove a file came from you

Signing doesn't hide anything: anyone can still read the file. What it does is let people check that it came from you and that nobody changed it along the way.

```shell
gpg --detach-sign --armor report.pdf
```

This creates `report.pdf.asc`, a small separate signature file. Send it along with the PDF. Anyone who has your public key can then check it:

```shell
gpg --verify report.pdf.asc report.pdf
```

*Good signature from "John Doe"* means the file is exactly what you signed. If even a single byte has changed, GPG says *BAD signature* instead.

For a text message, `gpg --clearsign message.txt` creates `message.txt.asc`: the text stays readable, with the signature wrapped around it.

## Check a download (like the Arch ISO)

Many projects sign their releases, so you can check that the file you downloaded is exactly what they published, and not a corrupted or tampered copy from a compromised mirror. Arch does this for its installation ISO: next to the ISO on the [download page](https://archlinux.org/download/) there's a `.sig` file. Download both into the same folder, then run:

```shell
gpg --keyserver-options auto-key-retrieve --verify archlinux-x86_64.iso.sig
```

`auto-key-retrieve` lets GPG download the signer's public key by itself. What you're looking for is:

```text
gpg: Good signature from "..."
```

You'll most likely also see this:

```text
gpg: WARNING: This key is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
```

That's normal. It only means you haven't personally checked that key yet. To do that, compare the *Primary key fingerprint* GPG prints with the PGP fingerprint listed on Arch's download page. If they match, the ISO is genuine, and you can go ahead and write it to a USB stick (see [Bootable USB](SysAdmin/bootable_usb.md) and the [Arch install notes](SysAdmin/Arch.md)).

If you're already on Arch, `pacman-key -v archlinux-x86_64.iso.sig` does the same check using the keys pacman already trusts.

> **Why not just a checksum?** A SHA256 checksum catches a download that got corrupted, but if someone controls the mirror, they can replace the checksum along with the file. A signature can't be forged without the project's private key.

## Keep your passwords with pass

[`pass`](https://www.passwordstore.org/) is a password manager built entirely on GPG. Each password is a small file encrypted with your key, stored in `~/.password-store`. There's no account and no cloud service, just files and your key. On Arch, install it with `sudo pacman -S pass`.

```shell
pass init john@doe.net          # set up the store, encrypted to your key
pass insert email/gmail         # add a password (it asks you to type it)
pass generate shop/amazon 20    # create a random 20-character password and store it
pass                            # list everything, as a tree
pass email/gmail                # show a password
pass -c email/gmail             # copy it to the clipboard instead; cleared after 45 seconds
```

Because every entry is just a file, `pass git init` turns the store into a Git repository, and every change you make becomes a commit. Push it to a private repository to keep your passwords in sync across machines. The contents are encrypted, so the hosting site can't read them. The entry *names* aren't encrypted, though: `email/gmail` gives away that you have a Gmail account.

`pass` itself runs on Linux and macOS. On Windows, [gopass](https://www.gopass.pw/) works with the same password store.

## Keep secrets out of Git

Files with passwords or API keys in them, like a `.env` file, shouldn't be committed in plain text (see [Ignoring files](Git.md#ignoring-files) on the Git page). If you still want them versioned along with the project, commit an encrypted copy:

```shell
gpg -e -r john@doe.net .env       # creates .env.gpg
```

Add `.env` to `.gitignore` and commit `.env.gpg`. On a new machine, after cloning:

```shell
gpg -o .env -d .env.gpg
```

Whenever you change `.env`, encrypt it again (GPG asks before overwriting the old `.env.gpg`) and commit the new version.
