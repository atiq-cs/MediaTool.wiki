media tool converter issues (`Stream-Converter.ps1 convert`) bug for bad boys (Bad Boys (1983).BDRip.720p.yst.mkv), it chooses italian sub instead..

Here are some example metadata info from 2017-11-11’s conversions,

_ac3_, Language and subformat example,
```
Input #0, matroska,webm, from 'up_c\24.S02.720p.BluRay.x265.HETeam\S02E01.mkv':
  Metadata:
    title           : Encoded by Hunter | Crazy4TV.com
    encoder         : libebml v1.3.4 + libmatroska v1.4.5
    creation_time   : 2017-08-13T22:02:31.000000Z
  Duration: 00:51:55.66, start: 0.000000, bitrate: 993 kb/s
    Stream #0:0: Video: hevc (Main), yuv420p(tv, bt709), 1280x720 [SAR 1:1 DAR 16:9], 23.98 fps, 23.98 tbr, 1k tbn, 23.98 tbc (default)
    Metadata:
      BPS             : 895815
      BPS-eng         : 895815
      DURATION        : 00:51:55.655000000
      DURATION-eng    : 00:51:55.655000000
      NUMBER_OF_FRAMES: 74701
      NUMBER_OF_FRAMES-eng: 74701
      NUMBER_OF_BYTES : 348881351
      NUMBER_OF_BYTES-eng: 348881351
    Stream #0:1(eng): Audio: eac3, 48000 Hz, stereo, fltp, 96 kb/s (default)
    Metadata:
      title           : Stereo
      BPS             : 96000
      BPS-eng         : 96000
      DURATION        : 00:51:55.648000000
      DURATION-eng    : 00:51:55.648000000
      NUMBER_OF_FRAMES: 97364
      NUMBER_OF_FRAMES-eng: 97364
      NUMBER_OF_BYTES : 37387776
      NUMBER_OF_BYTES-eng: 37387776
    Stream #0:2: Subtitle: subrip (default)
    Metadata:
      BPS             : 68
      BPS-eng         : 68
      DURATION        : 00:00:09.873000000
      DURATION-eng    : 00:00:09.873000000
      NUMBER_OF_FRAMES: 2
      NUMBER_OF_FRAMES-eng: 2
      NUMBER_OF_BYTES : 84
      NUMBER_OF_BYTES-eng: 84
```

