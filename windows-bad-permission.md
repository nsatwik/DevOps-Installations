```bash
icacls.exe .\dockerkey.pem /inheritance:r
icacls.exe .\dockerkey.pem /grant:r "${env:USERNAME}:R"
icacls.exe .\dockerkey.pem /remove "LAPTOP-QI0VU7MI\CodexSandboxUsers"
```
