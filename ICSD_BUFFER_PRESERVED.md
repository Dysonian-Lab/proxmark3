# PM5 iCS Decoder buffer capture - preserved branch

This branch preserves the opt-in buffer capture mode for the Nikola
iCS Decoder on the Proxmark5 CEP port, in case upstream removes the
icsd functionality from the client/firmware.

## What it is

- Base: upstream master 8264c0191
- Firmware commit: 1b063565e - buffer capture mode
- Client commit: 19cfe45db - pm5 icsd rd -b flag
- Tag: icsd-buffer-v1
- PR: https://github.com/RfidResearchGroup/proxmark3/pull/4031

Plain pm5 icsd rd is unchanged master behavior. The -b flag arms
background capture: firmware polls the decoder bulk-IN endpoint and
appends every byte after the one-time RD to a 1024-byte buffer.
Retrieval does not clear. One card per plug-in; detach/re-plug
between cards. DIY CDC decoder ignores -b (pass-through).

Bench-proven 2026-12-11: Nikola record FC 100 / ID 612 /
Blk7# 0000000006C804C9 returned clean via rd -b after plain rd
failed 4x with no response.

## Build

    make PLATFORM=PM5 PLATFORM_EXTRAS="BWM ICSD" -j1 bootrom fullimage client

Client and firmware must match. Flash with pm3-flash-fullimage.

## Cherry-pick onto newer master

    git cherry-pick 1b063565e 19cfe45db

If upstream has removed icsd entirely, these two commits are not
sufficient alone; the base icsd layer (CEP USB host CDC + pm5 icsd
commands) must also be restored from master at or before 8264c0191.
