# SSH Key-Based Authentication 

## 1. Overview

**SSH (Secure Shell)** is a widely used protocol for securely accessing
and managing remote systems. 

Traditional SSH authentication requires entering a username and
password. For system administrators managing multiple servers,
repeatedly entering credentials can become inefficient.

**Solution:** SSH key-based authentication provides a more efficient and
secure way to authenticate with remote servers.

## 2. SSH Key-Based Authentication

SSH uses a pair of cryptographic keys:

  Key           Purpose
  ------------- ------------------------------------------------------
  Private key   Stays on the client machine and must be kept secure.
  Public key    Copied to the remote server for authentication.

### How it works

1.  Generate a public and private key pair on your local machine.
2.  Copy the public key to the remote server.
3.  When connecting, the server verifies that you possess the matching
    private key.
4.  If verification succeeds, access is granted.

> **Important:** Never share your private key. Only the public key
> should be copied to remote servers.

## 3. Generating SSH Key Pairs

Use `ssh-keygen` to generate a key pair.

### A. Without a passphrase

``` bash
ssh-keygen
```

Press Enter when prompted for the passphrase to leave it empty.

Default key locations:

  File                  Description
  --------------------- -------------
  `~/.ssh/id_rsa`       Private key
  `~/.ssh/id_rsa.pub`   Public key

-   **Advantage:** Convenient authentication without entering a
    passphrase.
-   **Disadvantage:** Anyone who obtains your private key may be able to
    authenticate using it.

### B. With a passphrase

``` bash
ssh-keygen -f ~/.ssh/key-with-password
```

Enter a passphrase when prompted.

Generated files:

-   `~/.ssh/key-with-password` --- Private key.

-   `~/.ssh/key-with-password.pub` --- Public key.

-   **Advantage:** Adds protection if someone obtains your private key.
    The passphrase is required to unlock it.

-   **Recommendation:** Use a passphrase-protected private key. An SSH
    agent can cache the unlocked key to avoid repeatedly entering the
    passphrase.

## 4. SSH Key File Permissions

SSH keys are stored inside the `~/.ssh/` directory.

  File          Recommended permission
  ------------- ------------------------
  Private key   `600`
  Public key    `644`

Example:

``` bash
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub
```

-   `600`: Only the file owner can read and write.
-   `644`: Owner can read and write; other users can read.

## 5. Sharing Public Keys

After generating the keys, copy the public key to the remote server.

``` bash
ssh-copy-id -i ~/.ssh/id_rsa.pub user@destination
```

For a custom public key:

``` bash
ssh-copy-id -i ~/.ssh/key-with-password.pub user@destination
```

This installs the public key in the remote user's
`~/.ssh/authorized_keys` file.

> **Note:** Initial setup generally requires the remote account's
> password.

## 6. Connecting Using SSH Keys

Once the public key is installed, connect using SSH:

``` bash
ssh -i ~/.ssh/key-with-password user@destination
```

-   `-i`: Specifies the identity (private key) file.
-   `user`: Remote username.
-   `destination`: Remote server hostname or IP address.

If using the default private key (`~/.ssh/id_rsa`), SSH normally checks
it automatically, so specifying `-i` is generally unnecessary.

## 7. Important Warning: Overwriting SSH Keys

When generating another key pair, specify a unique filename.

Otherwise, SSH may prompt you to overwrite existing keys.

**Why does this matter?**

If you overwrite your existing private and public keys, servers
configured with your previous public key will no longer recognize the
newly generated private key.

You would need to install the new public key on those servers.

## 8. Advantages of SSH Key-Based Authentication

-   **Improved security:** Avoids relying on reusable account passwords
    for every SSH connection.
-   **Convenience:** Reduces repeated password entry.
-   **Automation:** Useful for scripts, deployment pipelines, and server
    health checks.
-   **Scalability:** Makes managing access across multiple servers
    easier.
-   **Passphrase protection:** Adds another layer of protection to
    private keys.

## 9. Quick Revision: Important Commands

  Command                      Purpose
  ---------------------------- ---------------------------------------
  `ssh-keygen`                 Generate an SSH key pair
  `ssh-keygen -f keyname`      Generate keys with a custom filename
  `ssh-copy-id user@host`      Copy a public key to a remote server
  `ssh -i keyfile user@host`   Connect using a specified private key
  `chmod 600 keyfile`          Set private key permissions
  `chmod 644 keyfile.pub`      Set public key permissions

## 10. Practical Sysadmin Scenario

Imagine you manage 20 Linux servers and frequently connect to them for
monitoring and maintenance.

With password-based authentication, repeatedly entering account
passwords becomes inconvenient.

With SSH key-based authentication:

1.  Generate one SSH key pair.
2.  Install the public key on each server where access is required.
3.  Use the matching private key to authenticate.
4.  Secure the private key with a passphrase.

This makes routine server administration more efficient.

## Key Takeaway

SSH key-based authentication uses cryptographic identity verification
instead of requiring repeated account-password entry. Protect your
private key, use a passphrase, and distribute only your public key.

Link: https://www.redhat.com/en/blog/configure-ssh-keygen
