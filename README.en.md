# Chrona · A lifetime of trips on one map

[简体中文](README.md) · [Download Windows x64 ZIP](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.12.0-preview.1/Chrona-1.12.0-Windows-x64-preview.zip) · [Checksums](DOWNLOAD.md) · [Android](https://github.com/Sense-Uesugi/Chrona-Android) · [Sample tracks](examples/README.md) · [Feedback](CONTRIBUTING.md)

Bring together past trips from your phone, GPS logger and watch. Add each new journey when you get home. A few years later you can pick a familiar spot, see when you visited, and replay the day you walked through it. Your library and original imports stay on your device.

![Three years of fictional travel on the built-in offline map. The left column follows a single day.](guide/images/travels.png)

*An invented [GPX example](examples/travels.gpx) shown in the Windows app. [Map credits](MAPS.md).*

**[Windows 1.12.0 preview](https://github.com/Sense-Uesugi/Chrona-Windows/releases/tag/v1.12.0-preview.1)** is unsigned. Check the ZIP before opening it. Extract it to a new folder and run `Chrona.exe`. Back up existing data first. Changing folders can still open your default library. Startup on a clean PC and cross-device recovery need further testing.

## Start with one of your trips

1. Open the Windows **1.12.0** preview. Set **设置回顾时区** (library time zone) and click **保存回顾时区**. This determines the day assigned to each timestamp.
2. Choose **选择轨迹文件** (Choose a track file). Pick a familiar GPX 1.1 track or a point-by-point CSV. Keep a separate copy of your original file.
3. Check the dates and point count. For CSV, confirm WGS84 coordinates, the time unit and the column order. Choose **生成样本预览** (Preview), then **完整校验此文件** (Validate the whole file).
4. Choose **导入到资料库** for GPX or **保存到资料库** for CSV. Select **全部** (All) to see the trip, or filter by **年 / 月 / 日** (Year / Month / Day). Click a line to replay it. Add the next trip with **导入** (Import).

You may cancel before saving. Hiding a trip after import keeps its records and source file. The app has no permanent deletion for individual imports yet. The [sample files](examples/README.md) are optional.

## As your map grows

- **A place you remember.** Open a stop in **时间线** (Timeline), choose **查这里** (Check this spot) and **全部时间** (All dates). Pick a visit to replay. [Illustrated example](guide/start.md)
- **A year in review.** In **总览** (Overview), compare active days, distance and transport, then return to a specific day. **轨迹 → 旅程簿** brings dates and notes together. [Map guide](guide/map.md)
- **On the road.** The Android **1.11.0** preview supports user-initiated recording. Transfer GPX manually. The two libraries are separate. Android does not yet offer full-library restore.
- **Moving to another computer.** Back up the Windows library, export saved places, timeline edits, drawn routes, travel journals and the album separately, and keep full-size photos. Verify the restored copy before retiring the old one. [Backup checklist](guide/your-data.md)

## What stays private

Local maps work offline. Online maps reveal the viewed area to the provider. GPX exports contain the full selected segment or trip even when the screen shows just one day. Backups and exported notes are unencrypted. [Privacy](PRIVACY.md)

Both builds are closed-source previews. No redistribution permission is granted for Chrona’s own materials. Third-party rights remain separate. [Terms](TERMS.md) · [Third-party notices](THIRD-PARTY.md)

**Transferring a GPX file.** A single segment with only one point will block the entire import. Keep the original recording and CSV as well as the GPX. The importer accepts up to 200 segments per file.

## How to help

Tell us which step was confusing or describe an unsupported export format with invented values. Please keep real locations, files, photos, identifiers, keys and logs out of public reports. [Feedback guide](CONTRIBUTING.md) · [Report a security concern privately](SECURITY.md)
