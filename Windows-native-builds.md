Much suffering there is.

So far its has involved:
 - MinGW
 - http://win-builds.org
 - Some manual linking steps/workarounds

## LibVPX

Seems to be working fine, apart from erroring out when trying to strip the library variables. At this point we can take over the process by adding some code to the Makefile:

In the Makefile immediately after "define archive_template", add this to the top of the rule:

`
@echo "   [HACK] libvpx.dll" \
$(qexec)$$(CC) $$? -o libvpx.dll -shared
`

NOTE: Each line above should start with a TAB character

## LibMKV

Use this command:

`gcc webmenc.c third_party/libmkv/EbmlWriter.c -I . -shared -o libmkv.dll -lvpx -L .`

## LibYUV

Follow the Linux instructions, but instead of using the "ninja/gyp" system to compile things, Follow the Linux instructions using Make. When the code is compiled, run:

gcc -o libyuv.dll \`ls source/*.o\` -shared

Which will re-use the compiled files.

## Compiling native code interface

Very similar, but also link against the other generated libraries.