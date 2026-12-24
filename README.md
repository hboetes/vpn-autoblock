# vpn-autoblock

Blocks addresses that spray usernames at the web login of OpenVPN Access
Server. It is the little brother of
[sshd_blacklist](https://github.com/hboetes/sshd_blacklist): follow the log,
put the offenders in an nftables set and let the kernel do the rest.

```
blocked 192.0.2.17 (NL): invalid usernames: 'grafana'
blocked 198.51.100.4 (DE): invalid usernames: 'backupsvc'
```

## Why

Access Server has a lockout policy, but that works per account. A spray tries
every username only once, from many addresses, with minutes between the
attempts. No account is ever locked, and a counter such as "3 failures in 10
minutes" never triggers either.

What does give them away is the usernames. If all your accounts look like
`f.last`, then `grafana` is not a colleague with a typo. So an address is
blocked after:

- `max_bad_names` different usernames that can't exist at your place, or
- `max_any_names` different usernames of any kind, for when they find out what
  your usernames look like.

A colleague who gets the password wrong ten times uses one username, and is
left alone.

## Requirements

- OpenVPN Access Server, with nftables, systemd and python3 (3.9 or later)
- zsh and curl
- `mmdblookup`, to show the country

Enterprise Linux and Fedora:
```
dnf install nftables python3 zsh curl libmaxminddb
```

Debian and Ubuntu:
```
apt install nftables python3 zsh curl mmdb-bin
```

It was written for Access Server 3.3.0 on Enterprise Linux 10. Other versions
and distributions are untested, reports are welcome.

### Check the log first

The script needs the `LOG_DB RECORD` lines in the log:
```
grep -c 'LOG_DB RECORD' /var/log/openvpnas.log
```

If that says 0, add `DEBUG_LOGDB=1` to `/usr/local/openvpn_as/etc/as.conf` and
restart `openvpnas`. Restarting disconnects your VPN users.

## Installation

Run everything as root, and make sure you have another way in than the VPN.

```
git clone https://github.com/hboetes/vpn-autoblock
cd vpn-autoblock
./install
```

It starts as a dry run: it logs who it would block, and blocks nobody.

Next, edit `/etc/vpn-autoblock.conf`. The settings that matter most:

| Setting | Meaning |
|---|---|
| `valid_user` | regular expression that your usernames match |
| `known_users` | real accounts that don't match it |
| `allow` | addresses that are never blocked, such as your office |
| `max_bad_names` | 3 by default; 1 is fine if your users log in with SAML and never type a username |
| `apply` | `yes` to really block |

Try the settings on the logs you already have. This only reports:
```
vpn-autoblock /var/log/openvpnas.log.1 /var/log/openvpnas.log
```

If there are no colleagues in that list, set `apply = yes` and restart:
```
systemctl restart vpn-autoblock
```

To upgrade, run `./install` again. It keeps your config.

## Daily use

What is it doing:
```
journalctl -fu vpn-autoblock
```

Who is blocked, and how many packets were dropped:
```
nft list table inet auto_blocks
```

Unblock someone. Add the address to `allow` first, or the old attempts in the
log will get it blocked again at the next restart:
```
systemctl restart vpn-autoblock
nft delete element inet auto_blocks auto4 '{ 192.0.2.17 }'
```

Remove it all, except for the config file:
```
./uninstall
```

## Good to know

- A block drops all traffic from that address, not only the VPN.
- A block lasts 30 days and every new attempt starts it again, so only those
  who give up get unblocked.
- Blocks survive a reboot. They are saved in `/var/lib/vpn-autoblock`.
- It has its own nftables table and doesn't touch the rules of Access Server.
- It doesn't need `nftables.service`. If you do have that enabled, see
  [below](#keep-nftablesservice-from-flushing-access-server).
- Only IPv4 is blocked.
- Access Server sometimes logs 127.0.0.1 instead of the real address. Those
  attempts are ignored, the next one usually has the real address.
- One username with many different passwords isn't noticed, because it looks
  like a colleague who forgot theirs. The lockout policy of Access Server
  covers that.
- With your office in `allow`, `max_any_names` can be a lot lower, such as 3.
  Someone at home only uses one username.
- The country is only shown, never used to decide anything. Attackers rent
  servers everywhere.

## Keep nftables.service from flushing Access Server

Access Server 3.3.0 keeps its own rules in nftables, including the ones that
let your users in. On Enterprise Linux 10, stopping, restarting or
reloading `nftables.service` flushes all tables, so those too. An update of
the nftables package restarts the service if it's running, which is a nasty
surprise if your updates run at night.

If you use `nftables.service` for rules of your own, this stops it from
flushing anything:
```
mkdir -p /etc/systemd/system/nftables.service.d
cat > /etc/systemd/system/nftables.service.d/no-flush.conf << 'EOF'
[Service]
ExecStop=
ExecReload=
ExecReload=/sbin/nft -f /etc/sysconfig/nftables.conf
EOF
systemctl daemon-reload
```

Your own files are then loaded on top of what is already there, so start each
of them with these lines, to replace the table instead of adding every rule
twice:
```
table inet my_table
delete table inet my_table
```

To see if it works, with another way in at hand. No output means that all
tables are still there:
```
nft list tables | sort > /tmp/before
systemctl restart nftables
nft list tables | sort | diff /tmp/before -
```

If a table did go missing, `systemctl restart openvpnas` should bring the rules
of Access Server back. That disconnects your VPN users.

## Credits

The country database is
[IP Geolocation by DB-IP](https://db-ip.com), licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) and packaged by
[ip-location-db](https://github.com/sapics/ip-location-db). `update-geoip`
downloads it weekly, it is not part of this repository.

## License

MIT, see [LICENSE](LICENSE).
