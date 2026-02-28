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
