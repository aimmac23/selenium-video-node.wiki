## Compiling native dependencies

### WebM/VP8 encoder

- Download the video encoder codec from http://code.google.com/p/webm/downloads/list
- Install "yasm" compiler
- Build against a target: `./configure --target=x86_64-linux-gcc --enable-shared && make -j 4`
- Run the tests - `./test_libvpx` - some of them errored for me, not sure its an issue? (360 failures)

### WebM encoder

For whatever reason, this code isn't included in the above library:

`gcc webmenc.c third_party/libmkv/EbmlWriter.c -I . -shared -fPIC -o libmkv.so`

### YUV Library

We need this to convert from RGB Java screenshots to YUV images, which the encoder requires.

Follow the instructions at https://code.google.com/p/libyuv/wiki/GettingStarted
- Modify the "libyuv.gyp" file
    - In the 'targets' section, modify 'type' to be 'shared_library'
    - Comment out 'standalone_static_library'
    - Uncomment LIBYUV_USING_SHARED_LIBRARY (in 'defines' section)
- Re-run ` gclient runhooks` in the root gclient directory (one above the actual libyuv checkout)
- Proceed to compile step (which errors for me when linking test code), but you should find the generated library at "out/Release/lib/libyuv.so"