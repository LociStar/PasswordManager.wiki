# 1. What is the PasswordManager

The PasswordManager is a Program written in Java. <br/>
It is a tool to save passwords in a database and to automatically access these passwords through a key-shortcut.<br/>

It uses [scrypt](https://github.com/wg/scrypt) for hashing the master password and it is stored as a [GuardedString](https://docs.oracle.com/en/middleware/idm/identity-governance/12.2.1.4/omicf/org/identityconnectors/common/security/GuardedString.html) in memory. <br/>
The saved passwords in the password manager are encrypted with [AES256TextEncryptor](http://www.jasypt.org/) and saved in a [h2](http://www.h2database.com/html/main.html) database, which only allows one connection at any given time.