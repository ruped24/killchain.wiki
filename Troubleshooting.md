## Veil-Evasion 3.0

**Error:**
```
[*] Check your path /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

[!] Can't find veil-evasion, Permission denied Aborting!
root@kali:~/killchain# 
```

**Fix:**

Create the file   `/usr/local/bin/veil-evasion` and make it executable.

Method One:

From the command line
```bash
echo '#!/bin/bash' > /usr/local/bin/veil-evasion

echo 'cd /usr/share/veil/ && ./Veil.py "$@"' >> /usr/local/bin/veil-evasion
```

Method Two:

With a text editor, create the file `veil-evasion` in `/usr/local/bin`

```bash
#!/bin/bash

cd /usr/share/veil/ && ./Veil.py "$@"
```

**Don't Forget:**

Copy/paste

```bash
cd /usr/local/bin && chmod +x veil-evasion
```