Here's an example with eng lang in all of the streams,
```
Input #0, matroska,webm, from 'up_c\Adam.Ruins.Everything.S01E02.720p.HDTV.HEVC.x265-RMTM.mkv':
  Metadata:
    title           : Adam Ruins Everything S01E02 - RMTeam, Rapidmoviez.com
    DESCRIPTION     : Encoded By RMTeam, Rapidmoviez.com
    ENCODER         : Lavf56.40.101
  Duration: 00:21:00.41, start: 0.000000, bitrate: 818 kb/s
    Stream #0:0(eng): Video: hevc (Main), yuv420p(tv), 1280x720 [SAR 1:1 DAR 16:9], 23.98 fps, 23.98 tbr, 1k tbn, 23.98 tbc (default)
    Metadata:
      LANGUAGE        : eng
      ENCODER         : Lavc56.57.100 libx265
      DURATION        : 00:21:00.405000000
    Stream #0:1(eng): Audio: aac (LC), 48000 Hz, stereo, fltp (default)
    Metadata:
      LANGUAGE        : eng
      ENCODER         : Lavc56.57.100 aac
      DURATION        : 00:21:00.373000000
    Stream #0:2(eng): Subtitle: ass
    Metadata:
      LANGUAGE        : eng
      ENCODER         : Lavc56.57.100 ass
      DURATION        : 00:21:00.408000000

Stream #0:0: Video: hevc (Main), yuv420p(tv, bt709), 1280x720 [SAR 1:1 DAR 16:9], 23.98 fps, 23.98 tbr, 1k tbn, 23.98 tbc (default)
Stream #0:1(eng): Audio: ac3, 48000 Hz, stereo, fltp, 128 kb/s (default)

Stream #0:0: Video: hevc (Main), yuv420p(tv), 1920x800, SAR 1:1 DAR 12:5, 23.98 fps, 23.98 tbr, 1k tbn, 23.98 tbc (default)
Metadata:
  BPS             : 1791842
  BPS-eng         : 1791842
  DURATION        : 01:58:17.090000000
  DURATION-eng    : 01:58:17.090000000
  NUMBER_OF_FRAMES: 170160
  NUMBER_OF_FRAMES-eng: 170160
  NUMBER_OF_BYTES : 1589608179
  NUMBER_OF_BYTES-eng: 1589608179
  _STATISTICS_WRITING_APP: mkvmerge v17.0.0 ('Be Ur Friend') 64-bit
  _STATISTICS_WRITING_APP-eng: mkvmerge v17.0.0 ('Be Ur Friend') 64-bit
  _STATISTICS_WRITING_DATE_UTC: 2017-11-11 10:49:58
  _STATISTICS_WRITING_DATE_UTC-eng: 2017-11-11 10:49:58
  _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
  _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
Stream #0:1(eng): Audio: aac (HE-AAC), 48000 Hz, 5.1, fltp (default)
Metadata:
  BPS             : 197923
  BPS-eng         : 197923
  DURATION        : 01:58:17.088000000
  DURATION-eng    : 01:58:17.088000000
  NUMBER_OF_FRAMES: 166338
  NUMBER_OF_FRAMES-eng: 166338
  NUMBER_OF_BYTES : 175584765
  NUMBER_OF_BYTES-eng: 175584765
  _STATISTICS_WRITING_APP: mkvmerge v17.0.0 ('Be Ur Friend') 64-bit
  _STATISTICS_WRITING_APP-eng: mkvmerge v17.0.0 ('Be Ur Friend') 64-bit
  _STATISTICS_WRITING_DATE_UTC: 2017-11-11 10:49:58
  _STATISTICS_WRITING_DATE_UTC-eng: 2017-11-11 10:49:58
  _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
  _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
Stream #0:2: Subtitle: subrip (default)
Metadata:
  BPS             : 58
  BPS-eng         : 58
  DURATION        : 01:56:59.771000000
  DURATION-eng    : 01:56:59.771000000
  
Stream #0:0(eng): Video: h264 (High), yuv420p(progressive), 720x406 [SAR 1:1 DAR 360:203], 23.98 fps, 23.98 tbr, 1k tbn, 47.95 tbc (default)
Metadata:
  BPS             : 992619
  BPS-eng         : 992619
  DURATION        : 00:21:16.943000000
  DURATION-eng    : 00:21:16.943000000
  NUMBER_OF_FRAMES: 30616
  NUMBER_OF_FRAMES-eng: 30616
  NUMBER_OF_BYTES : 158439761
  NUMBER_OF_BYTES-eng: 158439761
  _STATISTICS_WRITING_APP: no_variable_data
  _STATISTICS_WRITING_APP-eng: no_variable_data
  _STATISTICS_WRITING_DATE_UTC: 1970-01-01 00:00:00
  _STATISTICS_WRITING_DATE_UTC-eng: 1970-01-01 00:00:00
  _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
  _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
Stream #0:1(eng): Audio: aac (LC), 48000 Hz, stereo, fltp (default)
Metadata:
  BPS             : 111867
  BPS-eng         : 111867
  DURATION        : 00:21:16.971000000
  DURATION-eng    : 00:21:16.971000000
  NUMBER_OF_FRAMES: 59858
  NUMBER_OF_FRAMES-eng: 59858
  NUMBER_OF_BYTES : 17856464
  NUMBER_OF_BYTES-eng: 17856464
```

