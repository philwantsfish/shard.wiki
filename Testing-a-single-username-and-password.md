The username is passed to the program using *-u* and the password using *-p*. Specifying only these two parameters shard will load all modules.

```bash
➜ java -jar shard-1.5.jar -u username -p password
21:26:13.622 [+] Selected single-user single-password mode
21:26:13.624 [+] Running 12 modules
21:26:35.595 [+] username:password - Reddit, Instagram, GitHub, Kijiji
➜ 
```

The output displays the username and password used followed by all websites the credentials were valid. Note the username parameter can be an email.