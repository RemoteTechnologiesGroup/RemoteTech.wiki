Title: [Development Resumed] RemoteTech 2

### Remote Technologies Group presents...

# RemoteTech 2 - Version 1.4.0

## Summary

RemoteTech is a modification for Squad’s ‘Kerbal Space Program’ (KSP) which overhauls the unmanned space program. It does this by requiring unmanned vessels have a connection to Kerbal Space Center (KSC) to be able to be controlled. This adds a new layer of difficulty that compensates for the lack of live crew members.

## Instruction Manual

An extensive instruction manual is available at http://remotetechnologiesgroup.github.io/RemoteTech/ and includes a player guide, gameplay mechanics, detailed part summaries and tutorials.

## Download

Curse - TBC

GitHub - https://github.com/RemoteTechnologiesGroup/RemoteTech/releases

**Important:** GitHub releases come in two flavours - the 'latest release' (labelled in green) is a mirror for the latest official release, and is a mirror of whatever is available on Curse.

The 'pre-releases' (labelled in orange) are debug builds of the current development tree. This is not guaranteed to be feature-complete or bug-free. They are intended for those that wish to test out the next version of RemoteTech 2 before it goes on general release and are aware of the risks of doing so.

## What's new in version 1.4.0

### Features:

* KSP-AVC Support
* Updated bundled ModuleManager to 2.1.5
* EXEC commands are now executed at the correct time in advance of the maneuver node (accounts for signal delay and vessel acceleration)
* Added logging to API - useful for developers of mods that wish to interact with RT - requires `VERBOSE_DEBUG_LOG = True` in `settings.cfg`

### Bug Fixes:

* Fixed display of execution delay for simple commands such as running experiments
* **Significantly reduced** occurrences of the dreaded 'vessel duplication' bug
* Fixed display of the Flight Computer icon below the time-warp/clock display in the upper-left of the screen
* Fixed electric charge consumption at higher time-warp factors
* Prevented flight computer from crashing when scheduling a Maneuver Node Execution ('EXEC') command when no engines are active
* Fixed orientation when orienting in Target ('TGT') reference frame
* Fixed calculation of burn time for EXEC commands when engine thrust limit is less than 100%
* Fixed calculation of burn time for EXEC commands when using ModuleEnginesFX parts (eg. NASA 'Kerbodyne' engines)

### Miscellaneous:

* Minor codebase tweaks and cleanups
* Continuous Integration via Travis CI - https://travis-ci.org/RemoteTechnologiesGroup/RemoteTech

For past release notes, please consult https://github.com/RemoteTechnologiesGroup/RemoteTech/wiki/Release-Notes

## Bug Reports

To make a Bug Report, **please** use the Github issue tracker - https://github.com/RemoteTechnologiesGroup/RemoteTech/issues/new and **please** follow the instructions at https://github.com/RemoteTechnologiesGroup/RemoteTech/blob/master/CONTRIBUTING.md when reporting your bug.

Forum posts are difficult to track, and incomplete reports make it impossible for us to locate the source of the problem.

## Credits

RT1 Contributors: JDP, The_Duck, gresrun, Tosh, rkman, NovaSilisko, r4m0n, Alchemist, Kreuzung, Spaceghost, Tomato, BoJaN, Mortaq.

RT2 Contributors: JDP, Cilph, TaranisElsu, acc, Vrana, MedievalNerd, NathanKell, jdmj, kommit.

RT2 v1.4.0 and beyond is maintained by the Remote Technologies Group, a community effort to ensure the proliferation of unmanned vessels throughout the known Kerbalverse: Erendrake, Pezmc, Starstrider42, Peppie23, Warrenseymour