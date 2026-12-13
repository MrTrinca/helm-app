---
title: Helm — Privacy Policy
---

# Privacy Policy

*Last updated: 13 December 2026*

This policy explains how the Helm iPhone app ("Helm", "the app") handles your information. Helm is developed by Mário Trinca ("I", "me"), based in Portugal, who is the data controller under the EU General Data Protection Regulation (GDPR).

## The short version

- Your data is stored **on your iPhone**. I don't run a server that receives or stores it, and the app has no user accounts.
- Helm **reads** data from Apple Health and, if you connect it, from your Oura account. It does not sell, rent or share this data, and does not use it for advertising.
- Some features send specific content to **Anthropic's Claude** to be processed (reading a nutrition label or a lab report, building a weekly plan). Helm sends only what that feature needs and keeps only the result.
- No analytics, no ads, no tracking across apps or websites.

## What Helm stores on your iPhone

Profile (name, date of birth, sex, height), your answers to the plan questionnaire, daily targets, meal plans and food log, your food library, weight and body-composition readings, blood pressure, sleep, activity and recovery data, urine and lab-test values, settings, and the tokens or keys you enter (stored in the iOS Keychain). Lab reports and photos are **not** stored: Helm keeps only the values you confirm.

This data is included in your iPhone's encrypted backups as set by you in iOS. Helm's own "Export backup" creates a file only when you ask, and you decide where it goes.

## Data Helm reads from other services

- **Apple Health (HealthKit)** — with your permission: weight and body composition, active energy, steps, workouts and workout effort, heart rate, sleep, blood pressure and electrocardiogram classifications. HealthKit data is used only to provide Helm's features, is never used for advertising or marketing, and is never shared with third parties except as described under "Claude" below when you use a feature that needs it.
- **Oura** — only if you connect your Oura account (OAuth). Helm reads sleep, heart-rate and recovery data to show your recovery and patterns. The access token is kept in the Keychain; you can disconnect at any time in Profile → Connections.
- **Open Food Facts** — when you scan a barcode, Helm sends the barcode number to the public Open Food Facts database to look up the product.

## Claude (Anthropic)

When you choose to read a nutrition label or a lab report, Helm sends the photo, PDF text or images to Anthropic's Claude API to extract the values. When you build or rebuild a weekly plan, Helm sends your daily targets, the foods you selected, your food rules and goals (without your name). The results come back to your iPhone; Helm does not keep the images or documents. Helm asks for your consent before sending a report for the first time. Anthropic processes this content under its own terms and privacy policy: <https://www.anthropic.com/legal/privacy>. You provide your own Anthropic API key, which stays in your Keychain.

## Legal basis (GDPR)

Health data is processed on the basis of your **explicit consent** (Art. 9(2)(a) GDPR), given when you grant Apple Health or Oura access, add a report, or use a feature that sends content to Claude. You can withdraw consent at any time by turning off access in iOS Settings → Health, disconnecting Oura, or not using those features.

## Your rights

Because your data stays on your device, you control it directly: you can view, correct, export (Profile → Backup) and delete it (deleting the app removes all of its data from your iPhone). You also have the rights of access, rectification, erasure, restriction, portability and objection under the GDPR, and the right to complain to the Portuguese data protection authority (CNPD, <https://www.cnpd.pt>). For any request, write to CONTACT_EMAIL.

## Children

Helm is intended for adults (18+) and does not knowingly process data of children.

## Changes

If this policy changes, the new version will be posted on this page with a new date.

## Contact

Mário Trinca — CONTACT_EMAIL
