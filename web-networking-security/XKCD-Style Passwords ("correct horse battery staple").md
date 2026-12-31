---
theme: default
version: 1.0
tags: [security, passwords, reference]
plugins: [com.thoughtasylum.callout]
---

# XKCD-Style Passwords

The passphrase scheme from [xkcd #936](https://xkcd.com/936/): a handful of random common words beats a short string of mangled leet-speak, because entropy comes from the number of independent random choices, not from how unreadable the result looks to a human.

{callout type="note" title="e.g. &quot;correct horse battery staple&quot;"}{/callout}

## The core argument

| Scheme                     | Example                        | Approx. entropy |
| :------------------------- | :----------------------------- | :-------------: |
| "Complex" mangled password | `Tr0ub4dor&3`                  | ~28 bits        |
| Four random common words   | `correct horse battery staple` | ~44 bits        |

The mangled password *looks* harder but draws from a small, predictable substitution space (`o`→`0`, `a`→`4`, one capital, one symbol, one digit — patterns crackers already model). The word-list version draws each word independently from a large dictionary, and length adds entropy almost for free.

## Entropy maths

Entropy in bits = `log2(N^k)` = `k × log2(N)`, where `N` is the word-list size and `k` is the number of words chosen independently and uniformly at random.

| Word list size (N)         | Words (k) | Entropy  |
| :------------------------: | :-------: | :------: |
| 2,048 (Diceware-ish, 2^11) | 4         | 44 bits  |
| 2,048                      | 5         | 55 bits  |
| 2,048                      | 6         | 66 bits  |
| 7,776 (Diceware, 6^5)      | 4         | ~52 bits |
| 7,776                      | 5         | ~65 bits |
| 7,776                      | 6         | ~78 bits |

Diceware's list is sized 6^5 = 7,776 specifically so each word can be selected by rolling five six-sided dice.

## Generating one properly

The randomness must come from a real random source, not a human "picking" words — humans are bad at being random and will unconsciously favour common/memorable words, shrinking the effective word-list size.

```bash
# 6 words from the system dictionary, chosen using /dev/urandom (rough approximation: that
# dictionary is full of obscure words — use a real Diceware list for anything that matters)
words=/usr/share/dict/words
total=$(wc -l < $words)
for i in 1 2 3 4 5 6; do
  n=$(od -An -N4 -tu4 /dev/urandom)
  sed -n "$((n % total + 1))p" $words
done | tr '\n' ' '
```

```bash
# Actual Diceware: roll 5 dice per word, then look each result up in the EFF long word list
# (https://www.eff.org/dice — not reproduced here, use the source list)
```

## Practical guidance

- 4 words from a small (~2,000) list is roughly the *minimum* worth using today; 5–6 words is a safer margin against offline brute-force given modern hashing rates.
- Word lists should be the actual randomisation source (dice, CSPRNG) — don't "pick words that feel random," which reintroduces the human-predictability problem the scheme is meant to avoid.
- This scheme protects against **offline brute-force guessing** of a single password. It does nothing for password reuse across sites, phishing, or a site storing passwords in plaintext — use a password manager with unique passwords per site as the actual primary defence; a strong memorable passphrase is for the handful of secrets you must memorise (a password manager's master password, disk encryption, etc).
- Longer ≠ automatically stronger if the extra length is predictable (`password1`, `password12`, `password123`) — entropy comes from unpredictability per symbol/word, not raw character count.
