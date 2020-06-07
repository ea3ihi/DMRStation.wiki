Welcome to the DMRStation wiki!

As of June 07th 2020 there is a new option to use codec2 as encoding/decoding engine instead of AMBE. You can grab the codec2 server (c2server) from the [DMRStation release](https://github.com/ea3ihi/DMRStation-release) repository or compile it from source from the [codec2 repository](https://github.com/ea3ihi/codec2).

You can learn more about Codec2 [here](http://www.rowetel.com/wordpress/?page_id=452).

Using Codec2 with the 2400 bps setting produces 48 bits of encoded data per 160 frames of audio. In order to make it work exactly as the md380-emu server, a one byte prefix (0xC2) is added, so in total the encoded data is 7 bytes long.

