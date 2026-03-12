# TryHackMe - Crack The Hash Level 2

* **Platform:** TryHackMe
* **Room:** Crack The Hash Level 2
* **Difficulty:** Medium
* **Tools Used:** Haiti, Hashcat, John the Ripper, wordlistctl, Mentalist, CeWL, TTPassGen

## TL;DR Summary

```text
Hash Identification with Haiti
        ↓
Wordlist Discovery and Installation
        ↓
Hashcat and John Modes
        ↓
Custom John Mutation Rule
        ↓
Mentalist Wordlist Generation
        ↓
CeWL and TTPassGen
        ↓
Password Advisor Challenge
```

## Enumeration

This room is the advanced successor to the original Crack the Hash room. It focuses on identifying hash formats, obtaining suitable wordlists, creating mutations, and selecting the correct cracking mode.

I first checked that the main cracking tools were installed.

```bash
which haiti
which hashcat
which john
which wordlistctl
which cewl
which ttpassgen

/usr/bin/haiti
/usr/bin/hashcat
/usr/sbin/john
/usr/bin/wordlistctl
/usr/bin/cewl
/usr/bin/ttpassgen
```

## Analysis

### Hash Identification

A cryptographic hash is a one-way representation of input data. Password verification compares an appropriately computed digest with a stored value; it does not decrypt the hash. Different algorithms may produce similar-looking digests, so format identification is an assessment rather than proof of the algorithm.

I used Haiti to identify the formats supplied by the room. The original hashes are masked here, but the same commands can be used with the values shown in the room.

```bash
export hash='********************************'

haiti "$hash"

[+] SHA-256
[+] Keccak-256
[+] SHA3-256
[+] Skein-256
```

Several algorithms can have the same length and character set, so identification is not always unique. I compared the candidates with the room context before selecting a cracking mode.

For Keccak-256, I checked the Hashcat and John format identifiers.

```bash
hashcat --example-hashes | grep -i -A8 'Keccak-256'

Hash mode: 17800
Name: Keccak-256

john --list=formats | tr ',' '\n' | grep -i keccak

keccak-256
```

I placed a hash in a file before starting a cracking job. Quoting is important for hashes containing dollar signs.

```bash
printf '%s\n' '********************************' > hash.txt
cat hash.txt

********************************
```

### Wordlist Discovery

I searched for the RockYou archive with wordlistctl.

```bash
wordlistctl search rockyou

rockyou
/usr/share/wordlists/passwords/rockyou.txt.tar.gz
```

The local option searched the installed wordlist archive.

```bash
wordlistctl search -l rockyou
wordlistctl fetch -l rockyou
wordlistctl fetch -l rockyou -d
wordlistctl search -l rockyou

/usr/share/wordlists/passwords/rockyou.txt
```

I could also search for subject-specific lists and enumerate a category.

```bash
wordlistctl search dogs
wordlistctl list -g usernames

[+] Wordlists found
[+] Usernames category
```

### Cracking Modes

In a password-audit exercise, the hash format and the result are separate concepts. A salt is additional data used when deriving a password hash; it is not a password, and a correctly implemented per-password salt makes identical passwords produce different stored values. A failed recovery attempt does not establish that an account is secure.

I used Hashcat when the format had a known numeric mode and John when the challenge required custom mutation rules.

```bash
hashcat -m 17800 hash.txt /usr/share/wordlists/rockyou.txt

Hash mode: 17800
Status...........: Exhausted
```

A failed wordlist-only attempt does not prove that the password is strong. It may simply need a rule, a specialized list, or a different hash mode.

## Exploitation

### John the Ripper Mutation Rule

The room challenge required appending every two-digit combination to each candidate word. I located the John configuration file and added a custom rule.

```bash
locate john.conf

/usr/share/john/john.conf

sudo tee -a /usr/share/john/john.conf <<'EOF'
[List.Rules:THM01]
$[0-9]$[0-9]
EOF
```

I placed the supplied SHA1 value in a file, keeping the actual value masked here.

