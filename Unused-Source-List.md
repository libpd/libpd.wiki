Unused Source Files
===================

For completeness, here is a list of the following Pure Data "vanilla" source files **not** used in libpd.
This is useful if you need to build libpd manually and only want to include the sources in `libpd_wrapper`, `pure-data/src`, and `pure-data/extra`.

**unneeded audio apis**  
src/s_audio_alsa.h  
src/s_audio_alsa.c  
src/s_audio_audiounit.c  
src/s_audio_esd.c  
src/s_audio_jack.c  
src/s_audio_mmio.c  
src/s_audio_oss.c  
src/s_audio_pa.c  
src/s_audio_paring.h  
src/s_audio_paring.c  

**unneeded midi apis**  
src/s_midi_alsa.c  
src/s_midi_dummy.c  
src/s_midi_mmio.c  
src/s_midi_oss.c  
src/s_midi_pm.c  
src/s_midi.c  

**unneeded fft library interfaces**   
src/d_fft_fftw.c  

**windows-specific main function**  
src/s_entry.c

**unneeded external programs**  
src/s_watchdog.c  
src/u_pdreceive.c   
src/u_pdsend.c  

**extra**  
extra/pd~/binarymsg.c\*

---

\* binarymsg.c is directly included in pd~.c, it should not be built and linked directly.
 