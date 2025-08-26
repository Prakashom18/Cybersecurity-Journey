# Bandit Solutions (Levels 9 → 11)

---

## Level 9 → 10
- **Goal:** The password is stored in `data.txt` and is **the only human-readable string** among binary data.

### Commands:
```bash
ssh bandit9@bandit.labs.overthewire.org -p 2220
# password from level 8: 5Te8Y4drgCRfCx8ugdwuEX8KFC6k2EUu

strings data.txt

truKLdjsbJ5g7yyJ2X2R0o3a5HQJFuLk
- **Goal:** The password is base64 encoded in data.txt.
## Level 9 → 10

ssh bandit10@bandit.labs.overthewire.org -p 2220
# password from level 9: truKLdjsbJ5g7yyJ2X2R0o3a5HQJFuLk

cat data.txt | base64 -d

IFukwKGsFW8MOq3IRFqrxE1hxTNEbUPR
