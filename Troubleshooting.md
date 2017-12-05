## Veil-Evasion 3.0

**Error:**
```
[*] Check your path /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

[!] Can't find veil-evasion, Permission denied Aborting!
root@kali:~/killchain# 
```

**Fix:**

In killchain.py change [line 67](https://github.com/ruped24/killchain/blob/master/killchain.py#L67) to 5: [`"Veil-Evasion.py"`](https://github.com/Veil-Framework/Veil-Evasion/blob/master/Veil-Evasion.py#L46),


Note: Bug fixing in progess