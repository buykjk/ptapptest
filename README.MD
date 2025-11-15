[![penterepTools](https://www.penterep.com/external/penterepToolsLogo.png)](https://www.penterep.com/)

# ptapptest

ptapptest is a tool for automated penetration testing of application layer services. It is modular, with each module providing the ability to test a single application protocol. Due to its modular design, it is easily extendible by implementing a new module for an arbitrary application protocol.

Currently implemented modules cover the following application protocols: FTP, SSH, SMTP, POP3, and IMAP

## Installation
```
pip install ptapptest
```

## Add to PATH
If you cannot invoke the script in your terminal, its probably because its not in your PATH. Fix it by running commands below.

> Add to PATH for Bash
```bash
echo "export PATH=\"`python3 -m site --user-base`/bin:\$PATH\"" >> ~/.bashrc
source ~/.bashrc
```

> Add to PATH for ZSH
```bash
echo "export PATH=\"`python3 -m site --user-base`/bin:\$PATH\"" >> ~/.zshrc
source ~/.zshhrc
```

## Usage examples
```
ptapptest ftp --starttls -iAal 127.0.0.1
ptapptest ssh -ia --bad-pubkeys ./hostkeys/ 127.0.0.1:22
ptapptest smtp -e ALL -sd -w wordlist.txt mail.example.com:25
ptapptest pop3 --tls -iAN 127.0.0.1:110
ptapptest imap --starttls -iAN 127.0.0.1
```

## Options

```
positional arguments:
  {ftp,ssh,smtp,pop3,imap}

options:
  -h, --help            show this help message and exit
  -v, --version         print version
  -j, --json            use Penterep JSON output format
  --debug               enable debug messages
```

### Module options example (IMAP)

```
positional arguments:
  target                IP[:PORT] (e.g. 127.0.0.1 or 127.0.0.1:143)

options:
  -h, --help            show this help message and exit
  --tls                 use implicit SSL/TLS
  --starttls            use explicit SSL/TLS

RECON:
  -i, --info            grab banner and inspect ID an CAPABILITY commands
  -A, --anonymous       check anonymous authentication
  -N, --ntlm            inspect NTLM authentication

LOGIN / BRUTEFORCE:
  user/users-file + passw/passw-file

  -u USER, --user USER  username
  -U USERS_FILE, --users-file USERS_FILE
                        file containing usernames
  -p PASSW, --passw PASSW
                        password
  -P PASSW_FILE, --passw-file PASSW_FILE
                        file containing passwords
  --spray               try 1 password/key for all users (instead of trying all passwords/keys for 1 user)
  --threads [THREADS]   numbers of threads (by default 10)

example usage:
  ptapptest imap -h
  ptapptest imap --tls -iAN 127.0.0.1
  ptapptest -j imap -u admin -P passwords.txt --threads 20 127.0.0.1:12345
```

## Dependencies

```
ptlibs>=1.0.6
ptntlmauth
paramiko
beautifulsoup4
httpx
h2
lxml
ssh_audit
dnspython
```

## Version History

* 1.0.0 - first public release as a master thesis project

## License

Copyright (c) 2024 Penterep Security s.r.o.

ptapptest is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

ptapptest is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with ptapptest. If not, see https://www.gnu.org/licenses/.

## Warning

You are only allowed to run the tool against the websites which
you have been given permission to pentest. We do not accept any
responsibility for any damage/harm that this application causes to your
computer, or your network. Penterep is not responsible for any illegal
or malicious use of this code. Be Ethical!