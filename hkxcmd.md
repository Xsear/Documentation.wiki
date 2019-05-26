**hkxcmd** converts [Havok](http://www.havok.com/) behavior files ([HKX]) into different formats and was originally developed for Skyrim by [figment](https://github.com/figment).

## Usage

Convert existing HKX file to a human readable XML file.

```
hkxcmd convert -v:XML -i 00123456.hkx -o 00123456.xml
hkxcmd convert -v:TAGXML -i 00123456.hkx -o 00123456.xml
```

Convert human readable XML file to HKX file.

```
hkxcmd convert -v:TAGFILE -i 00123456.xml -o 00123456.hkx
```

## Downloads

* [hkxcmd 1.4](http://www.nexusmods.com/skyrim/mods/1797/) [2.18 MiB]

## References

* [Bethsoft forum](http://forums.bethsoft.com/topic/1336657-rel-havok-animation-converter-thread-2/)
* [GitHub](https://github.com/figment/hkxcmd)