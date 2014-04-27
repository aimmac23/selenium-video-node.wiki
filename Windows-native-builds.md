Much suffering there is.

So far its has involved:
 - MinGW
 - http://win-builds.org
 - Some manual linking steps/workarounds

## LibVPX

Seems to be working fine, apart from erroring out when trying to strip the library variables. At this point we can take over the process with:

`dlltool -l libvpx.dll libvpx_g.a --export-all-symbols`

## LibMKV

Use this command:

`gcc webmenc.c third_party/libmkv/EbmlWriter.c -I . -shared -fPIC -o libmkv.dll -lvpx -L .`

We could probably omit "-fPIC"