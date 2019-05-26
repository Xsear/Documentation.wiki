**ww2ogg** converts AudioKinetic Wwise RIFF (or RIFX) Vorbis ([[WEM]]) to standard OGG Vorbis files. Currently supports files from Assassin's Creed II, Army of Two: 40th Day, Mass Effect 2, and King of Fighters 12 for Xbox 360, as well as The Saboteur, Divinity 2, EVE Online, Mass Effect 2, Star Wars The Force Unleashed II for PC, Firefall and many others. Exports loop points as Vorbis comments for use with vgmstream (rename .logg).

This is known to compute the granulepos incorrectly, so if you are using a player (such as foobar2000) which relies on the granulepos, you may wish to use revorb to fix the output from ww2ogg.

## Usage

```
ww2ogg.exe audio.wem --pcb packed_codebooks_aoTuV_603.bin
revorb.exe audio.ogg
```

## Note

If using against an older version of Firefall files, such as Client 1297, the default codebooks need to be used instead of the additional packed ones.

## Downloads

* [ww2ogg v0.24](https://github.com/hcs64/ww2ogg/releases/download/0.24/ww2ogg024.zip) [332 KiB]

## References

* [Website](http://hcs64.com/vgm_ripping.html)
* [GitHub](https://github.com/hcs64/ww2ogg)