---
title: "The Tragedies of WebRTC"
description: "Lies, Laziness and Apathy that held WebRTC back"
date: 1970-01-01
authors: ["Sean DuBois"]
---

I find joy working with WebRTC because of its range. It has a unique combination
of technologies. WebRTC is the only technology that lets you do real-time media
and data with client/server and P2P across web, mobile, desktop and embedded.

WebRTC still hasn't reached its full potential. We can continue to improve software,
API and protocol. The biggest place it can still improve is education. I see so many
users struggle for no reason. They will roll their own technology or, worse, adopt proprietary
solutions. The vendors behind them will publish FUD to improve their bottom line.

These are some of the things I have encountered and wish were better.

## I don't like WebRTC software
Users/developers will write blog posts about how 'WebRTC is bad because of...'

* Long build times
* Large binary size
* Don't like C++
* Hard to modify

This one frustrates me a lot because other ecosystems rarely get the same critique.
If you use HTTP it's totally normal to switch between browsers and servers. No
one ever said 'HTTP is bad because I don't like N server'. I feel bad for these
users who struggle on this one.

## WebRTC is bad because of the browser API
Often you will read blog posts claiming 'WebRTC cannot do X/Y'. Companies will then
claim their protocol doesn't suffer the same fate. Things like...

* No control over the jitter buffer
* No control over congestion control
* No control over the encoder
* No access to RTP/RTCP packets
* No control over which ICE candidates are used

I find these articles frustrating because they engage in two tactics.

First, they compare browser WebRTC to their protocol in native code. If you do
WebRTC outside the browser, all the things above are easily controllable.

Second, they ignore that you will never get full control over congestion control in the browser.
If you are running untrusted code, the browser needs to protect against congestion collapse.
Any congestion control implemented in JavaScript just stacks a second controller on top of the browser's.

## Codec Wars

## Configs for me, not for thee

At certain points Google added features to WebRTC in the browser that only they could use.
Some of the cynicism/distrust/frustration in the WebRTC space started with this. Developers
felt they couldn't compete with Google when using WebRTC.

* **[Screen sharing](https://webrtchacks.com/chrome-screensharing-getdisplaymedia/)** Hangouts was able to screen share with a built-in extension. Everyone else had to install a browser extension.
* **[Simulcast](https://webrtchacks.com/hangout-analysis-philipp-hancke/)** Simulcast in Chrome was turned on by munging the SDP and adding an undocumented
  `a=x-google-flag:conference`. Hangouts used it for years before the standard API existed.
* **[VP9 SVC](https://webrtchacks.com/meet-vs-duo-2-faces-of-googles-webrtc/)** Meet enabled VP9 SVC with munged SDP while the standard API was still years away.
* **[Audio Network Adaptation](https://webrtc.googlesource.com/src/+/refs/heads/main/modules/audio_coding/audio_network_adaptor/config.proto)** Configured with an undocumented protobuf encoded into a string.
* **[RemoteEstimate](https://medium.com/@ggarciabernardo/another-sneaky-webrtc-optimisation-only-known-by-google-meet-remoteestimate-rtcp-packets-1d8f835eff67)** Meet's servers send a proprietary RTCP `goog` APP packet with a bandwidth estimate.
  Chrome uses it to keep bitrate stable when latency changes. No one outside Google knew about it for years.
* **[System stats](https://news.ycombinator.com/item?id=40918052)** Chrome's built-in `hangout_services` extension gives `*.google.com`
  CPU, GPU and memory usage. That is how Meet's troubleshooting panel works. No other site can do this.

## Lack of empathy for other use cases

Features of WebRTC that some depend on are detested by others. I think of
WebRTC's feature richness as 'a rising tide lifts all boats'. Everyone converging around one
protocol makes things better for everyone.

### ICE slows down my server
Developers don't like the complexity that ICE adds to their servers. They are optimizing for
scale and lowest connection times. So for them ICE doesn't bring anything.

Projects like [Tor Snowflake](https://snowflake.torproject.org/) wouldn't exist without ICE.
Many robotics and VPN companies only exist because of ICE. These companies all contribute
to the WebRTC ecosystem. Without their feedback, bug testing and PRs, WebRTC wouldn't be nearly as good.

### RTP/RTCP, I can do better!
Often I see developers critique RTP/RTCP and try to roll their own. Either they push
video over DataChannels or something else entirely. Developers will ship an MVP that is
simple. As time goes on they add more and more features, and eventually end up re-implementing RTP.

### SCTP bloats my code base
SCTP was another one that some media developers would complain about.
I would often hear complaints about how the protocol is too complicated.
They argued that sending data over RTP would have been better. Another
complaint was that they didn't like usrsctp itself.

SCTP solves quite a bit that people don't appreciate. You are able to
accomplish high throughput transfers on a wide range of different networks.
Things like [WebTorrent](https://webtorrent.io/) would never exist if clients
had to roll this themselves.

## WebRTC doesn't scale

## WebRTC loses packets

## WebRTC can only do low quality media

## WebRTC leaks your IP
