# bangladesh-iptv-live-tv
Bangladesh IPTV playlist for TubPlayer on Android TV, featuring BTV National, BTV News, T Sports, and Bengali and Hindi channels. The playlist contains 130 playback-tested channels, including 33 from Bangladesh and 10 Bangladeshi news channels. Entries include channel logos and are grouped by region and category.

## Add the playlist in TubPlayer

1. Install [TubPlayer](https://play.google.com/store/apps/details?id=com.tubs.tubplayer) from Google Play on your Android TV or Google TV.
2. Open TubPlayer, choose to add a playlist, and select **M3U**.
3. Paste the playlist URL below. If TubPlayer displays a phone setup QR code, scan it and paste the URL on your phone.
4. Once the playlist loads, open **Live TV** and choose a channel group.

```text
https://raw.githubusercontent.com/TariqueRahman/bangladesh-iptv-live-tv/refs/heads/main/South_Asian_Live_TV_US.m3u
```

**BTV News HD** and **ATN News** are in **Bangladesh - News**. BTV National HD is in **Bangladesh - General & Entertainment**. T Sports HD is in **Bangladesh - Sports**.

If you already added the playlist, refresh it in TubPlayer to load the repaired streams.

## Optional TV guide

If schedules do not appear automatically, open **Add EPG Source** in TubPlayer and add the XMLTV sources you want to use.

- [Supplemental Bangladesh guide](https://raw.githubusercontent.com/TariqueRahman/bangladesh-iptv-live-tv/main/bangladesh-epg.xml) for ATN Bangla, Banglavision, BTV National, Channel i, Maasranga TV, and RTV. This is a snapshot with listings ending between November 28 and December 5, 2026, depending on the channel. Times are based on U.S. Eastern time for those end dates.
- [Bangladesh and selected international channels](https://raw.githubusercontent.com/saeidrahmanbd/BDIX-IPTV/main/epg/epg.xml)
- [India guide 1](https://epgshare01.online/epgshare01/epg_ripper_IN1.xml.gz)
- [India guide 4](https://epgshare01.online/epgshare01/epg_ripper_IN4.xml.gz)

On November 28, 2026, the linked guide sources had upcoming listings for 79 playlist channels. BTV News HD and T Sports HD had no matching schedule. External guides can change independently of the playlist.

## Playback checks

On December 11, 2026, FFmpeg decoded at least 15 seconds of video for every listed stream using default HTTP headers. Updated feeds passed two checks. BTV National HD uses the original adaptive feed, which passed a 75-second check. BTV News HD passed a 75-second check with some H.264 decoder warnings. Playback on your TV can vary by connection. BTV also has an [official web player](https://www.btvlive.gov.bd/).

The playlist has five sports channels and four kids channels across all regions. T Sports HD passed on a replacement feed. Duronto TV is currently unavailable in the playlist.

## Copyright and rights inquiries

This repository contains a playlist and program guide data. Video streams come from third-party servers. Broadcasters and other rights holders retain rights in their programming, logos, and trademarks. A playback check only establishes that a URL worked at the time of testing. Use streams in accordance with the rights holder's terms and applicable law.

Rights holders can [open an issue](https://github.com/TariqueRahman/bangladesh-iptv-live-tv/issues/new) with the channel name and playlist line so the maintainer can review the entry. For formal notices, see [GitHub's DMCA takedown policy](https://docs.github.com/en/site-policy/content-removal-policies/dmca-takedown-policy).