Audio/Video stream info example 1,
```
Input #0, matroska,webm, from 'E:\up_usb\Shows\AHS.S01\S01E08.mkv':
  Metadata:
    encoder         : libebml v1.0.0 + libmatroska v1.0.0
    creation_time   : 2011-11-24T07:02:23.000000Z
  Duration: 00:42:46.96, start: 0.000000, bitrate: 972 kb/s
    Chapter #0:0: start 0.097000, end 2566.955000
    Metadata:
      title           : 00:00:00.097
    Stream #0:0: Video: h264 (High), yuv420p(progressive), 1280x720 [SAR 1:1 DAR 16:9], 23.98 fps, 23.98 tbr, 1k tbn, 47.95 tbc (default)
    Stream #0:1: Audio: aac (HE-AAC), 48000 Hz, stereo, fltp (default)

Input #0, matroska,webm, from 'E:\up_usb\Shows\FRG.s04.x265.yourserie\S0410.720p.x265.mkv':
  Metadata:
    CREATION_TIME   : 2016-07-29T23:05:03Z
    ENCODER         : Lavf55.12.0
  Duration: 00:43:39.20, start: 0.062000, bitrate: 502 kb/s
    Stream #0:0: Video: hevc (Main), yuv420p(tv, bt709), 1280x720 [SAR 1:1 DAR 16:9], 23.98 fps, 23.98 tbr, 1k tbn, 23.98 tbc (default)
    Stream #0:1(eng): Audio: aac (LC), 48000 Hz, stereo, fltp (default)
    Metadata:
      title           : Stereo

  Metadata:
    title           : Crazy Ex Girlfriend S01E03 - RMTeam, Rapidmoviez.com
    DESCRIPTION     : Encoded By RMTeam, Rapidmoviez.com
    encoder         : Lavf58.2.100
    Stream #0:0(eng): Video: hevc (Main) (hev1 / 0x31766568), yuv420p(tv), 1280x720 [SAR 1:1 DAR 16:9], q=2-31, 23.98 fps, 23.98 tbr, 16k tbn, 1k tbc (default)
    Metadata:
      BPS             : 3206087
      BPS-eng         : 3206087
      ENCODER         : Lavc57.7.100 libx265
      DURATION-eng    : 00:42:27.420000000
      NUMBER_OF_FRAMES: 61077
      NUMBER_OF_FRAMES-eng: 61077
      NUMBER_OF_BYTES : 1020906586
      NUMBER_OF_BYTES-eng: 1020906586
      _STATISTICS_WRITING_APP: mkvmerge v8.4.0 ('A better way to fly') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v8.4.0 ('A better way to fly') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2015-10-26 22:49:11
      _STATISTICS_WRITING_DATE_UTC-eng: 2015-10-26 22:49:11
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      DURATION        : 00:42:27.441000000
    Stream #0:1: Audio: aac (LC) (mp4a / 0x6134706D), 48000 Hz, stereo, fltp (default)
    Metadata:
      BPS             : 384000
      BPS-eng         : 384000
      ENCODER         : Lavc57.7.100 aac
      DURATION-eng    : 00:42:27.456000000
      NUMBER_OF_FRAMES: 79608
      NUMBER_OF_FRAMES-eng: 79608
      NUMBER_OF_BYTES : 122277888
      NUMBER_OF_BYTES-eng: 122277888
      _STATISTICS_WRITING_APP: mkvmerge v8.4.0 ('A better way to fly') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v8.4.0 ('A better way to fly') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2015-10-26 22:49:11
      _STATISTICS_WRITING_DATE_UTC-eng: 2015-10-26 22:49:11
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      DURATION        : 00:42:27.477000000


Input #0, matroska,webm, from 'D:\Docs\temp\10000 Saints (2015).720p.BluRay.2CH.x265.HEVC-PSA.mkv':
  Metadata:
    title           : PSArips.com | Ten.Thousand.Saints.2015.720p.BluRay.2CH.x265.HEVC-PSA
    encoder         : libebml v1.3.1 + libmatroska v1.4.2
    creation_time   : 2015-09-22T13:33:27.000000Z
  Duration: 01:47:05.86, start: 0.000000, bitrate: 587 kb/s
    Stream #0:0: Video: hevc (Main), yuv420p(tv, bt709), 1280x688 [SAR 1:1 DAR 80:43], 23.98 fps, 23.98 tbr, 1k tbn, 23.98 tbc (default)
    Metadata:
      BPS             : 519630
      BPS-eng         : 519630
      DURATION        : 01:47:05.753000000
      DURATION-eng    : 01:47:05.753000000
      NUMBER_OF_FRAMES: 154064
      NUMBER_OF_FRAMES-eng: 154064
      NUMBER_OF_BYTES : 417377350
      NUMBER_OF_BYTES-eng: 417377350
    Stream #0:1(eng): Audio: aac (HE-AAC), 48000 Hz, stereo, fltp (default)
    Metadata:
      title           : Stereo
      BPS             : 66121
      BPS-eng         : 66121
      DURATION        : 01:47:05.728000000
      DURATION-eng    : 01:47:05.728000000
      NUMBER_OF_FRAMES: 150603
      NUMBER_OF_FRAMES-eng: 150603
      NUMBER_OF_BYTES : 53109452
      NUMBER_OF_BYTES-eng: 53109452
    Stream #0:2: Subtitle: subrip (default)
    Metadata:
      BPS             : 70
      BPS-eng         : 70
      DURATION        : 01:40:31.393000000
      DURATION-eng    : 01:40:31.393000000
      NUMBER_OF_FRAMES: 1628
      NUMBER_OF_FRAMES-eng: 1628
      NUMBER_OF_BYTES : 53459
      NUMBER_OF_BYTES-eng: 53459
```

