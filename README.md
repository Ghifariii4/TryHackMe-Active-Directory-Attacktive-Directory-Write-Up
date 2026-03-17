# Exploiting Active Directory in TryHackMe: Attacktive Directory Walkthrough

## Introduction

Pada artikel ini kita akan membahas salah satu room klasik di TryHackMe yaitu **Attacktive Directory**. Lab ini berfokus pada eksploitasi kelemahan yang umum ditemukan di lingkungan Windows Active Directory.

Dalam walkthrough ini kita akan melalui beberapa tahap penting seperti:

  * Reconnaissance dan enumerasi layanan
  * Enumerasi user menggunakan Kerberos
  * Serangan AS-REP Roasting
  * Eksplorasi SMB shares
  * Privilege escalation menggunakan DCSync
  * Login sebagai Administrator menggunakan Pass-the-Hash

Target akhirnya adalah mendapatkan akses penuh ke Domain Controller dan mengumpulkan semua flag yang tersedia.

-----

## 1\. Reconnaissance & Service Enumeration

Tahap pertama dalam hampir semua penetration testing adalah enumerasi. Kita perlu mengetahui layanan apa saja yang berjalan pada mesin target. Untuk itu kita melakukan port scanning menggunakan Nmap.

**Contoh command:**

```bash
nmap -sC -sV -oN scan.txt <target-ip>
```

Dari hasil scanning terlihat beberapa port khas Windows Server terbuka, antara lain:

  * **53** — DNS
  * **88** — Kerberos
  * **139 / 445** — SMB
  * **389** — LDAP

Port-port tersebut biasanya menandakan bahwa mesin target adalah Domain Controller.

Selain itu kita juga menemukan informasi penting seperti:

  * **Domain:** `spookysec.local`
  * **Hostname:** `AttacktiveDirectory`

-----

## 2\. SMB Enumeration Using Enum4Linux

Setelah mengetahui bahwa port SMB terbuka, langkah berikutnya adalah melakukan enumerasi menggunakan `enum4linux`.

Tool ini sangat berguna untuk mengekstrak informasi seperti:

  * Nama domain
  * Informasi user
  * Shares yang tersedia
  * Informasi NetBIOS

**Command yang digunakan:**

```bash
enum4linux <target-ip>
```

Dari hasil enumerasi kita mendapatkan informasi penting:

  * **NetBIOS Domain Name:** `THM-AD`
  * Domain menggunakan TLD `.local`. Domain dengan `.local` sering digunakan dalam lingkungan Active Directory internal.

-----

## 3\. Enumerating Valid Users with Kerbrute

Setelah mengetahui domainnya, langkah berikutnya adalah mencari username yang valid. Untuk ini kita menggunakan tool bernama **Kerbrute**, yang memanfaatkan protokol Kerberos untuk melakukan enumerasi user.

**Command yang digunakan:**

```bash
kerbrute userenum --dc <target-ip> -d THM-AD users.txt
```

Setelah menjalankan tool tersebut, beberapa username valid berhasil ditemukan. Dari daftar tersebut ada dua akun yang cukup menarik:

  * `svc-admin`
  * `backup`

Kedua akun ini kemungkinan memiliki peran penting di dalam sistem.

-----

## 4\. AS-REP Roasting Attack

Sekarang kita memiliki daftar username. Langkah selanjutnya adalah memeriksa apakah ada akun yang tidak memerlukan Kerberos pre-authentication.

Jika ada, kita bisa melakukan serangan **AS-REP Roasting** untuk mendapatkan hash Kerberos dan mencoba memecahkannya secara offline. Tool yang digunakan adalah `GetNPUsers.py` dari Impacket.

**Contoh command:**

```bash
python3 GetNPUsers.py THM-AD/ -usersfile users.txt -dc-ip <target-ip>
```

Saat mencoba beberapa user:

  * User `backup` gagal karena membutuhkan authentication
  * User `svc-admin` berhasil memberikan Kerberos hash

-----

## 5\. Cracking the Kerberos Hash

Hash yang didapat kemudian kita simpan ke dalam file: `hash.txt`

Untuk memecahkan hash tersebut kita menggunakan **John The Ripper** dengan wordlist `rockyou.txt`.

**Command:**

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt --rules hash.txt
```

Setelah beberapa saat password berhasil ditemukan:

> `svc-admin : management2005`

Dengan ini kita mendapatkan akses awal ke sistem.

-----

## 6\. Exploring SMB Shares

Dengan kredensial yang sudah didapat:

> `svc-admin : management2005`

Kita dapat mengakses SMB share pada server.

**Command untuk melihat share yang tersedia:**

```bash
smbclient -L //<target-ip> -U svc-admin
```

Dari hasil tersebut terdapat beberapa share, salah satunya yang bisa diakses adalah: `backup`.

-----

## 7\. Discovering Backup Credentials

Saat masuk ke share `backup`, ditemukan file bernama: `backup_credentials.txt`

Isi file tersebut berupa string yang terlihat seperti encoded text:
`YmFja3VwQHNwb29reXNlYy5sb2NhbDpiYWNrdXAyNTE3ODYw`

Setelah dianalisis ternyata ini adalah Base64 encoded string. Decode menggunakan command:

```bash
cat backup_credentials.txt | base64 -d
```

> Hasil: `backup@spookysec.local:backup2517860`

Hasilnya adalah kredensial baru:

> `backup@spookysec.local : backup2517860`

-----

## 8\. Dumping NTDS Using DCSync

Akun `backup` memiliki privilege tinggi di dalam Active Directory. Dengan akun ini kita dapat melakukan **DCSync Attack** untuk mengambil hash password dari database Active Directory (NTDS.dit).

**Tool yang digunakan:** `secretsdump.py`

**Command:**

```bash
secretsdump.py spookysec.local/backup:<password>@<target-ip>
```

Serangan ini berhasil menghasilkan hash NTLM milik Administrator.

-----

## 9\. Pass-the-Hash with Evil-WinRM

Alih-alih memecahkan hash Administrator, kita bisa langsung login menggunakan teknik **Pass-the-Hash**. Tool yang digunakan adalah **Evil-WinRM**.

**Command:**

```bash
evil-winrm -i <target-ip> -u Administrator -H <NTLM hash>
```

Setelah login berhasil, kita mendapatkan akses penuh sebagai Administrator.

-----

## 10\. Collecting the Flags

Setelah mendapatkan akses Administrator, langkah terakhir adalah mencari semua flag yang tersedia pada mesin. Flag dapat ditemukan pada direktori Desktop masing-masing user.

**Flag yang berhasil didapat:**

  * **Administrator:**

    > `TryHackMe{4ctiveD1rectoryM4st3r}`

  * **Backup:**

    > `TryHackMe{B4ckM3UpSc0tty!}`

  * **svc-admin:**

    > `TryHackMe{K3rb3r0s_Pr3_4uth}`

-----

## Conclusion

Lab **Attacktive Directory** memberikan gambaran lengkap tentang bagaimana serangan terhadap Active Directory dapat dilakukan dari tahap awal hingga mendapatkan kontrol penuh terhadap domain.

Beberapa teknik penting yang dipelajari dalam lab ini antara lain:

  * Enumerasi layanan dan domain
  * Kerberos user enumeration
  * AS-REP Roasting
  * Eksplorasi SMB share
  * DCSync attack
  * Pass-the-Hash authentication

Dengan memahami alur ini, kita bisa lebih memahami bagaimana attacker mengeksploitasi kelemahan pada Active Directory serta bagaimana cara mempertahankan sistem dari serangan serupa.

-----

*Write-up ini Dibuat Oleh: Ahmad Ghifari*
