# SIMETBOX base firmware (OpenWRT)

## Purpose

This repository is used by the SIMET team to help track the base firmware used in SIMETBOX images.  Normal users are encouraged to work directly off the upstream openwrt/* repository, instead.

This repository may include hardware enablement support for equipments sold in Brazil that are not yet present upstream, or unacceptable for upstream.

## Activity tracking

Relevant public activity is tracked here:
[SIMETBox project @ github/simetnicbr](https://github.com/orgs/simetnicbr/projects/1)

## Relevant remarks

Currently, SIMETBOX binary images available at the SIMET website are based in the OpenWRT "Chaos Calmer" release (chaos_calmer branch).  However, this is now considered a legacy version of the SIMETBOX stack.

All production work is being done on the lede-17.01, openwrt-18.06 and master branches.  This may change in the future.  Currently, we consider the lede-17.01 the more stable branch of the stack, so it is set as the default.

The chaos_calmer branch comes from a different remote than openwrt/openwrt, i.e. from openwrt/chaos_calmer (cloned also at simetnicbr/openwrt-chaos_calmer).

**The branches (especially master) may be _rewound/rebased_ when appropriate (e.g. because of still-in-development hardware support that has not been accepted upstream yet, sourced from third parties).**


Active branches for SIMETBOX:
* chaos_calmer  (production, legacy)
* lede-17.01    (production)
* openwrt-18.06 (pre-production, hardware enablement)
* master        (production, hardware enablement)