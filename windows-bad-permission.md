```bash
icacls.exe .\pemfile /inheritance:r
icacls.exe .\pemfile /grant:r "${env:USERNAME}:R"
icacls.exe .\pemfile /remove "LAPTOP-QI0VU7MI\CodexSandboxUsers"
```
