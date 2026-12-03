# Xserver reply-assembly migration — 2026-12-03

## Ownership and scope

- User directed ChatGPT to take over implementation directly; no fleet assignment for this task.
- Repository: `X11Libre/xserver`, target branch: `master`.
- Current verified master HEAD: `90e2b8cc462ec03adb3c0b992fe8958b8b89370c`.
- Initial PR base was `c7d8a22cd476af5cc3b82f683b24aea975d66db8`; master later advanced through unrelated commits (XI DevicePropertyNotify event swap and Composite backing-pixmap initialization). Those commits touch `Xext/xinput/extinit.c` / tests and `Xext/composite/compalloc.c`, not the reply-assembly files.
- Scope: request-handler reply assembly only; fixed reply fields use `X_REPLY_FIELD_CARD16/CARD32/CARD64`; variable payloads use typed `x_rpcbuf_t` writers.
- Explicit exclusions: event swapping, all request-side SProc/request swapping work (including separate PRs #4397–#4400), XAverius, HDR/color-management, and fleet coordination.
- Each handler has its own PR. The RandR screen-resources assembly is the one documented shared-helper exception: #4366 changes the common helper called by the trivial `ProcRRGetScreenResources` and `ProcRRGetScreenResourcesCurrent` wrappers, avoiding duplicate implementations.
- Owner retains merge approval.

## Current status

- 82 canonical per-handler/shared-helper PRs are open, all Draft.
- No PR has been merged by this migration.
- Sampled CI runs remain queued or pending; no passing CI claim is made.
- PRs target `master`; because master advanced after the initial branch cut, check each PR's mergeability and rebase/reconcile before any merge.
- Parallel duplicate PRs were detected and closed with comments pointing to canonical PRs; no duplicate titles remain open at the time of this note.
- The source audit covered current search hits for `swapl(&reply.`, `swaps(&reply.`, `swapl(&reply->`, `swaps(&reply->`, `SwapLongs((CARD32 *)&reply`, `SwapShorts((short *)reply`, and direct `dixWriteToClient(client,` reply assembly. Test-only matches and connection-setup code are not request handlers.
- The two color-allocation handlers preallocate RPC-buffer capacity before their server-side allocation calls, so reply-buffer OOM is detected before color cells/planes are allocated.

## Non-trivial payload migrations requiring especially careful review

- #4333 `ProcAllocColorCells`: temporary pixel/mask array plus typed CARD32 payload write; RPC-buffer capacity is preallocated before allocating color cells; PanoramiX suppression path retained.
- #4334 `ProcAllocColorPlanes`: temporary pixel array plus typed CARD32 payload write; RPC-buffer capacity is preallocated before allocating color planes; PanoramiX suppression path retained.
- #4335 `ProcQueryColors`: temporary xrgb array plus typed CARD16 payload write.
- #4336 `ProcXResQueryClientIds`: private helper emits typed CARD32 fields using the recipient RPC buffer's byte order.
- #4340 `ProcRRGetProviderInfo`: typed CARD32 arrays and padded provider name; associated-provider ordering/count must be checked.
- #4341 `ProcRRGetScreenInfo`: typed size/rate fields, with the size array kept separate from the rate array and final payload padded to protocol units.
- #4348 `ProcRecordGetContext`: typed client-info and xRecordRange serialization; wire order is clientResource then nRanges, and xRecordRange fields are serialized in protocol order. `RecordSwapRanges` remains only for request-side parsing.
- #4349 `ProcListHosts`: typed xHostEntry header and individually padded address payloads.
- #4352 `ListFontsWithInfo`: per-font reply header macros plus typed font properties and padded name payload.
- #4366 RandR screen-resources shared helper: CRTC IDs, output IDs, mode-info records, then concatenated mode names, with final padding.
- #4382 `ProcQueryFont`: typed font-property pairs and xCharInfo glyph records; generic reply header is emitted by `X_SEND_REPLY_WITH_RPCBUF`.
- #4395 `ProcXResQueryResourceBytes`: typed CARD32 serialization of resource-size values and cross-reference specs; removes the in-place response-fragment swaps.
- #4396 `ProcVidModeGetGammaRamp`: typed CARD16 ramp payload; allocated ramp length is rounded up to an even count, keeping the three-channel payload 4-byte aligned.
- #4401 `ProcXvQueryImageAttributes`: offsets and pitches are collected in a temporary host-order array, then emitted as typed CARD32 values.
- #4402/#4403 XFixes cursor-image replies: pixel arrays emitted through typed CARD32 writes, with the cursor name kept as a padded string in the latter handler.
- #4404 `ProcXIQueryDevice`: typed serialization of device headers, names, and all XI2 class records.
- #4405 `ProcXGetFeedbackControl`: typed serialization of XI1 feedback classes, including explicit zeroed protocol padding.
- #4406 `ProcXQueryDeviceState`: key/button bitmaps emitted as CARD8 data and valuator samples as typed INT32 values; BadAccess still returns zeroed state.
- #4407 `ProcXListInputDevices`: typed serialization of XI1 device headers, button/key/valuator classes, axis records, and name data.

## Canonical PR inventory

| PR | Request handler / scope | Head SHA | State |
|---|---|---|---|
| [#4286](https://github.com/X11Libre/xserver/pull/4286) | dix: use reply field macros in ProcGetWindowAttributes | `adebc18d3aecd5ce26094c6eb5a987a4360dd7e4` | Draft / CI pending |
| [#4287](https://github.com/X11Libre/xserver/pull/4287) | dix: use reply field macro in ProcGetSelectionOwner | `184d310656f68450d8a77683fe0ee23e767a004f` | Draft / CI pending |
| [#4288](https://github.com/X11Libre/xserver/pull/4288) | dix: use reply field macro in ProcListProperties | `ece2c272e71512bbbebfd244a2f00c0d1154fec1` | Draft / CI pending |
| [#4290](https://github.com/X11Libre/xserver/pull/4290) | dix: use reply field macros in ProcGetProperty | `3476d47cf3c97e25dab60a418a641415d0becfeb` | Draft / CI pending |
| [#4292](https://github.com/X11Libre/xserver/pull/4292) | dix: use reply field macros in ProcGetGeometry | `d4927210e6998ea007e6e3bd8598b28e0fb1194c` | Draft / CI pending |
| [#4294](https://github.com/X11Libre/xserver/pull/4294) | dix: use reply field macros in ProcQueryTree | `aae122cce7140bc1a38970f9ea01210d26bd4bbe` | Draft / CI pending |
| [#4296](https://github.com/X11Libre/xserver/pull/4296) | dix: use reply field macro in ProcInternAtom | `b2336ada4e6f19d063cae9bb683b3c59a1d504b9` | Draft / CI pending |
| [#4297](https://github.com/X11Libre/xserver/pull/4297) | dix: use reply field macro in ProcGetAtomName | `d0cd193967428f549eb6fe49d37f234b59bd5039` | Draft / CI pending |
| [#4298](https://github.com/X11Libre/xserver/pull/4298) | dix: use reply field macros in ProcTranslateCoords | `b36a42aeae4c5bf01584aec607c5a45faa08c7be` | Draft / CI pending |
| [#4299](https://github.com/X11Libre/xserver/pull/4299) | dix: use reply field macros in ProcAllocColor | `d920e20cad126baa618517820a9c1df719ccfae9` | Draft / CI pending |
| [#4300](https://github.com/X11Libre/xserver/pull/4300) | dix: use reply field macros in ProcAllocNamedColor | `76828883a4e37f6aa572d694f6cdcbd33fdc4611` | Draft / CI pending |
| [#4301](https://github.com/X11Libre/xserver/pull/4301) | dix: use reply field macro in ProcListInstalledColormaps | `d8be83be2319dbb4a60af2bf418a895f64cbe1bc` | Draft / CI pending |
| [#4302](https://github.com/X11Libre/xserver/pull/4302) | dix: use reply field macros in ProcLookupColor | `6cb7c64447d3bbffb3974be975ec9c7d8a539f89` | Draft / CI pending |
| [#4303](https://github.com/X11Libre/xserver/pull/4303) | dix: use reply field macros in ProcQueryBestSize | `dfdaf32e0fb5238828701ce9d1b2eb3193bd7d37` | Draft / CI pending |
| [#4304](https://github.com/X11Libre/xserver/pull/4304) | dix: use reply field macros in ProcGetScreenSaver | `72d1cf33b0f57f66d2fb8d89d0c7c9b555cbfcf3` | Draft / CI pending |
| [#4305](https://github.com/X11Libre/xserver/pull/4305) | dix: use reply field macro in ProcGetFontPath | `103babef65d9d2d417f93b98e6080d07deefee9e` | Draft / CI pending |
| [#4306](https://github.com/X11Libre/xserver/pull/4306) | randr: use reply field macros in ProcRRGetScreenSizeRange | `67314e35b911d452217a5dc8c4ea87f1ff39f1ea` | Draft / CI pending |
| [#4307](https://github.com/X11Libre/xserver/pull/4307) | randr: use reply field macros in ProcRRSetScreenConfig | `7a1d32f636646faa96cf83dae54f5f5009e9480e` | Draft / CI pending |
| [#4308](https://github.com/X11Libre/xserver/pull/4308) | randr: use reply field macro in ProcRRGetOutputPrimary | `04ce299e72556bea11a0793737a725f195db3cbe` | Draft / CI pending |
| [#4309](https://github.com/X11Libre/xserver/pull/4309) | randr: use reply field macro in ProcRRSetCrtcConfig | `e87a1b7edbed8d0067844cf473e79f15aa34b60f` | Draft / CI pending |
| [#4310](https://github.com/X11Libre/xserver/pull/4310) | randr: use reply field macros in ProcRRGetPanning | `0ea027113880bcb2aac94c9d9a1c085408fb15f9` | Draft / CI pending |
| [#4311](https://github.com/X11Libre/xserver/pull/4311) | randr: use reply field macro in ProcRRSetPanning | `3eceea7113b3f9df73669dc711addf581fa702d9` | Draft / CI pending |
| [#4312](https://github.com/X11Libre/xserver/pull/4312) | randr: use reply field macro in ProcRRGetCrtcGammaSize | `9d53317272475255e4a3bb338982453a9511b212` | Draft / CI pending |
| [#4313](https://github.com/X11Libre/xserver/pull/4313) | randr: use reply field macros in ProcRRGetOutputInfo | `5f78550a11f5f26bdb89ba6cbaab7ca03f595371` | Draft / CI pending |
| [#4314](https://github.com/X11Libre/xserver/pull/4314) | randr: use reply field macro in ProcRRGetCrtcGamma | `6830e0104eac16f6dce685f09add4606d4ab6ac8` | Draft / CI pending |
| [#4315](https://github.com/X11Libre/xserver/pull/4315) | randr: use reply field macro in ProcRRListOutputProperties | `ec8e8344ac67d444a993088948a14c6922504970` | Draft / CI pending |
| [#4316](https://github.com/X11Libre/xserver/pull/4316) | randr: use reply field macro in ProcRRGetProviders | `3dbeeef5ad2408c330fa7956b155f60ea90284da` | Draft / CI pending |
| [#4317](https://github.com/X11Libre/xserver/pull/4317) | randr: use reply field macros in ProcRRGetCrtcTransform | `5203e1b7f515e928ee32a8353d9d56427c77b48a` | Draft / CI pending |
| [#4318](https://github.com/X11Libre/xserver/pull/4318) | dri2: use reply field macros in ProcDRI2QueryVersion | `506c83e963f9389e18c7a770d04b8281f8301f0f` | Draft / CI pending |
| [#4319](https://github.com/X11Libre/xserver/pull/4319) | record: use reply field macros in ProcRecordQueryVersion | `c5d318b8e2c8fcc03b4bb1974e4c1e37b86eb42a` | Draft / CI pending |
| [#4320](https://github.com/X11Libre/xserver/pull/4320) | present: use reply field macros in proc_present_query_version | `ef67e3d4ddc05c9b6060803d1450005a2ac9c237` | Draft / CI pending |
| [#4321](https://github.com/X11Libre/xserver/pull/4321) | present: use reply field macro in proc_present_query_capabilities | `c7602c50da1708b9f6fc313c21a93123b1440ae1` | Draft / CI pending |
| [#4322](https://github.com/X11Libre/xserver/pull/4322) | xkb: use reply field macros in ProcXkbGetKbdByName | `5a7e5ec14ef193528c0cceba5e2695fb8c64373b` | Draft / CI pending |
| [#4323](https://github.com/X11Libre/xserver/pull/4323) | windowsdri: use reply field macros in ProcWindowsDRIQueryVersion | `3d22c9cd8c9255638a129f5d71fa5beffb7ef3a9` | Draft / CI pending |
| [#4324](https://github.com/X11Libre/xserver/pull/4324) | windowsdri: use reply field macros in ProcWindowsDRIQueryDrawable | `9c14306328ffceba536e8256f7ef155be4da3d2a` | Draft / CI pending |
| [#4325](https://github.com/X11Libre/xserver/pull/4325) | windowsdri: use reply field macros in ProcWindowsDRIFBConfigToPixelFormat | `5f71cf1bd5a409e7eaafba07cee17b1cb1a3aa04` | Draft / CI pending |
| [#4326](https://github.com/X11Libre/xserver/pull/4326) | appledri: use reply field macros in ProcAppleDRIQueryVersion | `403b156ce5494d82becfd89b4d0803ce7ff100e1` | Draft / CI pending |
| [#4327](https://github.com/X11Libre/xserver/pull/4327) | appledri: use reply field macros in ProcAppleDRIAuthConnection | `e4ff0140a839a1d5a11da3d614bb5814eca78677` | Draft / CI pending |
| [#4328](https://github.com/X11Libre/xserver/pull/4328) | appledri: use reply field macros in ProcAppleDRICreateSurface | `ab833a238f75649cac66705f2d2b43422dc16ee2` | Draft / CI pending |
| [#4329](https://github.com/X11Libre/xserver/pull/4329) | appledri: use reply field macros in ProcAppleDRICreatePixmap | `8c800bde2d321bc4fbf41fd96581fa39cc3f18de` | Draft / CI pending |
| [#4330](https://github.com/X11Libre/xserver/pull/4330) | xkb: use reply field macros in ProcXkbGetDeviceInfo | `4c1f384024e5672c6c701da0c8e85af79bc55257` | Draft / CI pending |
| [#4331](https://github.com/X11Libre/xserver/pull/4331) | dix: use reply field macros in ProcQueryTextExtents | `0dec5695c16af58dbe7c916aa50c33dde843dc04` | Draft / CI pending |
| [#4332](https://github.com/X11Libre/xserver/pull/4332) | dix: use reply field macros in DoGetImage | `e1628dfc4853f1a2056e1317bbe23bd39e816f58` | Draft / CI pending |
| [#4333](https://github.com/X11Libre/xserver/pull/4333) | dix: assemble ProcAllocColorCells reply with rpcbuf | `80a39ad10425995e8a6926c772b1c9c6d0778ffd` | Draft / CI pending |
| [#4334](https://github.com/X11Libre/xserver/pull/4334) | dix: assemble ProcAllocColorPlanes reply with rpcbuf | `3ffb6213f7598870fb222aa2ccdb1ccd70c61095` | Draft / CI pending |
| [#4335](https://github.com/X11Libre/xserver/pull/4335) | dix: assemble ProcQueryColors reply with rpcbuf | `ffb9990ea150eaf839d599e6c7a8bc15d6e085a3` | Draft / CI pending |
| [#4336](https://github.com/X11Libre/xserver/pull/4336) | xres: write client id values through typed rpcbuf helpers | `c781765f7a1cb5ca34e09c4461eeb0bd9af6d4ec` | Draft / CI pending |
| [#4337](https://github.com/X11Libre/xserver/pull/4337) | randr: use reply field macros in ProcRRGetCrtcInfo | `6e615950310e42d2558546431a7bc7634eb4f2a9` | Draft / CI pending |
| [#4338](https://github.com/X11Libre/xserver/pull/4338) | randr: use reply field macros in ProcRRGetOutputProperty | `24ea974719736d282ce5a2b32543332e584f784f` | Draft / CI pending |
| [#4340](https://github.com/X11Libre/xserver/pull/4340) | randr: assemble ProcRRGetProviderInfo payload with typed rpcbuf writes | `3ef058b112dc3ce8ca31fddc9ecba50697872bb5` | Draft / CI pending |
| [#4341](https://github.com/X11Libre/xserver/pull/4341) | randr: assemble ProcRRGetScreenInfo payload with typed rpcbuf writes | `50d834dc8a6a5ed810fa7d12accd174c3c5b6f39` | Draft / CI pending |
| [#4342](https://github.com/X11Libre/xserver/pull/4342) | glx: use reply field macros in __glXDisp_QueryVersion | `7802e3df45388becc3b355c8275eaafa10ce99ac` | Draft / CI pending |
| [#4343](https://github.com/X11Libre/xserver/pull/4343) | glx: use reply field macros in __glXDisp_GetVisualConfigs | `61d340a1bee490c810d9d53e7325b7b2d9063789` | Draft / CI pending |
| [#4345](https://github.com/X11Libre/xserver/pull/4345) | glx: use reply field macro in DoQueryContext | `62c79a186ffe4edd17de053c42108e5327ffdd49` | Draft / CI pending |
| [#4346](https://github.com/X11Libre/xserver/pull/4346) | glx: use reply field macro in DoGetDrawableAttributes | `b83a471dd6a3459075fcf8403119ee60af564a68` | Draft / CI pending |
| [#4347](https://github.com/X11Libre/xserver/pull/4347) | glx: use reply field macro in __glXDisp_QueryExtensionsString | `9393a1e34ff1f31cc6572111eb27232f069c95ba` | Draft / CI pending |
| [#4348](https://github.com/X11Libre/xserver/pull/4348) | record: assemble ProcRecordGetContext reply with rpcbuf | `902ccc8f794ad1211744487b88b76ccf4d91b2ab` | Draft / CI pending |
| [#4349](https://github.com/X11Libre/xserver/pull/4349) | dix: assemble ProcListHosts reply with typed rpcbuf writes | `2751fb29298d7930ca3c1bbf6ffe5c50124fa2ed` | Draft / CI pending |
| [#4350](https://github.com/X11Libre/xserver/pull/4350) | dix: use reply field macro in ListFonts reply assembly | `5d5e5021d5f24d2d93efd6ef8f736bfcdea26930` | Draft / CI pending |
| [#4352](https://github.com/X11Libre/xserver/pull/4352) | dix: assemble ListFontsWithInfo replies with rpcbuf | `3c374d8feb83190c11445d4897c5db134ed02bb5` | Draft / CI pending |
| [#4353](https://github.com/X11Libre/xserver/pull/4353) | randr: use reply field macro in ProcRRCreateMode | `24e4d6d49ff42cc6227a8a9978411847325bd003` | Draft / CI pending |
| [#4354](https://github.com/X11Libre/xserver/pull/4354) | randr: use reply field macros and rpcbuf in ProcRRGetMonitors | `f0f83d8a575ad179e9492da0413bf976e791ff4f` | Draft / CI pending |
| [#4355](https://github.com/X11Libre/xserver/pull/4355) | randr: use reply field macros and rpcbuf in ProcRRListProviderProperties | `03a0d41ea4dc6e40d337cac51d308621e2bcde83` | Draft / CI pending |
| [#4356](https://github.com/X11Libre/xserver/pull/4356) | randr: use reply field macros in ProcRRGetProviderProperty | `5cc22ada4fdc404d18b918d8819bcf373c2f7fd1` | Draft / CI pending |
| [#4357](https://github.com/X11Libre/xserver/pull/4357) | panoramix: use reply field macros in PanoramiXGetGeometry | `6ea53f731a4b18eb1294b2dced335e82d1f8239a` | Draft / CI pending |
| [#4358](https://github.com/X11Libre/xserver/pull/4358) | panoramix: use reply field macros in PanoramiXTranslateCoords | `098a91cae84f68ac851ea8a40cb3d0121043005d` | Draft / CI pending |
| [#4359](https://github.com/X11Libre/xserver/pull/4359) | panoramix: use reply field macros in PanoramiXGetImage | `d6a84a085577e65a65dad41ed1cf39ec8b1c9ec3` | Draft / CI pending |
| [#4360](https://github.com/X11Libre/xserver/pull/4360) | panoramix: use reply field macros in PanoramiXAllocColor | `456c379288d24a7f9638e9d7fed2815279db12c8` | Draft / CI pending |
| [#4361](https://github.com/X11Libre/xserver/pull/4361) | dix-events: use reply field macros in ProcGetInputFocus | `e1c7fb9f28303f1fdbe600e75367954ddeacd371` | Draft / CI pending |
| [#4362](https://github.com/X11Libre/xserver/pull/4362) | dix-events: use reply field macros in ProcQueryPointer | `63fd5cdca2c429ba12059a3f94c5dca98f678f6c` | Draft / CI pending |
| [#4363](https://github.com/X11Libre/xserver/pull/4363) | randr: use reply field macros in ProcRRQueryVersion | `59a4a63bbc8690c9207225875627c9af830cf559` | Draft / CI pending |
| [#4366](https://github.com/X11Libre/xserver/pull/4366) | randr: assemble screen resources replies with typed rpcbuf writes | `cbc1488634789c217387092772474d39828dd1de` | Draft / CI pending |
| [#4382](https://github.com/X11Libre/xserver/pull/4382) | dix: assemble ProcQueryFont reply with rpcbuf | `4997d52db976c79c708b33c2a2e969d15c8bdff7` | Draft / CI pending |
| [#4395](https://github.com/X11Libre/xserver/pull/4395) | xres: assemble ProcXResQueryResourceBytes payload with rpcbuf | `af74b846b419da8940ee8a581011bdefcb4ebf45` | Draft / CI pending |
| [#4396](https://github.com/X11Libre/xserver/pull/4396) | vidmode: use typed rpcbuf writes in ProcVidModeGetGammaRamp | `0e21f92c293b0eb6d5373fc723d802be00e28ba6` | Draft / CI pending |
| [#4401](https://github.com/X11Libre/xserver/pull/4401) | ProcXvQueryImageAttributes: use typed rpcbuf payload writes | `7d7142f9c3b59eff98d6b483c29ec93e3b7d41f9` | Draft / CI pending |
| [#4402](https://github.com/X11Libre/xserver/pull/4402) | ProcXFixesGetCursorImage: use typed rpcbuf payload writes | `359841b1460e5881664cdc3bf2ed316b01272e58` | Draft / CI pending |
| [#4403](https://github.com/X11Libre/xserver/pull/4403) | ProcXFixesGetCursorImageAndName: use typed rpcbuf payload writes | `7ce1cf3a14822e62958177337d443ff60048d5a7` | Draft / CI pending |
| [#4404](https://github.com/X11Libre/xserver/pull/4404) | xinput: assemble ProcXIQueryDevice reply with typed rpcbuf writes | `f10c9e1e859e7f5c50f3685b4b584dd7ebd935a5` | Draft / CI pending |
| [#4405](https://github.com/X11Libre/xserver/pull/4405) | xinput: assemble ProcXGetFeedbackControl reply with typed rpcbuf writes | `70b55d9c59aa6d0dd2aa5adbdab1a00dd2f2fc81` | Draft / CI pending |
| [#4406](https://github.com/X11Libre/xserver/pull/4406) | xinput: assemble ProcXQueryDeviceState reply with typed rpcbuf writes | `bc255698895a339296e8eaaa91e7c50ea8770e9d` | Draft / CI pending |
| [#4407](https://github.com/X11Libre/xserver/pull/4407) | xinput: assemble ProcXListInputDevices reply with typed rpcbuf writes | `df874c39e3a86b606c8ec2de27dc3a712a2c9c3a` | Draft / CI pending |

## Follow-up

1. Continue source-level review of every PR, especially payload ordering, padding, OOM/error cleanup, and variable scope.
2. Poll CI; fix failures individually without combining handlers.
3. Once a PR is fully reviewed and CI passes, make it ready for review. Do not merge without owner approval.
4. After the PR series lands, rerun a fresh tree-wide scan for open-coded reply swaps and document any remaining intentional helper/special-case conversions.
