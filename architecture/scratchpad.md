# SCRATCH PAD

- upload and store video files
- what needs to be done after uploading to storage?
- need to handle large files
- gate/authorize upload - PAR?
- process into lower resolutions for variable streaming quality
- process into various formats for different devices, apple may have different file format
- what is transcoding?
- processing of uploaded videos wll be an async job as it may take a while
- 5 developers and 6 months = 30 developer months (call it 25 dev months accounting for code freeze and time off)
- how much of this can be glued together with existing services?
  - with 25 dev months, better to not own transcoding and storage technologies if possible.
  - focus on business logic, security, compliance
- users in Canada and Europe have stricter consumer protection laws
  - data residency?
  - what data is collected?
  - opt in/out to tracking cookies
  - privacy
- mobile and desktop means mobile networks (flaky), and long duration (start/stop/resume) uploads
