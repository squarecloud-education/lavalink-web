<p align="center">
  <a href="https://squarecloud.app/en/templates/lavalink-web"><img alt="Lavalink on Square Cloud: The audio server of your Discord music bot" src="https://cdn.squarecloud.app/png/github/cover/lavalink.png" width="100%"></a>
</p>

# Host a Lavalink server on Square Cloud

Run your own [Lavalink](https://lavalink.dev/) v4 audio server, with YouTube support, and connect your Discord music bot to it over HTTPS. Install it from the dashboard with a generated password, or upload the ready-made zip from this repository. No coding needed for the server.

**[Install Lavalink](https://squarecloud.app/en/templates/lavalink-web)** · [Download project.zip](https://github.com/squarecloud-education/lavalink-web/releases/latest) · [Full guide](https://docs.squarecloud.app/en/tutorials/how-to-create-your-lavalink-server)

<table>
<tr>
<td width="33%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/tile/equalizer-dark.png"><img alt="Bars of an equalizer" src="https://cdn.squarecloud.app/png/github/tile/equalizer-light.png" width="100%"></picture><br><b>Audio for your bot</b><br>The server plays, your bot stays light.</td>
<td width="33%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/tile/youtube-dark.png"><img alt="The YouTube mark" src="https://cdn.squarecloud.app/png/github/tile/youtube-light.png" width="100%"></picture><br><b>YouTube support</b><br>The youtube-source plugin comes installed.</td>
<td width="33%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/tile/lock-dark.png"><img alt="A padlock" src="https://cdn.squarecloud.app/png/github/tile/lock-light.png" width="100%"></picture><br><b>HTTPS and password</b><br>The dashboard generates the password for you.</td>
</tr>
</table>

| What you need | |
| --- | --- |
| Memory | 1 GB of RAM |
| Plan | [Hobby](https://squarecloud.app/en/pricing) or higher |
| Versions | Lavalink `4.2.2` with the youtube-source plugin `1.18.2` |
| Your bot | A Lavalink v4 client library [with DAVE support](https://lavalink.dev/clients) |

## Install from the dashboard

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/dashboard-dark.png"><img alt="Pick the template, fill in the form and open your application" src="https://cdn.squarecloud.app/png/github/band/dashboard-light.png" width="100%"></picture></p>

1. Sign up on the [Square Cloud signup page](https://squarecloud.app/en/signup) and choose a [plan](https://squarecloud.app/en/pricing).
2. Open the [Lavalink template](https://squarecloud.app/en/templates/lavalink-web), choose the name and the subdomain, and install it.
3. The dashboard generates `LAVALINK_SERVER_PASSWORD` and shows it once, at the end of the installation: save it. Then [connect your bot](#connect-your-bot).

## Upload the project yourself

### 1. Create your account and choose a plan

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/account-dark.png"><img alt="Your account, the plan and the payment" src="https://cdn.squarecloud.app/png/github/band/account-light.png" width="100%"></picture></p>

Sign up on the [Square Cloud signup page](https://squarecloud.app/en/signup) with your email. Hosting on Square Cloud requires an active plan, and the upload asks for one. Lavalink needs **1 GB of RAM**: the **Hobby plan** runs it. If your bot plays music on many servers at once, the **Standard plan** gives it more RAM and CPU. The [pricing page](https://squarecloud.app/en/pricing) compares every plan.

### 2. Download the project

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/download-dark.png"><img alt="From the repository to a ready-made zip" src="https://cdn.squarecloud.app/png/github/band/download-light.png" width="100%"></picture></p>

Download **`project.zip`** from the [latest release](https://github.com/squarecloud-education/lavalink-web/releases/latest). You don't need to extract it.

### 3. Upload it to Square Cloud

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/upload-dark.png"><img alt="The zip goes up and the application is online" src="https://cdn.squarecloud.app/png/github/band/upload-light.png" width="100%"></picture></p>

1. Open the [new application page](https://squarecloud.app/en/dashboard/new) and drop the `project.zip` there.
2. Check that **Publish with a subdomain** is on and choose a subdomain, for example `my-lavalink`: your server will be at `my-lavalink.squareweb.app`.
3. Under **Environment variables**, add `LAVALINK_SERVER_PASSWORD` with your own random password, 32 characters or more (for example, the output of `openssl rand -hex 32`). Your bot uses this password to connect, and anyone who has it can use your server.
4. Click **Deploy**.

On the first start, Lavalink downloads the [youtube-source](https://github.com/lavalink-devs/youtube-source) plugin, so give it a minute before you connect.

> [!IMPORTANT]
> The project ships with no password on purpose. Without `LAVALINK_SERVER_PASSWORD`, Lavalink starts with a random password nobody knows and refuses every connection (the log shows `Authorization failed` or `Authentication failed` lines). Set the variable and restart the application.

## Connect your bot

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/music-dark.png"><img alt="Your bot, the password and the audio server" src="https://cdn.squarecloud.app/png/github/band/music-light.png" width="100%"></picture></p>

Square Cloud serves your Lavalink over HTTPS, so connect on port **`443`** with **`secure: true`**. The field names change between client libraries:

```javascript
const node = {
  host: "my-lavalink.squareweb.app", // <subdomain>.squareweb.app
  port: 443,
  password: process.env.LAVALINK_PASSWORD, // the LAVALINK_SERVER_PASSWORD you set
  secure: true,
};
```

To check the server from a terminal, ask for its version:

```bash
curl https://my-lavalink.squareweb.app/version -H "Authorization: YOUR_LAVALINK_PASSWORD"
```

> [!WARNING]
> Discord requires [DAVE](https://daveprotocol.com/) (end-to-end encrypted voice) since March 2026. Use a Lavalink v4 client library [with DAVE support](https://lavalink.dev/clients), or your bot won't be able to join voice channels.

If the bot doesn't connect, the [full guide](https://docs.squarecloud.app/en/tutorials/how-to-create-your-lavalink-server#common-errors) lists the common errors. The bot itself can run on Square Cloud too: see the [Discord bot guide](https://docs.squarecloud.app/en/tutorials/bots/discord).

## What's inside

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.squarecloud.app/png/github/band/inside-dark.png"><img alt="The project's files, its settings and its start command" src="https://cdn.squarecloud.app/png/github/band/inside-light.png" width="100%"></picture></p>

- **Lavalink 4.2.2** (`Lavalink.jar`) with the **youtube-source 1.18.2** plugin, configured in `application.yml`. The jar in the release is the official one: its SHA-256 is `8cb801e591072c3689fafd71ccf571a95a4ead3cc35dfc045e157d763d89119a`, the same as the [Lavalink 4.2.2 release](https://github.com/lavalink-devs/Lavalink/releases/tag/4.2.2).
- `squarecloud.app`: the [Square Cloud configuration file](https://docs.squarecloud.app/en/getting-started/config-file).

### Build the project from this repository

`Lavalink.jar` is not stored in this repository: it ships inside the release `project.zip`. To build the project yourself, download `Lavalink.jar` from the [Lavalink 4.2.2 release](https://github.com/lavalink-devs/Lavalink/releases/tag/4.2.2) and put it next to `application.yml`.

## Help and contributing

- Questions about hosting: [Square Cloud support](https://squarecloud.app/en/support) or the [Discord community](https://discord.gg/squarecloudofc).
- A problem in this project: open an issue or a pull request in this repository.
- A security problem: report it in private, as the [vulnerability disclosure policy](https://squarecloud.app/en/legal/disclosure) explains.

More projects ready to host: [Square Cloud Education](https://github.com/squarecloud-education).

## Credits

Lavalink is made by [the Lavalink contributors](https://github.com/lavalink-devs/Lavalink) under the MIT license. The Square Cloud version is maintained by [@JoaoOtavioS](https://github.com/JoaoOtavioS).

<p align="center">
  <a href="https://squarecloud.app/en/signup"><img alt="Square Cloud: all-in-one cloud hosting. Applications, databases, storage, network and AI in one place" src="https://cdn.squarecloud.app/png/github/cover/footer-en.png" width="100%"></a>
</p>
