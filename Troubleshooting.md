## Courses of Action Matrix:
---

[Phase](https://github.com/ruped24/killchain/wiki/What-is-Kill-Chain%3F) | Detect | Deny | Disrupt | Degrade | Deceive | Destroy
----- | ------ | ---- | ------- | ------- | ------- | -------
**Reconnaissance** | [Web Analytics](https://en.wikipedia.org/wiki/Web_analytics) | Firewall [ACL](https://en.wikipedia.org/wiki/Access_control_list)
**Weaponization** | [NIDS](https://en.wikipedia.org/wiki/Intrusion_detection_system#Network_intrusion_detection_systems) | [NIPS](https://en.wikipedia.org/wiki/Intrusion_detection_system#Intrusion_prevention)
**Delivery** | Vigilant User | Proxy [Filter](https://en.wikipedia.org/wiki/Proxy_server#Filtering_of_encrypted_data) | In-line AV | [Queuing](https://en.wikipedia.org/wiki/Priority_queue)
**Exploitation** | [HIDS](https://en.wikipedia.org/wiki/Host-based_intrusion_detection_system) | [Patch](https://en.wikipedia.org/wiki/Patch_(computing)) | [DEP](https://en.wikipedia.org/wiki/Executable_space_protection#Windows)
**Installation** | HIDS | "[chroot](https://en.wikipedia.org/wiki/Chroot)" jail | [AV](https://en.wikipedia.org/wiki/Antivirus_software)
**Command & Control** | NIDS | Firewall ACL | NIPS | [Tarpit](https://en.wikipedia.org/wiki/Tarpit_(networking)) | [DNS Redirect](https://en.wikipedia.org/wiki/Captive_portal#Redirect_by_DNS)
**Actions on Objectives** | [Audit Log](https://en.wikipedia.org/wiki/Information_technology_security_audit) | | | [Quality of Service](https://en.wikipedia.org/wiki/Quality_of_service) | [Honeypot](https://en.wikipedia.org/wiki/Honeypot_(computing))

***

## Troubleshooting:
<details><summary>Expand for troubleshooting</summary>
<br>

<details><summary>Expand for Anonymizer</summary>
<br>

[▹ Tor anonymizer troubleshooting](https://github.com/ruped24/toriptables2/wiki/Troubleshooting)

</details>

<details><summary>Expand for OpenVas</summary>
<br>

~**[[Fixed]](https://github.com/ruped24/killchain/commit/f231e9738bafcee93b2f0e88ca3f8fff49bd5229)**~ OpenVAS – sudo: openvas-setup: command not found. 

**The Fix**: Kali Linux 2020.2

OpenVAS is changing the name, the new command gvm will replace all openvas commands.

Since Kali Rolling updated repository, we now should use gvm instead of openvas commands.


`sudo apt install gvm -y`

`sudo gvm-setup`

**Other gvm commands:**

`sudo gvm-feed-update`

`sudo gvm-start`

</details>

<details><summary>Expand for Veil-Evasion</summary>
<br>

~~**[Fixed]:**~~
```
[*] Check your path /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

[!] Can't find veil-evasion, Permission denied Aborting!
root@kali:~/killchain# 
```

**The Fix:**

Method One: Destructive

Change the [tool](https://github.com/ruped24/killchain/commit/ffcabb1938ade0383f04b79d9af21bdced5fedd2) name from `veil-evasion` in the `killchain.py` file to `veil`.

```bash
sed -i 's/veil-evasion/veil/' killchain.py
```


Method Two: Nondestructive

Create the file   `/usr/local/bin/veil-evasion` and make it executable.

From the command-line copy/paste
```bash
echo '#!/bin/bash' > /usr/local/bin/veil-evasion
```

```bash
echo 'cd /usr/share/veil/ && ./Veil.py "$@"' >> /usr/local/bin/veil-evasion
```

Change mode: Copy/paste

```bash
cd /usr/local/bin && chmod +x veil-evasion
```

```diff
- Veil Evasion is no longer supported, use Veil 3.0!
```

</details>

</details>

***