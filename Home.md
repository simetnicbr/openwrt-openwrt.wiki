# SIMETBOX base firmware (OpenWRT)

## Purpose

This repository is used by the SIMET team to help track the base firmware used in SIMETBOX images.  Normal users are encouraged to work directly off the upstream openwrt/* repository, instead.

This repository may include hardware enablement support for equipments sold in Brazil that are not yet present upstream, or unacceptable for upstream.

## Relevant remarks

Currently, SIMETBOX is based in the OpenWRT "Chaos Calmer" release (chaos_calmer branch), which is set as the default branch of this repository.  The default branch will reflect the branch used by the newest SIMET-provided firmware images, and will change in the future.

The chaos_calmer branch comes from a different remote than openwrt/openwrt, i.e. from openwrt/chaos_calmer (cloned also at simetnicbr/openwrt-chaos_calmer).

**The branches (especially master) may be _rewound/rebased_ when appropriate (e.g. because of still-in-development hardware support that has not been accepted upstream yet, sourced from third parties).**


Active branches for SIMETBOX:
* chaos_calmer  (production)
* master        (alpha, hardware enablement)