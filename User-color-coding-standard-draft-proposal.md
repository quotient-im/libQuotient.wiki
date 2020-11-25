# User color-coding standard draft proposal

In addition to showing `MXID` for user disambiguation, it makes sense to use color-coding for user names.
To provide a common color disambiguation functionality across the clients, the next algorithm is proposed.

## Introdution

Currently, projects like [matrix react sdk (at least at v1.0)](https://github.com/matrix-org/matrix-react-sdk/blob/v1.0.0/src/components/views/messages/SenderProfile.js#L100) or [telegram desktop (at least a v2.0)](https://github.com/telegramdesktop/tdesktop/blob/v2.0.0/Telegram/SourceFiles/data/data_peer.cpp#L51) are using ~8 colors table to distinguish user names. While it is possible to accept that method and standardize it for the matrix or provide additional user defined property, another idea for color selection is proposed too.

The idea is to hash user identifier for hue value from [HSL, HSV or similar color model with hue](https://en.wikipedia.org/wiki/HSL_and_HSV) in a range from 0 to 1.
Additional recommendations for the other parameters like saturation and lightness to make the text readable on different backgrounds is also provided (`TODO:` *decide is it a recommendation or part of the standard*).

Silimilar idea was found at [xep-0392](https://xmpp.org/extensions/xep-0392.html), and proposed document follows it a lot as good source. 

## Implementation

### String to hue hash algorithm

+ [SHA-1](https://xmpp.org/extensions/xep-0392.html#design-mixing)

Using `MXID` as input and normalize result by scaling between 0 and 1 to accept as hue value.

>Rationale: Use a persistent user identifier to keep the same color e.g. on user displayName changed.

### Result color generation recommendations

According to:
+ ["How To Avoid Equidistant HSV Colors" by Gregor Aisch](https://www.vis4.net/blog/2011/12/avoid-equidistant-hsv-colors/)
+ [zenozeng's color-hash FAQ section](https://github.com/zenozeng/color-hash#why-not-lab),

  -- different hue values, ceteris paribus, are perceived "not equally" due to the physiology of the human eye.

Possible recommendations could be:
+ work with LAB color model: use HCL color space ([chroma.js](https://github.com/gka/chroma.js) could be used as reference probably)
+ ignore it and use HSL, since it's easier in some cases:
  Naive implementation with experimentally picked values is showing acceptable results:
  
```
Hue: as described earlied,
Saturation: 1-backgroundColor.hslSaturation,
/* experimentally picked values:
  bg lightness=0 -> text lightness=0.9
  bg lightness=1 -> text lightness=0.2
  so line equation by two points:
  y = -0.7x + 0.9
 */
Lightness: -0.7*backgroundColor.hslLightness + 0.9),
Alpha: generalTextColor.alpha
```
checked with kde themes, quaternion:

![Imgur](https://i.imgur.com/DXb8UL7.png)

and neochat:

![Imgur](https://i.imgur.com/IlmD6FY.png)

## Sources

+ [zenozeng/color-hash](https://github.com/zenozeng/color-hash)
+ [0x263b/colors.md: Random color from string in javascript](https://gist.github.com/0x263b/2bdd90886c2036a1ad5bcf06d6e6fb37)
+ ["How To Avoid Equidistant HSV Colors"](https://www.vis4.net/blog/2011/12/avoid-equidistant-hsv-colors/)
+ [i want hue](http://tools.medialab.sciences-po.fr/iwanthue/)
+ [chroma.js](https://github.com/gka/chroma.js)
+ [telegram desktop `PeerUserpicColor`](https://github.com/telegramdesktop/tdesktop/blob/master/Telegram/SourceFiles/data/data_peer.cpp#L51)
+ [Quaternion PR](https://github.com/QMatrixClient/Quaternion/pull/528)
+ [libQuotient PR](https://github.com/quotient-im/libQuotient/pull/298)
+ [NeoChat MR](https://invent.kde.org/network/neochat/-/merge_requests/87)
+ [XMPP XEP-0392: Consistent Color Generation](https://xmpp.org/extensions/xep-0392.html)