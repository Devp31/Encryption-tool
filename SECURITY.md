# 🔒 Security Notes

## ⚠️ Limitations
- Base64 is encoding, **not encryption**.  
- Weak hardcoded password (`qazwsx`).  
- GUI does not provide secure password input handling.  

## ✅ Recommendations
- Replace Base64 with secure algorithms (AES, Fernet).  
- Add password-based key derivation.  
- Allow configurable passwords.  
- Add better error handling.  

## 📚 References
- [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)  
- [Python cryptography library](https://cryptography.io/en/latest/)  
