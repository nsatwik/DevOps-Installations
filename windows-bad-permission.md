```bash
icacls.exe .\jenkins-ops.pem /inheritance:r
icacls.exe .\jenkins-ops.pem /grant:r "${env:USERNAME}:R"
icacls.exe .\jenkins-ops.pem /remove "LAPTOP-QI0VU7MI\CodexSandboxUsers"
ssh -i .\jenkins-ops.pem ubuntu@13.235.81.27
```
