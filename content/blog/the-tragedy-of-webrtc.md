---
title: "The Tragedy of WebRTC"
description: "The lies, laziness, and apathy that held WebRTC back"
date: 2026-12-23
authors: ["Sean DuBois"]
---

*Author's note:* I was frustrated when I started writing this article.
It was cathartic to write about things that have bothered me for years.
With Pion, we always try to highlight the strengths of what we build.
I didn't want Pion to be just another `Alternative to $X` project, so I avoided that theme.

These problems apply to the tech industry at large, and I feel like they've gotten worse recently.

---

I find joy in working with WebRTC because of its range. It brings together a unique combination
of technologies. You can build Client/Server or P2P systems with it. You exchange media and data in real time
And it works across web, mobile devices, desktops, and embedded systems. It's the only technology that can
do all this.

For me WebRTC still hasn't reached its full potential. It's frustrating to work in
the space and see how much better things *could* be. For me this is the tragedy

Here are some of the things I've encountered that I wish were different.

## WebRTC is seen as a single software stack

I often see users and developers write blog posts arguing that WebRTC is bad for reasons like these.

* It takes too long to build.
* The binaries are too large.
* They don't like C++.
* The code is hard to modify.

This frustrates me because other ecosystems rarely get the same criticism.
If you use HTTP, it's perfectly normal to switch between browsers or web servers.
I've never heard anyone say, “HTTP is bad because I don't like a particular web server.”

I feel for users who struggle with this. I don't blame them, though.
Visit [webrtc.org](https://webrtc.org/) and you'll see WebRTC presented as a single repository.

## Browser security model woes

Lots of marketing blogs make a claim that WebRTC can't $X.
Then it leads into the claim that their own protocols don't have the same limitations.
They say WebRTC is bad becaus....

* You can't control the jitter buffer.
* You can't choose the congestion control algorithm.
* You can't control the encoder.
* You can't access RTP or RTCP packets.
* You can't choose which ICE candidates to use.
* You can only send low-quality video.

Two things about these articles frustrate me.

First, the authors compare WebRTC in the browser with a native implementation of their own protocol.
If you use WebRTC outside the browser, you can easily control all of the above.

Second, they ignore the fact that browsers can NEVER give you full control.
The browser runs untrusted code. It needs to guard against congestion collapse, hardware abuse and lots of
other nasty stuff. Implementing congestion control in JavaScript just stacks a second controller on
top of the browser's.

## Codec wars

For a long time, WebRTC in the browser supported only VP8. This wasn't a problem
for `browser<->browser` communication. It did make WebRTC a poor fit for other emerging/unique use cases though.

* Security cameras and other devices had built-in H.264 hardware encoders.
* Software like OBS worked with x264 but had no VPx support at all.
* Even when H.264 worked, features like B-frames still caused problems.

The situation has improved! WebRTC forever has a poor reputation in these communities though.

## Configs for me, not for thee

In the past Google added WebRTC features to Chrome that only they could use.
This fueled some of the cynicism, distrust, and frustration in the WebRTC community.
Developers felt they couldn't compete with Google using WebRTC.

* **[Screen sharing](https://webrtchacks.com/chrome-screensharing-getdisplaymedia/)** — Hangouts used a built-in extension for screen sharing. Everyone else had to install a browser extension.
* **[Simulcast](https://webrtchacks.com/hangout-analysis-philipp-hancke/)** — Enabling simulcast in Chrome involved munging the SDP to add an undocumented flag,
  `a=x-google-flag:conference`. Hangouts used it for years before the standard API existed.
* **[VP9 SVC](https://webrtchacks.com/meet-vs-duo-2-faces-of-googles-webrtc/)** — Meet enabled VP9 SVC by munging the SDP while the standard API was still years away.
* **[Audio Network Adaptation](https://webrtc.googlesource.com/src/+/refs/heads/main/modules/audio_coding/audio_network_adaptor/config.proto)** — Configuring this feature required an undocumented protobuf message encoded as a string.
* **[RemoteEstimate](https://medium.com/@ggarciabernardo/another-sneaky-webrtc-optimisation-only-known-by-google-meet-remoteestimate-rtcp-packets-1d8f835eff67)** — Meet's servers send a proprietary RTCP APP packet named `goog` containing a bandwidth estimate.
  Chrome uses it to keep the bitrate stable when latency changes. For years, no one outside Google knew about it.
* **[System stats](https://news.ycombinator.com/item?id=40918052)** — Chrome's built-in `hangout_services` extension gives sites under `*.google.com` access to
  CPU, GPU, and memory usage stats. That's how Meet's troubleshooting panel works. No other site can do this.

## Lack of empathy for other use cases

Some developers detest the very WebRTC features others depend on. When I think about
WebRTC's range of features, the saying “a rising tide lifts all boats” comes to mind.
Converging on one protocol makes things better for everyone.

### ICE slows down my server

Developers complains about the complexity ICE adds to their servers. They're trying to
scale up and keep connection setup times as short as possible. In their case ICE offers no benefit.

Projects like [Tor Snowflake](https://snowflake.torproject.org/) wouldn't exist without ICE.
Many robotics and VPN companies exist only because of ICE. These companies all contribute
to the WebRTC ecosystem. Without their feedback, testing, and pull requests, WebRTC wouldn't be nearly as good.

### RTP/RTCP? I can do better!

I often see developers criticize RTP and RTCP and try to roll their own protocols.
Some send video over data channels. Others try something else entirely.
They ship a simple MVP. Over time, they add more and more features and eventually end up reimplementing RTP.

### SCTP bloats my codebase

I often heard media developers complain that SCTP was too complicated.
Some argued that sending data over RTP would have been better.
Others disliked usrsctp itself.

SCTP solves more problems than people give it credit for. It supports
high-throughput transfers across a wide range of networks.
Projects like [WebTorrent](https://webtorrent.io/) wouldn't exist if client developers had to implement all of that themselves.

## WebRTC doesn't scale

Companies often pitch their own solutions by claiming that WebRTC can't scale.
I hear the same arguments over and over.

* *WebRTC is peer-to-peer only* — WebRTC can easily run in [multiple topologies](https://webrtcforthecurious.com/docs/08-applied-webrtc/#webrtc-topologies). Most large deployments use SFUs.
* *UDP can't match TCP's throughput* — Large-scale WebRTC deployments use tools like DPDK and eBPF to achieve equivalent performance.
* *No CDNs support WebRTC* — Several WebRTC CDNs compete in a crowded market. WHIP and WHEP make it easy to switch providers.
* *Every viewer needs a separate encode* — With simulcast, the sender encodes a few layers. The SFU forwards the layer each viewer can handle without re-encoding the video for each viewer.

Lots of companies have scaled WebRTC successfully.

## WebRTC loses packets

Bullshit. This frustrates me for a couple of reasons.

* WebRTC can use TCP, which retransmits lost data.
* WebRTC has recovery mechanisms for both media and data. Even over UDP, you can use those mechanisms to recover lost data.

In most cases, I think this is an honest mistake. Users see UDP and don't look any further.
What annoys me is seeing companies publish articles claiming, “You have to use our $X because WebRTC loses data.”
