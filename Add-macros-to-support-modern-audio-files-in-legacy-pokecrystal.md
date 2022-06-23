This wiki page will provide a method for using modern audio files in older pokecrystal versions without the requirement to actually having to merge pokecrystal PRs and updating lots of files unrelated to music macros.

## Contents

1. Support for pokecrystal 12/28/2017 [b9a68fec2](https://github.com/pret/pokecrystal/commit/b9a68fec2589eb6969be63e6ed1eb3fca312c307) - 08/27/2019 [abee217](https://github.com/pret/pokecrystal/commit/abee217ce0e29331f1ac691fd1d4edeacf2295f9)

## Support for pokecrystal 12/28/2017 [b9a68fec2](https://github.com/pret/pokecrystal/commit/b9a68fec2589eb6969be63e6ed1eb3fca312c307) - 08/27/2019 [abee217](https://github.com/pret/pokecrystal/commit/abee217ce0e29331f1ac691fd1d4edeacf2295f9) 

To add support for modern audio files to work in pokecrystal from these versions all you need to do is add some new MACROs and modify a couple existing macros.

Edit [`macros/script/audio.asm`](https://github.com/pret/pokecrystal/blob/abee217ce0e29331f1ac691fd1d4edeacf2295f9/macros/scripts/audio.asm):

```diff
 vibrato: MACRO
 	db vibrato_cmd
 	db \1 ; delay
-	db \2 ; extent
+	IF _NARG > 2
+		dn \2, \3 ; extent, rate
+	ELSE
+		db \2 ; LEGACY: Support for 1-arg extent
+	ENDC
 ENDM

...

 volume: MACRO
 	db volume_cmd
-	db \1 ; volume
+	IF _NARG > 1
+		dn \1, \2 ; left volume, right volume
+	ELSE
+		db \1 ; LEGACY: Support for 1-arg volume
+	ENDC
 ENDM

...


+channel_count: MACRO
+IF !(0 < (\1) && (\1) <= NUM_MUSIC_CHANS)
+	fail "channel_count must be 1-{NUM_MUSIC_CHANS}"
+ENDC
+_num_channels = \1 - 1
+ENDM
+
+channel: MACRO
+IF !(0 < (\1) && (\1) <= NUM_CHANNELS)
+	fail "channel id must be 1-{NUM_CHANNELS}"
+ENDC
+	dn (_num_channels << 2), \1 - 1 ; channel id
+	dw \2 ; address
+_num_channels = 0
+ENDM
+
+stereo_panning: MACRO
+	db stereopanning_cmd
+	dn %1111 * (1 && \1), %1111 * (1 && \2) ; left enable, right enable
+ENDM
+
+note_type: MACRO
+	db notetype_cmd
+	db \1 ; note length
+	if _NARG >= 2
+		if \3 < 0
+			dn \2, %1000 | (\3 * -1) ; volume envelope
+		else
+			dn \2, \3 ; volume envelope
+		endc
+	endc
+ENDM
+
+volume_envelope: MACRO
+	db intensity_cmd
+	if \2 < 0
+		dn \1, %1000 | (\2 * -1) ; volume envelope
+	else
+		dn \1, \2 ; volume envelope
+	endc
+ENDM
+
+rest: MACRO
+	note 0, \1 ; length
+ENDM
+
+toggle_noise: MACRO
+	db togglenoise_cmd
+	if _NARG > 0
+		db \1 ; drum kit
+	endc
+ENDM
+
+drum_speed: MACRO
+	note_type \1 ; note_length
+ENDM
+
+drum_note: MACRO
+	note \1, \2 ; drum instrument, length
+ENDM
+
+transpose: MACRO
+	db pitchoffset_cmd
+	dn \1, \2 ; num octaves, num pitches
+ENDM
+
+pitch_slide: MACRO
+	db slidepitchto_cmd
+	db \1 - 1 ; duration
+	dn 8 - \2, \3 % 12 ; octave, pitch
+ENDM
+
+square_note: MACRO
+	db \1 ; length
+	if \3 < 0
+		dn \2, %1000 | (\3 * -1) ; volume envelope
+	else
+		dn \2, \3
+	endc
+	dw \4 ; frequency
+ENDM
+
+noise_note: MACRO
+	db \1 ; length
+	if \3 < 0
+		dn \2, %1000 | (\3 * -1) ; volume envelope
+	else
+		dn \2, \3 ; volume envelope
+	endc
+	db \4 ; frequency
+ENDM
+
+duty_cycle_pattern: MACRO
+	db sound_duty_cmd
+	db (\1 << 6) | (\2 << 4) | (\3 << 2) | (\4 << 0) ; duty cycle pattern
+ENDM
+
+pitch_sweep: MACRO
+	db soundinput_cmd
+	if \2 < 0
+		dn \1, %1000 | (\2 * -1) ; pitch sweep
+	else
+		dn \1, \2 ; pitch sweep
+	endc
+ENDM
+
+sfx_toggle_noise: MACRO
+	db sfxtogglenoise_cmd
+	if _NARG > 0
+		db \1 ; drum kit
+	endc
+ENDM
+
+sound_ret        EQUS "endchannel"
+duty_cycle       EQUS "dutycycle"
+pitch_offset     EQUS "tone"
+sound_loop       EQUS "loopchannel"
+sound_call       EQUS "callchannel"
+sound_jump       EQUS "jumpchannel"
+toggle_sfx       EQUS "togglesfx"
+sfx_priority_on  EQUS "sfxpriorityon"
+sfx_priority_off EQUS "sfxpriorityoff"
```

For documentation referring to the music commands in that commit, please refer to it's [music_commands.md](https://github.com/pret/pokecrystal/blob/abee217ce0e29331f1ac691fd1d4edeacf2295f9/docs/music_commands.md)