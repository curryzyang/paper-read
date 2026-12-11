# From Sky to Screen - Improving File Downlinking over Error-Prone, Omni-directional Links from the Stratosphere

- 区域：速读区
- 排名：11
- 匹配度：3.3/10
- 来源：arxiv
- 作者：Emaad Paracha, Steven J. Benton, Aurelien A. Fraisse, Ajay S. Gill, John W. Hartley, Bradley Holder, William C. Jones, Lun Li, Thuy Vy T. Luu, Richard J. Massey, Jacqueline E. McCleary, Johanna M. Nagy, C. Barth Netterfield, Susan F. Redmond, Jason D. Rhodes, L. Javier Romualdez, Jurgen Schmoll, Sayan Saha, Bryce J. J. Warren, Jason Brown, Peter Bartosik, Benjamin E. Boyde, Pablo Trujillo, Philippe Voyer
- 机构：Princeton University, StarSpec Technologies Inc., California Institute of Technology, University of Toronto, Durham University, NRC Herzberg Astronomy and Astrophysics Research Centre, Case Western Reserve University, Northeastern University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13703v1) · [PDF](https://arxiv.org/pdf/2612.13703v1)

## TLDR
The paper presents a chunk-based, semi-autonomous file-downlink system for stratospheric balloon astronomy that tolerates lossy, bandwidth-constrained omni-directional links through resumable transfers and selective retransmission, improving data throughput and telemetry downlink and releasing an open-source implementation called *parachuter*.

## Abstract
Long-duration stratospheric balloon missions must transmit large volumes of scientific and telemetry data over variable, omni-directional links that are prone to packet loss and bandwidth fluctuations. To address this, we developed a semi-autonomous file-downlink system for high-altitude astronomy missions such as SuperBIT and its successor, GigaBIT. The system comprises a payload client, a ground server, and a cleaner program capable of operating across both UDP and TCP links. The client manages a dynamic queue of data products and divides them into fixed-size chunks with metadata, enabling resumable transfers and selective retransmissions. This chunk-level approach ensures that only corrupted or missing data is resent, reducing bandwidth usage. The system increases overall throughput and substantially improves telemetry downlink on the constrained links typical of stratospheric telescope missions. This paper presents the system design and protocol behaviour in detail, situates it within SuperBIT's broader communications architecture, reports its performance during SuperBIT's final flight, and introduces parachuter, an open-source reimplementation released so that future missions can adopt and extend the approach.
