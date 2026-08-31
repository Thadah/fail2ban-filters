<h2 align="center">⚠️ THIS IS A MIRROR ⚠️</h2>

> [!WARNING]  
> Hi there! This is a **read-only mirror**, automatically synced from our Forgejo instance.  
>   
> - 🛠️ All development happens on the primary Forgejo repository  
> - 💬 You’re welcome to open Issues, Discussions, or even PRs here if it’s convenient — just know they may not be acted on directly, since the sync is one-way  
>   
> For the best chance of your contributions being merged, or for quicker responses, please head over to the main Forgejo repo.  
>   
> - Original repo: https://git.prisma.moe/Thadah/fail2ban-filters
>   
> — *Self-hosting 4 the win!*

---

# fail2ban-filters

Custom [fail2ban](https://github.com/fail2ban/fail2ban) filter configurations.

## Filters

### npm-proxy.conf

Filter for an npm reverse proxy. Matches requests that return error status codes (401, 403, 404, 405, 307) while ignoring 404s on static assets (images, scripts, stylesheets, fonts).

### pelican-sftp.conf

Filter for [Pelican Panel](https://pelican.dev/) SFTP. Matches failed credential validations and failed inbound SFTP connections.

## Usage

Copy the desired `.conf` files into your fail2ban filter directory (typically `/etc/fail2ban/filter.d/`) and reference them in your jail configuration.

## License

Distributed under the copyfarleft Cooperative Software License. See `LICENSE` for more information.

---

> [!WARNING]
> **🔗 This repository is automatically mirrored from a private Forgejo instance.**