Audio/Video stream info example 2,
```
Input #0, matroska,webm, from 'E:\up_usb\Movies\up\Pirates Of The Caribbean At Worlds End (2007).1080p.10bit.BluRay.joy.mkv':
  Metadata:
    title           : Crazy4TV.com
    encoder         : libebml v1.3.4 + libmatroska v1.4.5
    creation_time   : 2017-07-17T11:57:57.000000Z
  Duration: 02:48:31.10, start: 0.000000, bitrate: 1808 kb/s
    Stream #0:0: Video: hevc (Main 10), yuv420p10le(tv), 1920x800, SAR 1:1 DAR 12:5, 23.98 fps, 23.98 tbr, 1k tbn, 23.98 tbc (default)
    Metadata:
      BPS             : 1540025
      BPS-eng         : 1540025
      DURATION        : 02:48:31.101000000
      DURATION-eng    : 02:48:31.101000000
      NUMBER_OF_FRAMES: 242424
      NUMBER_OF_FRAMES-eng: 242424
      NUMBER_OF_BYTES : 1946419321
      NUMBER_OF_BYTES-eng: 1946419321
      _STATISTICS_WRITING_APP: mkvmerge v13.0.0 ('The Juggler') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v13.0.0 ('The Juggler') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-07-17 11:57:57
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-07-17 11:57:57
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:1(eng): Audio: aac (LC), 48000 Hz, 5.1, fltp (default)
    Metadata:
      title           : Crazy4TV.com
      BPS             : 266178
      BPS-eng         : 266178
      DURATION        : 02:48:30.123000000
      DURATION-eng    : 02:48:30.123000000
      NUMBER_OF_FRAMES: 473912
      NUMBER_OF_FRAMES-eng: 473912
      NUMBER_OF_BYTES : 336387289
      NUMBER_OF_BYTES-eng: 336387289
```
Audio/Video stream, one subrip in container, additional mjpeg in video,