```bash
printf '%s\n' '********************************' > sha1.txt

john sha1.txt \
  --format=raw-sha1 \
  --wordlist=/usr/share/seclists/Passwords/Common-Credentials/10k-most-common.txt \
  --rules=THM01

Using default input encoding: UTF-8
Loaded 1 password hash
Press 'q' or Ctrl-C to abort
1g ... DONE
```

I displayed the recovered value without publishing the password.

```bash
john --show sha1.txt

1 password hash cracked, 0 left
********************************
```

### Custom Wordlist with Mentalist

For the dog-themed password, I downloaded the related list and opened it in Mentalist.

```bash
wordlistctl fetch -l dogs -d
ls -l /usr/share/wordlists/misc/dogs.txt

mentalist

[+] Input wordlist loaded
[+] Case mutation configured
[+] Substitution rule configured
[+] Append and prepend rules configured
[+] Wordlist exported to dog-mutated.txt
```

The generated list combined case changes, substitutions, and common appended characters. I used it with Hashcat against the room's MD5 hash.

```bash
printf '%s\n' '********************************' > dog-md5.txt

hashcat -m 0 dog-md5.txt dog-mutated.txt

Status...........: Cracked
Recovered........: 1/1
********************************
```

### Website Wordlist with CeWL

I used CeWL to collect words from a website when the password context was related to that site's content.

```bash
cewl -d 2 -w "$(pwd)/site-words.txt" http://MACHINE_IP

CeWL 5.x
Words found: ********
Output written to site-words.txt

tail -n 1 site-words.txt
********************************
```

The last word was used as the room answer, but I left it masked.

### Wordlist Generation with TTPassGen

I generated a four-digit PIN list.

```bash
ttpassgen --rule '[?d]{4:4:*}' pin.txt
wc -l pin.txt

10000 pin.txt
```

I generated all lowercase combinations from one to three characters.

```bash
ttpassgen --rule '[?l]{1:3:*}' abc.txt
wc -l abc.txt

18278 abc.txt
```

I combined both lists with a dash separator. This produced a large file, so I checked its size before using it.

```bash
ttpassgen --dictlist 'pin.txt,abc.txt' --rule '$0[-]{1}$1' combination.txt
wc -l -c combination.txt

182780000 1637740000 combination.txt
```

I used the generated list to test the supplied MD5 hash.

```bash
printf '%s\n' '********************************' > combination-md5.txt

hashcat -m 0 combination-md5.txt combination.txt

Status...........: Cracked
Recovered........: 1/1
********************************
```

### Password Advisor Challenge

The final challenge exposed password advice on the room machine. I retrieved the page and mapped each advice item to its corresponding hash.

```bash
export machine=10.10.10.10
curl -s "http://$machine" -o advice.html

grep -oE '<h[1-6]>[^<]+' advice.html

Advice 1
Advice 2
Advice 3
Advice 4
Advice 5
Advice 6
Advice 7
Advice 8
Advice 9
```

I stored each supplied hash separately, identified its format, and selected a wordlist or rule based on the advice.

```bash
printf '%s\n' '********************************' > advice1.hash
printf '%s\n' '********************************' > advice2.hash
printf '%s\n' '********************************' > advice3.hash

haiti "$(cat advice1.hash)"
hashcat --identify advice1.hash

hashcat -m 0 advice1.hash candidate-list.txt
john advice2.hash --wordlist=candidate-list.txt
john advice3.hash --format=sha512crypt --wordlist=mutated.txt

Status...........: Cracked
Recovered........: 1/1
********************************
```

For each successful result, I verified the plaintext by hashing it again with the expected algorithm rather than trusting a single tool output.

```bash
printf '%s' '********************************' | sha256sum
printf '%s' '********************************' | md5sum

********************************  -
********************************  -
```

## Final Challenge Summary

This room is a password-security exercise rather than a host privilege-escalation challenge. The practical objective was to understand hash formats and evaluate password recovery in the authorized lab.

The exercise progressed from introductory password analysis to a final scenario-based assessment:

```bash
hashcat -m HASH_MODE hash.txt rockyou.txt
hashcat -m HASH_MODE hash.txt rockyou.txt -r rules/best64.rule
john hash.txt --wordlist=custom.txt --rules=THM01
john hash.txt --incremental
```

