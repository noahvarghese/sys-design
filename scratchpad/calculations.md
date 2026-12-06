# Calculations

## Daily active uploaders

- 1% - 5% of users will upload videos
  - 20,000 = (200 - 1000)
  - 50,000 = (500, 2500)
- 80% of uploaders will upload 1 video per day (0.8), 15% will upload 2 videos per day (0.3), 5% will upload 10 videos per day (0.5) for a total of 1.6 videos per uploader
- daily active uploads
  - per 20,000 DAU = (320, 1600)
  - per 50,000 DAU = (800, 4000)

## Throughput

- 4000 / 86400 = 0.0462962963 per second
- 4000 / 1440 = 2.778 uploads per minute

## Peak throughput

- Take throuput, multiply by 10x
- 2.778 \* 10 = 27.78 uploads per minute at peak
- 0.46 uploads per second at peak

## Video size

- Assume 4k resolution max
- Assume 4 hours max
- Assume 60fps max
- assume size per frame
  - h.264 0.21 Megabits - 0.42 Megabits
- 60 \* 4 \* 60 \* 60 \* 0.42 = 45 Gigabytes at largest
- At max 4000 uploads \* 45 gigabytes = 168 Terabytes a day

## Peak concurrent uploads

- 5G mobile speed is 100Mbps - 400Mbps, assume 100Mbps
- 100MBps = 12.5 MB/s
- 42GB / 12.5MB/s = 60 minutes to upload
- concurrent uploads = arrival rate \* duration
  - 0.5s \* 60 minutes = 1656 uploads in peak
- ingest bandwidth = 0.46 \* 42GB = 19.32GB/s
