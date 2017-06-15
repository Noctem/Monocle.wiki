# RocketMap provides a Blacklist to lock out some Apps / Pages who are collecting your data from your page

**Note: do not use this if you have your page run over Cloudflare, some Cloudflare IPs are in this blacklist!**

the following command will create a blacklist set which is used by the firewall to lock them out
```bash
ipset create blacklist hash:net
curl https://blist.devkat.org/blacklist.json | jq '.[] | "\(.[0])-\(.[1])"' | tr -d '"' | xargs -n1 ipset add blacklist 2>/dev/null
iptables -A INPUT -p tcp -m multiport --dports 80,443,5000 -m set --match-set blacklist src -j DROP
```
as the list may be updated from time to time you may want to rerun the second command

you may want to make this persistant
CentOS / Fedora use firewall-cmd for this
```bash
firewall-cmd --permanent --direct --add-rule ipv4 filter INPUT_direct 23 -p tcp -m multiport --dports 80,443,5000 -m set --match-set blacklist src -j DROP
firewall-cmd --reload
```

*TODO:*
- make ipset persistant(?)
- make service to update blacklist
