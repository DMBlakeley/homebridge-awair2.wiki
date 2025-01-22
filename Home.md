Welcome to the homebridge-awair2 Wiki!

In this Wiki you will learn how to install and configure the homebridge-awair2 plugin. If you are new to HomeKit and homebridge, Section 7 covers how to set up your own homebridge server.

---

<u><h3 align=center>NOTES:</h3></u>

`v5.11.x` Adds support for `LocalAPI` which samples data from your device over your local LAN. Sampling rates can be as low as 10 seconds with 30 seconds recommended. This sampling rate is faster than the `CloudAPI` permits and enables more responsive automations.

`v5.10.x` Removes support for Awair v1 (including Awair Baby), Awair Glow, and Awair Glow-C. These devices were "sunsetted" by Awair as of 30 November 2022 and are no longer supported by the Awair iOS app or the Awair Cloud which the plugin relies on. Additional details can be found [here](https://support.getawair.com/hc/en-us/articles/9948422782999-How-to-identify-device-models-and-features-that-will-close-by-Nov-30-2022).

`v5.9.x` Introduced binary limit switches for VOC and PM2.5. The switches are implemented as dummy `occupancy sensors` and can be used to trigger HomeKit automations.

`v5.7.x` Introduced control of the Awair device display for Awair Omni, Awair r2, and Awair Element. Reference Wiki for details and examples of HomeKit automations for this feature.

---