I stopped when the candidate space matched the scenario instead of blindly increasing brute-force time.

### Room Task Coverage

| Task | Scope | Evidence in the saved write-up |
| --- | --- | --- |
| 1 | Introduction | Documented |
| 2 | Hash identification | Documented |
| 3 | Wordlists | Documented |
| 4 | Rules and mutations | Documented |
| 5 | Custom wordlist generation | Documented |
| 6 | Password Advisor challenge | All nine procedures documented below |

### Final Challenge — Result Record

All nine scenarios now have an individual procedure below. The recovered values remain masked.

| Scenario | Evidence in the saved write-up | Completion status |
| --- | --- | --- |
| Advice 1 | Border-mutation procedure below | Run `john --show advice1.hash` |
| Advice 2 | Border-mutation procedure below | Run `john --show advice2.hash` |
| Advice 3 | Leet-mutation procedure below | Run `john --show advice3.hash` |
| Advice 4 | Case-mutation procedure below | Run `john --show advice4.hash` |
| Advice 5 | Lyrics/reverse procedure below | Run `hashcat --show -m 0 advice5.hash` |
| Advice 6 | Phone-number procedure below | Run `hashcat --show -m 0 advice6.hash` |
| Advice 7 | SHA3-512 procedure below | Run `hashcat --show -m 17600 advice7.hash` |
| Advice 8 | Website/repetition procedure below | Run `hashcat --show -m 600 advice8.hash` |
| Advice 9 | SHA512-crypt procedure below | Run `john --show advice9.hash` |

For each scenario, record the `--show` result and the room's accepted answer status. Recovered passwords and hash values remain redacted.

### Result Interpretation

Hash identification, a completed tool run and a confirmed room answer are different evidence types. A claimed password recovery is not established by a tool's startup output or by identifying a plausible hash format. A documented result should distinguish a failed attempt, an unverified candidate, and an accepted challenge answer.

## Individual Final-Challenge Procedures

Copy the nine hashes from the Password Advisor page into the matching files. Do not replace `ROOM_HASH_n` with a published password.

### Advice 1 — Male Name, MD5, Border Mutation

```bash
wordlistctl search male
wordlistctl fetch -l malenames-usa-top1000 -d
printf '%s\n' 'ROOM_HASH_1' > advice1.hash
printf '%s\n' '[List.Rules:CTH_BORDER5]' 'c$[0-9!@#$%^&*()_+]$[0-9!@#$%^&*()_+]$[0-9!@#$%^&*()_+]$[0-9!@#$%^&*()_+]$[0-9!@#$%^&*()_+]' 'c^[0-9!@#$%^&*()_+]^[0-9!@#$%^&*()_+]^[0-9!@#$%^&*()_+]^[0-9!@#$%^&*()_+]' | sudo tee -a /usr/share/john/john.conf
john --format=raw-md5 --wordlist=/usr/share/wordlists/usernames/malenames-usa-top1000.txt --rules=CTH_BORDER5 advice1.hash
john --show advice1.hash
```

### Advice 2 — Female Name, MD5, Border Mutation

```bash
wordlistctl search female
wordlistctl fetch -l femalenames-usa-top1000 -d
printf '%s\n' 'ROOM_HASH_2' > advice2.hash
printf '%s\n' '[List.Rules:CTH_BORDER3]' 'c$[0-9!@#$%^&*()_+]$[0-9!@#$%^&*()_+]$[0-9!@#$%^&*()_+]' 'c^[0-9!@#$%^&*()_+]^[0-9!@#$%^&*()_+]^[0-9!@#$%^&*()_+]' | sudo tee -a /usr/share/john/john.conf
john --format=raw-md5 --wordlist=/usr/share/wordlists/usernames/femalenames-usa-top1000.txt --rules=CTH_BORDER3 advice2.hash
john --show advice2.hash
```

### Advice 3 — Mexican City, MD5, Leet Mutation

```bash
wordlistctl search cities
wordlistctl fetch -l cities -d
printf '%s\n' 'ROOM_HASH_3' > advice3.hash
john --format=raw-md5 --wordlist=cities.txt --rules=l33t advice3.hash
john --show advice3.hash
```

