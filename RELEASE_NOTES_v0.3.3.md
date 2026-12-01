# PS5 Relapse AutoLoader v0.3.3
By **Manohar Padul**

### Changes
- Fixed Wobkot's pointer arithmetic to use its `BInt.add()` API, resolving the `base.add32 is not a function` error during the post-exploit patch stage.
- Corrected the native app and offline-cache identity to v0.3.3; each build receives a unique timestamped cache path.
- Keeps Wobkot as the default route for firmware 7.00–13.60 and retains the Relapse fallback.
- Retains the removed fixed five-second pre-exploit wait. The known startup reduction is five seconds; total jailbreak time has not been benchmarked.
- Includes the native installer ELF and SHA-256 checksum.

The build links, but this corrected installer has not yet been validated on target hardware. Firmware support and exploit reliability can vary by console.

The Y2JB repositories cover YouTube-based userland execution and setup after kernel access. They do not replace the initial WebKit jailbreak chain used by this project.

Based on [Wobkot](https://github.com/ufm42/wobkot), [itsPLK AutoLoader](https://github.com/itsPLK/ps5-webkit-autoloader), and [Relapse](https://github.com/soniciso1/relapse). See the README for requirements, instructions, and credits.
