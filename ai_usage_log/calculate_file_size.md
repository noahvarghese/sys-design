# AI Usage Log Entry

## Question

how to calculate average and max file size for video upload service

## Source

Google search ai overview

## Time accessed

Thursday December 3 9:18 am

## Answer

Average File Size Formula

Calculate average file size from total bitrate and duration:
\(\text{File\ Size\ (MB)}=\frac{(\text{Video\ Bitrate}\_{\text{avg}}+\text{Audio\ Bitrate})\times \text{Duration\ (seconds)}}{8}\)
• Example: A 2-minute (120s) video at 10 Mbps video + 0.192 Mbps (192 kbps) audio is (10.192 × 120) ÷ 8 ≈ 152.88 MB.
• Overhead: Add roughly 2%–5% for container metadata (MP4/MOV) and variable bitrate (VBR) spikes.
• Fleet/service average: Average the sizes of a representative sample of expected uploads (by resolution, codec, and length) or multiply average duration by average bitrate.
You can test different bitrates and durations using the [AdManage Video File Size Calculator](https://www.google.com/goto?url=CAESZgHEIkXXeyBAzXHm4ZiwrMinINQl9ifnxAPdDAx6oksve7cnXkg9E3JyP2MDwL5pjZ5nyOJ0EZsp2p81HLjjT22ZFAMDUQ4KThFUjlhc3rcFlCARPXjO_Xh1qbh-52NWFyDQMYRZsg).

Max File Size for Capacity & Limits

Set your maximum upload limit based on both product/business rules and storage/bandwidth capacity:

1. Worst-case upload formula: Plug in your longest allowed duration, highest supported resolution/fps, and highest allowed bitrate (plus ~5%–10% buffer for VBR peaks and container overhead).
2. Product & platform caps: Decide whether you want to allow massive files (like YouTube's 256 GB / 12-hour ceiling) or enforce strict limits to save bandwidth, storage, and transcoding time.
3. Infrastructure safety margin: Size storage buckets, multipart upload timeouts, and CDN/origin buffers for peak concurrent uploads at your max file size, not just the average.
