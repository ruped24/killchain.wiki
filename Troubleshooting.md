## Veil 3.0

Veil Evasion is no longer supported, use Veil 3.0! 

**Error:**
```
[*] Check your path /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

[!] Can't find veil-evasion, Permission denied Aborting!
root@kali:~/killchain# 
```

**The Fix:**

Method One: Destructive

Change the [tool](https://github.com/ruped24/killchain/blob/master/killchain.py#L67) name in the `killchain.py` file to `veil`.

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

---
## Courses of Action Matrix


Phase | Detect | Deny | Disrupt | Degrade | Deceive | Destroy
----- | ------ | ---- | ------- | ------- | ------- | -------
**Reconnaissance** | Web Analytics | Firewall ACL
**Weaponization** | NIDS | NIPS
**Delivery** | Vigilant User | Proxy Filter | In-line AV | Queuing
**Exploitation** | HIDS | Patch | DEP
**Installation** | HIDS | "chroot" jail | AV
**Command & Control** | NIDS | Firewall ACL | NIPS | Tarpit | DNS Redirect
**Actions on Objectives** | Audit Log | | | Quality of Service | Honeypot

 _[Courtesy](https://www.lockheedmartin.com/content/dam/lockheed/data/corporate/documents/LM-White-Paper-Intel-Driven-Defense.pdf)_