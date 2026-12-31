---
theme: default
version: 1.0
tags: [radio, frequency, reference]
---

# Radio Frequency Chart

ITU band designations, then the amateur/broadcast/common allocations within them.

## ITU band designations

| Band | Name                     | Frequency     | Wavelength        | Typical use                                   |
| :--- | :----------------------- | :------------ | :---------------- | :-------------------------------------------- |
| ELF  | Extremely Low Frequency  | 3–30 Hz       | 100,000–10,000 km | Submarine communication                       |
| SLF  | Super Low Frequency      | 30–300 Hz     | 10,000–1,000 km   | Submarine communication                       |
| ULF  | Ultra Low Frequency      | 300 Hz–3 kHz  | 1,000–100 km      | Mine communication                            |
| VLF  | Very Low Frequency       | 3–30 kHz      | 100–10 km         | Navigation, time signals                      |
| LF   | Low Frequency            | 30–300 kHz    | 10–1 km           | AM longwave broadcast, navigation beacons     |
| MF   | Medium Frequency         | 300 kHz–3 MHz | 1 km–100 m        | AM broadcast radio                            |
| HF   | High Frequency           | 3–30 MHz      | 100–10 m          | Shortwave broadcast, amateur radio, aviation  |
| VHF  | Very High Frequency      | 30–300 MHz    | 10–1 m            | FM broadcast, TV, air traffic control, marine |
| UHF  | Ultra High Frequency     | 300 MHz–3 GHz | 1 m–10 cm         | TV, mobile phones, Wi-Fi, GPS, Bluetooth      |
| SHF  | Super High Frequency     | 3–30 GHz      | 10–1 cm           | Satellite, radar, Wi-Fi (5/6 GHz)             |
| EHF  | Extremely High Frequency | 30–300 GHz    | 10–1 mm           | Radio astronomy, 5G mmWave, satellite links   |

## Common broadcast/communication allocations

| Service             | Frequency range                                 | Notes                                                                               |
| :------------------ | :---------------------------------------------- | :---------------------------------------------------------------------------------- |
| AM radio (MW)       | 530–1700 kHz                                    | 10 kHz channel spacing (US); 9 kHz in most of the rest of the world                 |
| Shortwave broadcast | ~2.3–26.1 MHz                                   | Several discrete bands (e.g. 31m, 25m, 19m, 16m, 13m) within HF                     |
| Citizens Band (CB)  | 26.965–27.405 MHz                               | 40 channels, 10 kHz spacing                                                         |
| FM radio            | 87.5–108 MHz (most of world), 76–95 MHz (Japan) | Channel spacing varies by region (100/200 kHz)                                      |
| VHF TV              | ~54–216 MHz (varies by country)                 | Analogue channels mostly retired/repurposed                                         |
| UHF TV              | ~470–806 MHz (varies by country)                | Digital terrestrial TV; upper portions increasingly repurposed for mobile broadband |
| GPS L1              | 1575.42 MHz                                     | Civilian GPS signal                                                                 |
| Wi-Fi 2.4 GHz       | 2.400–2.4835 GHz                                | Also Bluetooth, microwave ovens (source of interference)                            |
| Wi-Fi 5 GHz         | 5.150–5.850 GHz                                 | Multiple sub-bands, DFS restrictions in parts                                       |
| Wi-Fi 6E / 6 GHz    | 5.925–7.125 GHz                                 | Newest Wi-Fi allocation                                                             |
| Bluetooth           | 2.400–2.4835 GHz                                | Frequency-hopping within the 2.4 GHz ISM band                                       |

## Amateur (ham) radio bands — HF/VHF/UHF (IARU Region 1/2/3 vary slightly)

| Band  | Frequency         | Name / typical use                                   |
| :---- | :---------------- | :--------------------------------------------------- |
| 160 m | 1.8–2.0 MHz       | "Top Band"                                           |
| 80 m  | 3.5–4.0 MHz       | Local/regional by day; long distance at night        |
| 40 m  | 7.0–7.3 MHz       | Popular for regional and long-distance contacts      |
| 20 m  | 14.0–14.35 MHz    | Popular for long-distance (DX) contacts              |
| 17 m  | 18.068–18.168 MHz | WARC band; good for DX contacts                      |
| 15 m  | 21.0–21.45 MHz    | Popular for long-distance (DX) contacts              |
| 12 m  | 24.89–24.99 MHz   | WARC band; good for DX contacts                      |
| 10 m  | 28.0–29.7 MHz     | Can support long-distance and sporadic-E propagation |
| 6 m   | 50–54 MHz         | "Magic Band"; sporadic-E propagation                 |
| 2 m   | 144–148 MHz       | Most common VHF band for local/repeater use          |
| 70 cm | 420–450 MHz       | Most common UHF band for local/repeater use          |

## Practical mnemonics

- **Frequency and wavelength are inversely proportional**: `wavelength (m) ≈ 300 / frequency (MHz)`. A 2 m ham band signal is roughly 300/144 ≈ 2.08 m — checks out.
- **Lower frequency = longer range but less bandwidth**: HF can bounce off the ionosphere (skywave) for worldwide range on low power; VHF/UHF are mostly line-of-sight but carry far more data per second.
- ISM (Industrial, Scientific, Medical) bands — 2.4 GHz being the most familiar — are licence-free/unlicensed in most jurisdictions, which is exactly why Wi-Fi, Bluetooth, and microwave ovens all share it and interfere with each other.