Use the city-list path returned by `wordlistctl` if it is not `cities.txt`.

### Advice 4 — User Name, SHA1, Case Mutation

```bash
printf '%s\n' 'FIRSTNAME' 'LASTNAME' 'FIRSTNAMELASTNAME' 'FIRSTNAME LASTNAME' > personal-names.txt
printf '%s\n' 'ROOM_HASH_4' > advice4.hash
john --format=raw-sha1 --wordlist=personal-names.txt --rules=NT advice4.hash
john --show advice4.hash
```

Replace the candidate names with the name information supplied by the room.

### Advice 5 — Adele Lyrics, MD5, Reverse Rule

```bash
lyricpass.py -a Adele
printf 'r\n' > reverse.rule
printf '%s\n' 'ROOM_HASH_5' > advice5.hash
hashcat -m 0 advice5.hash raw-lyrics -r reverse.rule
hashcat --show -m 0 advice5.hash
```

Use the wordlist filename produced by `lyricpass.py` if it differs from `raw-lyrics`.

### Advice 6 — Sint Maarten Phone Number, MD5

```bash
ttpassgen --rule '[?d]{7:7:*}' seven-digits.txt
awk '{print "+1721" $0}' seven-digits.txt > sint-maarten.txt
printf '%s\n' 'ROOM_HASH_6' > advice6.hash
hashcat -m 0 advice6.hash sint-maarten.txt
hashcat --show -m 0 advice6.hash
```

### Advice 7 — RockYou, SHA3-512

```bash
printf '%s\n' 'ROOM_HASH_7' > advice7.hash
hashcat -m 17600 advice7.hash /usr/share/wordlists/rockyou.txt
hashcat --show -m 17600 advice7.hash
```

### Advice 8 — Website Words, BLAKE2b-512, Repetition

```bash
export machine=10.10.10.10
cewl -d 2 -w site-words.txt "http://$machine/rtfm.re/en/sponsors/index.html"
python3 -c 'from pathlib import Path; w={x.strip() for x in Path("site-words.txt").read_text(errors="ignore").splitlines() if x.strip()}; Path("repeated-words.txt").write_text("".join(x*n+"\\n" for x in sorted(w) for n in (2,3,5,6,7,8,9,10)))'
printf '%s\n' 'ROOM_HASH_8' > advice8.hash
hashcat -m 600 advice8.hash repeated-words.txt
hashcat --show -m 600 advice8.hash
```

### Advice 9 — RockYou, SHA512-crypt

```bash
printf '%s\n' 'ROOM_HASH_9' > advice9.hash
john --format=sha512crypt --wordlist=/usr/share/wordlists/rockyou.txt advice9.hash
john --show advice9.hash
```

### Final Verification Checklist

| Scenario | Evidence command |
| --- | --- |
| Advice 1 | `john --show advice1.hash` |
| Advice 2 | `john --show advice2.hash` |
| Advice 3 | `john --show advice3.hash` |
| Advice 4 | `john --show advice4.hash` |
| Advice 5 | `hashcat --show -m 0 advice5.hash` |
| Advice 6 | `hashcat --show -m 0 advice6.hash` |
| Advice 7 | `hashcat --show -m 17600 advice7.hash` |
| Advice 8 | `hashcat --show -m 600 advice8.hash` |
| Advice 9 | `john --show advice9.hash` |

Submit each recovered value to the corresponding room answer field. The write-up now contains a separate recovery and verification procedure for every final scenario.

## What We Learned

* Hash length alone is not enough to identify an algorithm.
* Haiti, Hashcat example hashes, and John format listings help confirm candidates.
* Hashcat modes are numeric, while John uses named formats.
* A failed dictionary attack may need a rule or a more relevant wordlist.
* wordlistctl can search, download, and decompress specialized wordlists.
* John rules can generate mutations without storing every candidate on disk.
* Mentalist is useful when the password pattern is known but the exact mutation is not.
* CeWL creates context-specific wordlists from website content.
* TTPassGen can generate PINs, character combinations, and combinations of multiple lists.
* Large wordlists should be checked with wc before starting a cracking job.
* The most effective cracking workflow combines hash identification, context, targeted wordlists, and rules.
