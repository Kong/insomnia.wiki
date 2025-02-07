# Combining Multiple Root CAs into a single file

### Windows

```cmd
cmd /c copy rootCA1.crt+rootCA2.crt+rootCA3.crt certificateBundle.crt
```

### MacOS/\*nix

```sh
cat rootCA1.crt rootCA2.crt rootCA3.crt > certificateBundle.crt
```