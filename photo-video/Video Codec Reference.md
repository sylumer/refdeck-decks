---
theme: default
version: 1.0
tags: [video, codec, compression, reference]
---

# Video Codec Reference

An overview of the more common video coders/decoders.

## Delivery codecs (lossy, for playback)

| Codec        | Compression approach                                                                               | Typical use                                                                                        | Quality/size trade-off                                                                                                       |
| :----------- | :------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------- |
| H.264 / AVC  | Block-based inter/intra prediction + DCT + CABAC entropy coding                                    | The universal baseline — web video, streaming, most cameras, still the safest compatibility choice | Good compression, decades of hardware decode support; largest files of the modern codecs for equal quality                   |
| H.265 / HEVC | Same family as H.264 but larger prediction blocks (up to 64×64) and more prediction modes          | 4K/HDR streaming, newer cameras and phones                                                         | ~40–50% smaller than H.264 at equal quality; slower to encode, patent licensing has slowed web adoption                      |
| VP9          | Google's royalty-free alternative to HEVC, similar block-based approach                            | YouTube's default for web delivery                                                                 | Roughly comparable to HEVC efficiency, free of licensing fees, well supported in browsers                                    |
| AV1          | Royalty-free, successor to VP9, built by the Alliance for Open Media (Google, Netflix, Meta, etc.) | Modern streaming (YouTube, Netflix) where encode time isn't the bottleneck                         | ~30% smaller than HEVC/VP9 at equal quality; historically the slowest to encode, hardware decode now common in newer devices |

## Production/mastering codecs (intra-frame, for editing)

| Codec            | Compression approach                                    | Typical use                                      | Quality/size trade-off                                       |
| :--------------- | :------------------------------------------------------ | :----------------------------------------------- | :----------------------------------------------------------- |
| ProRes 422 Proxy | Intra-frame only (every frame independently compressed) | Offline editing on modest hardware               | Smallest ProRes variant, visibly softer, not for finishing   |
| ProRes 422       | Intra-frame, 4:2:2 chroma                               | Standard editing/mastering workhorse             | Good balance of quality and file size for most productions   |
| ProRes 422 HQ    | Intra-frame, higher bitrate 4:2:2                       | Colour-critical work, broadcast delivery masters | Larger files, preserves more detail through grading          |
| ProRes 4444      | Intra-frame, 4:4:4 chroma, optional alpha channel       | VFX compositing, graphics with transparency      | Largest common ProRes variant, effectively visually lossless |
| DNxHD/DNxHR      | Avid's intra-frame equivalent to ProRes                 | Avid Media Composer workflows                    | Comparable role/trade-offs to ProRes                         |

**Why intra-frame for editing**: every frame decodes independently, so scrubbing, trimming, and frame-accurate seeking don't need to decode a chain of preceding frames the way a compressed inter-frame delivery codec does. That real-time responsiveness costs a lot of file size.

## Inter-frame vs. intra-frame, in one picture

Delivery codecs (H.264/HEVC/VP9/AV1) store most frames as *differences* from nearby frames (inter-frame prediction: motion vectors + residual detail), only occasionally storing a full "keyframe" (I-frame). This is what makes seeking sometimes stutter to the nearest keyframe, and why heavy motion compresses worse than a static shot — there's less to predict from.

```
I-frame (full)              P-frame (diff)
       ●━━━━━━━━━━━━▶●━━━━━━━━━━━━▶●━━━━━━━━━━━━▶●
              P-frame (diff)              I-frame (full)
```

Production codecs skip this entirely — every frame is its own "I-frame" — trading that compression efficiency for editing responsiveness.

## Quick pick

| If you need...                        | Reach for                                       |
| :------------------------------------ | :---------------------------------------------- |
| Smallest file, universal playback     | H.264                                           |
| Smallest file, modern devices, 4K/HDR | HEVC or AV1                                     |
| Royalty-free web streaming            | VP9 or AV1                                      |
| Smooth timeline editing/grading       | ProRes 422 (or 422 HQ for critical colour work) |
| Transparency / VFX compositing        | ProRes 4444                                     |
| Avid-based post-production pipeline   | DNxHD/DNxHR                                     |
