---
title: "CEKATAN: JKN Participant Data Validation for Bojonegoro Regency"
date: 2023-12-31T00:00:00+00:00
draft: false
description: "A CodeIgniter and MySQL web application I built to verify and validate JKN (national health insurance) participant data for Bojonegoro Regency."
summary: "A CodeIgniter and MySQL web application I built to verify and validate JKN (national health insurance) participant data for Bojonegoro Regency."
categories: ["Projects"]
tags: ["cekatan", "php", "codeigniter", "mysql"]
showToc: true
TocOpen: false
cover:
  image: "/images/cekatan.png"
  alt: "CEKATAN application screen"
---

![CEKATAN application screen](/images/cekatan.png)

**CEKATAN** (*Cek dan Validasi Data JKN Kabupaten Bojonegoro*) is a web application for verifying and validating participant data in the JKN national health insurance program, administered by BPJS (*Badan Penyelenggara Jaminan Sosial*). I built it with CodeIgniter 3 and MySQL between November and December 2023.

Its purpose is simple: make sure participant data in Bojonegoro Regency is accurate and complete before it is used to manage the program.


## Features

1. **Participant data verification**
    - Checks each participant record for accuracy.
    - Flags anomalies and inconsistencies.
    - Notifies the responsible staff when a record needs correction.

2. **Document management**
    - Upload, store, and organize participant documents.
    - Find any document quickly through search.

3. **Data import and export**
    - Import data from several sources.
    - Export validated data in the formats other systems need.

4. **Premium calculation**
    - Calculates JKN premiums automatically from participant data.


## Impact

- **Accuracy:** reliable data supports better planning and decisions.
- **Central management:** participant data lives in one system instead of scattered files.
- **Efficiency:** automated checks replace repetitive manual work.


## Tech stack

| | |
| --- | --- |
| Framework | CodeIgniter 3 |
| Database | MySQL |
| Frontend | AJAX, HTML5, CSS3 |

CEKATAN is available at [cekatan.bojonegoro.com](https://cekatan.bojonegoro.com/).
