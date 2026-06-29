Setting up a VNC connection between a modern Windows 10 PC (Client) and an older Red Hat Enterprise Linux (RHEL) 5.4 machine (Server) requires a few specific steps, mainly because RHEL 5.4 uses an older version of `vnc-server` (Tornado/RealVNC derivative) and has legacy firewall configurations.
## Step 1: Configure the VNC Server on RHEL 5.4

First, we need to configure the default VNC server on your Red Hat machine and set up a user account for remote access.

1. **Log in to the RHEL 5.4 machine** as the user you want to desktop into (or switch to that user in the terminal).
2. **Set a VNC password** by running the following command:
    ```
    vncpasswd
    ```
    Enter and verify your desired password. This is the password you will use on your Windows 10 PC to connect.
3. **Edit the VNC configuration file.** Switch to the root user (`su -`) and open `/etc/sysconfig/vncservers` in a text editor (like `vi` or `nano`):
    ```
    vi /etc/sysconfig/vncservers
    ```
4. **Define the display number and user.** Un-comment and modify the lines at the bottom of the file to look like this (replace `username` with your actual RHEL username):    
    ```
    VNCSERVERS="1:username"
    VNCSERVICEARGS[1]="-geometry 1920x1080 -depth 24"
    ```
    > **Note:** `1` represents display port `:1`, which maps to network port `5901`.
5. **Start and enable the VNC Service:**
    ```
    chkconfig vncserver on
    service vncserver start
    ```
## Step 2: Allow VNC Through the RHEL 5.4 Firewall

RHEL 5.4 uses `iptables` by default. You need to open port `5901` (for display `:1`) so Windows can connect.

1. **Start VNC manually (No root access required at all).** If you cannot get root access and cannot edit the system-wide file, **you don't actually need to**. The `/etc/sysconfig/vncservers` file is only used to make VNC start automatically when the computer boots up.

As a normal user, you can manually start your own personal VNC server at any time by just running:
```
vncserver
```

The first time you run this, it will ask you to create a VNC password. It will then spit out a line telling you what desktop number it assigned you (usually `:1` or `:2`). You can then connect to it from Windows 10 using that specific number, completely bypassing the need for root permissions.    ```
1. **Find your RHEL IP Address:** Run `ifconfig` and note down the IP address of the Linux machine (e.g., `192.168.1.50`).
manually starting `vncserver` as a normal user is a great workaround. Because you started it as a regular user, it successfully bypassed the system configuration files, and your VNC server is now actively running on display **`:1`** (which maps to network port **`5901`**).

Here are the remaining steps to get your Windows 10 TightVNC viewer connected to it.

## Step 1: Fix the RHEL GUI (Preventing a Black Screen)

When you run `vncserver` for the first time as a normal user on RHEL 5.4, it creates a default startup script. By default, this script often loads a very primitive text-based window manager rather than the actual RHEL GNOME desktop, resulting in a blank or grey screen with a crosshair cursor.

Let's fix that configuration file so you get the full desktop interface.

1. In your RHEL terminal, open your personal VNC startup file using `vi`:
    
    Bash
    
    ```
    vi ~/.vnc/xstartup
    ```
    
2. Look for these two lines near the top of the file:
    
    Plaintext
    
    ```
    # unset SESSION_MANAGER
    # exec /etc/X11/xinit/xinitrc
    ```
    
3. Remove the `#` comment symbol from both lines so they look exactly like this:
    
    Plaintext
    
    ```
    unset SESSION_MANAGER
    exec /etc/X11/xinit/xinitrc
    ```
    
4. Save and exit the file (Press `Esc`, type `:wq`, and press `Enter`).
    
5. **Restart the VNC server** for changes to take effect:
    
    Bash
    
    ```
    vncserver -kill :1
    vncserver :1
    ```

## Step 2: Open the RHEL Firewall Port (Port 5901)

Even though your user-level server is running, the RHEL system firewall (`iptables`) will likely block outside incoming connections on port `5901`.

### Choice B: SSH Port Forwarding (No Admin/Root required!)

If you cannot get an admin to open the firewall, you can securely tunnel the VNC connection through SSH (Port 22), which is almost certainly already open on your RHEL machine.

1. Open **PowerShell** or **Command Prompt** on your Windows 10 PC.
    
2. Run this command to create a secure tunnel (replace `your_user` and `rhel_ip` with your actual Linux details):
    
    DOS
    
    ```
    ssh -L 5901:localhost:5901 your_user@rhel_ip
    ```
    
1. Keep this terminal window open. It will route any traffic sent to `localhost:5901` on your Windows PC directly over SSH to port `5901` on your Linux PC, completely bypassing the RHEL firewall obstacle.



## Step 3: Connect Using TightVNC on Windows 10

Now that the server is configured and the network path is open, it's time to connect.

1. Find the IP address of your Linux machine by running `ifconfig` in the RHEL terminal (look for `inet addr` under `eth0` or `wlan0`, e.g., `192.168.1.50`).
    
2. Open **TightVNC Viewer** on your Windows 10 PC.
    
3. In the **Remote Host** box, type the connection address:
    
    - **If the firewall port was opened (Choice A):** Enter your Linux IP address followed by your display number.
        
        > _Example:_ `192.168.1.50:1`
        
    - **If you used the SSH Tunnel (Choice B):** Enter localhost instead of the Linux IP.
        
        > _Example:_ `localhost:1` (or `127.0.0.1:1`)
        
4. Click **Connect**.
    
5. When prompted for the password, enter the **VNC password** you created when you first typed `vncserver` on the Linux machine (not your Linux login password).
    

Click **OK**, and your RHEL 5.4 graphic desktop environment will launch seamlessly in a window on your Windows 10 screen.