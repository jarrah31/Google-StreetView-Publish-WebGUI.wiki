# Docker
## Prerequisites

This app runs as a **single Docker container**. There are two common ways to host it, and the only real difference between them is **how you reach the web page** — which in turn decides **which kind of Google OAuth client you use**:

- **Docker Desktop on your own machine (Windows or macOS).** You open the app in a browser on the *same* machine, at `http://127.0.0.1:5001`. This is the simplest setup and lets you use a **Desktop** OAuth client, which avoids the weekly re-login. See [Setting Up OAuth 2.0 Client IDs](#setting-up-oauth-20-client-ids).
- **A Docker host on your network (NAS, home server, or Linux box).** You want to open the app from *other* devices on your LAN, so you reach it by the host's address rather than `127.0.0.1`. That needs a **Web** OAuth client with a `nip.io` redirect — or an HTTPS reverse proxy if you also want access from outside your network.

> ⚠️ **Do not expose this app directly to the internet** unless it sits behind an additional layer of authentication. The app is a single-user tool with no built-in user accounts or login wall of its own, so a public HTTPS endpoint would let anyone who finds the URL reach your Street View account. If you need remote access, we recommend putting it behind a zero-trust access layer such as [NetBird](https://netbird.io/), which authenticates you before any request reaches the app.

The setup steps below are the **same for both**: you create one `docker-compose.yml` and one `.env`. Only three things change depending on which you pick — the `REDIRECT_URI`, the OAuth client type, and the URL you browse to — and those differences are called out inline.

> **Does Docker Desktop need a different tool?** No. Docker Desktop includes Docker Compose, so `docker compose …` works exactly the same on Windows and macOS as on a Linux server. For a single long-running service Compose is the right choice everywhere — you *could* use a raw `docker run` command, but Compose keeps your settings in a re-usable file you can version and edit, so the rest of this guide uses Compose throughout.

**You will need:**

- **Docker** — [Docker Desktop](https://www.docker.com/products/docker-desktop/) on Windows/macOS, or Docker Engine on a Linux host. Docker Compose is included with both.
- **Google API credentials** (Client ID, Client Secret, and API Key) — see [Setting up a Google Cloud Developer Project](https://github.com/jarrah31/Google-StreetView-Publish-WebGUI/wiki/Installation-Instructions/_edit#setting-up-a-google-cloud-developer-project) below.

## Setup Instructions

> **Which scenario are you setting up?** Both follow the same steps below.
> - **Docker Desktop, same-machine access** → use the `127.0.0.1` `REDIRECT_URI` (the default in the `.env` example) and a **Desktop** OAuth client (`OAUTH_CLIENT_TYPE=installed`).
> - **LAN Docker host, access from other devices** → use the `nip.io` `REDIRECT_URI` and a **Web** OAuth client (the default `OAUTH_CLIENT_TYPE=web`).
>
> The OAuth client is created in [Setting Up OAuth 2.0 Client IDs](#setting-up-oauth-20-client-ids); the redirect-URI forms are listed in step 2.

1. **Create a docker-compose file**

   Pick a folder to hold the app's configuration and create the file there as `docker-compose.yml`. A dedicated folder is tidiest, for example `~/docker/streetview/` on macOS/Linux or `C:\Users\you\docker\streetview\` on Windows. **Your `.env` file (step 2) must live in this same folder**, because Docker Compose only auto-loads a `.env` from the directory you run the command in.

   Either create a new `docker-compose.yml` file there, or add the following to your existing one.

    ```yaml
    services:
      streetview-app:
        container_name: streetview-app
        image: jarrah31/streetview-publish-webgui:latest 
        restart: unless-stopped
        ports:
          - "${PORT}:5001" # The left-hand port number must match what is specified in REDIRECT_URI
        volumes:
          - ~/docker/streetview:/app/userdata
        environment:
          - GOOGLE_CLIENT_ID=${GOOGLE_CLIENT_ID}
          - GOOGLE_CLIENT_SECRET=${GOOGLE_CLIENT_SECRET}
          - GOOGLE_MAPS_API_KEY=${GOOGLE_MAPS_API_KEY}
          - REDIRECT_URI=${REDIRECT_URI}
          - PUID=${PUID}
          - PGID=${PGID}
          # Optional — only needed for a Desktop client or an HTTPS reverse proxy
          # (see "Setting Up OAuth 2.0 Client IDs" below). The defaults shown apply
          # when the matching .env entries are absent, so these are safe to leave in.
          - OAUTH_CLIENT_TYPE=${OAUTH_CLIENT_TYPE:-web}
          - TRUST_PROXY=${TRUST_PROXY:-0}
    ```

   > **Volume path (Windows note):** the `~/docker/streetview` path on the left of the `volumes:` line is where the app stores its data (database, OAuth login, uploads). `~` expands to your home folder on macOS and Linux. On **Docker Desktop for Windows** `~` is not reliably expanded — use an absolute path instead, e.g. `C:/Users/you/docker/streetview:/app/userdata`, or a named volume.

   > **How the `.env` file and `docker-compose.yml` are linked:** the `environment:` section only passes through the variables it explicitly lists, taking each value from the `.env` file in the same folder via `${VARIABLE}`. **If you ever add a new variable to `.env` (for example `OAUTH_CLIENT_TYPE`), you must also add a matching `- NAME=${NAME}` line here**, otherwise the container will never receive it.

2. **Create Environment Variables File**

   > **Is a `.env` file required?** Not strictly. Docker Compose automatically reads a `.env` file in the same folder to fill in the `${VARIABLE}` placeholders used in step 1 — it just keeps your credentials tidy and separate from the compose file. **For a simple local Docker Desktop setup you can skip the `.env` entirely** and put the literal values straight into the `environment:` section of `docker-compose.yml` instead. If you do, remember to also replace the `${PORT}` placeholder in the `ports:` line with a literal number (e.g. `"5001:5001"`), since that came from `.env` too:
   >
   > ```yaml
   >     environment:
   >       - GOOGLE_CLIENT_ID=your_google_oauth_client_id_here
   >       - GOOGLE_CLIENT_SECRET=your_google_oauth_client_secret_here
   >       - GOOGLE_MAPS_API_KEY=your_google_maps_api_key_here
   >       - REDIRECT_URI=http://127.0.0.1:5001/oauth2callback
   >       - OAUTH_CLIENT_TYPE=installed   # Desktop client for same-machine access
   > ```
   >
   > With everything inline like this there is no `.env` file to create, so you can skip the rest of this step. (Note `PUID`/`PGID` are only needed on Linux hosts for file ownership — they can be omitted on Docker Desktop.)

   Otherwise, edit or create an `.env` file within the same folder as your docker-compose file and add your Google API credentials and the OAuth redirect URI (See section below: [Setting up a Google Cloud Developer Project](https://github.com/jarrah31/Google-StreetView-Publish-WebGUI/wiki/Installation-Instructions/_edit#setting-up-a-google-cloud-developer-project))

   ```bash
   # Google API Credentials
   GOOGLE_CLIENT_ID=your_google_oauth_client_id_here
   GOOGLE_CLIENT_SECRET=your_google_oauth_client_secret_here
   GOOGLE_MAPS_API_KEY=your_google_maps_api_key_here
   PUID=1000 # Adjust these to match your local user UID/GID numbers
   PGID=1000
   PORT=5001

   # OAuth Redirect URI — must EXACTLY match the value configured in your Google
   # Cloud Console, and the left-hand PORT above must match its port. Use the form
   # that matches your OAuth client type (see "Setting Up OAuth 2.0 Client IDs"):
   #   Desktop client (local only):      http://127.0.0.1:5001/oauth2callback
   #   Web client, LAN via nip.io:        http://192.168.1.30.nip.io:5001/oauth2callback
   #   Web client, HTTPS reverse proxy:   https://streetview.example.com/oauth2callback
   REDIRECT_URI=http://127.0.0.1:5001/oauth2callback

   # Optional — only set these if "Setting Up OAuth 2.0 Client IDs" tells you to.
   # If you add either one, also add a matching line to the docker-compose
   # environment: section above (see the note under step 1).
   #OAUTH_CLIENT_TYPE=installed   # use a Desktop OAuth client (default: web)
   #TRUST_PROXY=1                 # set when behind an HTTPS reverse proxy (default: 0)
   ```

   **Important**: The `REDIRECT_URI` must match the one configured in your Google Cloud Console. The localhost value above is for accessing the app on the same machine. If you need LAN access instead, use the `nip.io` form (with your Docker host's IP) — see [Redirect URIs](https://github.com/jarrah31/Google-StreetView-Publish-WebGUI/wiki/Installation-Instructions/_edit#redirect-uris) in the instructions below.

3. **Start the Container**

   > **Before you start:** make sure you have completed [Setting Up a Google Cloud Developer Project](#setting-up-a-google-cloud-developer-project) below — the app needs your API key and OAuth Client ID/secret (and a matching `REDIRECT_URI`) to authenticate. Starting the container without those configured will leave you unable to log in.

   Adjust the `docker-compose.yml` path specified below to match your own path.

   ```bash
   docker compose -f ~/docker/docker-compose.yml up -d --remove-orphans
   ```

   > **Docker Desktop users:** the first start has to be done with the command above — Docker Desktop has no button to "import and run" a `docker-compose.yml`, so it must be brought up from the command line once (you can use Docker Desktop's own built-in **Terminal** for this if you prefer not to open a separate one). After that first `up`, the stack appears in Docker Desktop's **Containers** tab grouped under its project name, where you can **Start / Stop / Restart / Delete** it with buttons — no CLI needed for everyday use. You only need the command line again when you change the compose file or `.env`, or when [updating the container](#updating-the-container).

4. **Check Container Status**

   ```bash
   docker compose ps
   ```

   Verify that the container is running and healthy.

5. **View Logs**

   Use this command to view the application logs if required.

   ```bash
   docker compose logs -f streetview-app
   ```

6. **Browse to the application**

   Open the app at the address that matches your `REDIRECT_URI`:

   - **Docker Desktop, same machine:** `http://127.0.0.1:5001`
   - **LAN Docker host (from any device on your network):** the `nip.io` URL, e.g. `http://192.168.1.30.nip.io:5001`

## Updating the container

1. Run these commands to update to the latest container image:

   ```
   docker pull jarrah31/streetview-publish-webgui:latest
   docker compose -f ~/docker/docker-compose.yml up -d --remove-orphans
   ```

2. You may need to run this command as well

   ```
   docker compose up -d --force-recreate streetview-app
   ```

# Setting Up a Google Cloud Developer Project

Ideally you should use the Google account associated with your Streetview images, but if you have two Google accounts, one for the project and one for Streetview images, then ensure you specify the Streetview account in step 4 within [Setting Up OAuth 2.0 Client IDs](https://github.com/jarrah31/Google-StreetView-Publish-WebGUI/wiki/Installation-Instructions/_edit#setting-up-oauth-20-client-ids)

1. Visit the [Google Cloud Console](https://console.cloud.google.com).

2. Click on "Create or select a project" below Welcome, then click on "New Project".

3. In the New Project window, enter a project name (like "StreetView") and optionally select a location for the project. Click "Create".

4. After the project is created, click "SELECT PROJECT".

## Enabling APIs and Setting Up API Key

1. In your project dashboard, hover over "APIs and Services" in the left-hand menu bar and click on "Enabled APIs and Services". If you can't see the menu bar, press the hamburger icon top-left (three horizontal lines) which is named the Navigation Menu.

![Capto_Capture 2024-08-02_05-39-55_PM](https://github.com/user-attachments/assets/9f4ce868-e758-440a-8c35-efdeecedcd2c)

2. Click the blue "+ ENABLE APIS AND SERVICES" link from the bar along the top.

![Capto_Capture 2024-08-02_05-43-34_PM](https://github.com/user-attachments/assets/f07ed8d8-316f-4cfa-8e70-538a98ee1f66)

3. Search for "Street View Publish API" and enable it.

4. Go back to the API library and enable "Places API" (not the "new" one though), and "Maps JavaScript API".

5. At this point you may need to go through a 2-step process to verify your account with a credit card and address details. It says that you won't be charged until you manually upgrade to a paid account. Once done, click "Start my free trial".

6. After filling in a short survey, you will be given your API key. Copy this somewhere safe (it will be used in .env file described later).

7. Untick the "Enable all Google Maps APIs for this project", and leave the "Create budget alerts" option enabled. Next click "Go to Google Maps Platform"


## Setting Up OAuth 2.0 Client IDs

Google offers two kinds of OAuth client, and which one you pick affects **how often you have to log in again**. While your Google project's publishing status is **"Testing"**, Google expires your login (refresh token) after **7 days** — so if you don't use the app for a week, you'll be sent back through the Google sign‑in. To get **long‑lived logins**, the project must be **published to production**, and that has different requirements for each client type:

| | **Desktop app client** | **Web application client** |
|---|---|---|
| Best for | Running on the same machine / local Docker, accessed via `http://127.0.0.1` | Access from other devices on your LAN (`nip.io`) or over the internet via an HTTPS reverse proxy |
| Redirect URI **in Google Console** | **No field — nothing to configure** (loopback `http://127.0.0.1` is allowed automatically) | Must be registered; **must be HTTPS** to publish to production |
| Can publish to "In production" (long‑lived logins)? | ✅ Yes, over plain `http://localhost` — no HTTPS needed | ✅ Only if its redirect URI is HTTPS (i.e. behind a reverse proxy) |
| LAN access via `nip.io` | ❌ Loopback (`127.0.0.1` / `localhost`) only | ✅ Supported |
| App setting | `OAUTH_CLIENT_TYPE=installed` | `OAUTH_CLIENT_TYPE=web` (default) |

**In short:** if you only use the app on the machine it runs on, a **Desktop client** is the simplest way to get logins that don't expire every week. If you need to reach it from other devices, use a **Web client** — and to avoid the 7‑day expiry you'll need to put it behind an HTTPS reverse proxy.

Whichever you choose, first configure the consent screen (Step 1), then create your client (Step 2).

### Step 1 — Configure the OAuth consent screen (required for both client types)

Before you can create an OAuth client you must set up the consent screen, which Google now calls the **Google Auth Platform**.

1. From the Navigation (hamburger) menu, go to **APIs & Services → OAuth consent screen**. If the project hasn't been configured yet, click **Get started**.
2. **App Information:** enter an **App name** (e.g. `StreetViewApp`) and select your **User support email**. Click **Next**.
3. **Audience:** select **External**. Click **Next**.
4. **Contact Information:** enter your email address. Click **Next**.
5. Tick to agree to the user data policy, then click **Create**.
6. **Test users:** in the left‑hand menu click **Audience**, scroll to **Test users**, and — if you publish 360 photos with a *different* Google account — add that account's email under **+ Add users**. (Skip this if you use a single account.)

> You don't need to add scopes under **Data Access** — the app requests the `streetviewpublish` scope automatically during sign‑in.

### Step 2 — Create your OAuth client

OAuth clients are created from the **Credentials** page.

1. From the Navigation menu, go to **APIs & Services → Credentials**.

![Capto_Capture 2024-08-02_05-49-05_PM](https://github.com/user-attachments/assets/17ec76eb-8d31-48c3-89f1-8c2957a6461f)

2. Click **+ CREATE CREDENTIALS** at the top and select **OAuth client ID**.

![Capto_Capture 2024-08-02_05-50-03_PM](https://github.com/user-attachments/assets/fee3a702-4075-4750-8fd3-2ffbef7ff2db)

Now follow **Option A** *or* **Option B** below for the **Application type** (or both — see "Running both at once").

#### Option A — Desktop client (local‑only, no weekly re‑login)

1. For **Application type**, select **Desktop app** and give it a name such as `StreetViewDesktop`.
2. Click **Create**. Note down the **Client ID** and **Client secret**. **Unlike a Web client, a Desktop client has no "Authorized redirect URIs" field — there is nothing to add in the console.** Google automatically permits loopback addresses (`http://127.0.0.1`). You only tell the *app* where its callback lives, via `REDIRECT_URI` in your `.env`.
3. In your `.env`, point the app at its local callback and set the client type to `installed` (`REDIRECT_URI` here is the address the app serves the callback on — it is **not** registered in the console for Desktop clients):

```env
GOOGLE_CLIENT_ID=your_desktop_client_id
GOOGLE_CLIENT_SECRET=your_desktop_client_secret
REDIRECT_URI=http://127.0.0.1:5000/oauth2callback
OAUTH_CLIENT_TYPE=installed
```

> **Note:** A Desktop client only works over `127.0.0.1` / `localhost`, so you must use the app from the same machine it runs on. For LAN access, use Option B.

#### Option B — Web client (LAN access via `nip.io`, or external HTTPS)

This is the right choice if you host the app on a Docker server and want to reach it from **other devices on your network**.

1. For **Application type**, select **Web application** and give it a name such as `StreetViewOAuth`.
2. Within **Authorized redirect URIs** click **+ ADD URI** and paste in your required URI (see details below).

> **Note:** The Redirect URI you enter here must match the `REDIRECT_URI` in your docker compose's `environment:` variables section.

3. Click **Create**. Note down the **Client ID** and **Client secret**.

**B1 — LAN access over `http` (using `nip.io`):** Register a `nip.io` redirect URI (e.g. `http://192.168.1.50.nip.io:5000/oauth2callback`) as above — see the **[Redirect URIs](#redirect-uris)** section below — so you can open the GUI from any machine on your network. Leave `OAUTH_CLIENT_TYPE` unset (it defaults to `web`) and `TRUST_PROXY` unset.

> **Trade‑off:** because a `nip.io` redirect is plain `http`, Google will **not** let you publish the project to production, so logins still expire after **7 days**. This is unavoidable without HTTPS — it's the price of `http` LAN access. If that's acceptable, you're done; just re‑authenticate when prompted.

**B2 — LAN/internet access over HTTPS (no 7‑day expiry):** If you run the app behind an HTTPS reverse proxy (e.g. `https://streetview.example.com/`), you get both remote access **and** long‑lived logins:

1. Register only the **HTTPS** redirect URI on the Web client (e.g. `https://streetview.example.com/oauth2callback`), then publish the project to production (Step 3) — it will be accepted because the redirect is HTTPS.
2. Configure the app's environment:

```env
environment:
  - GOOGLE_CLIENT_ID=your_web_client_id
  - GOOGLE_CLIENT_SECRET=your_web_client_secret
  - REDIRECT_URI=https://streetview.example.com/oauth2callback
  - OAUTH_CLIENT_TYPE=web
  - TRUST_PROXY=1
  - OAUTHLIB_INSECURE_TRANSPORT=0
```

3. Ensure your reverse proxy forwards the `X-Forwarded-Proto` and `X-Forwarded-Host` headers (Caddy and Cloudflare Tunnel do this by default; for nginx add the corresponding `proxy_set_header` lines). `TRUST_PROXY=1` tells the app to trust these headers so the OAuth callback is recognised as the external HTTPS address.

### Step 3 — Publish to production (stops the 7‑day login expiry)

Unless you only need the `http`/`nip.io` setup in B1, publish the project so logins stop expiring every 7 days:

1. From the Navigation menu, go to **APIs & Services → OAuth consent screen** (this opens the **Google Auth Platform** page).
2. In the left‑hand menu, click **Audience**.
3. Under **Publishing status** (which shows *Testing*), click **PUBLISH APP**, then confirm "Push to production".
4. Because you're using your own account, you can ignore the "Needs verification" / unverified status — at sign‑in just click **Advanced → Go to (app name)** to continue.

> Publishing applies to the whole project, so it covers every OAuth client you created above.

### Running both at once (advanced)

The two options aren't mutually exclusive. If you run the app in **two places** — for example a local Docker instance you reach at `http://127.0.0.1`, *and* a second instance exposed on an external HTTPS URL via a reverse proxy — you can create **both** a Desktop client and a Web client inside the **same Google Cloud project**:

- The local instance uses the **Desktop** client (`OAUTH_CLIENT_TYPE=installed`).
- The reverse‑proxied instance uses the **Web** client (`OAUTH_CLIENT_TYPE=web`, `TRUST_PROXY=1`).

Because publishing status applies to the whole project, publishing once (Step 3) gives **both** instances long‑lived logins. Each instance authenticates independently and keeps its own login (`creds.data`), so you log in once per instance.

### Environment variable reference

| Variable | Default | Purpose |
|---|---|---|
| `OAUTH_CLIENT_TYPE` | `web` | `web` for a Web application client, `installed` for a Desktop client |
| `TRUST_PROXY` | `0` | Set to `1` only when running behind a trusted HTTPS reverse proxy |

Both are optional — leaving them unset keeps the original behaviour (Web client, no proxy).

> **Docker users:** these go in your `.env` file, but a variable in `.env` is only passed to the container if it is also listed in the `docker-compose.yml` `environment:` section. The compose example in [Setup Instructions](#setup-instructions) already includes `OAUTH_CLIENT_TYPE` and `TRUST_PROXY` with safe defaults, so you only need to add the value(s) to your `.env`.

Now your Google Cloud Developer Project is set up with an API Key and OAuth 2.0 Client IDs, and you have a billing account for API usage.

## Redirect URIs
The problem with redirect URIs when hosting your own internal web server is that you can only specify either a fully qualified domain name or a localhost entry, such as 127.0.0.1. If you tried to use a normal private IP, you would see the following error:

<img width="475" alt="image" src="https://github.com/user-attachments/assets/6935130d-b631-4acd-8b79-27c1d44e069d">

A solution is to use something like https://nip.io by appending `.nip.io` to the end of your private IP, e.g.

<img width="476" alt="image" src="https://github.com/user-attachments/assets/49dc96f8-836f-4e77-b652-3b07be456bcd">

This allows you to access Streetview GUI Web page from any other machine on your network instead of the computer where it is installed.

**Make sure you also update `REDIRECT_URI` in your `.env` file with the same redirect_uris specified above.**

You will also need to browse to the same URL, e.g. `http://192.168.1.107.nip.io:5000` when accessing the application in your browser.



# Locally Hosted Instructions

**Docker is the preferred installation method**

These local install instructions have been retained for reference.

The comprehensive installation steps for the Google StreetView Publish WebGUI are required because this is a self-hosted setup. Due to the requirement to authenticate a Google user via OAuth you can only set up the web server locally and access it from the same machine via a localhost IP (127.0.0.1). It should be possible to host this on the internet with your own domain name, but that is outside the scope of this guide. 
It covers configuring your local environment with Python and Git, cloning the project repository, and setting up a virtual environment to manage dependencies. Additionally, you need to create a Google Cloud Developer Project to access the required APIs for publishing photospheres. This involves creating API keys and OAuth 2.0 credentials, ensuring secure and authenticated interactions with Google StreetView services. The detailed steps ensure your system is correctly configured to run the web app locally.

## Linux / MacOS
Docker is the preferred way to use this project, but if you would like to install locally without Docker, follow these instructions (same goes for Windows)
### Install Python and Git on Linux
These instructions assume you are using a Debian-based OS such as Ubuntu.
1. Update the package repository using: `sudo apt update`
2. Install git and python3: `sudo apt install git python3`
3. Verify python version: `python3 --version`

### Install Python and Git on MacOS
Before you start, you should have [Homebrew](https://brew.sh/) installed on your macOS. If it's not installed, open a terminal window and paste the following command:

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

1. Open a Terminal window from Applications > Utilities > Terminal.
2. Before you install anything with Homebrew, you should always update it to get the latest packages. You can do this with the command: `brew update`
3. After updating Homebrew, install Python with the command: `brew install python`
4. To check that Python was installed correctly, you can use the command: `python3 --version`
5. Install Git with the command: `brew install git`
Remember to periodically update Homebrew and the packages installed through it with the command: `brew update && brew upgrade`


### Git clone the project to your local machine

1. **Open your Terminal**
2. **Navigate to Your Project Directory**: Use the `cd` command to navigate to the directory where you want to create the virtual environment. The default location of your home folder will be fine.
3. **Clone the repository:** `git clone https://github.com/jarrah31/Google-StreetView-Publish-WebGUI.git`
4. **Navigate to the project directory:** `cd Google-StreetView-Publish-WebGUI`

To update the code with a new version, simply run "git pull" from within the Google-StreetView-Publish-WebGUI folder.

### Set Up Python Virtual Environment

1. **Open your terminal**
2. **Navigate to the project directory:** `cd ~/Google-StreetView-Publish-WebGUI`
3. **Check your Python version:** `python3 --version`
   This command should return Python 3.5 or higher. If not, you'll need to install a more recent version of Python.
4. **Create a virtual environment:** `python3 -m venv streetview`
5. **Activate Virtual Environment**: To start using the virtual environment, you need to activate it. In the command prompt, type `source streetview/bin/activate`. Your command prompt should now show `(streetview)` at the beginning of the line, indicating that the virtual environment is active.
6. **Install Required Python Libraries:** `pip install -r requirements.txt`

Remember to always activate the virtual environment whenever you're running this app. When you're done, you can leave the virtual environment with the `deactivate` command. 

## Windows

### Install Python

1. **Download Python Installer**: Go to the official Python website [here](https://www.python.org/downloads/windows/). Click on the link for the latest Python version.

2. **Run Installer**: Once the installer is downloaded, run it.

3. **Choose Install Options**: On the first page of the installer, check the box that says `Add Python.exe to PATH`, then click on `Install Now`.

4. **Wait for Installation to Complete**: The installer will display a progress bar. Once it's finished, click `Close`.

5. **Verify Installation**: Open a new command prompt (press `Win + R`, type `cmd`, then press `Enter`). In the command prompt, type `python --version`. If Python is installed correctly, this command should print the Python version number.

### Install Git

1. **Download Git Installer**: Go to the official Git website [here](https://git-scm.com/download/win) and select `Click here to download`.

2. **Run Installer**: Once the installer is downloaded, run it.

3. **Choose Install Options**: You can leave the defaults checked for most of the installation, except for `Choosing the default editor for git`. Instead, select your preferred editor from the drop-down list.

4. **Wait for Installation to Complete**: The installer will display a progress bar. Once it's finished, click `Finish`.

5. **Verify Installation**: From the Start menu, select `Git` -> `Git Cmd`. In the command prompt, type `git --version`. If Git is installed correctly, this command should print the Git version number.

### Git Clone the Project and Set Up a Python Virtual Environment (venv)

1. **Open Git Cmd**: From the Start menu, select `Git` -> `Git Cmd`.

2. **Navigate to Your Project Directory**: Use the `cd` command to navigate to the directory where you want to create the virtual environment. The default location of your home folder will be fine.

3. **Git Clone the Project**: Run this command: `git clone https://github.com/jarrah31/Google-StreetView-Publish-WebGUI.git`

4. **Navigate to the Git Repository folder**: `cd Google-StreetView-Publish-WebGUI`

5. **Create Virtual Environment**: Type `python -m venv streetview`. This creates a new virtual environment in a directory called `streetview`.

6. **Activate Virtual Environment**: To start using the virtual environment, you need to activate it. In the command prompt, type `.\streetview\Scripts\activate`. Your command prompt should now show `(streetview)` at the beginning of the line, indicating that the virtual environment is active.

7. **Install Packages**: You can now install Python packages that will only be available in this virtual environment. 
   `pip install -r requirements.txt`

8. **Deactivate Virtual Environment**: When you're done working in the virtual environment, you can deactivate it by typing `deactivate` in the command prompt. This returns you to your regular system Python environment.




## Create a .env file for Google Client Secret and ID

(for Windows, activate venv as described in the Windows instructions, and use notepad to edit the file) 
1. **Navigate to Your Project Directory**: `cd Google-StreetView-Publish-WebGUI`
2. **Rename ".env.example" to ".env" and start editing it:** (same place where app.py is located)
   
   macOS/Linux: `mv .env.example .env && nano .env`
  
   Windows: Use File Explorer to rename the file and open it in Notepad.
   
   **Caution on Windows**
   If you create a text file on Windows via File Explorer, it may actually be called `.env.txt` even if it displays `.env`. 
   To check, find the option to show filename extensions, and correct if necessary.
    
3. Include your Google keys generated earlier and API key in the following variables where applicable. PORT and REDIRECT_URI can be left with default values.
    ```
    GOOGLE_CLIENT_ID=
    GOOGLE_CLIENT_SECRET=
    GOOGLE_MAPS_API_KEY=
    ```
 
## Running the StreetView Web App
1. **Navigate to Your Project Directory**: `cd Google-StreetView-Publish-WebGUI`
2. **Start venv**:

   macOS: `source streetview/bin/activate`
   
   Windows: `.\streetview\Scripts\activate`
   
3. **Start the app**: `python app.py`
4. This should start the Flask web server and will look like this:
    ```
     * Serving Flask app 'app'
     * Debug mode: on
    WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
     * Running on http://127.0.0.1:5000
    Press CTRL+C to quit
     * Restarting with stat
     * Debugger is active!
     * Debugger PIN: 200-769-643
    ```
5. In your browser, navigate to: `http://127.0.0.1:5000`. You should see now see the icons!
 
6. Click "View Photos". You will be redirected to "Sign in with Google"

7. Select or sign into the account you use for publishing StreetView 360 photos

8. Click "Continue" if it says Google hasn't verified this app.

9. Click "Continue" to allow access to the StreetViewApp

10. You should now be authenticated!

## Updating to the latest version 
1. **Navigate to Your Project Directory**: `cd Google-StreetView-Publish-WebGUI`
2. **Fetch the latest changes from the remote repository**: `git fetch`
3. **Pull the latest changes from the remote repository**: `git pull`
4. **Start venv again**:
   
   macOS: `source streetview/bin/activate`
   
   Windows: `.\streetview\Scripts\activate`

   5. **Start the app**: `python app.py`
