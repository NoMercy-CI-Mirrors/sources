# sources

Every source the [NoMercy FFmpeg](https://github.com/NoMercy-Entertainment/nomercy-ffmpeg) build downloads. Each source is one release here, and the build uses a file only if its SHA-256 is the one written in the build file. The release notes of each say where the file came from and when.

The four NoMercy sources (`ffmpeg-beatdetect`, `ffmpeg-keydetect`, `ffmpeg-stemsplit`, `omnidrive`) are the exception: the build takes their newest release, so its files hold no SHA-256 for them; the release here is put up when one of them is released.

How a new version gets here: `tools/mirror-sources/README.md` in the NoMercy FFmpeg repository.

## Git sources

`<release>.tar.gz` holds the directory that the build's `git clone` of that version gave, `.git` included, with the submodules the build needs, under `<release>/`. The commands that made it are in the release notes. A release whose name ends in a commit was taken from a branch or a bare commit, not from a tag.

| release | origin | commit | sha256 of `<release>.tar.gz` |
|---|---|---|---|
| amf-1.5.2 | <https://github.com/GPUOpen-LibrariesAndSDKs/AMF.git> | `eadd00804d5f` | `d9bee7958216cfed7b108d89dcb12181df2d3cf03c2ce3a77d161bf897284de0` |
| avisynth-3.7.6 | <https://github.com/AviSynth/AviSynthPlus.git> | `523370a39933` | `a41ef14ed43deb311f93b7fd86c5acc91a1c1039cec94ebfca6309087dc11264` |
| cairo-1.18.6 | <https://github.com/NoMercy-CI-Mirrors/cairo.git> | `018b3424a10e` | `743eb4baad847e4590c87c904f105e7102bc27379aaea1f8d3f70f2572bff38d` |
| cairo-1.18.6-darwin | <https://github.com/NoMercy-CI-Mirrors/cairo.git> | `018b3424a10e` | `212f19e0e6d9fff54f12726936edde3936344bacb54556228aa1a5aca14fe3df` |
| chromaprint-1.6.2 | <https://github.com/acoustid/chromaprint.git> | `3b38c100022b` | `53dd0e6bf8e87b58248925ea1404a7622a65abf5024d8abca70d8f7487f0ebdd` |
| espeak-ng-1.52.0 | <https://github.com/espeak-ng/espeak-ng.git> | `4870adfa25b1` | `ec495f86f7bdbdce7a8fd94c3ef9b0162c5b833c78c3b00830bbb0e028eb7aa3` |
| ffnvcodec-13.0.19.1 | <https://github.com/FFmpeg/nv-codec-headers.git> | `88fee5c37318` | `45355cd475c55a8cb23d858fdddccf03fee616d9e260f1296924f8994537cb1c` |
| fontconfig-2.18.4 | <https://github.com/NoMercy-CI-Mirrors/fontconfig.git> | `fbe1d59967aa` | `659200e6fc725d70a32889f0a7330bdfc8967c100e16c8446af1be10c201231e` |
| frei0r-3.7.1 | <https://github.com/dyne/frei0r.git> | `6156f2ed78d7` | `e024b4f7bab2bb168f60fe466e18086b8e18b2b609ef46e3433bdba490f9bd85` |
| frei0r-3.9.1 | <https://github.com/dyne/frei0r.git> | `ae2957025c23` | `119ee850340355c6725c09c041d36b69fa7e48bd591f4ed9d855267810bb9ca4` |
| gdk-pixbuf-2.44.8 | <https://github.com/NoMercy-CI-Mirrors/gdk-pixbuf.git> | `0bd66153abb6` | `4000b5ddda59711b452a7ebc00e085783292571b4fc11376d96f207c1cb9afc2` |
| gdk-pixbuf-2.44.8-darwin | <https://github.com/NoMercy-CI-Mirrors/gdk-pixbuf.git> | `0bd66153abb6` | `9c407533bffd631910237e2a31de20261f10d184e29791a82e12d6cb343cac94` |
| glib-2.90.2 | <https://github.com/NoMercy-CI-Mirrors/glib.git> | `ba72ed0b1887` | `80e79c7104bc00bc615c06978134891ac24fd6be6cc6c655639794afc7d3ecaf` |
| glib-2.90.2-darwin | <https://github.com/NoMercy-CI-Mirrors/glib.git> | `ba72ed0b1887` | `98dec6f63c37570b830ec1bb724819b4a1fe766b05f4303b1f34119de962ae77` |
| harfbuzz-15.2.0 | <https://github.com/harfbuzz/harfbuzz.git> | `ed51d202cfd0` | `838748cd1304ed506440d087c13849d2ad941fcfdf79453e14f1e80d8adfe5a6` |
| leptonica-1.87.0 | <https://github.com/DanBloomberg/leptonica.git> | `13275a278eb5` | `335db0cb5b1571696ea9c2d91f6a7b2c8f32b3c23bf413ebd6eb39b2972cd198` |
| libaacs-0.11.1 | <https://github.com/NoMercy-CI-Mirrors/libaacs.git> | `915e63c2caa6` | `79ddb23ef038716a7d55cc6e4c27058acbc03c31b0bb9c7f0f144dc310ea82ad` |
| libaom-3.15.3 | <https://github.com/NoMercy-CI-Mirrors/aom.git> | `b141d9c45db2` | `c444f50600444bdb41a1c3f8dba570d3ca8a51d042397148370f8412391930f5` |
| libass-0.17.5 | <https://github.com/libass/libass.git> | `4a05d8127f52` | `259ee327ca28e6bd8bd6bf483a8388aedd597e5419b8c824eeb710a3ac1bb414` |
| libbdplus-0.2.0 | <https://github.com/NoMercy-CI-Mirrors/libbdplus.git> | `98a4ba110406` | `b6df2bfc82357c5918f7e1d87d12a26e6e70faa23fd82e19e355969e7060e22d` |
| libbluray-1.5.2 | <https://github.com/NoMercy-CI-Mirrors/libbluray.git> | `9a9f9c7c10c9` | `d2169996f96f910c3009f8097eb0955e30b74a9f779a38da614ce26760c870bd` |
| libcdio-2.4.0 | <https://github.com/libcdio/libcdio.git> | `ee2f9e380e34` | `fc55d74d924cec3d676eeabbb93e7f5a8b22046aef76e106cc6f16536bb57f01` |
| libcdio-paranoia-10.2-2.0.2 | <https://github.com/libcdio/libcdio-paranoia.git> | `9086b36d2b43` | `a5f41e77d05da0564b35bb8df89bd62fb93f568d7acb45d1fb386068f10178ae` |
| libdav1d-1.5.5 | <https://github.com/NoMercy-CI-Mirrors/dav1d.git> | `6c7bee685677` | `7a8735ae171312e33962d5413f2f4a925467146838bf762f5b639942e69ab21a` |
| libdavs2-1.7 | <https://github.com/pkuvcl/davs2.git> | `b06d7585620f` | `160542a9f84e18a0321e0cd6829d0955225ab1e7034fc3e0fd27dadf3e604dff` |
| libdrm-2.4.134 | <https://github.com/NoMercy-CI-Mirrors/drm.git> | `e984d448b8b1` | `191c8a964a7c695c775abf074f9dfee3631f89345073265de6b1bbcc9e554944` |
| libdvdcss-1.6.0 | <https://github.com/NoMercy-CI-Mirrors/libdvdcss.git> | `9de0528e142d` | `34d6f8226e17744a198c4a9d0e47cac627228a0ab2c2fea8a9ef0d0c8d177320` |
| libdvdnav-7.0.0 | <https://github.com/NoMercy-CI-Mirrors/libdvdnav.git> | `38238caf599d` | `e85119a448d53d121b82dbaae3c20677a196b766c65be3b2296b14fc17a75b6d` |
| libdvdread-7.1.1 | <https://github.com/NoMercy-CI-Mirrors/libdvdread.git> | `8e43bfea6cc7` | `9f225be8e71dad49a6ddbadc8bc0cb1df97088880af129d0f1b665d4a9dafe16` |
| libgcrypt-1.12.4 | <https://github.com/gpg/libgcrypt.git> | `9a53b01742be` | `1723e3929c042d7ab2f99c24a3a6f5efee0cc52532fe8f6fe1b92ebf17d65b6e` |
| libgcrypt-1.12.5 | <https://github.com/gpg/libgcrypt.git> | `d0aa72e24911` | `5217524bf0c05f3cca5bf0b7fd29157282a6146fe7ae4bfd6b8ba182744785a3` |
| libgpg-error-1.62 | <https://github.com/gpg/libgpg-error.git> | `af08f307e6d1` | `6a7dac1f80990732ef2150eadfd72b55f63420ac4307493b79b8f39641912726` |
| libjpeg-turbo-3.2.1 | <https://github.com/libjpeg-turbo/libjpeg-turbo.git> | `7b4993786d85` | `cb507bf7a519a1503bb0e3b6d7258409c05b7b2513eb4a4f15e41a502c064f72` |
| libjxl-0.13.0 | <https://github.com/libjxl/libjxl.git> | `5a7da8344721` | `f1dbe291d60c022dad0f37e0dfbfd8ac53b240ea42405935f92712a16a6a653f` |
| libogg-1.3.6 | <https://github.com/xiph/ogg.git> | `be05b13e98b0` | `8ee7f9dff7bae440a44422c1b65e4416a871089e375a282b8f42d0ccb078e9b1` |
| libpciaccess-0.19 | <https://github.com/NoMercy-CI-Mirrors/libpciaccess.git> | `38e6f15f839f` | `8490a29610d32abcbc74cde5049aec0201e73e5cf4b02837a8c667542db979d5` |
| libplacebo-7.387.0 | <https://github.com/NoMercy-CI-Mirrors/libplacebo.git> | `275f7dea2792` | `23bb96303d75905be6d67983e0bd1a0f54b70cf97a68afd8bf863f51a987ca95` |
| librav1e-0.8.1 | <https://github.com/xiph/rav1e.git> | `1fe82de02510` | `e08663514f3ac79b35b9aafeede380ae963f37c442ee389e2b5f2168177ec697` |
| librsvg-2.63.4 | <https://github.com/NoMercy-CI-Mirrors/librsvg.git> | `0c074d0a25ad` | `473d57d9d42ba691cfafe7e1b2562569de2b6014854dab2ffb94fd8e4aaf421e` |
| librsvg-2.63.4-darwin | <https://github.com/NoMercy-CI-Mirrors/librsvg.git> | `0c074d0a25ad` | `04bac9c7d938cbcf56b20a4d6ddf1fbb0da8c2b28ae087ef4ed24f3da1cf7669` |
| libsamplerate-0.2.2 | <https://github.com/libsndfile/libsamplerate.git> | `c96f5e3de9c4` | `8c6d71614621351704f2a7bf6419f800de6fe3575d1e8ff5ea1cbf7faf745f8d` |
| libsrt-1.5.7 | <https://github.com/Haivision/srt.git> | `899348d8318e` | `bb3c6308ffccbe651a26cec714c86ecef0a17e587dc4af83b8f69d0bca2d901e` |
| libsvtav1-4.3.0 | <https://github.com/NoMercy-CI-Mirrors/SVT-AV1.git> | `e3d63405f9ba` | `fd22f89d52528d361270b63ab415a05bcb2ebae7b990ec69911c0553aa73ed82` |
| libtesseract-5.5.5 | <https://github.com/tesseract-ocr/tesseract.git> | `4292f6890aa8` | `c44fb0f88c0a4e0e6f70b6b415bb47f0442ccc8b9c99248038267f18602a49ff` |
| libtheora-1.2.0 | <https://github.com/xiph/theora.git> | `8e4808736e9c` | `6253fb533d78f058b404e960207df3e0981ddbb1f06c94e8feb6d5b9fbd642f8` |
| libtiff-4.7.2 | <https://github.com/NoMercy-CI-Mirrors/libtiff.git> | `d01a94be176f` | `17fa5f4ac0141a1c988623f92329e0cede65899206a82ba6cd64a44ddb2b78eb` |
| libudfread-1.2.0 | <https://github.com/NoMercy-CI-Mirrors/libudfread.git> | `c3cd5cbb0979` | `cbc652926ce24a86b4ecebf94cc518271cf43fe9b42d8d36c3c91fd452f43e7c` |
| libva-2.24.1 | <https://github.com/intel/libva.git> | `710eb465c627` | `e0b7a20f9f5db4f78eeedc2c79a67166e0a5c2795b213d5a2d8d50b461ab1f24` |
| libvmaf-3.2.1 | <https://github.com/Netflix/vmaf.git> | `f85a853692a8` | `e2a3405eefeb3eb21fcede67233463b65fb16349b4c6139b2750a63d8b957c9d` |
| libvorbis-1.3.7 | <https://github.com/xiph/vorbis.git> | `0657aee69dec` | `ecb146ff5cac2fbbc78ee0d1af4e037598cee78cbae977595ec057e4c0399751` |
| libvpl-2.17.0 | <https://github.com/intel/libvpl.git> | `d77f9195cf49` | `f6ebaca085ff29a389407858e4160a31720e007fb3956c96344672f99f346487` |
| libvpx-1.17.0 | <https://github.com/NoMercy-CI-Mirrors/libvpx.git> | `6df3ec345578` | `cbd66fdc459b056fee22526b8689d96d8823bd0b63c198e45430ea3b95e64a8e` |
| libx11-1.8.14 | <https://github.com/NoMercy-CI-Mirrors/libx11.git> | `b8d5a7046a98` | `2faa5824602d27c6187bd0f00fad0821d82ba0cb9551af5a73cd7e98a1b11b3d` |
| libxavs2-1.4 | <https://github.com/pkuvcl/xavs2.git> | `eae1e8b9d124` | `4004c7808a0f999b70ff9aa412f6a3bb709187ae50ed1d30e42e1e226da53281` |
| libxcb-1.17.0 | <https://github.com/NoMercy-CI-Mirrors/libxcb.git> | `622152ee42a3` | `a7db0a2266a11f68dae16149905c8af618fc7ad7e582ab5a598237d93a2cf52c` |
| libxcursor-1.2.3 | <https://github.com/NoMercy-CI-Mirrors/libxcursor.git> | `8ae6cf61b18e` | `d05a0445892200b892edf3f0e578518270e6551e531d50960e61c186868825a1` |
| libxfixes-6.0.2 | <https://github.com/NoMercy-CI-Mirrors/libxfixes.git> | `70d5b0e37f8a` | `d7e2ecbe4a6b3574d5060079824d13ca96eb76bc0d095a28f42a8511d1f300cd` |
| libxi-1.8.4 | <https://github.com/NoMercy-CI-Mirrors/libxi.git> | `9ea632ab9dce` | `a7d962c17a6b063b23c619ee9cf227538c85209e72ce64ae0b8d5e0f597649b0` |
| libxinerama-1.1.6 | <https://github.com/NoMercy-CI-Mirrors/libxinerama.git> | `cc4ac9cf36fd` | `0c36a766f28590aa341e3641239d8598f465f6fd7df77d6459546b11b1c48eb3` |
| libxml2-2.15-96498992efa4 | <https://github.com/GNOME/libxml2.git> | `96498992efa4` | `a253a8c0888cbdbf9151c77a5d0526f48294e378f5bc35070927f89e5948bf5d` |
| libxrandr-1.5.5 | <https://github.com/NoMercy-CI-Mirrors/libxrandr.git> | `540c3ceef2be` | `7f05ffecb8a8d6c2953bf796a87ef828c362b144ea97117f904e4546de081112` |
| libxrender-0.9.13 | <https://github.com/NoMercy-CI-Mirrors/libxrender.git> | `f30d654658eb` | `b8837215eae1646da15c656e0416d6a151018ad85e6fc66483aca10a5b57ac51` |
| libxscrnsaver-1.2.5 | <https://github.com/NoMercy-CI-Mirrors/libxscrnsaver.git> | `60c957ba8a72` | `c561f9747bd3b2c89ec52696320723e07c508362d71e482ce88f105f0b32a8c0` |
| libxtrans-1.6.0 | <https://github.com/NoMercy-CI-Mirrors/libxtrans.git> | `cf05ba4a10c9` | `222ce8bb3a1430962a4e9255f23ff777e5c75cb7f859902af338e4ab3ad908a9` |
| libxxf86vm-1.1.7 | <https://github.com/NoMercy-CI-Mirrors/libxxf86vm.git> | `7f200bf00e3e` | `7d7981ee5a03e67930741f7d7b643cc68ead8d10d41202a61afb3e48d150426d` |
| omnidrive-0.1.0 | <https://forgejo.phillippepelzer.me/FiLL/omnidrive.git> | `53d2a96a1c75` | `747f85f95b597f516081c5d317bb24f3a43257c7d9059efcbc5160730d70ade4` |
| openapv-1.1.3.0 | <https://github.com/AcademySoftwareFoundation/openapv.git> | `b4ff69856b4c` | `0b4f71b6a9662fa737df2fd84ffdb1ec45ca69a20552f815dd2e5a99887dcae1` |
| openblas-0.3.34 | <https://github.com/OpenMathLib/OpenBLAS> | `e0166008be8e` | `86a54975024ad77cd40abfe17cb8ae7c4b43a28cba4f021f9d91cce49a1cc72d` |
| opencl-headers-30bc20a8e904 | <https://github.com/KhronosGroup/OpenCL-Headers.git> | `30bc20a8e904` | `5466af39afbedf5f0215c33d12dc438e12de053f69da2ca822cc37187bba7679` |
| opencl-icd-loader-5192c84f8059 | <https://github.com/KhronosGroup/OpenCL-ICD-Loader.git> | `5192c84f8059` | `29e5aed0d0a21b58412796b7610a30998b6b38f7962c411506dde5e292bba61c` |
| openjpeg-2.5.4 | <https://github.com/uclouvain/openjpeg.git> | `6c4a29b00211` | `30d31b3b720c95887b02a87591a39e96af59ee34619862ea23ea75467f30a218` |
| opus-1.6.1 | <https://github.com/xiph/opus.git> | `22244de5a79b` | `707a7ed226726c77a5331feda89d5e39fe43c9955cec1147a9e7703cc35a35d7` |
| osxcross-ce3a5af97ea1 | <https://github.com/tpoechtrager/osxcross.git> | `ce3a5af97ea1` | `e011ae57a94b7f36569f7e3f4adf57d2f16b593cc94b6e434784519d5643dfea` |
| pango-1.58.2 | <https://github.com/NoMercy-CI-Mirrors/pango.git> | `d360f14004e4` | `1e18254b1e56004fbfbdf554aa01dfd0f9be8eb12c79bc32afc9034938027a15` |
| pango-1.58.2-darwin | <https://github.com/NoMercy-CI-Mirrors/pango.git> | `d360f14004e4` | `d819eae9edf5256b7150a7139fe1bc7ed5503d4e937de381fc7e0f8238b63c81` |
| pango-1.58.3 | <https://github.com/NoMercy-CI-Mirrors/pango.git> | `61c582cf16f8` | `9e08bfad6333ecad3e33fc07a606e05052f3ffd854350bbb3e5bd4559be7a4d6` |
| pango-1.58.3-darwin | <https://github.com/NoMercy-CI-Mirrors/pango.git> | `61c582cf16f8` | `8443c529422b094df73f291c0455608b6bfc9999e4e492766d017930e1f94e8b` |
| pcre2-10.49 | <https://github.com/PCRE2Project/pcre2.git> | `6f9d7c137326` | `c957836f27db18fabdf0b9179f181407cfb955808c3d4f32c8e5e3b6a3ddd5af` |
| pcre2-10.49-darwin | <https://github.com/PCRE2Project/pcre2.git> | `6f9d7c137326` | `b6cb4b37a9184202dc365eea3b3f73a1d0e80b8539086450d705d93a7881b08d` |
| pcre2-10.50 | <https://github.com/PCRE2Project/pcre2.git> | `0553d50c83f3` | `ac1ed42791f39f209b955f5773ffe638cbf72680db8cde370bae531b20f5dd9e` |
| pcre2-10.50-darwin | <https://github.com/PCRE2Project/pcre2.git> | `0553d50c83f3` | `7c61485dd48eee09caaa8c497a2765217107f0c704cabed5164e1fd13733deaf` |
| pixman-0.46.4 | <https://github.com/NoMercy-CI-Mirrors/pixman.git> | `9cc163c9da0f` | `a69fe612f71e1d1af2d87b04b09a3ff4490706ec7e67e69bbef6b8f7baf45877` |
| pixman-0.46.4-darwin | <https://github.com/NoMercy-CI-Mirrors/pixman.git> | `9cc163c9da0f` | `50bf977a728d5555230635675e30cbb7d80adcab89544546c681fb70323b7053` |
| pulseaudio-17.0 | <https://github.com/NoMercy-CI-Mirrors/pulseaudio.git> | `1f020889c9aa` | `0aa8d832af591053c607b6cb8a24d70dd2eaf1f19a670927770b466250b42632` |
| rubberband-4.0.0 | <https://github.com/breakfastquay/rubberband.git> | `1d95888bec3a` | `4eb83e873efa78cb59856ecd47095b0819687b916f2d7cdba56a4e2476e38d32` |
| sdl2-2.32.10 | <https://github.com/libsdl-org/SDL.git> | `5d249570393f` | `a027cd2738dbb70b4d0f090fcadf649ed222dcdb0ad4c7df69d8b1879b45fe04` |
| shaderc-2026.4 | <https://github.com/google/shaderc.git> | `b64fd42c4a2a` | `a5700c2e2361ba7a55ef5212b938576c30cd2d92c66f65e6f5c3e6e655c7eca1` |
| shaderc-2026.5-19dcc644e314 | <https://github.com/google/shaderc.git> | `19dcc644e314` | `c1bc4871296c3705c9d90b154d7bcea012d3c2d61561cfa6bccf7c9797c3a880` |
| snappy-1.3.1 | <https://github.com/google/snappy.git> | `9c28114a3886` | `a6ff63bd20e58987bc813ec8c717dcbb0fc82afc261dfa3f4b0b7532fced2654` |
| soxr-0.1.3 | <https://github.com/chirlu/soxr.git> | `945b592b7047` | `383f5d2e0aec830530a3add1c650c4d2a6537b04e091ece29996b1df9f3846ec` |
| spirv-cross-f11ba9f0b21b | <https://github.com/KhronosGroup/SPIRV-Cross.git> | `f11ba9f0b21b` | `255152fba7df8210b5740893acc0cf1f867c438da1cdcc8ae0ab08c5d174a240` |
| twolame-0.4.0 | <https://github.com/njh/twolame.git> | `bec406999647` | `036a87e3ba14e06790eee1036be427bc294839c53dfe3090ca474e54390b4d10` |
| vulkan-headers-1.4.369 | <https://github.com/KhronosGroup/Vulkan-Headers.git> | `d277a0a3cda9` | `52f17fcae9f1db668bd45318e10c59c181365809da8d8cc7cca67381ffa81885` |
| vulkan-headers-1.4.370 | <https://github.com/KhronosGroup/Vulkan-Headers.git> | `ca4ece439712` | `9bda11840c629608387b9fd544b199557411a11282467013bd2bdc3d1b966ef1` |
| vulkan-headers-1.4.371 | <https://github.com/KhronosGroup/Vulkan-Headers.git> | `27673755cc88` | `52641f51164f7588b64a65a7bd1eda98d5743fe01f9b4c64b7641378ac5ac115` |
| whisper.cpp-1.9.6 | <https://github.com/ggml-org/whisper.cpp.git> | `96ec4d9823e9` | `7d180f0a20b085de4a39394441c8dee10bc68df648240576e424106f92b9fdea` |
| x264-stable-b35605ace3dd | <https://github.com/NoMercy-CI-Mirrors/x264.git> | `b35605ace3dd` | `c0302bebe128cc7c8db5b81918372e8192f7c6828e6a59689f5a8239885e5591` |
| x265-4.2 | <https://github.com/NoMercy-CI-Mirrors/x265_git.git> | `e444744c0397` | `ad0786df9f8bb04db0a619a4dca63974ad5c3354d51ce218e2b228b17537b977` |
| xcbproto-1.17.0 | <https://github.com/NoMercy-CI-Mirrors/xcbproto.git> | `77d7fc04da72` | `d15686a1f2135352dcdbee5e64f236ec6cd06767195971df0b444ce414770800` |
| xproto-2026.1 | <https://github.com/NoMercy-CI-Mirrors/xorgproto.git> | `6d3907b6d5dc` | `0dde6f77e1e772c97023bf7189eb9a91242b8a4910627187f474958dbfc496ce` |
| zimg-3.0.6 | <https://github.com/sekrit-twc/zimg.git> | `f819b14e8f39` | `52e5768af0f8d8e78e5f4f2a59e16f9459df3da7fb19e45e84e2eb4ae60fc8a6` |
| zlib-1.4 | <https://github.com/madler/zlib.git> | `99623ef70973` | `42fcc52bc130e5a41ac48783bbf03b286dc3a8d21babb7eae5d80572f5e851f8` |
| zvbi-0.2.46 | <https://github.com/zapping-vbi/zvbi.git> | `34bb6f660c5c` | `a1e9ce367185cbd69e123834a8e25c783a6bb5c8baad9bce8e66c94088b781d7` |

## Upstream files

Unmodified files, under their original names.

| release | file | origin | sha256 |
|---|---|---|---|
| expat-2.11.0 | expat-2.11.0.tar.gz | <https://github.com/libexpat/libexpat/releases/download/R_2_11_0/expat-2.11.0.tar.gz> | `b3e3fcbb629e4d357a9cc0af5b146b85959bcf1cefe87e529d2c0a9234be737f` |
| fdk-aac-3.0.0 | fdk-aac-3.0.0.tar.gz | <https://github.com/mstorsjo/fdk-aac/archive/v3.0.0.tar.gz> | `8538ea8f0f9915e460c106a13e1866a9e13c7ee48c1b67d0b2cf7b4e8159bd1a` |
| ffmpeg-9.0 | ffmpeg-9.0.tar.bz2 | <https://ffmpeg.org/releases/ffmpeg-9.0.tar.bz2> | `ce84a9d01766eacd271bef8fa6447593ccc691801b48ac4e7b9dc90a9483a422` |
| ffmpeg-9.0.2 | ffmpeg-9.0.2.tar.bz2 | <https://ffmpeg.org/releases/ffmpeg-9.0.2.tar.bz2> | `ee80a25a5621df84498cef46917be87eab3b4f01951e85c2c7cbe5c94914ee70` |
| ffmpeg-9.1 | ffmpeg-9.1.tar.bz2 | <https://ffmpeg.org/releases/ffmpeg-9.1.tar.bz2> | `1ba978f21a9cdf3506a98afb6b410f62c42a7225b08952ff437204156dfe7bef` |
| ffmpeg-beatdetect-1.5.0 | af_beatdetect.c | <https://forgejo.phillippepelzer.me/FiLL/ffmpeg-beatdetect/src/tag/v1.5.0/src/af_beatdetect.c> | `2df9d40ff14a21fe2a978135fb6a6bccb6bbb2bea60543aec7ee13badea9fb08` |
| ffmpeg-beatdetect-1.6.0 | af_beatdetect.c | <https://forgejo.phillippepelzer.me/FiLL/ffmpeg-beatdetect/src/tag/v1.6.0/src/af_beatdetect.c> | `a36bd4edfb13261552cbe8f4d62e7c71488066a8573fbae4c635db736a1a266d` |
| ffmpeg-beatdetect-1.7.0 | af_beatdetect.c | <https://forgejo.phillippepelzer.me/FiLL/ffmpeg-beatdetect/src/tag/v1.7.0/src/af_beatdetect.c> | `4397a4da8ee8acc7bb5033f10d337eb099fd990457195c5b4f07b95923c5ab75` |
| ffmpeg-beatdetect-1.9.0 | af_beatdetect.c | <https://forgejo.phillippepelzer.me/FiLL/ffmpeg-beatdetect/src/tag/v1.9.0/src/af_beatdetect.c> | `d3738328277fa907c2277e4857abdf5abdd2f343a381050e8204e1d07270df44` |
| ffmpeg-keydetect-1.6.0 | af_keydetect.c | <https://forgejo.phillippepelzer.me/FiLL/ffmpeg-keydetect/src/tag/v1.6.0/src/af_keydetect.c> | `c845ef45071f2e1a9df8d6aa9ebdff43da8d0675c05a6e73ecc2f4188f015fb5` |
| ffmpeg-keydetect-1.8.1 | af_keydetect.c | <https://forgejo.phillippepelzer.me/FiLL/ffmpeg-keydetect/src/tag/v1.8.1/src/af_keydetect.c> | `349fda22fe4065804f9df2c95425a240353b765519365d3f4ed4578c642147e3` |
| ffmpeg-stemsplit-2.0.2 | af_stemsplit.c | <https://forgejo.phillippepelzer.me/FiLL/ffmpeg-stemsplit/src/tag/v2.0.2> | `3b16213becfdd3a37ba3175bdba71567f5bf4406e682eee079920ff58fd570d7` |
| ffmpeg-stemsplit-2.0.2 | ffmpeg-stemsplit-71f9dbb.tar.gz | <https://forgejo.phillippepelzer.me/FiLL/ffmpeg-stemsplit/src/tag/v2.0.2> | `d5625c3ee9e5ee711e719d6078a06d1cbf8f8e337453652e2f725cd2d0e764db` |
| fftw-3.3.11 | fftw-3.3.11.tar.gz | <http://www.fftw.org/fftw-3.3.11.tar.gz> | `5630c24cdeb33b131612f7eb4b1a9934234754f9f388ff8617458d0be6f239a1` |
| freebsd-base-14.3 | base.txz | <https://archive.freebsd.org/old-releases/amd64/14.3-RELEASE/base.txz> | `e38b5cf756d60086a6c2f736eff19cc7685f7e2313e31d14342fc8df57200a92` |
| freetype-2.14.3 | freetype-2.14.3.tar.gz | <https://download.savannah.gnu.org/releases/freetype/freetype-2.14.3.tar.gz> | `e61b31ab26358b946e767ed7eb7f4bb2e507da1cfefeb7a8861ace7fd5c899a1` |
| freetype-2.15.0 | freetype-2.15.0.tar.gz | <https://download.savannah.gnu.org/releases/freetype/freetype-2.15.0.tar.gz> | `9186627467a616d9a9e3e574748ac0c45fa77398e6364edef3041a8ba8d92f64` |
| fribidi-1.0.18 | fribidi-1.0.18.tar.xz | <https://github.com/fribidi/fribidi/releases/download/v1.0.18/fribidi-1.0.18.tar.xz> | `1de5e8073d035388b71d0b2d452b1da1f8caeea8a7702997b401fe1b6250727f` |
| gettext-0.26 | gettext-0.26.tar.gz | <https://ftp.gnu.org/pub/gnu/gettext/gettext-0.26.tar.gz> | `39acf4b0371e9b110b60005562aace5b3631fed9b1bb9ecccfc7f56e58bb1d7f` |
| gettext-1.0 | gettext-1.0.tar.gz | <https://ftp.gnu.org/gnu/gettext/gettext-1.0.tar.gz> | `85d99b79c981a404874c02e0342176cf75c7698e2b51fe41031cf6526d974f1a` |
| giflib-5.2.2 | giflib-5.2.2.tar.gz | <https://sourceforge.net/projects/giflib/files/giflib-5.2.2.tar.gz/download> | `be7ffbd057cadebe2aa144542fd90c6838c6a083b5e8a9048b8ee3b66b29d5fb` |
| giflib-6.1.3 | giflib-6.1.3.tar.gz | <https://download.sourceforge.net/giflib/giflib-6.1.3.tar.gz> | `b65b66b99f0424b93525f987386f22fc5efb9da2bfc92ad4a532249aaffbab0e` |
| jpegsrc-v10 | jpegsrc.v10.tar.gz | <https://ijg.org/files/jpegsrc.v10.tar.gz> | `8b9eaa13242690ebd03e1728ab1edf97a81a78ed6e83624d493655f31ac95ab5` |
| lame-3.100 | lame-3.100.tar.gz | <https://downloads.sourceforge.net/project/lame/lame/3.100/lame-3.100.tar.gz> | `ddfe36cab873794038ae2c1210557ad34857a4b6bdc515785d1da9e175b1da1e` |
| lame-4.0 | lame-4.0.tar.gz | <https://downloads.sourceforge.net/project/lame/lame/4.0/lame-4.0.tar.gz> | `3df5124d5ad3a98312ffd7ba6a9b36230e4f8a3e66d3ce0f425e336c32d216eb` |
| libcddb-1.3.2 | libcddb-1.3.2.tar.gz | <https://sourceforge.net/projects/libcddb/files/libcddb/1.3.2/libcddb-1.3.2.tar.gz/download> | `68e9b53918b9bea727fb2db78936526671c039dcd7396cb82ecd6854e866048c` |
| libffi-3.8.2 | libffi-3.8.2.tar.gz | <https://github.com/libffi/libffi/releases/download/v3.8.2/libffi-3.8.2.tar.gz> | `a699fda2b090c4b46cb79cf60c4dacfce480eb05742c0de66acf3af174a47f92` |
| libffi-3.8.3 | libffi-3.8.3.tar.gz | <https://github.com/libffi/libffi/releases/download/v3.8.3/libffi-3.8.3.tar.gz> | `ec4eced49619165c5a18a66b00a0a501250e74eb1b0e7b6547c8beabf95a98e2` |
| libiconv-1.19 | libiconv-1.19.tar.gz | <https://ftp.gnu.org/gnu/libiconv/libiconv-1.19.tar.gz> | `88dd96a8c0464eca144fc791ae60cd31cd8ee78321e67397e25fc095c4a19aa6` |
| libiconv-1.19.1 | libiconv-1.19.1.tar.gz | <https://ftp.gnu.org/gnu/libiconv/libiconv-1.19.1.tar.gz> | `9a06844846d664d7122161700c10a64480d7c7bcead3091925a785b38c91edab` |
| libpng-1.6.47 | libpng-1.6.47.tar.gz | <https://download.sourceforge.net/libpng/libpng-1.6.47.tar.gz> | `084115c62fe023e3d88cd78764a4d8e89763985ee4b4a085825f7a00d85eafbb` |
| libpng-1.6.59 | libpng-1.6.59.tar.gz | <https://download.sourceforge.net/libpng/libpng-1.6.59.tar.gz> | `86a3e4b501f7f50e392c4e456ea158893e9a595b1c63eb88c7bb9f6cf8772dad` |
| libwebp-1.6.0 | libwebp-1.6.0.tar.gz | <https://storage.googleapis.com/downloads.webmproject.org/releases/webp/libwebp-1.6.0.tar.gz> | `e4ab7009bf0629fd11982d4c2aa83964cf244cffba7347ecd39019a9e38c4564` |
| llvm-mingw-20261117 | llvm-mingw-20261117-ucrt-ubuntu-22.04-x86_64.tar.xz | <https://github.com/mstorsjo/llvm-mingw/releases/download/20261117/llvm-mingw-20261117-ucrt-ubuntu-22.04-x86_64.tar.xz> | `e7a15a49a2ea95e9f3d8a9d0cfabe5052a4b10fb4777cc54de5a8c27b64bb701` |
| llvm-mingw-20261202 | llvm-mingw-20261202-ucrt-ubuntu-22.04-x86_64.tar.xz | <https://github.com/mstorsjo/llvm-mingw/releases/download/20261202/llvm-mingw-20261202-ucrt-ubuntu-22.04-x86_64.tar.xz> | `a6e2251b0e80035795726afe6b8f5be7c095826ff28434188ce18c4b82f0802b` |
| mingw-w64-headers-14.0.0 | d3d12.h | <https://raw.githubusercontent.com/mingw-w64/mingw-w64/v14.0.0/mingw-w64-headers/include/d3d12.h> | `b61aa7cad7c32ac5daec56d0e82286dcd6f8d7ecdac85665a98b1c8684b22253` |
| mingw-w64-headers-14.0.0 | d3d12video.h | <https://raw.githubusercontent.com/mingw-w64/mingw-w64/v14.0.0/mingw-w64-headers/include/d3d12video.h> | `59083942d46ec52397cc27ce2d5b199fc847f947a4c340fbae4b641f2da58621` |
| openssl-4.0.4 | openssl-4.0.4.tar.gz | <https://github.com/openssl/openssl/releases/download/openssl-4.0.4/openssl-4.0.4.tar.gz> | `88224ea8adb1e1802465e2c9095decc7ab8b44b55b9bcf734745bfc2acfa4cd2` |
| stemsplit-tiny-models-1.1.0 | stemsplit-tiny-models-v1.1.0.tar.xz | <https://forgejo.phillippepelzer.me/FiLL/ffmpeg-stemsplit/releases/download/v1.1.0/stemsplit-tiny-models-v1.1.0.tar.xz> | `7b04652c855296e7d428ad5a130cf842e4da90eb16d2246fc7393284c42ea235` |
| xvidcore-1.3.7 | xvidcore-1.3.7.tar.gz | <https://downloads.xvid.com/downloads/xvidcore-1.3.7.tar.gz> | `abbdcbd39555691dd1c9b4d08f0a031376a3b211652c0d8b3b8aa9be1303ce2d` |
