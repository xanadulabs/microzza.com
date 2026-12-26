# microzza.com

Public site for [microzza.com](https://microzza.com). GitHub Pages serves this repo from `main`.

The shop software stays in the private Microzza repo. This site is the marketing page the domain points at.

## DNS

NameSilo hosts DNS for microzza.com on `NS1.DNSOWL.COM`, `NS2.DNSOWL.COM`, and `NS3.DNSOWL.COM`. In Manage DNS, leave the hostname blank for the bare domain. NameSilo turns `@` into a blank hostname.

| Type | Hostname | Value |
| --- | --- | --- |
| A | leave blank | `185.199.108.153` |
| A | leave blank | `185.199.109.153` |
| A | leave blank | `185.199.110.153` |
| A | leave blank | `185.199.111.153` |
| CNAME | `www` | `xanadulabs.github.io` |

Delete any parking or forwarding records on the blank hostname and on `www` first. The www target is `xanadulabs.github.io`, with no repo path.

## License

MIT. See LICENSE.
