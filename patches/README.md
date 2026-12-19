# Patches

## ECS client identification

`ecs-client-id-upstream.patch` is the difference between the upstream AdGuard
Home master at commit `8dedd327` and the
[`elkrammer/AdGuardHome` `2514-dns-ecs-client-id` branch][branch], last commit
`18b97de8` ("dnsforward: do not pass a used ECS option on to upstreams").

[branch]: https://github.com/elkrammer/AdGuardHome/tree/2514-dns-ecs-client-id

It adds the `dns.edns_client_subnet.use_client_addr_from_ecs` setting, which
makes AdGuard Home identify the client by the address in the EDNS Client Subnet
option of requests coming from trusted proxies.  Such an option, as well as ECS
from untrusted senders while the setting is enabled, is removed from the request
before it is passed on to the upstreams.

**Do not apply this file to this tree**, since all of its backend changes are
already applied here.  The frontend hunks in it target the legacy `client/`
directory, which was replaced with `client_v2` upstream, so that part was ported
manually into:

- `client_v2/src/api/model/dNSConfig.ts`
- `client_v2/src/components/DnsSettings/ServerConfig/blocks/EdnsDialog.tsx`
- `client_v2/src/initialState.ts`
- `client_v2/src/stores/dnsConfig.ts`
- `client_v2/src/__locales/en.json`

The file is kept for traceability and to make future rebases easier: apply it to
a fresh checkout of the upstream commit above and merge the result.
