```bash
icacls pemfile /inheritance:r
icacls pemfile /remove:g Everyone Users "Authenticated Users"
icacls pemfile /grant:r "%USERNAME%:(R)"
```
