# My First Web Server — SSH & NGINX

Individual practical assignment for the **Operating System and Environment** course.  
**Student:** Ramina Zununova (Group SCA-25B, Ala-Too College)

---

## Project Overview
In this assignment, I configured an Ubuntu Server virtual machine in Oracle VirtualBox, connected to it via SSH, installed and verified the NGINX web server, and deployed a personal web page with an audio player.

---

## Repository Contents
- `index.html` — personal web page deployed to `/var/www/html/index.html`
- `bar-bar-bar.mp3` — audio track used in the page's built-in player
- `screenshot-1-ssh.png` — terminal output of `ssh localhost` and basic Linux commands (`whoami`, `hostname`, `pwd`)
- `screenshot-2-nginx.png` — NGINX version and active service status (`nginx -v`, `sudo systemctl status nginx`)
- `screenshot-3-website.png` — personal website running on NGINX and opened in a web browser
- `README.md` — project documentation and brief explanation of SSH and NGINX

---

## Step-by-Step Implementation

1. **SSH Connection & Linux Commands**
   - Connected to the local machine via `ssh localhost`.
   - Executed `whoami`, `hostname`, and `pwd` to verify the active user, host name, and current working directory, then closed the session with `exit`.

2. **NGINX Setup & Verification**
   - Installed NGINX (`sudo apt install nginx`), checked its version (`nginx -v`), and verified that the service is running (`sudo systemctl status nginx`).

3. **Website Creation & Deployment**
   - Built a personal card webpage (`index.html`) featuring a title, main heading, introduction, interests and skills, personal motto, custom styling, and an interactive audio player.
   - Transferred `index.html` and `bar-bar-bar.mp3` to the Ubuntu VM via `scp` and moved them into `/var/www/html/`.

4. **Testing**
   - Verified the HTTP response from the terminal using `curl http://localhost`.
   - Opened the webpage in a browser via the virtual machine's IP address (`http://192.168.0.105`) and tested the layout and audio playback.

---

## Brief Explanation of SSH and NGINX

- **What does SSH do?**  
  **SSH (Secure Shell)** is a network protocol used to securely connect to a remote or local Linux machine over an encrypted channel and execute commands in its terminal.

- **What does NGINX do?**  
  **NGINX** is a high-performance web server that listens for incoming HTTP requests from clients (such as a web browser or `curl`) and serves static website files like `index.html` and media assets from `/var/www/html/`.

---

## Screenshots

### 1. SSH Connection & Linux Commands
![SSH Connection](screenshot-1-ssh.png)

### 2. NGINX Service Running
![NGINX Status](screenshot-2-nginx.png)

### 3. Website in Browser
![Website Preview](screenshot-3-website.png)
visite site: https://ramina-lop.github.io/My-First-Web-Server-SSH-NGINX/
