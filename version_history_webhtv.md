### WebHomeTV [webhtv_dev] - 更新于 2026-12-23 09:10
- **原始版本**: 5.6.0
- **编译版本**: 261223-08-webhtv_dev
- **提交哈希**: [830bde9](https://github.com/IsayIsee/webhtv/commit/830bde9773ce6c549f79ed30b8a8beeed2c56925)

**详细日志/Changelog**:

```
26/12/23 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/12/23 fix(leanback): serialize Source ownership, prevent RecyclerSafe drops and harden PR #162 fixes (#162)
26/12/22 Merge PR #162 by @yyyyy114514: RecyclerSafe, player/suggest race guards and speed boost
26/12/22 Merge PR #164 by @yyyyy114514: startup configuration and verified JAR caching
26/12/22 fix(startup): serialize active config writes, join initial loads and isolate refreshed spiders (#164)
26/12/06 perf(startup): add MD5/CRC-verified JAR cache, schema-validated config generation, and exit lifecycle guards
26/12/06 fix(leanback): prevent RecyclerView layout crashes, close player/suggest race windows, fix speed boost

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-12-07 05:07
- **原始版本**: 5.6.0
- **编译版本**: 261207-08-webhtv_dev
- **提交哈希**: [9127a34](https://github.com/IsayIsee/webhtv/commit/9127a34135d51585e78983c281fdd9ce5b24805e)

**详细日志/Changelog**:

```
26/12/07 chore(git): ignore .cxx build cache and CLAUDE.md
26/12/07 build(gradle): enable tooling API parallel sync for Gradle 9.4+
26/12/07 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/12/07 ci(sync): fail the job on unresolved merge conflicts
26/12/06 Merge pull request #163 from yyyyy114514/fix/safe-cache-preserve-userdata
26/12/05 fix(cache): whitelist safe cache cleanup and protect history/keep on config delete

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-10-07 09:21
- **原始版本**: 5.6.0
- **编译版本**: 261007-08-webhtv_dev
- **提交哈希**: [819ad52](https://github.com/IsayIsee/webhtv/commit/819ad5269963ef89678fbf5d3ffe052914b749a5)

**详细日志/Changelog**:

```
26/10/07 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/10/07 fix(mobile): inset live player below the status bar

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-10-03 08:38
- **原始版本**: 5.6.0
- **编译版本**: 261003-07-webhtv_dev
- **提交哈希**: [b282257](https://github.com/IsayIsee/webhtv/commit/b2822570f75a19e5aba5071d33fbbee6078c39f8)

**详细日志/Changelog**:

```
26/10/03 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/10/03 chore: keep local task docs out of the repository
26/10/03 feat(exo): ship ARMv7 libass and dual-ABI ASS verification
26/09/28 docs: audit Exo ASS device compatibility and plan ARMv7 support
26/09/28 docs: prioritize lightweight offline voice conversion candidates
26/09/28 docs: research fully offline Android character voice replacement
26/09/27 fix: release download resources for the affected Pan proxy jar

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-09-24 07:58
- **原始版本**: 5.6.0
- **编译版本**: 260924-07-webhtv_dev
- **提交哈希**: [eb5fcbb](https://github.com/IsayIsee/webhtv/commit/eb5fcbb60a878f09b661fd8f198cd54ec4c2d927)

**详细日志/Changelog**:

```
26/09/24 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/09/24 test(exo): avoid package-private recoverable access

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-09-22 08:08
- **原始版本**: 5.6.0
- **编译版本**: 260922-07-webhtv_dev
- **提交哈希**: [fce4e71](https://github.com/IsayIsee/webhtv/commit/fce4e716419f49dc95e77735d8094d1aea7cd3a6)

**详细日志/Changelog**:

```
26/09/22 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/09/21 perf(exo): recover stalled audio startup within buffered media
26/09/21 fix(exo): honor disabled audio passthrough for all encoded outputs
26/09/21 docs(exo): define complete first-playback recovery plan
26/09/21 fix(exo): remember confirmed direct audio failures per media and route
26/09/21 docs(exo): record E11 audio startup design and implementation approval

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-09-21 08:23
- **原始版本**: 5.6.0
- **编译版本**: 260921-07-webhtv_dev
- **提交哈希**: [60235d9](https://github.com/IsayIsee/webhtv/commit/60235d9069853137360ef6b2c484befe06a9aafa)

**详细日志/Changelog**:

```
26/09/21 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/09/20 fix: defer leanback cloud route selection until layout completes
26/09/20 fix(exo): fall back to PCM when compressed audio stalls
26/09/20 fix(update): unblock legacy devices in APK identity precheck

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-09-19 07:45
- **原始版本**: 5.6.0
- **编译版本**: 260919-07-webhtv_dev
- **提交哈希**: [5039fb0](https://github.com/IsayIsee/webhtv/commit/5039fb0ca6327da456b66b9c5bdd01422124e4e4)

**详细日志/Changelog**:

```
26/09/19 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/09/19 fix(exo): preserve ASS styling over HDR video
26/09/19 docs(exo): diagnose HDR SSA style fallback and bound the fix
26/09/18 fix(ci): skip obsolete Android SDK tools package

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-09-18 07:49
- **原始版本**: 5.6.0
- **编译版本**: 260918-07-webhtv_dev
- **提交哈希**: [b9f9db4](https://github.com/IsayIsee/webhtv/commit/b9f9db4a9753224a85c31f27ff96e94ab3f9bc56)

**详细日志/Changelog**:

```
26/09/18 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/09/18 fix(exo): preserve audio output ownership and tunneling after seek
26/09/18 feat(exo): support independently selected dual subtitles
26/09/18 perf(exo): skip fixed-track constraint reselection and reuse codec diagnostics
26/09/18 fix(diagnostics): base audio conclusions on observed output state
26/09/18 fix(mpv): honor HLS media roles for playlist-named live segments
26/09/17 fix(live): expose playback parameters on mobile and TV controls
26/09/17 fix(mpv): clip smart ads before rendering and restore reused surfaces
26/09/17 fix(mpv): preserve programme blocks in HLS ad skip timelines
26/09/17 feat(mpv): add hardware-only AVS3 MediaCodec decoding
26/09/17 fix(mpv): defer resume seek until file loading completes
26/09/17 feat(player): decode AVS3 High 10-bit with isolated HPM backend
26/09/17 feat(mpv): honor global smart ad skipping for HLS
26/09/17 fix(mpv): apply P8 HDR10 compatibility in explicit output modes
26/09/17 fix(mpv): preserve ownership of FEL context options
26/09/17 fix(exo): enforce manual video decode mode for AVS3
26/09/17 feat(player): add baseline AVS3 decoding and fix Exo to MPV surface handoff
26/09/16 feat(mpv): add bounded FEL descriptor binding diagnostics
26/09/16 fix(mpv): select DV7 FEL before video chain initialization
26/09/16 docs(mpv): refine FEL diagnosis with cross-project source and binary evidence
26/09/16 docs(mpv): assess log33 FEL startup and persistent GPU stalls
26/09/16 fix(debug): remove pairing and promote log actions
26/09/16 perf(mpv): reuse unchanged FEL descriptor contents with fresh commands
26/09/16 docs: assess FEL Vulkan descriptor stalls across projects
26/09/16 mpv: add bounded FEL wait diagnostics for TV logs
26/09/15 fix(exo): include ASS rendering in normal builds
26/09/15 feat(debug): capture crawler consoles and organize web logs into responsive tools
26/09/15 feat(diagnostics): complete native evidence and categorized playback logging
26/09/15 feat(diagnostics): add categorized capture controls, incident reports and bounded probes
26/09/15 fix(diagnostics): preserve MPV native attempt ownership across media changes
26/09/15 feat(diagnostics): add IJK evidence and bounded process recovery journal
26/09/15 feat(diagnostics): retain MPV native events and cached pipeline health
26/09/15 feat(diagnostics): observe Exo decoder, surface and audio output evidence
26/09/15 fix(mpv): show player rebuffer statistics in playback panel
26/09/15 fix(mpv): synchronize script button activation with Lua execution
26/09/15 fix(git-cloud): support token storage without AndroidKeyStore
26/09/15 fix(exo): render container ASS packets with original fonts
26/09/15 feat(exo): add gated libass rendering with attached fonts
26/09/14 fix(mpv): preserve ASS script fonts and explicit style overrides
26/09/14 docs: refine E4-LIBASS integration and validation plan
26/09/14 docs: assess Exo libass integration and MPV subtitle surface reuse
26/09/14 fix(settings): correct update dialog theme and sizing on TV
26/09/14 fix(settings): preserve playback performance focus after edits
26/09/14 feat(diagnostics): add bounded playback log foundation
26/09/14 fix(mpv): bound FEL renderer warmup and gate push descriptors
26/09/13 fix(mpv): refresh FEL frame commands and trace frame ordering
26/09/13 mpv: isolate FEL performance logs and add nonblocking stage timings
26/09/13 mpv: separate FEL cold initialization from cancellable frame handoff
26/09/13 mpv: checkpoint FEL producer handoff with unresolved playback stalls
26/09/12 fix(mpv): checkpoint pure-BL FEL reliability candidate
26/09/12 mpv: avoid synchronous audio probes in unrelated log callbacks
26/09/12 mpv: checkpoint opt-in DV7 FEL reconstruction (known bugs)

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-09-12 07:30
- **原始版本**: 5.6.0
- **编译版本**: 260912-07-webhtv_dev
- **提交哈希**: [4a0447c](https://github.com/IsayIsee/webhtv/commit/4a0447ce7b836dc79b15d540a536e0bb5f4b049c)

**详细日志/Changelog**:

```
26/09/12 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/09/12 fix(drive): prioritize 115 expired share status over metadata
26/09/12 fix(exo): enable DV5 GPU mapping by default
26/09/11 fix(player): wire source switch button into mobile video controls
26/09/11 feat(mpv): add independent script enable switch and list status
26/09/11 fix(mpv): align script button visibility with execution timing
26/09/11 fix(mpv): route child-menu touch misses through observed parent menus
26/09/10 fix(history): swap watched time and filename labels
26/09/10 fix(history): place watched time directly above filename
26/09/10 fix(history): move watched time to the top of cover cards
26/09/10 feat(history): show last watched time on cover cards
26/09/10 fix(mpv): keep disc menus responsive and stabilize TV output fallback
26/09/10 mpv: stream ISO cache pages progressively for disc navigation
26/09/09 fix(mpv): route merged Blu-ray menu backgrounds through authored returns
26/09/09 chore(git): allow normal tracking of task documentation
26/09/09 fix(mpv): follow authored HDMV menu return routes
26/09/08 fix(mpv): preserve disc visits and track ISO starvation
26/09/08 fix(mpv): stabilize Blu-ray navigation buffering and audio underruns
26/09/07 build(mpv): package HDMV menu native assets
26/09/07 fix(mpv): make Blu-ray menu patch apply cleanly
26/09/07 mpv: add HDMV Blu-ray menu navigation
26/09/06 docs: assess Blu-ray HDMV and BD-J menu support

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-09-07 07:44
- **原始版本**: 5.6.0
- **编译版本**: 260907-07-webhtv_dev
- **提交哈希**: [48b748e](https://github.com/IsayIsee/webhtv/commit/48b748e98c684d41d6c98855cd99f5253916c9c1)

**详细日志/Changelog**:

```
26/09/07 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/09/06 chore: remove local docs from remote
26/09/06 fix(mpv): prevent automatic script execution and remove button cap

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-09-07 01:06
- **原始版本**: 5.6.0
- **编译版本**: 260907-08-webhtv_dev
- **提交哈希**: [9af1263](https://github.com/IsayIsee/webhtv/commit/9af1263c74b22226be3086d2d714adb92426c19c)

**详细日志/Changelog**:

```
26/09/07 feat(update): pick per-ABI size/sha256 from update manifest

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-09-06 07:28
- **原始版本**: 5.6.0
- **编译版本**: 260906-07-webhtv_dev
- **提交哈希**: [7f45988](https://github.com/IsayIsee/webhtv/commit/7f45988cadd86e25f1ca8f76a9590045d1d6aafc)

**详细日志/Changelog**:

```
26/09/06 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/09/06 fix(tv): intercept search result focus entry
26/09/06 fix(tv): reset search result focus on CSP switch
26/09/06 fix: omit generated script suffix from button title
26/09/06 fix: toggle custom script button feedback
26/09/06 fix: show custom script button click feedback
26/09/06 fix: unify mpv scripts settings flow
26/09/06 fix: open script text editor and refresh list
26/09/06 docs: close MPV configuration sync record
26/09/06 sync: clear stale MPV profile preferences on restore
26/09/06 sync: add optional MPV configuration transfer
26/09/05 fix(mpv): align right script buttons
26/09/05 fix(mpv): reposition custom script buttons
26/09/05 fix(mpv): keep script creation in one dialog
26/09/05 feat(mpv): add script custom button management UI
26/09/05 fix(mpv): use scripts new button for custom controls
26/09/05 feat: add MPV script custom buttons
26/09/05 docs: record MPV script button design
26/09/05 fix(mpv): gate compressed audio by passthrough route
26/09/05 MPV: disable automatic software video fallback
26/09/05 Fix audio diagnostics Android API compatibility
26/09/05 Fix MPV P8.1 HDR10 hardware fallback
26/09/04 fix(exo): support APE demux and FFmpeg playback
26/09/04 docs: close C4 implementation record
26/09/04 common: unify audio diagnostics contract
26/09/04 docs: close C4 audio policy assessment record
26/09/04 docs: define common audio policy contract
26/09/04 fix(exo): extract ALAC cookie from QuickTime wave atoms
26/09/04 fix(exo): route ALAC away from stalled vendor decoder
26/09/04 docs: add audio and multichannel strategy assessment
26/09/04 fix(exo): support AV3A 5.1 mixed-content channel downmix
26/09/04 fix(exo): parse AVS3A DASH channel configuration
26/09/03 fix(mpv): downmix unknown AV3A channels to stereo
26/09/03 fix(mpv): recover AAC playback through PCM fallback
26/09/03 Fix MPV compressed audio output fallback
26/09/02 fix Exo compressed audio PCM channel fallback
26/09/02 fix Exo audio output configuration recovery
26/09/02 mpv: expose AV3A audio tracks with canonical MIME
26/09/02 exo: route MP4 AV3A tracks to compatible decoder
26/09/02 docs: record Exo audio codec compatibility investigation
26/09/02 mpv: repair compressed AudioTrack fallback patch hunks
26/09/02 exo: gate network protection on actual audio output
26/09/02 mpv: report actual hardware audio decoder state
26/09/02 mpv: add compressed AudioTrack output path
26/09/02 player: align audio decode labels with video diagnostics
26/09/02 exo: recover compressed audio output failures with PCM fallback
26/09/01 mpv: prefer hardware audio MediaCodec with fallback
26/09/01 feat(exo): prioritize hardware audio decoders
26/08/31 Show runtime audio playback diagnostics
26/08/31 feat(mpv): add multichannel audio fallback policy

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-08-31 10:05
- **原始版本**: 5.6.0
- **编译版本**: 260831-17-webhtv_dev
- **提交哈希**: [2972fd4](https://github.com/IsayIsee/webhtv/commit/2972fd43267565108738a463541025549e57db26)

**详细日志/Changelog**:

```
26/08/31 fix: add missing string resources for update settings and APK push
26/08/31 merge: integrate package validation from main while preserving webhtv_dev upgrade path
26/08/31 chore: ignore local docs directory
26/08/31 feat: simplify update download settings
26/08/31 docs: record verified OCI beta publication
26/08/31 fix: pin ORAS release asset in workflow
26/08/31 docs: record Docker Hub OCI publishing setup
26/08/31 feat: add OCI APK update source
26/08/30 feat: merge APK URL push into main

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-08-30 08:44
- **原始版本**: 5.6.0
- **编译版本**: 260830-08-webhtv_dev
- **提交哈希**: [563baa9](https://github.com/IsayIsee/webhtv/commit/563baa9d2ff03bfcdf6ffd3e9260283a95e49ccd)

**详细日志/Changelog**:

```
26/08/30 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/08/30 fix(mpv): preselect persisted subtitle before load
26/08/30 fix(mpv): restore subtitles before autoplay
26/08/30 fix(mpv): stabilize subtitle and transient surface lifecycle
26/08/30 fix(mpv): restore direct subtitle controls and armv7 parity
26/08/30 Merge fongmi-sync into main without temporary docs
26/08/30 docs(governance): persist upstream assessment workflow
26/08/30 docs(c2): record first-frame fix recovery point
26/08/30 fix(mpv): reveal direct video at playback restart
26/08/30 fix(mpv): separate DV source labels from playback profile
26/08/30 fix(mpv): drop stale DV7 enhancement configuration
26/08/30 docs: record C2 Dolby decoder release evidence
26/08/30 docs: close C2 chapter startup stall fix
26/08/30 fix(mpv): defer startup chapter metadata for DV7 P8.1
26/08/29 fix(mpv): fallback converted DV7 P8.1 on startup timeout
26/08/29 fix(mpv): avoid blocking disabled subtitle track queries
26/08/29 docs: record C2 implementation checkpoint
26/08/29 mpv: complete DV7 to P8.1 fallback integration
26/08/29 docs: streamline explicit task closure
26/08/29 docs(mpv): close P4-4 autoplay pause race
26/08/29 fix(mpv): preserve autoplay intent across pause callbacks
26/08/29 docs: close P4-3 Surface teardown
26/08/29 mpv: avoid terminal Surface reconfiguration
26/08/29 docs(mpv): assess terminal Surface teardown race
26/08/29 docs(mpv): close C0-M implementation record
26/08/29 build(mpv): align FFmpeg with 9.0.1
26/08/29 docs(mpv): close P4-1 shutdown task
26/08/29 fix(mpv): serialize JNI shutdown requests
26/08/29 docs(mpv): record P3 AudioTrack closure
26/08/29 feat(mpv): support DTS-HD MA AudioTrack carriers
26/08/29 docs: close P2-2 verification record
26/08/29 mpv: complete DV7 HDR10 fallback codec metadata sync
26/08/29 mpv: auto-route unsupported DV5 through Vulkan
26/08/29 fix(mobile): refresh subtitle action visibility
26/08/29 merge: integrate verified player fixes into fongmi-sync
26/08/29 fix(mobile): dim inactive playback diagnostics icon
26/08/29 fix(exo): resolve deferred cues through chained seekheads
26/08/29 docs: close P2-1 implementation record
26/08/29 mpv: precompute generic Vulkan UV transforms
26/08/28 chore: simplify agent governance constraints
26/08/28 Merge verified Exo DV5 renderer into fongmi-sync
26/08/28 docs: close P1 MPV correctness stage
26/08/28 mpv: add P1 format and shader correctness fixes
26/08/28 Merge Exo DV5 renderer into P0 MPV baseline
26/08/28 fix(exo): release DV5 surface before DV7 fallback
26/08/28 fix(exo): decode Dolby Vision RPU pivot deltas
26/08/28 docs: add MPV P1 format and shader decision packet
26/08/28 docs: close P0 MPV native baseline assessment
26/08/28 Fix Exo DV5 renderer output color contract
26/08/28 fix(exo): retain DV5 RPU metadata through codec pre-roll
26/08/28 exo: signal DV5 Vulkan output as HDR10 PQ
26/08/28 fix: preserve ordered DV5 RPU metadata for Exo renderer
26/08/27 Merge branch 'fongmi-sync-bugfix' into fongmi-sync
26/08/27 docs: record E-SP3 merge into fongmi-sync
26/08/27 media3: merge HLS pre-cache safety with fongmi-sync artifacts
26/08/27 docs: record E9-3 DV5 device render failure
26/08/27 exo: merge E-SP3 seek recovery fixes
26/08/27 Docs: record E7-2 C3 completion
26/08/27 Exo: support ISO UDF multi-extent files
26/08/27 docs: record Android resource cache recovery
26/08/27 Wire experimental Exo DV5 Vulkan renderer
26/08/27 exo: isolate user seek from rebuffer telemetry
26/08/27 Prepare Exo DV5 Vulkan renderer admission telemetry
26/08/27 Implement Exo DV5 Vulkan/libplacebo renderer path
26/08/27 exo: use seek-specific playback recovery threshold
26/08/27 exo: add seek recovery timing diagnostics
26/08/27 exo: vendor libplacebo renderer headers batch two
26/08/27 exo: vendor libplacebo renderer headers batch one
26/08/27 exo: route DV5 RPU metadata into native renderer
26/08/27 exo: vendor libdovi parser closure for DV5 renderer
26/08/27 docs: record DV5 libdovi renderer gate
26/08/27 Docs: record E7-1 completion
26/08/27 Exo: harden ISO reader boundaries
26/08/27 exo: vendor DV5 libplacebo native closure
26/08/27 Docs: record E6-1 completion
26/08/27 Exo: bound cache writer requests
26/08/27 feat(exo): add DV5 AImageReader diagnostic bridge
26/08/27 docs: record unresolved Exo seek pause
26/08/27 Docs: close E4-J1 integration record
26/08/27 Exo: add Cue data contract
26/08/27 feat(exo): add DV5 GPU mapping route policy
26/08/27 docs: define Exo DV5 Vulkan renderer plan
26/08/27 docs(E-SP3): record implementation and device validation blocker
26/08/27 publish(media3): ship HLS pre-cache request safety artifact
26/08/27 fix(media3): contain preload request lifecycle race
26/08/27 fix(exo): isolate preload across seeks
26/08/27 docs: remove unrequested DV5 conversion assessment
26/08/27 docs: record approved E-SP3 implementation plan
26/08/27 Docs: assess Exo DV5 output policy
26/08/27 Docs: close Exo subtitle byte safety record
26/08/27 Exo: harden subtitle byte and charset handling
26/08/26 docs: standardize JDK 21 requirements
26/08/26 Docs: require standalone JDK 21 toolchain
26/08/26 Docs: close E3-1b reproducibility record
26/08/26 Exo: correct DTS 14-bit frame sizes
26/08/26 Docs: mark E3-1a fully closed
26/08/26 Docs: close E3-1a integration record
26/08/26 Exo: guard Pixel E-AC3 JOC codec fallback
26/08/26 docs: close E2-1 implementation record
26/08/26 exo: harden HDR and Dolby Vision parser safety
26/08/23 docs: establish stable upstream task records
26/08/23 fix(exo): preserve DV7 access units for HDR10 fallback
26/08/23 docs: decouple build instructions from Android Studio
26/08/23 fix(exo): retain DV7 P8.1 fallback evidence
26/08/23 fix(exo): retry failed DV7 P8.1 as HDR10
26/08/23 fix(exo): choose HDR10 when DV7 P8.1 is unsupported
26/08/23 exo: scope deferred Cues to remote Matroska inputs; Preserve local files and DV RPU behavior while enabling deferred Cues only for HTTP/HTTPS URIs; Assessment: docs/exo-startup-performance-assessment-2026-08-22.md#checkpoint-6
26/08/23 exo: install deferred Cues extractor artifact; Media3 artifact: androidx.media3:media3-extractor:1.11.0-alpha01-fongmi; AAR-SHA256: ec3ac41088e496bdfe63925ca0751234e0178a9d92e8deedf8734dfe36fab8fe; Sources-SHA256: a9a813622f10b4735f71ba3c8e535981adca4941bd0f6d832efe31e80b033295; Assessment: docs/exo-startup-performance-assessment-2026-08-22.md#checkpoint-6
26/08/23 exo: stage deferred Matroska Cues extractor patch; Upstream-Source: androidx/media@859f7b3b5388378698ff23a667d3e2db5ac41aed; Assessment: docs/exo-startup-performance-assessment-2026-08-22.md#checkpoint-5
26/08/22 docs: finalize Exo deferred Cues assessment
26/08/22 fix(exo): reveal video after first rendered frame
26/08/22 docs: clarify Exo assessment provenance
26/08/22 docs: assess Exo startup performance options
26/08/22 fix(exo): stop startup timeout after first video frame
26/08/22 fix(exo): fallback to HDR10 after DV7 first-frame timeout
26/08/22 fix(exo): preserve DV7 HDR10 fallback across rebuild
26/08/22 Record Exo DV CSD compatibility recovery point
26/08/22 Fix Exo DV7 to P8.1 CSD compatibility
26/08/22 fix(exo): feed pure HDR10 data after DV7 runtime failure
26/08/22 fix(mpv): keep direct output for DV7 HDR10 fallback
26/08/22 docs(exo): record DV7 to P8.1 CSD recovery point\n\nRecord the verified implementation commit and immediate recovery tag for the Exo Dolby Vision CSD adaptation.\n\nImplementation: docs/upstream-player-dependency-a1-2-implementation-2026-08-22.md
26/08/22 fix(exo): keep DV7 to P8.1 codec and CSD aligned\n\nSynchronize the Dolby Vision configuration record with the existing Exo DV7 to P8.1 sample conversion. Preserve non-DV initialization data and keep the current converter policy unchanged.\n\nUpstream-Source: FFmpeg@177f090e0503b7e013922ca903bde14b1c375f18\nAssessment: docs/upstream-player-dependency-merge-assessment-2026-08-20.md#43.4\nImplementation: docs/upstream-player-dependency-a1-2-implementation-2026-08-22.md
26/08/22 docs(exo): record FFmpeg 9.0.1 completion anchor
26/08/22 build(exo): upgrade nextlib FFmpeg to 9.0.1

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-08-22 03:34
- **原始版本**: 5.6.0
- **编译版本**: 260822-03-webhtv_dev
- **提交哈希**: [3893b83](https://github.com/IsayIsee/webhtv/commit/3893b83afb857d97cc4bd9276ee8a8807d464ba0)

**详细日志/Changelog**:

```
26/08/22 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/08/21 fix(exo): align buffered diagnostics with disk preload

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-08-21 03:44
- **原始版本**: 5.6.0
- **编译版本**: 260821-03-webhtv_dev
- **提交哈希**: [2439d4e](https://github.com/IsayIsee/webhtv/commit/2439d4e960682eb7030727d6fe6bfa6615c4f409)

**详细日志/Changelog**:

```
26/08/21 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/08/20 chore: remove docs directory
26/08/20 merge fongmi-sync into main
26/08/20 fix mpv preload network policy
26/08/20 fix: restore direct preload and disk buffer progress
26/08/20 fix: close failed CDN response before retry
26/08/20 fix: recover Kuaishou HLS segments across CDN aliases
26/08/20 fix: keep exo and mpv disk preload continuous
26/08/20 fix: restore eager exo disk preload
26/08/19 fix: restore continuous exo and mpv buffering
26/08/19 fix: keep pause preload on cost-constrained networks
26/08/19 fix: rebuild Exo pipeline on initial LUT apply
26/08/19 fix: release MPV output shutter when fallback request is rejected
26/08/19 fix: hide MPV direct probe frames before GPU fallback
26/08/19 fix: preserve DV metadata after direct decode failure
26/08/18 fix mpv auto output and lut adaptation
26/08/18 fix: schedule MediaCodec frames before flip
26/08/17 docs: sync dependency and native build documentation
26/08/17 fix: use texture output for Exo LUT
26/08/17 fix: stabilize MPV LUT preview
26/08/17 Fix MPV MediaCodec frame release scheduling
26/08/17 fix(mpv): avoid direct surface resize stalls
26/08/17 fix(mpv): adapt MediaCodec output scheduling
26/08/17 debug(mpv): expose MediaCodec output timing
26/08/17 fix(mpv): schedule MediaCodec output by presentation time
26/08/16 fix(mpv): remove synchronous queries from output hot path
26/08/16 fix(mpv): cache runtime properties off hot state path
26/08/16 fix mpv main thread ANR diagnostics
26/08/16 fix(mpv): minimize TV startup reconfigurations
26/08/16 fix(mpv): optimize TV direct audio and subtitles
26/08/16 fix(mpv): restore TV direct subtitle performance
26/08/16 fix(mpv): avoid TV startup output rebuild
26/08/16 fix(mpv): stabilize DV7 HDR10 fallback and audio routing
26/08/16 fix: keep MPV DV7 HDR10 fallback on direct output
26/08/15 fix: restore stable MPV DV7 HDR10 fallback
26/08/15 fix: preserve AC-3 multichannel PCM fallback
26/08/15 fix: improve Exo audio output diagnostics
26/08/15 fix: stabilize Dolby Vision and audio playback
26/08/15 fix: stabilize DV7 to P8.1 playback
26/08/15 feat: optimize DV7 playback labels and push play
26/08/15 feat: improve Dolby Vision and playback performance controls
26/08/14 feat: support per-option automatic playback overrides
26/08/14 feat: update mpv audio and playback diagnostics
26/08/14 feat: default Vulkan video path to direct
26/08/14 fix: stabilize MPV render path selection
26/08/13 fix: refresh bundled MPV libraries after app updates
26/08/12 feat: add GPU render load diagnostics
26/08/12 fix: optimize Android Vulkan HDR power usage
26/08/11 fix: clarify Dolby Vision fallback and reduce Vulkan GPU load
26/08/11 feat: add Exo AV3A software decoding
26/08/11 fix: stabilize Android MPV playback and passthrough
26/08/10 fix: stabilize Dolby Vision fallback and diagnostics
26/08/10 feat: finalize FongMi 5.6.0 sync
26/08/10 feat: sync FongMi playback stack and native dependencies
26/08/09 fix: port upstream playback end-state handling
26/08/07 Handle invalid DNS-over-HTTPS URLs
26/08/07 Handle task backgrounding on legacy TV firmware
26/08/05 Update Chrome user agent
26/08/01 Defer DNS-over-HTTPS initialization
26/07/26 Add cookie parsing for live playlists
26/07/16 Fix Leanback QR server address

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-08-10 04:49
- **原始版本**: 5.5.6
- **编译版本**: 260810-12-webhtv_dev
- **提交哈希**: [322a7fe](https://github.com/IsayIsee/webhtv/commit/322a7fe5133c2d82fbdfdc1d145c3465141497f6)

**详细日志/Changelog**:

```
26/08/10 merge: resolve OkProxySelector conflict — integrate health checking with rate-limited logging
26/08/07 chore: declare vibration permission
26/08/07 fix: keep mpv buffering and hls seeks accurate
26/08/07 fix: stabilize seek progress and mpv buffer timeline
26/08/07 fix: refine player dialog remote focus
26/08/07 feat: choose playback engine from dialog
26/08/07 merge: beta into main
26/08/07 fix: preserve mpv frame during transient seek
26/08/07 fix: preload opaque HTTP sources in mpv
26/08/07 fix: keep episode grid layout across fullscreen rotation
26/08/07 fix: handle ijk long-url playback errors
26/08/07 fix: keep paused buffer timeline live
26/08/06 fix: stabilize mpv and ijk buffering
26/08/06 fix: stabilize immersive audio layout
26/08/06 feat: improve paused preload across player kernels
26/08/06 feat: improve playback buffering and disk preload
26/08/05 fix: compact Quark episode titles
26/08/05 fix: synchronize MPV AImageReader frames
26/08/05 fix: support EXO playback on older Android versions
26/08/04 fix: enable live program catchup selection
26/08/04 fix: stabilize live stream playback
26/08/02 fix: stabilize EXO app proxy VOD buffering
26/08/02 fix: decode PNG-wrapped HLS segments in MPV
26/08/02 fix: align MPV sniffed media request headers
26/08/02 fix: support episode title regex on Android 9
26/08/01 feat: consolidate playback profiles into auto and light
26/08/01 fix: restore MPV proxy seeking and guard startup rotation
26/08/01 fix: restore EXO dynamic network protection
26/08/01 fix: keep MPV TV direct output in production
26/08/01 fix: internalize playback automatic optimizations
26/08/01 fix: shorten MPV HLS bitrate status
26/08/01 fix: show all playback performance parameters
26/08/01 fix: restore visible experiment controls and reset
26/08/01 fix: simplify playback performance controls
26/08/01 fix: simplify playback performance settings UI
26/08/01 fix: recover EXO after decoder resources are reclaimed
26/08/01 fix: use system font fallback for MPV subtitles
26/07/31 fix: allow scaling native ASS subtitles in MPV
26/07/31 fix: avoid reusing config name when adding source
26/07/31 fix: hide cast action in TV fullscreen controls
26/07/31 fix: unify background playback and audio mode PiP
26/07/31 feat: add compatible profile retention audit
26/07/31 feat: add lightweight profile retention assessment
26/07/31 feat: merge balanced playback profile into auto
26/07/31 feat: add playback profile A/B validation
26/07/31 feat: constrain EXO single-rate network rescue
26/07/31 feat: add EXO frame scheduling A/B
26/07/30 test: add playback scenario matrix
26/07/30 feat: add playback experiment rollback
26/07/30 feat: learn IJK runtime fallbacks
26/07/29 feat: control IJK decode pressure
26/07/29 feat: recover IJK realtime backlog
26/07/29 feat: adapt IJK finite buffer by scene and memory
26/07/29 feat: classify IJK stream scenes from manifests
26/07/28 feat: prioritize MPV HLS preloading
26/07/28 feat: add MPV resource pressure degradation
26/07/28 feat: add MPV HLS controlled variant fallback
26/07/28 feat: clarify MPV cache time controls
26/07/28 feat: manage MPV back cache from seek behavior
26/07/28 feat: scale MPV forward cache from runtime facts
26/07/28 feat: add MPV automatic controller baseline
26/07/28 feat: recover EXO RTSP live lag
26/07/27 feat: add versioned EXO decoder runtime blacklist
26/07/27 feat: prioritize foreground EXO playback
26/07/27 feat: isolate EXO rebuffer learning
26/07/27 feat: adapt EXO playback thresholds
26/07/27 feat: make EXO throughput estimates path aware
26/07/27 feat: separate EXO safety constraints from Media3 ABR
26/07/27 feat: adapt EXO buffering to memory pressure
26/07/27 feat: split EXO automatic load control modes
26/07/27 feat: size EXO target buffer from demand
26/07/26 feat: unify playback decision telemetry
26/07/26 feat: publish playback track and decoder facts
26/07/26 feat: publish playback system condition facts
26/07/26 feat: publish playback memory pressure facts
26/07/26 feat: classify playback resources and paths
26/07/25 feat: add shared playback auto context
26/07/25 fix: gate byte slope to continuous progressive streams
26/07/25 fix: separate average and burst media bitrate estimates
26/07/25 fix: protect MPV IJK HLS proxy disk cache
26/07/25 fix: protect EXO disk cache capacity
26/07/25 feat: add shared disk cache capacity policy
26/07/25 fix: keep IJK input queues bounded
26/07/25 fix: restore Media3 initial bandwidth estimates
26/07/25 fix: apply EXO adaptive bitrate cap
26/07/25 fix: preserve HLS master playlist variants
26/07/25 docs: add automatic playback implementation checklist
26/07/24 fix: preserve semantic compact episode titles
26/07/24 fix: isolate CSP protobuf classes
26/07/24 docs: deepen automatic playback performance review
26/07/23 docs: document automatic playback performance strategy
26/07/23 feat: consolidate appearance settings
26/07/23 feat: improve proxy rule suggestions and editing
26/07/23 refactor: remove duplicate mpv render setting
26/07/23 fix: handle bracketed episode prefixes
26/07/23 fix: preserve directional episode titles
26/07/23 fix: expand compact episode title parsing
26/07/23 fix: improve compact episode title matching
26/07/23 feat: add persistent playback sync servers
26/07/23 fix: sync playback history deletions
26/07/22 fix: keep CNB as primary update source
26/07/22 fix: restore EXO Dolby Vision HDR10 fallback
26/07/22 fix: use browser identity for web sniffing
26/07/22 revert: keep diagnostic sniffing webview configuration
26/07/22 fix: restore stock sniffing webview behavior
26/07/22 fix: keep media user agent out of web sniffing
26/07/22 refactor: humanize network protection status
26/07/22 fix: remove duplicate playback metrics
26/07/22 fix: restore MPV playback diagnostics
26/07/22 fix: simplify network guard toggle and hide karaoke control
26/07/22 refactor: clarify playback panel sections
26/07/22 fix: humanize panel and estimate HLS bitrate
26/07/22 refactor: simplify playback diagnostics panel
26/07/22 fix: expose actionable network guard metrics
26/07/22 fix: recover adaptive speed before full buffer saturation
26/07/22 fix: preserve network guard during ready-state reset
26/07/22 debug: trace EXO network guard runtime decisions
26/07/22 fix: use emergency speed rescue when buffer deadline is short
26/07/22 fix: apply floor rescue during transient bandwidth deficits
26/07/22 fix: preserve EXO network guard across rebuffering
26/07/22 feat: add deadline-aware adaptive EXO network guard
26/07/22 feat: finalize imperceptible dynamic EXO network guard
26/07/22 feat: add adaptive exo network guard
26/07/22 feat: add fixed exo network protection speeds
26/07/21 fix: isolate exo frame timing across interruptions
26/07/21 feat: add exo frame release timing diagnostics
26/07/21 fix: prioritize time buffer in exo auto mode
26/07/21 fix: circuit-break failed external preload
26/07/21 fix: extend loopback preload coverage
26/07/21 fix: keep loopback preload active behind playback
26/07/21 feat: make exo auto buffering adapt during playback
26/07/21 feat: expose exo frame timing diagnostics
26/07/21 fix: show exo media bitrate estimates in osd
26/07/21 fix: allow repeated HTTP EOF range recovery
26/07/21 fix: recover truncated HTTP playback reads with range resume
26/07/21 fix: improve playback metadata diagnostics and disable remote agent cleanly
26/07/21 feat: expose EXO tunneling runtime diagnostics
26/07/21 feat: detect EXO tunneling playback stalls
26/07/21 feat: add EXO tunneling first-frame watchdog
26/07/21 feat: remember EXO tunneling failures per codec
26/07/21 feat: fallback from EXO tunneling once on decoder failure
26/07/21 feat: gate EXO tunneling with eligibility policy
26/07/21 feat: apply and restore EXO display modes
26/07/21 feat: add television output mode policy
26/07/21 perf: separate codec track bitrate from network target
26/07/21 refactor: introduce playback capability report
26/07/21 fix: remove unsafe Dolby Vision profile fallback
26/07/21 perf: throttle playback diagnostic logs
26/07/21 perf: stabilize EXO high-bitrate playback
26/07/20 fix: serialize player source resolution

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-07-20 09:05
- **原始版本**: 5.5.6
- **编译版本**: 260720-16-webhtv_dev
- **提交哈希**: [d76415f](https://github.com/IsayIsee/webhtv/commit/d76415fff01a81043054661d790b57d5d295e430)

**详细日志/Changelog**:

```
26/07/20 fix: correct WeChat webhook JSON format in sync workflow
26/07/20 Merge remote-tracking branch 'origin/webhtv_dev' into webhtv_dev
26/07/20 Merge branch 'main' into webhtv_dev
26/07/20 merge: add LAN APK push
26/07/20 fix: select APK after choosing target device
26/07/20 feat: push local APKs over LAN
26/07/20 merge: add GitHub update fallback
26/07/20 fix: fall back to GitHub for app updates
26/07/20 merge: migrate CNB repositories to fish2035
26/07/20 fix: migrate in-app CNB links
26/07/20 ci: migrate optional CNB release mirror
26/07/20 merge: integrate MPV automatic 4K direct output fixes
26/07/20 fix: prioritize stable direct output for 4K MPV
26/07/20 fix: switch 4K MPV auto output before first frame
26/07/20 merge: integrate login state learning scalability fixes
26/07/20 fix: ignore diagnostic logs during login learning
26/07/20 fix: scale login state learning for large file sets
26/07/20 merge: integrate main-2 playback and diagnostics updates
26/07/20 docs: clarify playback performance choices
26/07/20 perf: keep automatic MPV direct output across episodes
26/07/19 fix: reuse MPV direct-output context across media
26/07/19 docs: document MPV TV output optimization
26/07/19 fix: treat MPV AImageReader starvation as transient
26/07/19 perf: reduce MPV surface and track update churn
26/07/19 feat: add adaptive MPV TV surface output
26/07/19 feat: add MPV TV output modes
26/07/19 fix: improve TV playback performance dialog focus
26/07/19 docs: finalize websocket danmaku build workflow
26/07/19 test: calibrate websocket danmaku load budgets
26/07/19 test: complete websocket danmaku device matrix
26/07/19 test: add websocket danmaku integration coverage
26/07/19 feat: aggregate live danmaku diagnostics
26/07/19 fix: align live danmaku with playback lifecycle
26/07/19 fix: clear stale live danmaku render work
26/07/19 perf: bound live danmaku render admission
26/07/19 perf: admit live danmaku by available tracks
26/07/19 perf: measure live danmaku off the main thread
26/07/19 feat: add Media3 live danmaku batch API
26/07/19 feat: expire and measure live danmaku backlog
26/07/19 feat: batch live danmaku delivery
26/07/19 feat: bound live danmaku input queues
26/07/19 feat: parse live danmaku messages safely
26/07/19 feat: retry live danmaku with jitter
26/07/19 feat: isolate live danmaku connection generations
26/07/19 feat: route local live danmaku directly
26/07/19 feat: add isolated live danmaku websocket client
26/07/19 feat: classify and sanitize danmaku sources
26/07/19 fix: apply danmaku visibility consistently
26/07/19 fix: restore danmaku across controller replacement
26/07/19 fix: clear danmaku across playback lifecycle

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-07-19 05:49
- **原始版本**: 5.5.6
- **编译版本**: 260719-05-webhtv_dev
- **提交哈希**: [88bdcf8](https://github.com/IsayIsee/webhtv/commit/88bdcf8eb23c6b08202e6b49f5bdca2b159e4255)

**详细日志/Changelog**:

```
26/07/19 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/07/19 merge: reduce hidden karaoke timeline overhead
26/07/19 fix: skip hidden karaoke timeline updates
26/07/19 merge: preserve site injection and WebHome extensions in backups
26/07/19 fix: continue backup restore when optional data is incomplete
26/07/19 fix: preserve injection and WebHome extensions in backups
26/07/19 merge: MPV Vulkan zero-copy and history URL fix
26/07/19 fix: strip config suffix from history vod id
26/07/19 feat: enable MPV MediaCodec Vulkan zero-copy
26/07/19 merge: restore YouTube live sniff fallback
26/07/19 fix: restore YouTube live sniff fallback
26/07/19 merge: integrate playback optimization and diagnostics
26/07/19 fix: prevent cast crash before playback is ready
26/07/19 refactor: generalize playback link diagnostics naming
26/07/19 fix: add TV remote focus to MPV config dialogs
26/07/18 fix: tolerate invalid mpv configs and restore URL import
26/07/18 feat: add TV pan diagnostics control
26/07/18 feat: marquee focused search titles
26/07/18 fix: shorten backup file names
26/07/18 feat: add full-chain pan network diagnostics
26/07/18 feat: add pan network diagnostic core
26/07/18 feat: adapt EXO startup buffer to prior rebuffering
26/07/18 Clarify external proxy boundaries
26/07/18 Classify playback error stages
26/07/18 Trace playback route ownership
26/07/18 Trace EXO preload lifecycle
26/07/18 Trace startup and rebuffer intervals
26/07/18 Trace playback startup stages
26/07/18 Add per-playback trace identifiers
26/07/18 Gate MPV detailed diagnostics behind demand
26/07/18 Throttle MPV cache observer fallback
26/07/18 Defer MPV cache fallback until file load
26/07/18 Prefer MPV cache property observers
26/07/18 Lock MPV option priority boundaries
26/07/18 Implement MPV network recovery ownership policy
26/07/18 fix: tune mpv rebuffer recovery profiles
26/07/18 test: lock mpv fast startup cache policy
26/07/18 feat: add automatic playback performance profile
26/07/18 feat(exo): add playback buffer diagnostics
26/07/18 fix(exo): separate rebuffer recovery presets
26/07/18 fix(exo): rebalance load control heap budget
26/07/18 fix(exo): bound preload range and defaults
26/07/18 fix(exo): separate preload buffer watermarks
26/07/18 fix(exo): scope playback priority to active io
26/07/18 refactor(exo): lock fast start thresholds
26/07/18 fix(exo): enforce target buffer capacity
26/07/18 fix(exo): preserve requested buffer capacity
26/07/18 fix(exo): cap buffer target by heap budget
26/07/17 fix(exo): preserve finite remote preload threads
26/07/17 feat(exo): limit loopback proxy preload concurrency
26/07/17 feat(exo): prioritize playback over preload
26/07/17 fix(exo): invalidate stale preload generations
26/07/17 fix(exo): wait for safe buffer before preload
26/07/17 fix(exo): stop preload while buffering
26/07/17 fix(exo): defer preload until playable
26/07/17 fix(exo): start preload after buffered position
26/07/17 build: verify bundled mpv native assets

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-07-17 13:02
- **原始版本**: 5.5.6
- **编译版本**: 260717-12-webhtv_dev
- **提交哈希**: [7adf051](https://github.com/IsayIsee/webhtv/commit/7adf051816832f5ac0a190e1d725717b343febe8)

**详细日志/Changelog**:

```
26/07/17 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/07/17 build: verify bundled mpv native assets
26/07/17 fix: map MPV ISO tracks by source PID
26/07/17 fix: map MPV ISO track metadata by playlist

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-07-17 05:39
- **原始版本**: 5.5.6
- **编译版本**: 260717-05-webhtv_dev
- **提交哈希**: [2e5f9df](https://github.com/IsayIsee/webhtv/commit/2e5f9df6477f2562059f1f0240208a56a23cdec0)

**详细日志/Changelog**:

```
26/07/17 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/07/17 fix: keep mobile offset dialog at bottom
26/07/17 docs: document mpv curl http2 native stack
26/07/17 build: enable mpv curl http2 on armv7
26/07/17 build: pin mpv curl http2 native stack
26/07/17 build: enable mpv curl http2 on arm64
26/07/17 build: add mpv libcurl http2 support
26/07/17 fix: share audio content state with control dialog
26/07/17 fix: recognize music content in audio controls
26/07/17 fix: scope audio controls to audio playback
26/07/17 docs: update mpv native build baseline
26/07/17 docs: record stable latest mpv combination
26/07/17 build: update armv7 mpv native stack
26/07/17 build: lock stable latest mpv combination
26/07/17 test: use upstream mpv ffmpeg 8.0.1 combination
26/07/17 test: restore latest mpv after lifecycle fix
26/07/17 fix: serialize mpv context recreation after teardown
26/07/17 build: support alternate mpv native lock files
26/07/17 docs: document mpv native hotfix compatibility
26/07/17 fix: restore verified mpv binaries for android
26/07/17 fix: install android-stable mpv native libraries
26/07/17 fix: pin android-stable mpv native revision
26/07/17 test: build latest mpv with previous libplacebo
26/07/17 test: isolate libplacebo native regression
26/07/17 test: isolate mpv native upgrade regression
26/07/17 revert: restore mpv context reset behavior
26/07/17 fix: reuse mpv context across media changes
26/07/17 build: install upgraded mpv native libraries
26/07/16 build: pin mpv version check to release tag
26/07/16 build: upgrade mpv native dependencies
26/07/16 chore: stop tracking ignored plans
26/07/16 fix: defer leanback flag selection refresh
26/07/16 docs: add netdisk playback optimization plan
26/07/16 Optimize playback rebuffering and mpv config precedence
26/07/16 fix: avoid synthetic referer for MPV local proxies

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-07-16 05:37
- **原始版本**: 5.5.6
- **编译版本**: 260716-05-webhtv_dev
- **提交哈希**: [6f9e67d](https://github.com/IsayIsee/webhtv/commit/6f9e67d4d0cb814be282af8e83810b67dd45c798)

**详细日志/Changelog**:

```
26/07/16 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/07/16 fix: preserve original search keyword conversion
26/07/16 fix: restore all global search sources
26/07/16 fix: restore original search source inclusion
26/07/16 fix: improve sync workflow merge conflict handling
26/07/16 Merge branch 'main' into webhtv_dev
26/07/16 fix: align leanback audio light effect halo
26/07/16 fix: decouple leanback playback options state
26/07/16 fix: hide mobile karaoke effects outside immersive audio
26/07/16 fix: pin leanback lyrics search sheet position
26/07/16 fix: keep leanback lyrics search sheet height stable
26/07/16 fix: stabilize leanback lyrics search results
26/07/16 feat: add immersive audio toggle to leanback player settings
26/07/16 fix: restore leanback in-player settings dialog
26/07/16 fix: lock leanback playback options sheet height
26/07/16 fix: center leanback lyrics offset label
26/07/16 fix: preserve leanback playback options height
26/07/16 fix: switch leanback playback option tabs in place
26/07/16 chore: align leanback audio option label
26/07/16 fix: simplify leanback playback controls
26/07/16 chore: synchronize playback experience updates
26/07/16 merge: add Exo DV5 and DV7 HDR10 fallback
26/07/16 fix: force Exo DV5 HDR10 fallback
26/07/15 fix: make Exo Dolby Vision HDR10 fallback safe
26/07/16 merge: fix MPV playback regressions
26/07/16 fix: bypass ISO probing for regular pan media
26/07/16 fix: advance MPV VOD after playback ends
26/07/16 fix: decouple VOD rotation and control lock
26/07/16 fix: prevent release MPV initialization crash
26/07/15 merge: MPV config manager redesign
26/07/15 feat: redesign MPV config management
26/07/15 fix: decouple live control lock from orientation
26/07/15 docs: update MPV native build guidance
26/07/15 fix: stabilize Blu-ray ISO timeline and seeking
26/07/15 fix: map Blu-ray ISO track languages by stream order
26/07/15 fix: restore Blu-ray ISO track languages in MPV
26/07/15 debug: log MPV track names and languages
26/07/15 fix: expose MPV track languages in selector
26/07/15 fix: keep all label in search progress
26/07/15 fix: preserve concurrent native search results
26/07/15 feat: make interface scale presets more compact
26/07/15 fix: keep live orientation when unlocking controls
26/07/15 fix: ignore playback controls after service release

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-07-14 05:27
- **原始版本**: 5.5.6
- **编译版本**: 260713-17-webhtv_dev
- **提交哈希**: [dd7d57c](https://github.com/IsayIsee/webhtv/commit/dd7d57c1bb45814219f05ecce2e7b336472a090b)

**详细日志/Changelog**:

```
26/07/13 Merge branch 'main' into webhtv_dev
26/07/13 merge: add remote ISO playback support
26/07/13 fix: harden remote ISO detection and diagnostics
26/07/13 feat: support remote DVD and Blu-ray ISO playback
26/07/13 docs: add reproducible IJK native build guide
26/07/13 merge: migrate CNB release repository
26/07/13 fix: migrate CNB release repository
26/07/13 fix: refine playback performance dialog actions
26/07/13 fix: compact playback performance dialog actions
26/07/13 fix: improve IJK Bilibili seek and playback
26/07/13 fix: preserve IJK pan playback and adapt Bilibili DASH
26/07/13 fix: add IJK SegmentBase DASH native support
26/07/13 fix: restore TVBoxOSC IJK pan playback

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-07-13 06:05
- **原始版本**: 5.5.6
- **编译版本**: 260713-08-webhtv_dev
- **提交哈希**: [cc0a34b](https://github.com/IsayIsee/webhtv/commit/cc0a34b53d02578d48a823404203667e0a21f674)

**详细日志/Changelog**:

```
26/07/13 Merge branch 'main' into webhtv_dev
26/07/13 fix: restore IJK FFmpeg 4 HLS compatibility
26/07/13 fix: add native IJK support for Bilibili DASH
26/07/12 fix: support Bilibili MPD across player kernels
26/07/12 merge: optimize GitHub update checks
26/07/12 fix: speed up GitHub update checks
26/07/12 feat(webhome): add recommendation source preference
26/07/12 feat: add player-specific performance settings
26/07/12 feat: improve player track and danmaku panels
26/07/12 feat: complete app backup and git cloud restore
26/07/12 fix(mobile): adapt landscape layout to window bounds
26/07/12 fix: render MPV software Dolby Vision with gpu-next
26/07/12 fix: align fullscreen gesture regions
26/07/12 build: add reproducible MPV native toolchain
26/07/12 docs: record MPV native dependency baseline
26/07/11 build: timestamp fast release versions
26/07/11 fix: restore MPV LUT slider with Vulkan support
26/07/11 build: add optional fast release mode
26/07/11 merge: injected Python live playback fix
26/07/11 fix: support injected Python live playback
26/07/11 fix: support mpv subtitle hot switching
26/07/11 feat: split live tap controls by screen side
26/07/11 fix: adapt live fullscreen orientation
26/07/11 fix: recognize injected live spiders
26/07/11 fix: refresh source when switching player
26/07/11 fix: make jar youtube MPD playback usable
26/07/10 feat: add lightweight playback performance profile
26/07/10 fix: disable audio passthrough in recommended profile
26/07/10 fix: warm injected CSP sites after config load
26/07/10 ci: ignore deprecated CNB plugin output command
26/07/10 revert: remove youtube push routing changes
26/07/10 Merge branch 'fix/pan-playback-regression-20260710'
26/07/10 ci: publish large APKs as CNB release assets
26/07/10 fix: apply live playback headers consistently
26/07/10 feat: add playback performance help dialog
26/07/10 docs: reorganize project readme
26/07/10 fix: improve mpv config history and player switching
26/07/10 fix: add ExoPlayer Dolby Vision HEVC fallback

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-07-10 10:29
- **原始版本**: 5.5.6
- **编译版本**: 260710-10-webhtv_dev
- **提交哈希**: [093995d](https://github.com/IsayIsee/webhtv/commit/093995ddf8ac818d0db49bd2d252915f64b3f580)

**详细日志/Changelog**:

```
26/07/10 Merge remote-tracking branch 'origin/main' into webhtv_dev
26/07/10 Merge branch 'main' into webhtv_dev
26/07/10 fix: improve mpv config history and player switching
26/07/10 feat: add playback performance help dialog
26/07/10 fix: install Android SDK platform 37.0 in CI
26/07/10 Merge branch 'feature/android-mpv-player'
26/07/10 fix: apply live playback headers consistently
26/07/10 fix: preserve push playlist details
26/07/10 fix: stabilize youtube push playback
26/07/09 fix: stabilize remote relay origin identity
26/07/09 fix: adapt mobile search grid to result width
26/07/09 fix: stabilize mpv surface resize
26/07/09 feat: add mpv vulkan renderer diagnostics
26/07/09 fix: prevent duplicate decode switch tap
26/07/09 fix: use three columns for portrait history
26/07/09 fix: refresh parsed source when switching decode
26/07/09 feat: apply HLS adblock in MPV proxy
26/07/09 fix: compact mobile live program guide
26/07/09 fix: align MPV LUT preview slide with Exo
26/07/09 feat: add MPV native LUT shader pipeline
26/07/09 feat: add MPV config management
26/07/08 feat: add MPV secondary subtitle selection
26/07/08 docs: update Android build documentation
26/07/08 feat: report MPV native end-file details
26/07/08 fix: cache MPV VOD segments during playback
26/07/08 fix: show unsupported media tracks
26/07/08 fix: stabilize MPV default surface resizing
26/07/08 Revert \"fix: show unsupported media tracks\"
26/07/08 Revert \"fix: cache MPV HLS segments while streaming\"
26/07/08 fix: cache MPV HLS segments while streaming
26/07/08 fix: show unsupported media tracks
26/07/08 fix: select highest HLS variant for MPV
26/07/08 fix: improve MPV HLS handling
26/07/08 fix: adapt single episode button width
26/07/08 fix: support MPV audio passthrough and AAC preference
26/07/08 fix: handle native player audio focus
26/07/08 fix: expose mpv cache state
26/07/08 fix: map subtitle styles to mpv
26/07/08 fix: support MPV repeat and chapters
26/07/08 fix: reject DRM media for MPV
26/07/08 fix: publish MPV video size before first frame
26/07/08 fix: sync MPV surface size before render
26/07/08 fix: harden MPV HLS proxy responses
26/07/08 fix: classify MPV playback errors
26/07/08 fix: preserve bitmap subtitle mime types
26/07/08 fix: support MPV playback offsets
26/07/08 fix: support MPV HLS proxy range responses
26/07/08 fix: complete playback diagnostics fields
26/07/08 fix: correct media diagnostics track state
26/07/08 fix: show current media diagnostics for mpv and ijk
26/07/08 feat: expose mpv media tracks
26/07/08 fix: refresh source when switching decode mode
26/07/08 fix: refresh source when switching player kernels
26/07/07 feat: add Android MPV player integration

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-07-09 06:43
- **原始版本**: 5.5.6
- **编译版本**: 260708-16-webhtv_dev
- **提交哈希**: [518bddf](https://github.com/IsayIsee/webhtv/commit/518bddf4e1e42489bd59017dd3925ada2867d100)

**详细日志/Changelog**:

```
26/07/08 fix: branch name
26/07/08 fix: Secrets

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-07-08 08:04
- **原始版本**: 5.5.6
- **编译版本**: 260708-15-webhtv_dev
- **提交哈希**: [42271b6](https://github.com/IsayIsee/webhtv/commit/42271b65c77c65547ee99fd7fbb9df19b3733977)

**详细日志/Changelog**:

```
26/07/08 feat: 增加自动同步和合并

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-07-07 06:40
- **原始版本**: 5.5.6
- **编译版本**: 260707-10-webhtv_dev
- **提交哈希**: [60ec070](https://github.com/IsayIsee/webhtv/commit/60ec070dffa393a91f864be3a4d134ccc89cb862)

**详细日志/Changelog**:

```
26/07/07 Merge branch 'main' into webhtv_dev
26/07/07 Merge branch 'upgrade/media3-1.11-fongmi-20260705'
26/07/06 Refine CSP warmup dialog controls
26/07/06 Add custom CSP warmup site selection
26/07/06 Refine CSP warmup dialog controls
26/07/06 Add custom CSP warmup site selection
26/07/06 Fix Git cloud editor text padding
26/07/06 Fix Git cloud text editor sizing
26/07/06 Fix TV opening ending adjustment keys
26/07/06 Fix settings config and restore dialogs
26/07/06 Fix Git cloud editor text padding
26/07/06 Fix Git cloud text editor sizing
26/07/06 Fix TV opening ending adjustment keys
26/07/06 Fix settings config and restore dialogs
26/07/06 Document Media3 build requirements
26/07/06 Separate codec focus and track states
26/07/06 Reset codec panel scroll on tab switch
26/07/06 Fix TV focus for playback panels
26/07/06 Improve playback diagnostics panels
26/07/06 Move playback performance controls into panel
26/07/06 Add playback performance presets
26/07/06 Fix prefilled config add saving mode
26/07/06 Reset video surface when switching back to hard decode
26/07/06 Retry hard decode after manual switch
26/07/06 Improve landscape diagnostics readability
26/07/06 Improve playback diagnostics layout
26/07/06 Compact playback diagnostics HUD
26/07/06 Highlight current tracks in codec capability diagnostics
26/07/06 Tune playback diagnostics HUD presentation
26/07/06 Refine diagnostics HUD and codec capability UI
26/07/06 Improve playback diagnostics HUD layout
26/07/06 Add hardware codec capability diagnostics
26/07/06 Improve playback diagnostics and audio fallback
26/07/06 Add Exo FFmpeg soft decode load shedding
26/07/06 Expose playback optimization status
26/07/06 Clarify Exo track over-capability diagnostics
26/07/06 Prefer platform audio during Exo soft video decode
26/07/06 Revert Exo FFmpeg renderer queue tuning
26/07/06 Tune FFmpeg software video decode
26/07/06 Revert \"Prevent Exo soft decode from exceeding video limits\"
26/07/06 Prevent Exo soft decode from exceeding video limits
26/07/06 Constrain Exo enhanced profile for software decode
26/07/05 Fix config add dialog mode
26/07/06 Add adaptive Exo video profile downgrades
26/07/06 Point Media3 lock to pushed source branch
26/07/06 Upgrade FongMi Media3 to 1.11 alpha
26/07/05 Optimize Exo playback with latest Media3 fork
26/07/05 Optimize Exo enhanced video profile selection

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-07-06 00:48
- **原始版本**: 5.5.6
- **编译版本**: 260706-08-webhtv_dev
- **提交哈希**: [948b8c9](https://github.com/IsayIsee/webhtv/commit/948b8c98018c6a50a68cbe91f8d5ca9d6d0518e0)

**详细日志/Changelog**:

```
26/07/06 Merge branch 'main' into webhtv_dev
26/07/05 Fix config add dialog mode
26/07/05 Fix dialog action button layout
26/07/05 Fix leanback config dialog button truncation
26/07/05 Improve custom dialogs and playback controls
26/07/05 Fix mobile light dialog text colors
26/07/05 Fix mobile site dialog text colors
26/07/05 Force hardware video decode by default
26/07/05 Dismiss update check toast when dialog opens
26/07/05 Optimize update check requests
26/07/05 Fix mobile config history dialog colors
26/07/04 Refine mobile live list style setting
26/07/04 Add mobile live list style setting
26/07/04 Improve mobile live item contrast on dark wallpapers
26/07/04 Tune mobile live selected color
26/07/04 Tune mobile live selected item contrast
26/07/04 Improve mobile live list readability on light wallpapers
26/07/04 Use custom mobile site dialog shell
26/07/04 Use custom config history dialog shell
26/07/04 Use custom remote trust action dialogs
26/07/04 Use custom remote add device dialog
26/07/04 Polish quick search result item background
26/07/04 Use custom config dialog with optional name
26/07/04 Improve live source action icon contrast
26/07/04 Use custom manage page dialogs
26/07/04 Merge branch 'feature/dialog-ui-style-20260704' into fongmi-sync
26/07/04 Use custom login state learn dialog
26/07/04 Use overlay for danmaku setting side panel
26/07/04 Fix danmaku setting side sheet background
26/07/04 Polish mobile filter dialog glass style
26/07/04 Apply glass style to live source dialog
26/07/04 Increase dialog glass opacity
26/07/04 Polish player dialog glass styling
26/07/04 Merge danmaku search list focus fix
26/07/04 Fix danmaku search list focus highlight
26/07/03 Optimize danmaku rendering pipeline
26/07/03 Optimize danmaku reload performance

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-07-03 06:18
- **原始版本**: 5.5.6
- **编译版本**: 260703-13-webhtv_dev
- **提交哈希**: [71eb72a](https://github.com/IsayIsee/webhtv/commit/71eb72abfbdbcf21eb0841754fccadbb0b40e97c)

**详细日志/Changelog**:

```
26/07/03 Merge branch 'fish2018:main' into webhtv_dev
26/07/03 Add mobile OSD settings dialog
26/07/03 Add tablet live mode setting
26/07/03 Match TV OSD dialog to player button layout
26/07/03 Polish TV OSD settings dialog
26/07/03 Add TV exit confirmation dialog
26/07/03 Fix TV danmaku search focus
26/07/03 Add TV playback params control
26/07/03 Fix Nostr TV playback return route
26/07/03 Fix player button dialog top clipping
26/07/03 Fix site dialog group reset
26/07/02 Merge branch 'fish2018:main' into webhtv_dev
26/07/02 Merge branch 'fongmi-sync' into main
26/07/02 Add audio passthrough setting
26/07/02 Disable bottom danmaku
26/07/02 Remember player brightness
26/07/02 Refresh parse list after config reload
26/07/02 Fix site search and custom CSP parses input

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-07-02 00:26
- **原始版本**: 5.5.6
- **编译版本**: 260702-08-webhtv_dev
- **提交哈希**: [8fe278c](https://github.com/IsayIsee/webhtv/commit/8fe278c583b198fadf305b00ba388b0b7ab241d9)

**详细日志/Changelog**:

```
26/07/02 Merge branch 'main' into webhtv_dev
26/07/01 fix update manifest selection
26/07/01 Decode release notes markdown input
26/07/01 Add app language selection
26/07/01 Preserve size in compact episode titles
26/07/01 Merge branch 'main' into fongmi-sync
26/06/30 chore: sync upstream fongmi baseline
26/06/30 Fix epg title parse
26/06/29 Fix crash
26/06/30 fix: support ffmpeg dts audio fallback diagnostics
26/06/30 fix: keep exo enhanced audio fallback diagnostics
26/06/30 fix: refresh async danmaku and hot word focus
26/06/30 fix: align extension enable state ui
26/06/30 fix: keep resolution osd after lut playback
26/06/29 Merge branch 'bugfix/tv-card-click-service-null-20260629' into fongmi-sync
26/06/29 Fix playback resume for dynamic episode URLs
26/06/29 Fix TV playback history save on exit
26/06/29 Restore live URL scheme parsing
26/06/29 Fix mobile live channel selection state
26/06/29 Fix about dialog initial window layout
26/06/29 Fix mobile playback history save on exit
26/06/29 chore: sync upstream version to 5.5.6
26/06/29 style: compact TV playback control actions
26/06/29 chore: align mobile screen support manifest
26/06/29 refactor: centralize playback orientation handling

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-07-01 13:10
- **原始版本**: 5.5.5
- **编译版本**: 260701-20-webhtv_dev
- **提交哈希**: [216a48d](https://github.com/IsayIsee/webhtv/commit/216a48d808504a74a4328b4707f4d4af77f4ddea)

**详细日志/Changelog**:

```
26/07/01 Merge branch 'fish2018:main' into webhtv_dev
26/07/01 Add manual site dialog ordering
26/07/01 Default nonstandard parse types
26/07/01 Handle string parse types
26/07/01 Clean custom CSP files on save
26/07/01 Move custom CSP file button
26/07/01 Refine custom CSP file picker
26/07/01 Fix custom CSP local file handling
26/07/01 Add QuickJS drpy parser globals
26/07/01 Align cloud video mark episode selection with TV
26/07/01 Fix explicit cloud video episode selection
26/07/01 fix: respect disabled remote trust sessions
26/07/01 fix: simplify debug logs mobile layout
26/07/01 fix: keep debug logs page within viewport
26/07/01 chore: clarify git cloud cache button
26/07/01 fix: verify CNB create and search APIs
26/07/01 fix: normalize empty CNB create responses
26/07/01 fix: prevent debug log horizontal overflow
26/07/01 fix: use CNB owner repo creation endpoint
26/07/01 chore: improve git cloud debug diagnostics
26/07/01 chore: reduce debug log server noise
26/07/01 chore: log git cloud debug responses
26/07/01 fix: handle empty CNB git cloud repos
26/06/30 fix: support ffmpeg dts audio fallback diagnostics
26/06/30 fix: keep exo enhanced audio fallback diagnostics
26/06/30 fix: refresh async danmaku and hot word focus

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-30 06:50
- **原始版本**: 5.5.5
- **编译版本**: 260630-13-webhtv_dev
- **提交哈希**: [8d0fede](https://github.com/IsayIsee/webhtv/commit/8d0fede6c81e25bb227ab83263996e4271641407)

**详细日志/Changelog**:

```
26/06/30 Merge branch 'fish2018:main' into webhtv_dev
26/06/30 fix: align extension enable state ui
26/06/30 fix: keep resolution osd after lut playback
26/06/29 Launch tablet live in landscape fullscreen
26/06/29 Start live fullscreen on tablets

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-29 08:55
- **原始版本**: 5.5.5
- **编译版本**: 260629-16-webhtv_dev
- **提交哈希**: [c8d2dac](https://github.com/IsayIsee/webhtv/commit/c8d2dac6d8562b6d7c9e81339dc591a5211dc989)

**详细日志/Changelog**:

```
26/06/29 Merge branch 'fish2018:main' into webhtv_dev
26/06/29 Remove danmaku search input label
26/06/29 Consolidate danmaku display settings tabs
26/06/29 Simplify danmaku display settings
26/06/29 Add fixed danmaku row shortcuts
26/06/29 Redesign fullscreen danmaku search dialog
26/06/29 Improve mobile danmaku search controls
26/06/29 Refine mobile danmaku search dialog colors
26/06/29 Polish mobile danmaku search dialog UI
26/06/29 Show mobile danmaku search results in dialog
26/06/29 Fix danmaku search input dialog layout params
26/06/29 Use player fullscreen state for danmaku search
26/06/29 Fix mobile danmaku search keyboard overlap
26/06/29 Fix danmaku search result playback
26/06/29 Support object responses for danmaku search
26/06/29 Restore danmaku picker after child dialogs
26/06/29 Fix danmaku dialog return and white edges
26/06/29 Fix danmaku dialog overlay positioning
26/06/29 Fix video detail switch before playback service binds

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-29 07:36
- **原始版本**: 5.5.5
- **编译版本**: 260629-15-webhtv_dev
- **提交哈希**: [a40f1c4](https://github.com/IsayIsee/webhtv/commit/a40f1c4041d617897ababcb6d970a1b0361c548d)

**详细日志/Changelog**:

```
26/06/29 feat: 增加代理健康检查，如果代理不可用则降级到直连 fix: 版本已经最新还提示有更新
26/06/29 Merge branch 'main' into webhtv_dev
26/06/29 Fix playback resume for dynamic episode URLs
26/06/29 Fix TV playback history save on exit
26/06/29 Restore live URL scheme parsing
26/06/29 Fix mobile live channel selection state
26/06/29 Fix about dialog initial window layout
26/06/29 Fix mobile playback history save on exit

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-29 05:50
- **原始版本**: 5.5.5
- **编译版本**: 260629-13-webhtv_dev
- **提交哈希**: [ebeaef4](https://github.com/IsayIsee/webhtv/commit/ebeaef48c0a2a9756e8bf155ef4333d05340463b)

**详细日志/Changelog**:

```
26/06/29 chore: 由于 fish2018/webhtv 与 fongmi 同步代码的原因导致无法合并代码,因此 rebase 了代码 chore: 修改新 Update 检查代码来适配 TVBoxOS-Build 的升级路径
26/06/29
chore:　change Readme
26/06/24 docs: 增加 部署远程托管 WebHTV Remote Vercel Edge Relay 注意内容
26/06/24 fix: 格式占位符错误
26/06/24 chore: 优化版本检查代码
26/06/24 chore: 非手工检查更新时如果发生版本检查错误不提示
26/06/23 fix: 仓库填写错误
26/06/23 docs: 自定义内容说明
26/06/22 fix: 命名空间错误
26/06/19 merge: sync FongMi upstream through 1242ac7b3

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-27 15:37
- **原始版本**: 5.5.2
- **编译版本**: 260627-23-webhtv_dev
- **提交哈希**: [e653373](https://github.com/IsayIsee/webhtv/commit/e653373de87d2754df250f0e7d595f00b14cafff)

**详细日志/Changelog**:

```
26/06/27 Merge branch 'fish2018:main' into webhtv_dev
26/06/27 Merge fix-player-button-settings-tv-focus-20260627
26/06/27 Fix TV player button settings focus
26/06/27 merge: git cloud anonymous favorites
26/06/27 fix: require token for cnb search and fork actions
26/06/27 fix: add 2.5x playback speed preset
26/06/27 feat: allow anonymous git cloud browsing
26/06/27 feat: support dragging player button order
26/06/27 fix: use icons for player button actions
26/06/27 feat: add player button configuration
26/06/27 feat: enhance exo compatibility mode
26/06/27 fix: scope live source drawer to fullscreen
26/06/27 feat: add exo 4k compatibility mode

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-27 08:41
- **原始版本**: 5.5.2
- **编译版本**: 260627-16-webhtv_dev
- **提交哈希**: [660792f](https://github.com/IsayIsee/webhtv/commit/660792f451d4ec103584e08627d97fd93c1d0415)

**详细日志/Changelog**:

```
26/06/27 Merge branch 'fish2018:main' into webhtv_dev
26/06/27 feat: add tv compact title shortcut
26/06/27 fix: show tv quick search progress
26/06/27 feat: add compact title shortcut button
26/06/27 merge: compact episode title controls
26/06/27 fix: support scraper episode title formats
26/06/27 feat: move compact title toggle to playback controls
26/06/27 feat: add compact episode title option
26/06/27 merge: exo 4k60 research and webhome fixes
26/06/27 fix: guard webhome restore and collect selection
26/06/27 fix: restore native episode marquee
26/06/27 fix: restore original episode marquee speed
26/06/27 fix: restore episode marquee rendering
26/06/27 fix: stabilize episode marquee and ui scale steps
26/06/27 fix: tune episode marquee and ui scale
26/06/27 docs: record exo 4k60 device conclusion
26/06/27 merge: diagnostics controls update
26/06/27 fix: move diagnostics toggle into mobile controls
26/06/27 fix: toggle playback diagnostics panel
26/06/27 fix: move playback diagnostics osd panel
26/06/27 feat: add playback diagnostics osd
26/06/27 docs: add 4k60 exo decode analysis
26/06/27 merge: restore quick search base fixes
26/06/27 fix: make tv quick search drawer full height
26/06/27 fix: tune tv episode segment size
26/06/27 fix: show initial playback content metadata
26/06/27 fix: open webhome inline playback before resolving media
26/06/27 fix: recover webhome when returned url is empty
26/06/27 docs: compare non-exo decode strategies
26/06/27 docs: add exo hard decode optimization references
26/06/27 docs: document exo hard decode dependency gaps
26/06/27 fix: show tv quick search loading drawer
26/06/27 fix: open tv quick search dialog immediately
26/06/27 fix: anchor tv quick search dialog
26/06/27 fix: show tv quick search results in dialog
26/06/27 fix: restore tv quick search focus
26/06/27 fix: constrain custom recycler measurement
26/06/27 fix: align exo cache preload behavior
26/06/27 Revert \"fix: bypass cache for local proxy exo playback\"
26/06/27 fix: bypass cache for local proxy exo playback
26/06/26 fix: align exo ffmpeg renderer path
26/06/26 fix: size exo cache for preload
26/06/26 fix: add exo preload settings entry
26/06/26 fix: align exo precache settings
26/06/26 fix: improve tv lut quick panel navigation
26/06/26 fix: align exo audio passthrough default
26/06/26 fix: align exo retry format playback
26/06/26 fix: handle tv lut quick remote navigation
26/06/26 fix: focus tv lut dialog list
26/06/26 fix: keep tv lut menu focus in panel
26/06/26 fix: align exo playback and tv lut focus
26/06/26 fix: respect fullscreen episode column setting
26/06/26 Fix mobile player info and live controls

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-26 09:59
- **原始版本**: 5.5.2
- **编译版本**: 260626-17-webhtv_dev
- **提交哈希**: [0ad7491](https://github.com/IsayIsee/webhtv/commit/0ad74915ff02837e65489a8e5caefc67eeeb3e12)

**详细日志/Changelog**:

```
26/06/26 Merge branch 'main' into webhtv_dev
26/06/26 fix: shift mobile UI scale options down
26/06/26 fix: adjust mobile episode grid spacing
26/06/26 fix: restore fullscreen flag for mobile player
26/06/26 fix: allow fullscreen edge taps to show controls
26/06/26 Fix mobile VOD toolbar scrolling away

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-26 06:45
- **原始版本**: 5.5.2
- **编译版本**: 260626-13-webhtv_dev
- **提交哈希**: [b92710f](https://github.com/IsayIsee/webhtv/commit/b92710ff7bffb57bbb6929efa407fb9dae9acbad)

**详细日志/Changelog**:

```
26/06/26 Merge branch 'main' into webhtv_dev
26/06/26 Merge LUT warmup auto refresh recovery
26/06/26 Fix LUT warmup auto refresh recovery
26/06/26 Merge mobile UI scale setting
26/06/26 Refine mobile UI scale options
26/06/26 Restore home tab after UI scale change
26/06/26 Add app UI scale setting
26/06/26 Merge parse button style fix
26/06/26 Unify mobile parse button styling
26/06/26 Merge branch 'main' into webhtv_dev
26/06/26 Revert \"Fix LUT warmup source retry loop\"
26/06/25 Fix LUT warmup source retry loop
26/06/25 Revert \"Avoid restart when applying LUT effects\"
26/06/25 Avoid restart when applying LUT effects
26/06/25 Disable LUT effects for live playback
26/06/25 Use compact fixed LUT panel width
26/06/25 Tighten fullscreen LUT panel width
26/06/25 Move random wallpaper generator to scripts
26/06/25 Generate wallpaper variants from built-in templates
26/06/25 Simplify random wallpaper generator settings
26/06/25 Add random wallpaper generator
26/06/25 Stabilize live PiP aspect ratio
26/06/25 Use WebP resources for built-in wallpapers
26/06/25 Revert built-in wallpaper rendering changes
26/06/25 Render built-in wallpapers in dedicated view
26/06/25 Stabilize built-in wallpaper resume rendering
26/06/25 Fix built-in wallpaper lightweight rendering
26/06/25 Fix live embedded video height stability
26/06/25 Fix live fullscreen menu and custom CSP segments
26/06/25 Fix live fullscreen exit playback lifecycle
26/06/25 Fix live portrait back stopping playback
26/06/25 Fix live playback ignoring VOD speed
26/06/25 Fix live back handling and player overlays
26/06/25 Stop playback immediately on explicit exit
26/06/25 Fix CSP recognition and live rotation layout
26/06/25 Fix playback, LUT, and config injection issues
26/06/25 Merge remote-tracking branch 'origin/webhtv_dev' into webhtv_dev
26/06/25 Add missing LUT presets
26/06/24 docs: 增加 部署远程托管 WebHTV Remote Vercel Edge Relay 注意内容

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-24 23:03
- **原始版本**: 5.5.2
- **编译版本**: 260625-06-webhtv_dev
- **提交哈希**: [c12a050](https://github.com/IsayIsee/webhtv/commit/c12a0503c3923a253824dd245f3e1b3abf7bd666)

**详细日志/Changelog**:

```
26/06/25 Merge branch 'fish2018:main' into webhtv_dev
26/06/25 Tune premium wallpaper readability
26/06/25 Expand built-in premium wallpapers
26/06/24 Remove legacy solid wallpapers
26/06/24 Refine built-in wallpaper style
26/06/24 Add built-in premium wallpapers
26/06/24 Improve mobile custom CSP sorting
26/06/24 Refine mobile search result layout
26/06/24 Prevent back from entering PiP
26/06/24 Optimize mobile live channel list
26/06/24 Fix mobile live list selection
26/06/24 Exclude blocked sites from search
26/06/24 Compact search hot keyword chips
26/06/24 Group search hot keywords
26/06/24 Fix search layout toggle icon tint
26/06/24 Add search result layout toggle
26/06/24 Skip unsupported media tracks
26/06/24 Use state icons for CSP block toggle
26/06/24 Add mobile CSP site blocking
26/06/24 Merge bugfix v5.5.2-sdk28-202606241550
26/06/24 Fix mobile episode grouping and add LUT presets
26/06/24 Revert mobile episode layout to v5.5.2-sdk28-202606241247
26/06/24 Keep mobile episodes below group tabs
26/06/24 Raise mobile episode group layer
26/06/24 Clip mobile episode grid items
26/06/24 Fix mobile episode group overlap
26/06/24 Compact mobile video episode layout
26/06/24 Make episode groups scroll continuously
26/06/24 Guard episode group edge swipes
26/06/24 Stabilize episode group swipe direction
26/06/24 Improve episode group swipe navigation
26/06/24 Fix realtime live stream fallback
26/06/24 Fix mobile live fullscreen controls

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-24 02:25
- **原始版本**: 5.5.2
- **编译版本**: 260624-10-webhtv_dev
- **提交哈希**: [1c2963b](https://github.com/IsayIsee/webhtv/commit/1c2963ba2886b63a29b455ce76ed565fba7f119b)

**详细日志/Changelog**:

```
26/06/24 Merge branch 'main' into webhtv_dev
26/06/24 fix: 格式占位符错误
26/06/24 chore: 优化版本检查代码
26/06/24 chore: 非手工检查更新时如果发生版本检查错误不提示
26/06/24 Add live source shortcut button
26/06/24 Fix live HLS playback stalls
26/06/24 Fix live HLS stuck playback handling
26/06/24 Fix live OSD progress display
26/06/24 Reload short live streams near end
26/06/24 Respect navigation inset in mobile control sheet
26/06/24 Fix mobile sheet height and long title episodes
26/06/24 Fix mobile control height and episode focus
26/06/24 Fix live PiP dialog and episode scroll
26/06/24 Apply episode column changes live
26/06/24 Improve mobile episode grid controls
26/06/24 Fix mobile live dialog lifecycle
26/06/24 Guard custom CSP dialog lifecycle
26/06/24 Add custom scrollbar to CSP text editor
26/06/24 Remove green default wall option
26/06/24 Add cinema wall palette options
26/06/24 Update built-in LUT presets
26/06/24 Fix mobile player fallback state labels
26/06/23 Fix LUT label and live fullscreen tap
26/06/23 Fallback IJK timeout to Exo
26/06/23 Constrain mobile episode grid to visible viewport
26/06/23 Reset LUT state when switching player engines
26/06/23 Fix graphite wallpaper default index
26/06/23 Enable marquee for focused episode grid items
26/06/23 Limit default wallpapers to graphite and green
26/06/23 Tighten mobile playback action spacing
26/06/23 Set graphite default theme
26/06/23 Refine mobile episodes and live OSD
26/06/23 Fix TV site dialog search spacing

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-23 14:26
- **原始版本**: 5.5.2
- **编译版本**: 260623-22-webhtv_dev
- **提交哈希**: [4b1687b](https://github.com/IsayIsee/webhtv/commit/4b1687b63c7390d07d40fce36d31d96a217eb166)

**详细日志/Changelog**:

```
26/06/23 Merge branch 'fish2018:main' into webhtv_dev
26/06/23 Refine TV home function buttons
26/06/23 Adjust mobile live preview height
26/06/23 Adjust mobile live embedded controls
26/06/23 Filter empty live sources
26/06/23 Add mobile live program guide
26/06/23 Remove hardcoded EPG test behavior
26/06/23 Improve XML EPG channel matching
26/06/23 Fix live EPG source crash
26/06/23 Add live EPG source selector
26/06/23 Refine mobile live source sheet
26/06/23 Add mobile live control sheet
26/06/23 Keep status bar for type dialog
26/06/23 Refine mobile live line picker
26/06/23 Restore live panel visual style
26/06/23 Refine mobile live channel panel
26/06/23 Polish mobile quick search sheet
26/06/23 Restyle mobile danmaku setting choices
26/06/23 Align fullscreen episode panel to screen edge
26/06/23 Polish mobile danmaku chips and episode side sheet
26/06/23 Align danmaku setting sheet styling
26/06/23 Refine mobile episode grouping and cast UI
26/06/23 Refine mobile playback sheets and audio background
26/06/23 Fix mobile video page scroll and title metadata
26/06/23 Use shadowed mobile video action icons
26/06/23 Improve mobile video action buttons
26/06/23 Refine mobile video info layout
26/06/23 Fix mobile episode grid scroll and intro placement
26/06/23 Add mobile episode grid nav inset
26/06/23 Fix mobile episode grid scrolling
26/06/23 Refine mobile player controls and episode grid

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-23 08:47
- **原始版本**: 5.5.2
- **编译版本**: 260623-16-webhtv_dev
- **提交哈希**: [1fa918e](https://github.com/IsayIsee/webhtv/commit/1fa918eaeb831a437cd478df9afe13dea49fc50a)

**详细日志/Changelog**:

```
26/06/23 Merge branch 'fish2018:main' into webhtv_dev
26/06/23 fix: refine osd mini progress and csp okhttp compatibility
26/06/22 fix: restore osd mini progress line
26/06/22 fix: make mobile live fullscreen rotation explicit
26/06/22 fix: refine mobile live embedded UI
26/06/22 feat: embed mobile live view
26/06/22 feat: improve git cloud and site dialogs
26/06/22 fix: persist ijk playback history
26/06/22 fix: sync player resize mode after surface attach
26/06/22 Fix LUT first preset activation
26/06/21 fix: guard LUT and danmaku crash paths
26/06/21 fix: do not restart LUT preview on panel close
26/06/21 fix: restart LUT preview after panel closes
26/06/21 fix: stabilize LUT preview processing
26/06/21 feat: add dynamic LUT preview controls
26/06/21 fix: correct cube LUT axis mapping
26/06/21 feat: add playback LUT quick panel
26/06/21 chore: add LUT preset validator
26/06/21 fix: support 65-point LUT presets
26/06/21 feat: add video LUT color grading

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-23 06:42
- **原始版本**: 5.5.2
- **编译版本**: 260623-08-webhtv_dev
- **提交哈希**: [b224cb3](https://github.com/IsayIsee/webhtv/commit/b224cb3e6b40337ac6075595624de0a30d5f5d00)

**详细日志/Changelog**:

```
26/06/23 fix: 仓库填写错误
26/06/23 docs: 自定义内容说明

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-22 09:50
- **原始版本**: 5.5.2
- **编译版本**: 260622-17-webhtv_dev
- **提交哈希**: [525a97f](https://github.com/IsayIsee/webhtv/commit/525a97fc0d251d4f40fd5a4e448208dc2dd6f73d)

**详细日志/Changelog**:

```
26/06/22 fix: 命名空间错误

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-22 03:25
- **原始版本**: 5.5.2
- **编译版本**: 260622-09-webhtv_dev
- **提交哈希**: [32cb95e](https://github.com/IsayIsee/webhtv/commit/32cb95e0b559b40ca5998614292817968cea1c8a)

**详细日志/Changelog**:

```
26/06/22 Merge branch 'fish2018:main' into webhtv_dev
26/06/22 Merge branch 'main' into webhtv_dev
26/06/21 fix: fallback from ijk live errors
26/06/21 feat: update startup splash images
26/06/21 fix: isolate push playback history artwork
26/06/21 fix: improve remote sync and git cloud controls
26/06/21 fix: refresh remote device online status
26/06/21 feat: show update download progress
26/06/21 fix: show build tag and update check result
26/06/21 ci: require signing secrets for release builds
26/06/21 ci: strip v prefix from release title
26/06/21 ci: set repo for standalone cnb sync
26/06/21 ci: add standalone cnb release sync
26/06/21 fix: install android 37 platform in release workflow
26/06/21 fix: use available android sdk for release workflow
26/06/20 feat: improve playback and git cloud release flow
26/06/20 feat(player): persist playback speed and add episode shortcuts
26/06/20 feat(player): add IJK playback kernel
26/06/20 docs: record upstream baseline commits
26/06/20 merge: feat-player-osd-settings
26/06/20 feat: refine nostr homepage artwork and focus
26/06/20 docs: document push artwork history restore
26/06/20 fix: restore push recent wall artwork
26/06/20 fix: preserve push artwork and recent playback
26/06/20 fix: feather playback artwork background edges
26/06/19 feat: add player on-screen display settings
26/06/19 merge: integrate FongMi sync and site dialog perf
26/06/19 perf: defer leanback site dialog list rendering
26/06/19 debug: trace leanback site dialog timing
26/06/19 perf: cache custom csp json text
26/06/19 fix: improve custom csp tv focus states
26/06/19 merge: sync FongMi upstream through 1242ac7b3
26/06/12 Fix youtube
26/05/28 Fix youtube

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-19 22:48
- **原始版本**: 5.5.2
- **编译版本**: 260619-19-webhtv_dev
- **提交哈希**: [bf12ad9](https://github.com/IsayIsee/webhtv/commit/bf12ad9e487802e54aad5ed71188dcbbaeab27df)

**详细日志/Changelog**:

```
26/06/19 Merge branch 'fish2018:main' into webhtv_dev
26/06/19 feat: add about disclaimer dialog
26/06/19 docs: add community share link
26/06/19 docs: link remote relay server docs
26/06/19 chore: update webhome homepage examples
26/06/19 fix: apply opening seek after local proxy wait

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-19 01:36
- **原始版本**: 5.5.2
- **编译版本**: 260619-09-webhtv_dev
- **提交哈希**: [9ed9712](https://github.com/IsayIsee/webhtv/commit/9ed97120380cc938f0ac30b3ca0466ad539c65aa)

**详细日志/Changelog**:

```
26/06/19 Merge branch 'fish2018:main' into webhtv_dev
26/06/19 fix: always show subtitle off option
26/06/19 feat: allow disabling subtitle tracks
26/06/19 chore: keep plans local only
26/06/19 fix: encode playback sync headers
26/06/19 fix: show disabled remote trust summary
26/06/19 fix: prevent remote self binding
26/06/19 fix: separate enhance setting rows
26/06/19 fix: prevent adding local remote device
26/06/19 style: compact webhome debug controls
26/06/19 feat: refine webhome extension debug actions
26/06/19 feat: improve config list navigation
26/06/19 chore: refine enhance settings order
26/06/19 chore: reorder enhance settings
26/06/19 fix: improve remote sync status and controls
26/06/19 perf: gate player debug and trace proxy streams
26/06/19 perf: optimize local proxy playback diagnostics
26/06/19 fix: reduce playback debug overhead
26/06/19 fix: compact remote config actions
26/06/19 fix: simplify remote device list
26/06/19 fix: simplify remote trust refresh actions
26/06/19 fix: simplify config dialog navigation
26/06/19 fix: improve local config selection
26/06/19 fix: keep remote gson models in release
26/06/18 feat: add rust remote relay binaries
26/06/18 fix: avoid remote site read side effects
26/06/18 feat: add websocket remote relay
26/06/18 fix: prevent home picker flicker
26/06/18 fix: show remote sync progress
26/06/18 fix: remove remote relay count summary
26/06/18 fix: align remote config dialog chrome
26/06/18 fix: rework remote config dialog width
26/06/18 fix: polish remote config edit and sync progress
26/06/18 fix: clarify remote trust summary counts
26/06/18 fix: simplify remote config switch status
26/06/18 fix: simplify remote config add flow
26/06/18 fix: polish remote config dialog
26/06/18 fix: keep remote config dialog opaque
26/06/18 fix: stabilize remote relay binding
26/06/18 fix: sync remote relay setup dialog state
26/06/18 fix: keep remote relay detection non-blocking
26/06/18 fix: improve remote bind code and home status
26/06/18 fix: correct remote relay qr workflow
26/06/18 fix: keep remote server qr as display action
26/06/18 fix: polish remote config cache and actions
26/06/18 fix: redesign remote config management flow
26/06/18 fix: polish remote trust config dialogs
26/06/18 fix: refresh webhome fullscreen menu state
26/06/18 fix: stabilize remote trust scan and fullscreen toggle
26/06/18 feat: refine remote trust sync and webhome fullscreen
26/06/18 feat: complete simple remote trust actions
26/06/18 fix: improve remote trust reconnect behavior
26/06/18 fix: match remote trust server input style
26/06/18 fix: polish remote trust and csp dialogs
26/06/18 fix: simplify remote trust service settings
26/06/18 fix: polish remote trust settings and results
26/06/18 fix: refine remote trust device controls
26/06/17 fix: streamline remote trust controls
26/06/17 fix: polish remote trust dialog ui
26/06/17 feat: redesign remote trust ui
26/06/17 docs: add remote trust ui redesign plan
26/06/17 feat: add remote trust app controller
26/06/17 docs: add remote trust usage guide
26/06/17 feat: add remote trust agent foundation

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-17 04:46
- **原始版本**: 5.5.2
- **编译版本**: 260617-12-webhtv_dev
- **提交哈希**: [84c7ed9](https://github.com/IsayIsee/webhtv/commit/84c7ed93b1a41766c9e73e79ad58d4ef4a88341e)

**详细日志/Changelog**:

```
26/06/17 fix: 升级包未按 abi 分别下载

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-17 04:17
- **原始版本**: 5.5.2
- **编译版本**: 260617-12-webhtv_dev
- **提交哈希**: [741cc60](https://github.com/IsayIsee/webhtv/commit/741cc60787d2246237dcd83805c41ba5bc0b975a)

**详细日志/Changelog**:

```
26/06/17 Merge branch 'main' into webhtv_dev
26/06/17 update: 修改升级文件下载路径从 json 中获取
26/06/17 fix: suppress jgit release shrinker warnings
26/06/17 Merge remote-tracking branch 'origin/main' into feature/csp-init-warmup
26/06/17 fix: wait for local proxy before playback
26/06/17 fix: align settings clipboard with keyboard behavior
26/06/17 fix: adjust settings clipboard placement
26/06/17 fix: anchor settings clipboard to screen
26/06/17 fix: improve mobile settings clipboard overlay
26/06/17 fix: limit settings clipboard overlay to mobile
26/06/17 feat: add settings clipboard overlay
26/06/17 feat: refine git cloud drive manager
26/06/16 feat: add git cloud drive manager
26/06/16 fix: remove debug log retention cap
26/06/16 chore: add csp warmup diagnostics
26/06/16 feat: add csp init warmup

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-17 03:33
- **原始版本**: 5.5.2
- **编译版本**: 260617-10-webhtv_dev
- **提交哈希**: [92db641](https://github.com/IsayIsee/webhtv/commit/92db6414a8d5ba6b22da0ab66774a41495b8330e)

**详细日志/Changelog**:

```
26/06/17 Merge branch 'fish2018:main' into webhtv_dev
26/06/16 fix: isolate proxy auto detection input
26/06/16 feat: add proxy rule auto detection
26/06/16 Merge branch 'fish2018:main' into webhtv_dev
26/06/16 Remove duplicate custom CSP detect hint
26/06/16 Polish custom CSP detection UI
26/06/16 Add custom CSP snippet detection
26/06/16 Sync WebHome site matches into regex field
26/06/16 Polish WebHome extension setup UI
26/06/16 Improve WebHome extension setup UX

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-16 09:41
- **原始版本**: 5.5.2
- **编译版本**: 260616-15-webhtv_dev
- **提交哈希**: [298a2f3](https://github.com/IsayIsee/webhtv/commit/298a2f3189ca60111a53627d79b0c80d567db1ec)

**详细日志/Changelog**:

```
26/06/16 Merge branch 'fish2018:main' into webhtv_dev
26/06/16 Update WebHome devkit repository docs
26/06/16 Reorganize WebHome devkit docs
26/06/15 Improve mobile WebHome toolbar actions

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-15 11:33
- **原始版本**: 5.5.2
- **编译版本**: 260615-17-webhtv_dev
- **提交哈希**: [f026746](https://github.com/IsayIsee/webhtv/commit/f026746aac66aa35c15b7f433de8166462aae3b8)

**详细日志/Changelog**:

```
26/06/15 Merge branch 'fish2018:main' into webhtv_dev
26/06/15 Add playback still background toggle
26/06/15 update: 恢复启动时根据设置自动检查是否有新版本

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-15 00:55
- **原始版本**: 5.5.2
- **编译版本**: 260615-08-webhtv_dev
- **提交哈希**: [a56a589](https://github.com/IsayIsee/webhtv/commit/a56a589d0453a3aeecf670b1151ff78621eedd5d)

**详细日志/Changelog**:

```
26/06/15 Merge remote-tracking branch 'origin/webhtv_dev' into webhtv_dev
26/06/15 Merge branch 'main' into webhtv_dev
26/06/15 Lock playback background during source changes
26/06/15 Avoid mobile detail title flash before logo
26/06/15 Prefer logos on mobile Nostr detail
26/06/14 Fix Nostr search focus routing
26/06/14 Add distributable skills and serverless relays
26/06/14 Add AI client skills usage guide
26/06/14 Pass artwork through WebHome pan playback
26/06/14 Update WebHome playback artwork docs
26/06/14 Preload WebHome artwork from detail
26/06/14 Preload WebHome playback artwork before launch
26/06/14 Pass playback wall pictures from Nostr home
26/06/14 Remove playback wall scrim overlay
26/06/14 Support WebHome playback wall pictures
26/06/14 Improve playback context wallpaper framing
26/06/14 Use accent color for selected playback chips
26/06/14 Fix playback chip text contrast
26/06/14 Fix playback text style resource linking
26/06/14 Improve playback wallpaper readability
26/06/14 Place mobile playback wallpaper below preview
26/06/14 Preload contextual playback wallpaper
26/06/14 Add contextual playback wallpaper
26/06/13 Hide single-season tab in Nostr detail
26/06/13 Fix Nostr TV cast names layout
26/06/13 Remove native WebHome restore button
26/06/13 Stabilize Nostr TV header controls
26/06/13 Remove Nostr detail close button
26/06/13 Fix Nostr WebHome TV and tablet controls
26/06/13 Support raw hosted WebHome pages
26/06/13 Fix mobile WebHome detail restore affordance
26/06/13 Remove WebHome evaluation draft
26/06/13 Prevent TV toolbar from overlapping WebHome
26/06/13 Fix TV WebHome back exits fullscreen
26/06/13 Let TV WebHome exit fullscreen to toolbar
26/06/13 Make Nostr status panel opaque
26/06/13 Implement TV WebHome fullscreen overlay
26/06/13 Fix WebHome status panel legacy WebView layout
26/06/13 Add WebHome home fullscreen preference
26/06/13 Update WebHome chrome documentation
26/06/13 Preapply cached WebHome chrome on startup
26/06/13 Fix WebHome chrome gating outside vod home
26/06/13 Implement WebHome edge fusion
26/06/13 Update docs for single nostr demo

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-13 01:39
- **原始版本**: 5.5.2
- **编译版本**: 260613-09-webhtv_dev
- **提交哈希**: [080265d](https://github.com/IsayIsee/webhtv/commit/080265d1c7c3e3a67892ab10c26586524be339e3)

**详细日志/Changelog**:

```
26/06/13 Merge branch 'fish2018:main' into webhtv_dev
26/06/12 Merge viewing record sync APIs
26/06/12 Remove temporary playback sync docs
26/06/12 Document viewing record sync API
26/06/12 Implement viewing record sync write APIs
26/06/12 Clarify server-provided playback tokens
26/06/12 Fix viewing record sync entry label
26/06/12 Refine viewing record webhook options
26/06/12 Refine extension and injection dialogs
26/06/12 Add playback REST API docs
26/06/12 Add playback record reporting
26/06/11 fix: request file access for custom csp saves

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-11 08:42
- **原始版本**: 5.5.2
- **编译版本**: 260611-16-webhtv_dev
- **提交哈希**: [9de3e3d](https://github.com/IsayIsee/webhtv/commit/9de3e3dc9164ca422a78d5f6e4f1369568267793)

**详细日志/Changelog**:

```
26/06/11 Merge branch 'patch-nostr' into webhtv_dev
26/06/11 update: 优化 imdb 查询 fix: 刷新榜单丢失本地 TMDB 数据 feat: 详情页显示分级 feat: relay 数据中增加评分和分级数据方便有需要的人直接过滤而不等待imdb刷新
26/06/11 Merge branch 'fish2018:main' into webhtv_dev
26/06/11 docs: update WebHome extension docs and templates
26/06/10 Remove quark login state migration notes
26/06/10 Fix wallpaper config loading and tab selection
26/06/10 Limit WebHome back navigation to same site
26/06/10 Optimize login state dialog and text preview
26/06/10 Fix login state text preview safeguards
26/06/10 docs: update enhanced feature documentation
26/06/10 fix: 刷新榜单丢失 TMDB 数据 feat: 详情页显示分级
26/06/09 feat: 热播数据提交时增加分级和评分,避免本地查询所有热播的分级数据

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-10 08:42
- **原始版本**: 5.5.2
- **编译版本**: 260610-11-webhtv_dev
- **提交哈希**: [290ac5d](https://github.com/IsayIsee/webhtv/commit/290ac5deb886c539b1ece1060db939ac362dd1fb)

**详细日志/Changelog**:

```
26/06/10 Merge branch 'fish2018:main' into webhtv_dev
26/06/10 fix: avoid login state editor scrollbar crash
26/06/10 feat: unify manage file browser tree
26/06/09 feat: refine login state management page
26/06/09 feat: add login state learning sync

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-10 01:21
- **原始版本**: 5.5.2
- **编译版本**: 260610-09-webhtv_dev
- **提交哈希**: [7bc90d9](https://github.com/IsayIsee/webhtv/commit/7bc90d9c4437bccdad88ba867f264cfac5552f84)

**详细日志/Changelog**:

```
26/06/10 Merge branch 'fish2018:main' into webhtv_dev
26/06/09 merge: tv episode grid height fix
26/06/09 fix: preserve tv episode grid minimum rows
26/06/09 fix: expand tv episode grid height
26/06/09 merge: ymvid WebHome playback fixes
26/06/09 fix: stabilize ymvid inline WebHome playback
26/06/09 Merge branch 'fish2018:main' into webhtv_dev
26/06/09 fix: guard WebHome reloads for rate limited sites
26/06/09 feat: add ymvid WebHome inline playback
26/06/08 Merge remote-tracking branch 'origin/main' into eval/webhome-extension-scripts-main-20260607
26/06/08 docs: add DM WebHome example and shorthand config

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-08 09:41
- **原始版本**: 5.5.2
- **编译版本**: 260608-17-webhtv_dev
- **提交哈希**: [f79acb2](https://github.com/IsayIsee/webhtv/commit/f79acb2c761f092b36f638cefa116485405f0058)

**详细日志/Changelog**:

```
26/06/08 Merge branch 'fish2018:main' into webhtv_dev
26/06/08 为 nostr 推荐增加分级过滤 Merge pull request #19 from IsayIsee/patch-nostr
26/06/08 Merge branch 'fish2018:main' into webhtv_dev
26/06/08 feat: 为 nostr 推荐增加分级过滤
26/06/08 feat: 丢弃无 tmdb id 的数据(小视频之类的)
26/06/08 fix: 分级显示 fix: 评分显示 feat: 增加地区黑名单
26/06/08 feat: 增加分级显示
26/06/08 feat: 增加分级检测
26/06/08 fix: avoid Java 15 string API in WebHome extensions

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-08 06:57
- **原始版本**: 5.5.2
- **编译版本**: 260608-13-webhtv_dev
- **提交哈希**: [13c53d1](https://github.com/IsayIsee/webhtv/commit/13c53d1d9f7dda81fca2af2c1a1572f47011dc35)

**详细日志/Changelog**:

```
26/06/08 Merge branch 'fish2018:main' into webhtv_dev
26/06/08 fix: ignore invalid WebHome extension sources
26/06/08 feat: refine WebHome extension injection
26/06/07 docs: polish Pomo detail layout
26/06/07 docs: refine Pomo mobile WebHome UI
26/06/07 docs: improve Pomo WebHome extension
26/06/07 fix: stabilize custom csp keys
26/06/07 docs: add WebHome extension scripting guide
26/06/07 Clear WebHome debug console silently
26/06/07 Simplify WebHome debug workspace actions
26/06/07 Refine WebHome debug scroll range and clearing
26/06/07 Fix WebHome debug console and scrollbars
26/06/07 Disable WebHome native scrollbars on Android 15
26/06/07 Fix WebHome debug workspace stability
26/06/07 Refine WebHome network capture UI
26/06/07 Improve WebHome extension network debugger
26/06/07 Fix WebHome debug workspace scrollbars
26/06/07 Refine WebHome extension form and debug workflow
26/06/07 Improve WebHome extension debug UI and inline editing
26/06/07 Refine WebHome extension manager and debug workspace
26/06/07 Add WebHome extension source editor
26/06/07 Add WebHome extension framework

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-08 00:47
- **原始版本**: 5.5.2
- **编译版本**: 260608-08-webhtv_dev
- **提交哈希**: [732398b](https://github.com/IsayIsee/webhtv/commit/732398b8d12c43cd33c63976a18ca17a0dc7faba)

**详细日志/Changelog**:

```
26/06/08 Merge branch 'fish2018:main' into webhtv_dev
26/06/07 merge: live injection support
26/06/07 feat: add live injection support
26/06/06 docs: document site health ranking
26/06/06 feat: add site health ranking
26/06/06 fix: sync mobile vod pager after webhome switch
26/06/06 chore: update demo tmdb image host
26/06/06 docs: update webhome and proxy guidance
26/06/06 fix: make proxy rule deletion explicit
26/06/06 feat: add proxy rule suggestions
26/06/06 Merge clean without try assets
26/06/06 Add WebHome setting bridge and demo assets

```

---

### WebHomeTV [webhtv_dev] - 更新于 2026-06-05 07:51
- **原始版本**: 5.5.2
- **编译版本**: 260605-14-webhtv_dev
- **提交哈希**: [2919834](https://github.com/IsayIsee/webhtv/commit/29198342094f99142271143014c1ba42341d2dc3)

**详细日志/Changelog**:

```
26/06/05 * 清除缓存改为长按
26/06/05 * 同步 FongMi 修改
26/06/05 * 更新升级检查路径
26/06/03 fix: restore tv webhome title focus
26/06/03 docs: update friend link badge
26/06/03 docs: add discuss badge
26/06/03 demo: update immersive nostr webhome
26/06/03 docs: update webhome performance and management docs
26/06/03 feat: support mobile webhome fullscreen detail
26/06/03 perf: tune tv webview focus handling

```

---

