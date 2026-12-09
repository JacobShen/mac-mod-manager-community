# Known issues

- RE2 patch deployment requires a game volume that supports safe exclusive publication. Unsupported network shares are rejected without overwriting game files.
- Resident Evil 4, Resident Evil 2, Resident Evil 3, and Resident Evil Village are released on the website. Resident Evil 7 remains planned.
- RE3 launch acceptance covers the original FOV test archive with FOV110 selected, including complete generated output, enable/remove, and restart recovery. Gameplay was not verified in this release acceptance; other Mods and scenarios require separate validation.
- RE2 and RE3 currently support Mods made for the PC non-RT version
  only. RT-version Mods are not supported yet.
- RE2 conversion coverage includes the current tested resource corpus, but some
  newly convertible packages have not completed gameplay validation. A package
  importing successfully is not a guarantee that every costume, scene or
  optional component renders correctly in every game situation.
- Compatibility cannot be guaranteed for every Mod. Executable plugins,
  REFramework plugins, scripts, and unknown or unsafe resources are rejected or
  omitted rather than installed partially.
- Two enabled Mods that target the same game path produce an overwrite warning.
  Installation may continue; the later Mod in library order wins in the merged
  patch.
- Some large imports need significant temporary disk space. The app estimates
  space before work and cleans rebuildable temporary data after completion.

For a new incompatibility, use the dedicated issue form. Add the Mod's original
page when available; it is helpful but optional. A fix may be unavailable when
a safe conversion cannot be established.
