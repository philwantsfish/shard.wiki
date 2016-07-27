Grab a [password list](https://github.com/danielmiessler/SecLists/tree/master/Passwords) or create a file containing the passwords to test. Shard expects the file to contain one password per line, for example given a file at */tmp/passwords.txt*

```bash
➜  ~ cat /tmp/passwords.txt
123456
password
love
➜  ~
```

We can see a file containing 3 passwords. Pass the username you own to the program using *-u* and a path to the passwords file using *-f* like so:

```bash
➜  ~ java -jar shard-1.5.jar -u user@example.com -f /tmp/passwords.txt
21:40:09.965 [+] Running in single-user multi-password mode
21:40:10.016 [+] Parsed 3 passwords
21:40:10.016 [+] Running 12 modules
21:40:20.894 [+] user@example.com:123456 - No results
21:40:28.413 [+] user@example.com:password - No results
21:40:35.734 [+] user@example.com:love - No results
➜  ~
```

Shard by default loads all modules and tries each username-password combination for each module. Shard did not find any valid passwords for this user.