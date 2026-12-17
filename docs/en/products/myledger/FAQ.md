---
layout: default
title: FAQ
nav_order: 1
parent: "MyLedger: GnuCash Companion"
grand_parent: Home
description: "MyLedger: GnuCash Companion - Help - FAQ"
permalink: /en/myledger/faq
---

# MyLedger: GnuCash Companion - FAQ

## Contents
* [What is the relationship between 'MyLedger App' and 'GnuCash Desktop Software'?](#what-is-the-relationship-between-myledger-app-and-gnucash-desktop-software)
* [How does MyLedger app work with GnuCash desktop software?](#how-does-myledger-app-work-with-gnucash-desktop-software)
* [Where can I learn about the basic concepts of double-entry accounting system?](#where-can-i-learn-about-the-basic-concepts-of-double-entry-accounting-system)
* [How to backup and restore data?](#how-to-backup-and-restore-data)
* [Help - Account](/en/myledger/account)
* [Help - Transaction](/en/myledger/transaction)
* [Help - Import & Export](/en/myledger/import-export)
* [Help - Budget](/en/myledger/budget)
* [Help - Report](/en/myledger/report)

## What is the relationship between 'MyLedger App' and 'GnuCash Desktop Software'?
1. MyLedger is a companion mobile app for GnuCash (desktop software) . You can import the data from GnuCash, and record transactions on-the-go in the app, and later export the data into GnuCash.
2. MyLedger can also serve as a standalone finance app without using the GnuCash software. It tracks bank accounts, stocks, liabilities, incomes and expenses etc. It is based on formal double-entry accounting principles. When you need the powerful features of GnuCash (like the reporting feature), you can export data as a GnuCash file and open it with GnuCash.
3. MyLedger and GnuCash use the same concept. If you are familiar with using GnuCash, you will also be familiar with using MyLedger. If you are not familiar with Guncash, please refer to: [GnuCash Manual](https://www.gnucash.org/viewdoc.phtml?rev=5&lang=C&doc=help) and [GnuCash Tutorial and Concepts Guide](https://www.gnucash.org/viewdoc.phtml?rev=5&lang=C&doc=guide)

## How does MyLedger app work with GnuCash desktop software?
As shown in the figure below, 
1. The 'File.gnucash' file (sqlite3 format) can serve as an exchange file between 'MyLedger App' and 'GnuCash Desktop Software'.
    1. Edit File.gnucash using GnuCash; 
    2. Import data from File.gnucash using MyLedger; 
    3. Use MyLedger to record financial information anytime, anywhere; 
    4. Export data to File.gnucash using MyLedger app; 
    5. Repeat steps a, b, c, and d.
2. Please be careful to back up your important .gnucash files frequently.

![](/assets/images/MyLedger/ConjunctionGc.png)

<iframe width="560" height="315" src="https://www.youtube.com/embed/xjldUCiaprE?si=_CfrYXsEO2KiUtvO" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

<iframe width="348" height="756" src="https://www.youtube.com/embed/HIwmXmkbwYI" title="MyLedger GnuCash Companion App: How to use MyLedger app without relying on GnuCash desktop software?" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

<!-- 以下代码有效
# cccccccc

![](../../../assets/images/MyLedgerConjunctionGc.png)

# dddddddd
![](../../../../assets/images/MyLedgerConjunctionGc.png)
-->

<!-- 以下代码无效
# aaaaaaaa
![](./assets/images/MyLedgerConjunctionGc.png)

# bbbbbbbb
![](assets/images/MyLedgerConjunctionGc.png)
-->

## Where can I learn about the basic concepts of double-entry accounting system?
You can learn through [Chapter 2. The Basics](https://www.gnucash.org/docs/v5/C/gnucash-guide/chapter_basics.html) in the official GnuCash documentation.

## How to backup and restore data?
Use the [export function](/en/myledger/import-export) to export the data in the app as a GnuCash file and save it in any secure location to back up your data. When you want to restore the data, use the [import function](/en/myledger/import-export) to import the GnuCash file you saved into the app to complete the data restoration.