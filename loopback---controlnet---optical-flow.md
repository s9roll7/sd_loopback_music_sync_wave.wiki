### loopback + controlnet + optical flow (sample 5)
- Follow the steps in "loopback + controlnet (sample 2)" until just before Generate.  
- Make the following settings
- If [Interpolation Multiplier] is set, interpolated frames are generated at the end of video generation.
- Generate  
![optical_flow](https://github.com/s9roll7/sd_loopback_music_sync_wave/blob/main/imgs/optical_flow.png "optical flow")  
- A cache about flow is also generated in project_dir. Note that the cache is created for each [final fps = Frames per second x interpolation multiplier]. In other words, if you generate 24 in [Frames per second] and 1 in [interpolation multiplier], and then generate 8 in [Frames per second] and 3 in [interpolation multiplier], the cache has already been generated, so This will shorten the generation time.
