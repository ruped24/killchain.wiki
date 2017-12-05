## Veil-Evasion 3.0

**Error:**
```
[*] Check your path /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

[!] Can't find veil-evasion, Permission denied Aborting!
root@kali:~/killchain# 
```

**Fix:**

```
bash
#!/bin/bash

cd /usr/share/veil/ && ./Veil.py "$@"
```

Note: Bug fixing in progess