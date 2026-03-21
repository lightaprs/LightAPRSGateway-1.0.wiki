# How to Change Passwords

LightAPRS Gateway has two separate passwords you should change after first setup:

1. **SSH Password** — used to log in to the Linux system via SSH or USB console
2. **Web Interface Password** — used to access the web-based configuration UI

## 1. Change the SSH Password

The default SSH credentials are:

| | |
|---|---|
| **Username** | `pico` |
| **Password** | `luckfox` |

### Steps

1. Connect to your gateway via SSH:

   ```bash
   ssh pico@lightaprs-gateway.local
   ```

2. When prompted, enter the current password: `luckfox`

3. Run the password change command:

   ```bash
   passwd
   ```

4. Enter the current password (`luckfox`), then type your new password twice:

   ```
   Changing password for pico.
   Current password:
   New password:
   Retype new password:
   passwd: password updated successfully
   ```

> **Note:** Choose a strong password. If you forget it, you will need to re-flash the firmware image to regain access.

## 2. Change the Web Interface Password

The default web UI credentials are:

| | |
|---|---|
| **Username** | `admin` |
| **Password** | `admin123` |

The web interface uses HTTP Basic Authentication via lighttpd. Passwords are stored in `/etc/lighttpd/.htpasswd`.

### Steps

1. Connect to your gateway via SSH:

   ```bash
   ssh pico@lightaprs-gateway.local
   ```

2. Generate a new password hash using `openssl` (replace `YOUR_NEW_PASSWORD` with your desired password):

   ```bash
   echo "admin:$(openssl passwd -apr1 YOUR_NEW_PASSWORD)" | sudo tee /etc/lighttpd/.htpasswd
   ```

3. Verify the file was updated:

   ```bash
   sudo cat /etc/lighttpd/.htpasswd
   ```

   You should see something like:
   ```
   admin:$apr1$xxxxxxxx$xxxxxxxxxxxxxxxxxxxx
   ```

4. Restart lighttpd to apply the change:

   ```bash
   sudo systemctl restart lighttpd
   ```

5. Open `http://lightaprs-gateway.local` in your browser. You will be prompted to enter the new credentials.

### Changing the Web Username

If you also want to change the username from `admin` to something else, simply replace `admin` in step 2:

```bash
echo "MYUSERNAME:$(openssl passwd -apr1 YOUR_NEW_PASSWORD)" | sudo tee /etc/lighttpd/.htpasswd
```

### Adding Multiple Web Users

To add an additional user without removing existing ones, use `>>` (append) instead of `>`:

```bash
echo "newuser:$(openssl passwd -apr1 NEW_USER_PASSWORD)" | sudo tee -a /etc/lighttpd/.htpasswd
```

Then restart lighttpd:

```bash
sudo systemctl restart lighttpd
```
