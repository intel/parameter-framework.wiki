# Use Alsa & Tinyalsa plugins to parameterize Audio HW codec
Audio HW codec vendors are using Alsa framework to write drivers for their sound card. The Alsa framework allows them to expose:

- "Alsa mixer controls" to control the sound card parameters (Volumes, Switches, Processing, Interfaces...)

- "Alsa devices" the send/receive audio streams to/from a sound card

Alsa & TinyAlsa plugins have been developped to handle the parameterizing of "Alsa mixer controls" and "Alsa devices" from the [parameter-framework](https://github.com/01org/parameter-framework/)

***

These Alsa & TinyAlsa plugins are available here:

https://github.com/01org/parameter-framework-plugins-alsa

***

The details to handle Audio HW Codec parameterizing using alsa & tinyalsa plugins are available here:

https://github.com/01org/parameter-framework-plugins-alsa/wiki/Audio-HW-Codec-parameterizing-with-parameter-framework-through-Alsa-&-TinyAlsa-plugins
***