```
Input #0, matroska,webm, from 'E:\up_usb\Movies\up\Iron Man (2008).1080p.10bit.x265-MRN.mkv':
  Metadata:
    title           : Iron Man 2008 1080p 10bit BluRay x265 HEVC 6CH-MRN
    encoder         : libebml v1.3.4 + libmatroska v1.4.5
    creation_time   : 2017-06-04T19:24:48.000000Z
  Duration: 02:06:01.72, start: 0.000000, bitrate: 1798 kb/s
    Chapter #0:0: start 0.097000, end 7561.716000
    Metadata:
      title           : 00:00:00.097
    Stream #0:0(eng): Subtitle: subrip (default)
    Metadata:
      BPS             : 52
      BPS-eng         : 52
      DURATION        : 02:04:17.622000000
      DURATION-eng    : 02:04:17.622000000
      NUMBER_OF_FRAMES: 1309
      NUMBER_OF_FRAMES-eng: 1309
      NUMBER_OF_BYTES : 49368
      NUMBER_OF_BYTES-eng: 49368
      _STATISTICS_WRITING_APP: mkvmerge v9.6.0 ('Slave To Your Mind') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v9.6.0 ('Slave To Your Mind') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-06-04 19:24:48
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-06-04 19:24:48
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:1: Video: hevc (Main 10), yuv420p10le(tv), 1920x800 [SAR 1:1 DAR 12:5], 23.98 fps, 23.98 tbr, 1k tbn, 23.98 tbc (default)
    Metadata:
      BPS             : 1608861
      BPS-eng         : 1608861
      DURATION        : 02:06:01.638000000
      DURATION-eng    : 02:06:01.638000000
      NUMBER_OF_FRAMES: 181298
      NUMBER_OF_FRAMES-eng: 181298
      NUMBER_OF_BYTES : 1520703575
      NUMBER_OF_BYTES-eng: 1520703575
      _STATISTICS_WRITING_APP: mkvmerge v9.6.0 ('Slave To Your Mind') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v9.6.0 ('Slave To Your Mind') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-06-04 19:24:48
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-06-04 19:24:48
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:2: Audio: aac (HE-AAC), 48000 Hz, 5.1, fltp (default)
    Metadata:
      BPS             : 187794
      BPS-eng         : 187794
      DURATION        : 02:06:01.685000000
      DURATION-eng    : 02:06:01.685000000
      NUMBER_OF_FRAMES: 177227
      NUMBER_OF_FRAMES-eng: 177227
      NUMBER_OF_BYTES : 177505290
      NUMBER_OF_BYTES-eng: 177505290
                   ….. Stat info ….
    Stream #0:3: Video: mjpeg, yuvj420p(pc, bt470bg/unknown/unknown), 1012x1500 [SAR 1:1 DAR 253:375], 90k tbr, 90k tbn, 90k tbc
    Metadata:
      filename        : cover.jpg
      mimetype        : image/jpeg



Large number of subtitles in container, additional mjpeg in video,
Input #0, matroska,webm, from 'E:\up_usb\Movies\up\The Karate Kid (1984).1080p.x265.10bit.FS68.Joy.mkv':
  Metadata:
    title           : The Karate Kid 1984  (1080p x265 10bit Joy)[UTR]
    encoder         : libebml v1.3.4 + libmatroska v1.4.5
    creation_time   : 2017-09-10T00:25:56.000000Z
    Writing frontend: StaxRip v1.6.0.0
  Duration: 02:06:54.67, start: 0.000000, bitrate: 1875 kb/s
  
    Chapter #0:0: start 0.000000, end 537.537000
    Metadata:
      title           : Chapter 01
    .... a bunch of 'Chapter Info' ......
    Stream #0:0: Video: hevc (Main 10), yuv420p10le(tv), 1920x1040, SAR 1:1 DAR 24:13, 23.98 fps, 23.98 tbr, 1k tbn, 23.98 tbc (default)
    Metadata:
      BPS             : 1500708
      BPS-eng         : 1500708
      DURATION        : 02:06:54.607000000
      DURATION-eng    : 02:06:54.607000000
      NUMBER_OF_FRAMES: 182568
      NUMBER_OF_FRAMES-eng: 182568
      NUMBER_OF_BYTES : 1428413449
      NUMBER_OF_BYTES-eng: 1428413449
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:1(eng): Audio: aac (HE-AAC), 48000 Hz, 5.1, fltp
    Metadata:
      BPS             : 209430
      BPS-eng         : 209430
      DURATION        : 02:06:54.592000000
      DURATION-eng    : 02:06:54.592000000
      NUMBER_OF_FRAMES: 178467
      NUMBER_OF_FRAMES-eng: 178467
      NUMBER_OF_BYTES : 199340954
      NUMBER_OF_BYTES-eng: 199340954
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:2(eng): Audio: aac (HE-AAC), 48000 Hz, stereo, fltp
    Metadata:
      title           : Commentary
      BPS             : 41838
      BPS-eng         : 41838
      DURATION        : 02:06:54.635000000
      DURATION-eng    : 02:06:54.635000000
      NUMBER_OF_FRAMES: 178468
      NUMBER_OF_FRAMES-eng: 178468
      NUMBER_OF_BYTES : 39822699
      NUMBER_OF_BYTES-eng: 39822699
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:3(eng): Subtitle: hdmv_pgs_subtitle
    Metadata:
      BPS             : 36300
      BPS-eng         : 36300
      DURATION        : 02:02:07.070000000
      DURATION-eng    : 02:02:07.070000000
      NUMBER_OF_FRAMES: 2937
      NUMBER_OF_FRAMES-eng: 2937
      NUMBER_OF_BYTES : 33247236
      NUMBER_OF_BYTES-eng: 33247236
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:4(fre): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 6304
      BPS-eng         : 6304
      DURATION        : 02:02:36.171000000
      DURATION-eng    : 02:02:36.171000000
      NUMBER_OF_FRAMES: 1483
      NUMBER_OF_FRAMES-eng: 1483
      NUMBER_OF_BYTES : 5797523
      NUMBER_OF_BYTES-eng: 5797523
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:5(fre): Subtitle: dvd_subtitle, 1920x1080 (forced)
    Metadata:
      BPS             : 79
      BPS-eng         : 79
      DURATION        : 01:41:06.870000000
      DURATION-eng    : 01:41:06.870000000
      NUMBER_OF_FRAMES: 12
      NUMBER_OF_FRAMES-eng: 12
      NUMBER_OF_BYTES : 60619
      NUMBER_OF_BYTES-eng: 60619
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:6(fre): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 76
      BPS-eng         : 76
      DURATION        : 01:41:06.891000000
      DURATION-eng    : 01:41:06.891000000
      NUMBER_OF_FRAMES: 12
      NUMBER_OF_FRAMES-eng: 12
      NUMBER_OF_BYTES : 58235
      NUMBER_OF_BYTES-eng: 58235
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:7(fre): Subtitle: dvd_subtitle, 1920x1080 (forced)
    Metadata:
      BPS             : 79
      BPS-eng         : 79
      DURATION        : 01:41:06.870000000
      DURATION-eng    : 01:41:06.870000000
      NUMBER_OF_FRAMES: 12
      NUMBER_OF_FRAMES-eng: 12
      NUMBER_OF_BYTES : 60619
      NUMBER_OF_BYTES-eng: 60619
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:8(ger): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 7673
      BPS-eng         : 7673
      DURATION        : 02:02:04.982000000
      DURATION-eng    : 02:02:04.982000000
      NUMBER_OF_FRAMES: 1229
      NUMBER_OF_FRAMES-eng: 1229
      NUMBER_OF_BYTES : 7025971
      NUMBER_OF_BYTES-eng: 7025971
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:9(ger): Subtitle: dvd_subtitle, 1920x1080 (forced)
    Metadata:
      BPS             : 80
      BPS-eng         : 80
      DURATION        : 00:31:31.556000000
      DURATION-eng    : 00:31:31.556000000
      NUMBER_OF_FRAMES: 2
      NUMBER_OF_FRAMES-eng: 2
      NUMBER_OF_BYTES : 18978
      NUMBER_OF_BYTES-eng: 18978
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:10(ger): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 76
      BPS-eng         : 76
      DURATION        : 00:31:31.549000000
      DURATION-eng    : 00:31:31.549000000
      NUMBER_OF_FRAMES: 2
      NUMBER_OF_FRAMES-eng: 2
      NUMBER_OF_BYTES : 18198
      NUMBER_OF_BYTES-eng: 18198
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:11(ger): Subtitle: dvd_subtitle, 1920x1080 (forced)
    Metadata:
      BPS             : 80
      BPS-eng         : 80
      DURATION        : 00:31:31.556000000
      DURATION-eng    : 00:31:31.556000000
      NUMBER_OF_FRAMES: 2
      NUMBER_OF_FRAMES-eng: 2
      NUMBER_OF_BYTES : 18978
      NUMBER_OF_BYTES-eng: 18978
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:12(cze): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 6582
      BPS-eng         : 6582
      DURATION        : 02:02:34.044000000
      DURATION-eng    : 02:02:34.044000000
      NUMBER_OF_FRAMES: 1265
      NUMBER_OF_FRAMES-eng: 1265
      NUMBER_OF_BYTES : 6050692
      NUMBER_OF_BYTES-eng: 6050692
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:13(cze): Subtitle: dvd_subtitle, 1920x1080 (forced)
    Metadata:
      BPS             : 19964
      BPS-eng         : 19964
      DURATION        : 00:00:05.029000000
      DURATION-eng    : 00:00:05.029000000
      NUMBER_OF_FRAMES: 1
      NUMBER_OF_FRAMES-eng: 1
      NUMBER_OF_BYTES : 12550
      NUMBER_OF_BYTES-eng: 12550
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:14(cze): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 19044
      BPS-eng         : 19044
      DURATION        : 00:00:05.040000000
      DURATION-eng    : 00:00:05.040000000
      NUMBER_OF_FRAMES: 1
      NUMBER_OF_FRAMES-eng: 1
      NUMBER_OF_BYTES : 11998
      NUMBER_OF_BYTES-eng: 11998
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:15(cze): Subtitle: dvd_subtitle, 1920x1080 (forced)
    Metadata:
      BPS             : 19964
      BPS-eng         : 19964
      DURATION        : 00:00:05.029000000
      DURATION-eng    : 00:00:05.029000000
      NUMBER_OF_FRAMES: 1
      NUMBER_OF_FRAMES-eng: 1
      NUMBER_OF_BYTES : 12550
      NUMBER_OF_BYTES-eng: 12550
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:16(hun): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 7110
      BPS-eng         : 7110
      DURATION        : 02:02:31.967000000
      DURATION-eng    : 02:02:31.967000000
      NUMBER_OF_FRAMES: 1273
      NUMBER_OF_FRAMES-eng: 1273
      NUMBER_OF_BYTES : 6534793
      NUMBER_OF_BYTES-eng: 6534793
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:17(pol): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 6801 
      BPS-eng         : 6801
      DURATION        : 02:02:38.465000000
      DURATION-eng    : 02:02:38.465000000
      NUMBER_OF_FRAMES: 1241
      NUMBER_OF_FRAMES-eng: 1241
      NUMBER_OF_BYTES : 6255804
      NUMBER_OF_BYTES-eng: 6255804
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:18(ara): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 3875
      BPS-eng         : 3875
      DURATION        : 02:02:34.044000000
      DURATION-eng    : 02:02:34.044000000
      NUMBER_OF_FRAMES: 1313
      NUMBER_OF_FRAMES-eng: 1313
      NUMBER_OF_BYTES : 3562771
      NUMBER_OF_BYTES-eng: 3562771
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:19(bul): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 7849
      BPS-eng         : 7849
      DURATION        : 02:02:31.967000000
      DURATION-eng    : 02:02:31.967000000
      NUMBER_OF_FRAMES: 1353
      NUMBER_OF_FRAMES-eng: 1353
      NUMBER_OF_BYTES : 7213392
      NUMBER_OF_BYTES-eng: 7213392
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:20(gre): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 7198
      BPS-eng         : 7198
      DURATION        : 02:02:38.465000000
      DURATION-eng    : 02:02:38.465000000
      NUMBER_OF_FRAMES: 1256
      NUMBER_OF_FRAMES-eng: 1256
      NUMBER_OF_BYTES : 6621391
      NUMBER_OF_BYTES-eng: 6621391
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:21(hrv): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 8357
      BPS-eng         : 8357
      DURATION        : 02:02:34.044000000
      DURATION-eng    : 02:02:34.044000000
      NUMBER_OF_FRAMES: 1482
      NUMBER_OF_FRAMES-eng: 1482
      NUMBER_OF_BYTES : 7682422
      NUMBER_OF_BYTES-eng: 7682422
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:22(dut): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 7091
      BPS-eng         : 7091
      DURATION        : 02:02:04.982000000
      DURATION-eng    : 02:02:04.982000000
      NUMBER_OF_FRAMES: 1238
      NUMBER_OF_FRAMES-eng: 1238
      NUMBER_OF_BYTES : 6492774
      NUMBER_OF_BYTES-eng: 6492774
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:23(hin): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 6392
      BPS-eng         : 6392
      DURATION        : 02:02:34.044000000
      DURATION-eng    : 02:02:34.044000000
      NUMBER_OF_FRAMES: 1361
      NUMBER_OF_FRAMES-eng: 1361
      NUMBER_OF_BYTES : 5876565
      NUMBER_OF_BYTES-eng: 5876565
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:24(ice): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 7039
      BPS-eng         : 7039
      DURATION        : 02:02:07.059000000
      DURATION-eng    : 02:02:07.059000000
      NUMBER_OF_FRAMES: 1235
      NUMBER_OF_FRAMES-eng: 1235
      NUMBER_OF_BYTES : 6447786
      NUMBER_OF_BYTES-eng: 6447786
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:25(slo): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 8183
      BPS-eng         : 8183
      DURATION        : 02:02:07.059000000
      DURATION-eng    : 02:02:07.059000000
      NUMBER_OF_FRAMES: 1477
      NUMBER_OF_FRAMES-eng: 1477
      NUMBER_OF_BYTES : 7495321
      NUMBER_OF_BYTES-eng: 7495321
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:26(slv): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 8094
      BPS-eng         : 8094
      DURATION        : 02:02:07.059000000
      DURATION-eng    : 02:02:07.059000000
      NUMBER_OF_FRAMES: 1482
      NUMBER_OF_FRAMES-eng: 1482
      NUMBER_OF_BYTES : 7413819
      NUMBER_OF_BYTES-eng: 7413819
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:27(tur): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 6210
      BPS-eng         : 6210
      DURATION        : 02:02:34.044000000
      DURATION-eng    : 02:02:34.044000000
      NUMBER_OF_FRAMES: 1264
      NUMBER_OF_FRAMES-eng: 1264
      NUMBER_OF_BYTES : 5708660
      NUMBER_OF_BYTES-eng: 5708660
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:28(eng): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 16503
      BPS-eng         : 16503
      DURATION        : 02:06:30.910000000
      DURATION-eng    : 02:06:30.910000000
      NUMBER_OF_FRAMES: 2216
      NUMBER_OF_FRAMES-eng: 2216
      NUMBER_OF_BYTES : 15659619
      NUMBER_OF_BYTES-eng: 15659619
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:29(fre): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 15411
      BPS-eng         : 15411
      DURATION        : 02:06:30.910000000
      DURATION-eng    : 02:06:30.910000000
      NUMBER_OF_FRAMES: 2219
      NUMBER_OF_FRAMES-eng: 2219
      NUMBER_OF_BYTES : 14623757
      NUMBER_OF_BYTES-eng: 14623757
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:30(ger): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 18455
      BPS-eng         : 18455
      DURATION        : 02:06:30.910000000
      DURATION-eng    : 02:06:30.910000000
      NUMBER_OF_FRAMES: 2218
      NUMBER_OF_FRAMES-eng: 2218
      NUMBER_OF_BYTES : 17511829
      NUMBER_OF_BYTES-eng: 17511829
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:31(dut): Subtitle: dvd_subtitle, 1920x1080
    Metadata:
      BPS             : 15198
      BPS-eng         : 15198
      DURATION        : 02:06:30.910000000
      DURATION-eng    : 02:06:30.910000000
      NUMBER_OF_FRAMES: 2216
      NUMBER_OF_FRAMES-eng: 2216
      NUMBER_OF_BYTES : 14421142
      NUMBER_OF_BYTES-eng: 14421142
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:32(ara): Subtitle: subrip
    Metadata:
      BPS             : 0
      BPS-eng         : 0
      DURATION        : 00:00:00.000000000
      DURATION-eng    : 00:00:00.000000000
      NUMBER_OF_FRAMES: 0
      NUMBER_OF_FRAMES-eng: 0
      NUMBER_OF_BYTES : 0
      NUMBER_OF_BYTES-eng: 0
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:33(vie): Subtitle: subrip
    Metadata:
      BPS             : 62
      BPS-eng         : 62
      DURATION        : 02:02:06.740000000
      DURATION-eng    : 02:02:06.740000000
      NUMBER_OF_FRAMES: 1355
      NUMBER_OF_FRAMES-eng: 1355
      NUMBER_OF_BYTES : 57169
      NUMBER_OF_BYTES-eng: 57169
      _STATISTICS_WRITING_APP: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_APP-eng: mkvmerge v14.0.0 ('Flow') 64bit
      _STATISTICS_WRITING_DATE_UTC: 2017-09-10 00:25:56
      _STATISTICS_WRITING_DATE_UTC-eng: 2017-09-10 00:25:56
      _STATISTICS_TAGS: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
      _STATISTICS_TAGS-eng: BPS DURATION NUMBER_OF_FRAMES NUMBER_OF_BYTES
    Stream #0:34: Video: mjpeg, yuvj444p(pc, bt470bg/unknown/unknown), 150x225, 90k tbr, 90k tbn, 90k tbc
    Metadata:
      filename        : cover.jpg
      mimetype        : image/jpeg
```

_Large number of The example above contains cover jpg file as well. We don’t need that._