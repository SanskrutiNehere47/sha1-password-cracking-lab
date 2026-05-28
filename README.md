# SHA1 Password Cracking Lab using Hashcat

## Overview
This project focuses on recovering passwords from SHA1 hashes using Hashcat. The exercise demonstrates how dictionary attacks can reveal weak passwords stored in hashed form.

## Objectives
- Study SHA1 hashing
- Understand password recovery techniques
- Use custom wordlists with Hashcat
- Evaluate password strength

## Tools Used
- Hashcat v7.1.2
- Windows Terminal
- Custom Dictionary Wordlist

## Procedure
1. Generated a sample SHA1 hash.
2. Created a custom wordlist.
3. Performed a dictionary attack using Hashcat.
4. Analyzed the recovered password.

## Screenshots
### Hashcat Execution
![Execution](screenshots/hashcat_execution.png)

### Cracked Password Result
![Result](screenshots/sha1_cracked_result.png)

## Findings
The password was recovered successfully, indicating that common passwords remain vulnerable to dictionary-based attacks.

## Conclusion
The experiment demonstrates why users should avoid predictable passwords and adopt stronger authentication practices.