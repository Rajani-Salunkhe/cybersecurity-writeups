# Day 01 - OSINT: Wareville Gazette

## Objective
To find hidden information on the Wareville Gazette website using OSINT, without hacking.

## Tools Used
- Browser
- curl
- wget
- exiftool
- TryHackMe AttackBox

## Steps

### 1. Found hidden page - robots.txt
Every website has a `robots.txt` file which tells search engines which pages to skip.

curl 10.49.188.69

Found in it: Disallow: /archive/
This means the `/archive/` page was hidden.

### 2. Downloaded the PDF
wget 10.49.188.69


### 3. Extracted PDF metadata
exiftool WarevilleGazetteAnnualReport2025.pdf
