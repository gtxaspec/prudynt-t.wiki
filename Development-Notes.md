live555 requires a patch to prevent segfault's when using MUSL:

https://github.com/openwrt/packages/blob/master/multimedia/v4l2rtspserver/patches/001_live555_sprintf_format

---


freetype must be compiled without largefile & mmap:

https://github.com/themactep/thingino-firmware/blob/85f71d5ef6a97579119cefbb9da8cdb8b41811ac/package/thingino-freetype/thingino-freetype.mk#L20

---
