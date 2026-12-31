---
theme: default
version: 1.0
tags: [morse, reference, radio]
plugins: [com.thoughtasylum.morse]
---

# Morse Code — Prosigns, Q-Codes & Other Signals

Beyond the letter/number/punctuation alphabet, operators use a set of conventional shorthand: **prosigns** (procedural signals), **Q-codes** (three-letter operating shorthand), and a couple of universally-recognised special signals.

**Timing note:** a prosign is sent as one unbroken run of dots and dashes, with no gap between its component letters. `AR` is sent as `·-·-·`, not as `A` then `R`. The prosigns and `SOS` below play that way; everything else plays as ordinary letters.

You can click/tap on an entry to play it.

## Common prosigns

| Prosign | Meaning                         | Code (run together) | Play                             |
| :-----: | :------------------------------ | :-----------------: | :------------------------------- |
| AR      | End of message ("over")         | `·-·-·`             | {morse prosign="true"}AR{/morse} |
| AS      | Wait / stand by                 | `·-···`             | {morse prosign="true"}AS{/morse} |
| BT      | Break (new paragraph/section)   | `-···-`             | {morse prosign="true"}BT{/morse} |
| KN      | Go ahead, specific station only | `-·--·`             | {morse prosign="true"}KN{/morse} |
| SK      | End of contact                  | `···-·-`            | {morse prosign="true"}SK{/morse} |
| SN      | Understood ("sig" / roger)      | `···-·`             | {morse prosign="true"}SN{/morse} |
| HH      | Error, cancel last word         | `········`          | {morse prosign="true"}HH{/morse} |

## Distress and attention signals

| Signal | Meaning                                      | Code        | Play                              |
| :----: | :------------------------------------------- | :---------: | :-------------------------------- |
| SOS    | International distress call (not an acronym) | `···---···` | {morse prosign="true"}SOS{/morse} |
| CQ     | "Calling any station" — general call         | `-·-· --·-` | {morse}CQ{/morse}                 |

## Frequently used Q-codes

Q-codes are three-letter groups starting with Q, standardised for concise operating questions/statements regardless of the operators' spoken languages. Unlike prosigns, they are sent as ordinary letters, with normal inter-letter gaps.

| Code | As a question                     | As a statement                               | Play               |
| :--: | :-------------------------------- | :------------------------------------------- | :----------------- |
| QRM  | Are you troubled by interference? | I am troubled by interference.               | {morse}QRM{/morse} |
| QRN  | Are you troubled by static?       | I am troubled by static.                     | {morse}QRN{/morse} |
| QRO  | Shall I increase power?           | Increase power.                              | {morse}QRO{/morse} |
| QRP  | Shall I decrease power?           | Decrease power (also: "low-power operating") | {morse}QRP{/morse} |
| QRT  | Shall I stop sending?             | Stop sending.                                | {morse}QRT{/morse} |
| QRZ  | Who is calling me?                | You are being called by ___.                 | {morse}QRZ{/morse} |
| QSL  | Can you acknowledge receipt?      | I acknowledge receipt.                       | {morse}QSL{/morse} |
| QSO  | Can you communicate with ___?     | A contact/conversation with ___.             | {morse}QSO{/morse} |
| QSY  | Shall I change frequency?         | Change frequency to ___.                     | {morse}QSY{/morse} |
| QTH  | What is your location?            | My location is ___.                          | {morse}QTH{/morse} |
