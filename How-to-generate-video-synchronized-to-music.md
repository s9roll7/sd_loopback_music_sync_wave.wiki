### How to generate video synchronized to music  
1. Preparing music file  
First, bring the music file. If you are not familiar with it, you may want to make it about 10 seconds long.  

<br>

2. Find the correct bpm for a music file  
(See [Here](https://www.audionetwork.com/content/the-edit/expertise/what-is-bpm-and-how-to-find-it) for a description of bpm.)  
If you know how to find bpm, please skip this section.  
   - Enter the path to the music file in the following location.  
   ![audio_file_path](https://github.com/s9roll7/sd_loopback_music_sync_wave/blob/main/imgs/audio_file_path.png "audio_file_path")  
   - Press [Run] at the following location  
   ![audio_analyzer_run](https://github.com/s9roll7/sd_loopback_music_sync_wave/blob/main/imgs/audio_analyzer_run.png "audio_analyzer_run")  
Now we know the bpm and exact length in milliseconds. But this bpm is almost certainly not accurate.  
Find the correct bpm by following these steps  
   - Enter the values you just calculated for [BPM] and [End Time] and 1 for [Beat Per Wave].
Cut off any fraction of a bpm.  
   ![wave_list_generator](https://github.com/s9roll7/sd_loopback_music_sync_wave/blob/main/imgs/wave_list_generator.png "wave_list_generator")  
   - Press [Generate]  
   - The waveform image is generated at the bottom, so download it locally and enlarge it  
   - Look at where the red line is drawn in the lower figure. This red line is the bpm interval.  
   ![bpm_ng](https://github.com/s9roll7/sd_loopback_music_sync_wave/blob/main/imgs/bpm_ng.png "bpm_ng")  
   - In this image, the red lines seem to be spaced too short. Decrease the value of [BPM] and press [Generate] again   
   - Repeat this procedure to find the [BPM] value that results in the following.  
   ![bpm_ok](https://github.com/s9roll7/sd_loopback_music_sync_wave/blob/main/imgs/bpm_ok.png "bpm_ok")  
   - Finally, press [Generate Test Audio] to play the generated audio file and check if the metronome sound and music are not out of sync.  
   ![generate_test_audio](https://github.com/s9roll7/sd_loopback_music_sync_wave/blob/main/imgs/generate_test_audio.png "generate_test_audio")  
   
<br>

3. Generate wave list along bpm
   - Enter the values obtained in the above procedure in the [BPM] and [End Time] fields.  
   - Set [Beat Per Wave] to 4 for now. This makes one wave as long as 4 beats.  
   - Press [Generate]  
   ![wave_list_generator](https://github.com/s9roll7/sd_loopback_music_sync_wave/blob/main/imgs/wave_list_generator.png "wave_list_generator")  
   - The automatically generated wave list is output to [Wave List] immediately below.  

<br>

4. Write prompt along the wave list
   - Copy the wave list to [Wave List (Main)] in the [img2img] tab.  
   - Enter the path of the music file in the [Sound File Path(optional)]  
   ![main_wave_list](https://github.com/s9roll7/sd_loopback_music_sync_wave/blob/main/imgs/main_wave_list.png "main_wave_list")  
   - write prompt in [Prompt Changes (Main)][Extend Prompt (Main)].Click on [Cheat Sheet] to see the format  
   - Also, by using @function, you can also write how to change along the shape of the wave  
```
in [Extend Prompt (Main)]
0,2,4::cat
1::(smile:1.0)
2::(smile:@wave_amplitude(0,1.0))
3-5::#vel_x(@wave_amplitude(0.05,0.2))
-1::__back_ground__, __animal__
```

<br>

5. How to check prompts  
Video generation takes a long time, so it is recommended to check the prompt before proceeding with the actual generation  
   - Enter the music file path as you did in "Find the correct bpm" and press the [Run] button in Audio Analyzer.  
   - Copy the wave list to the following location and enter the prompt you wish to check  
   ![prompt_test](https://github.com/s9roll7/sd_loopback_music_sync_wave/blob/main/imgs/prompt_test.png "prompt_test")  
   - Press [Prompt Test] to update the waveform image  
   - Note that the numbers are normalized for graphical display. This function is for viewing a rough shape.  
   - As an example, try the following prompt  
```
0,2,3::#vel_x(1)
```
   ![promt_test_ok](https://github.com/s9roll7/sd_loopback_music_sync_wave/blob/main/imgs/promt_test_ok.png "promt_test_ok")  
```
-1::#zoom(@wave_amplitude(@random(0.8,1.0),@random(1.3,1.6)))
```
   ![promt_test_ok2](https://github.com/s9roll7/sd_loopback_music_sync_wave/blob/main/imgs/promt_test_ok2.png "promt_test_ok2")  

<br>

6. Add sub wave list  
[Wave List (Sub)] is an additional wave list that does not affect denoising strength.  
It is recommended to use the wave list generated in [Beat Per Wave] 1 or the wave list generated in [Wave List(Generated from Onset Time)] in [Audio Analyzer]  

<br>
