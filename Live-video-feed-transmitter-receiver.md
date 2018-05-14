Trello link: https://trello.com/c/ZH084nOr/94-live-video-feed-transmitter-and-receiver-module

# Module
## Description
This module can be used for sending and receiving live video feed.  
The live video feed module uses the output from the camera module as an input. Using an encoder (which will encode the video data according to the used protocol) and decoder it will sent the data from the camera module between devices.
  
Additionally, it will also need an interface to display the received content.

Source: Trello
## Functionalities

## Required Hardware

# Development Log
## Sprint 1
We created the repository and made a start with the code. We created a base64 class, it contains the code that will encode binary data. This will convert 3 bits into 4 bits, which will come down to 24 bits in chunks of 6 bits. 24 bits in 3 chunks of 8 bits, will for example change to 4 chunks of 6 bits.


# Research Summary
The chart below shows all gathered data for face recognition tested on different bit rates. It can been seen that the average performance is best at 1000 kbps and slightly decreases at 3000 and 7000 kbps. This is because of deficiencies in the face recognition algorithm that tests the performance.
A wall can been seen between 250 and 1000 kbps. This is the barrier where the video quality becomes unstable and false recognitions occur.

##### Average Performance and False Positive Rate per Bit Rate  
![Chart](img/average-performance-and-false-positive-rate-per-bit-rate-chart.png)

Between 3000 and 7000 kbps the false positive rate does not change much, which means that with some tuning 3000 kbps would be fit for most applications. At 1000 kbps most faces are still being recognized, but only a few false positives are detected. If the application can resist false positives, 1000 kbps would still be sufficient. It is possible to go lower but that would mean information has to be dropped in other ways, like reducing frames per second or by turning the source video grayscale.

In this research it was not explicitly researched what the minimum bit rate should be for humans to have a good user experience, due to an internal issue during the research. This research only included experiments that tested the ability for vision to be applied to particular bit rates.
It can be derived from the vision related experiments what the minimum bit rate should be for humans. It is safe to say that if the video bit rates are compliant with the ones concluded from the vision experiment that the video footage is sufficient for 1080p.

It is unclear whether this module requires the data communication to be wireless. However it is definitely possible for many embedded Wi-Fi modules since this research also tested the transmission rate for ESP32’s. The average data transfer rates measured in a practical environment are 1.33 Mbps for Wi-Fi. It is likely that platforms like the Raspberry Pi 3, with very optimized Wi-Fi driver software are able to achieve more bytes per second.

Be aware that the hardware used for this module has to support hardware accelerated encoding and decoding of video. If hardware acceleration is not available live streaming becomes a really beefy task for the CPU.
