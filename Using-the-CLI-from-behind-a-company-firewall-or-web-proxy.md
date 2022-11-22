If you install, update, or use the Coveo CLI on a computer that's behind a company firewall or web proxy, you may receive error messages. When those occur, you must configure your system to route traffic through the firewall/proxy.

# Minimal proxy/firewall requirements

To use the Coveo CLI with a proxy or firewall, it must not block the following domain:
- https://platform.cloud.coveo.com/

# System settings

The Coveo CLI uses the following environment variables as config for proxy and firewall:
- `HTTPS_PROXY`: must be set to the domain or IP address of your proxy server
- `NODE_EXTRA_CA_CERTS`: if your proxy requires an extra certificate authority. Should be an absolute path pointing on your certificate file <sup>1</sup>

***

1: See https://nodejs.org/api/cli.html#cli_node_extra_ca_certs_file