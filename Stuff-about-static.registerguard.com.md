Log in using your `OR_default.pem` file:
```bash
$ ssh -i ~/.ssh/OR_default.pem [see RG IT wiki for which user]@static.registerguard.com
```
A handy command to see what's running:
```bash
$ service --status-all
```
You may need to do a:
```bash
$ service nginx start
```