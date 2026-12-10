# w4yi-nxdngateway

This is a maintained fork of [g4klx/NXDNClients](https://github.com/g4klx/NXDNClients) (NXDNGateway component), with the following fixes and enhancements applied on top of upstream:

1. **Prefer IPv4 over IPv6** when a reflector's hosts entry lists both, avoiding failures when the IPv6 path is unreachable or misconfigured.
2. **Fixed a poll-ack race condition** where a static talkgroup's poll-ack reply could steal the "current talkgroup" slot from a different talkgroup's real, incoming voice traffic.
3. **Added callsign field and per-talkgroup MQTT topics** to the JSON event stream, so local RF link/unlink events include the originating station's callsign, and each talkgroup publishes to its own retained topic instead of sharing one (preventing one TG's event from overwriting another's last-known state).
4. **Fixed static talkgroups incorrectly reporting "Unlinked"** on the MQTT/dashboard side whenever a dynamic talkgroup or the hang timer took the current-TG slot, even though the static TG's underlying connection never actually dropped.
5. **Publishes the static talkgroup list and per-transmission voice events over MQTT** (`json/static` and `json/voice`), so dashboards can show which talkgroups are static and build a per-talkgroup Last Heard list from live RF and network traffic.
6. **Loads the private hosts file before the public JSON list**, so local entries (for example a talkgroup pointed at a DDNS name) take precedence when the public list is stale.
7. **No "linked to" voice announcement on static talkgroups.** Static talkgroups are always linked, so the announcement now plays only for dynamic talkgroups. The "not linked" announcement is unchanged.

See the commit history for full details on each change. This fork is not affiliated with or endorsed by the upstream maintainer; all original copyright and licensing terms below remain unchanged.

---

These programs are clients for the NXDN networking built into the MMDVM Host.

The Parrot is very simple minded and can only handle one client at a time and
is therefore not suitable for use as a shared resource via the Internet.

The Gateway allows for use of NXDN Talk Groups to control the access to the
various NXDN reflectors. It speaks the same language as Icom repeaters to the
MMDVM so can be used as a gateway for Icom NXDN repeaters. It also
includes experimental support for Kenwood NXDN repeaters.

The Gateway has an ini file that contain the parameters for running the
software. The filename of the ini file is passed as a parameter on the command
line. The Parrot takes the UDP port number to listen on as an argument.

The MMDVM .ini file should have the IP address and port number of the client in
the [NXDN Network] settings.

The file that contains the information about the reachable reflectors is held in
the NXDNHosts.txt file that should be donwloaded from the DVRef.com web site. A
script to do this under Linux is included. This is handled automatically in WPSD
and Pi-Star.

These programs build on 32-bit and 64-bit Linux as well as on Windows using
Visual Studio 2022 on x86 and x64.

This software is licenced under the GPL v2 and is primarily intended for amateur and
educational use.
