**[10-Dec-2026]**\
The v0.47 release adds support for targets from CMSIS-Packs installed with `cpackget`. It deprecates `pack` in favor of `cpackget` and `rtt` in favor of `run`. It also adds Cortex-M42 support, makes log prefixes consistent across `gdbserver` and `run`, and lets `info` show probe information without a connected target. It speeds up debug sequence buffer operations and fixes STLink JTAG selection and RTT file handling.

**[19-Oct-2026]**\
The v0.46 release introduces expanded trace support, including SWO and Trace Buffer capture, trace generation configuration, and integration with CMSIS-Toolbox. The GDB Server now supports SEGGER RTT and SystemView, with configurable output to files and TCP servers, and keeps trace, RTT, SystemView, and semihosting services running independently of GDB client connections. The release also includes expanded debug sequence capabilities and various reliability improvements. Finally, a new `info` subcommand provides debug probe and target information.

**[15-Jul-2026]**\
The v0.45 release extends debug sequence support with new flash programming setup sequences for flashinfo based regions, fallback to FLM algorithms when flash programming sequences are unavailable, and the ability to execute Python scripts from debug sequences. It also introduces file-based input and output for RTT channels and support for saving raw SWV trace data to a file. Additional improvements include enhanced CoreSight component discovery, better compatibility with newer J-Link DLL releases, and various bug fixes. It also adds Python 3.14 support and drops support for Python 3.8.

**[01-Apr-2026]** \
The v0.44 introduces default debug sequences as defined in the Open-CMSIS-Pack specification, improving consistency and standards alignment. It adds missing sequence support for flash programming and holding hardware reset, and changes the strategy for programming multiple flash memories to a single erase-program-verify sequence spanning all targeted memories. RTT support is updated by renaming the telnet channel mode to server, alongside improved robustness and logging. This release also adds a Segger SystemView server mode, enabling direct recording over TCP/IP via the run subcommand.

**[23-Feb-2026]** \
The 0.43 release introduces expanded support for SEGGER Real-Time Transfer (RTT) and SystemView within the `run` subcommand. RTT channels can now be individually configured via [CMSIS-Toolbox Run and Debug Management](https://open-cmsis-pack.github.io/cmsis-toolbox/YML-CBuild-Format/#run-and-debug-management), enabling flexible routing of target communication. Channels may function as standard I/O bridges, Telnet endpoints, or dedicated SystemView trace channels. Additionally, double buffering has been re-enabled for internal targets, excluding STM32H7xx devices due to known issues. Internal flash algorithms have been standardized around the `page_buffers` mechanism, and legacy template elements have been removed to improve consistency and maintainability across targets.

**[16-Dec-2025]** \
The v0.42 release introduces a new `run` subcommand, capable of running targets until a time limit or EOT, making it well suited for CI/CD environments that require deterministic behavior. The release also enhances integration with [CMSIS-Toolbox Run and Debug Management](https://open-cmsis-pack.github.io/cmsis-toolbox/YML-CBuild-Format/#run-and-debug-management) and includes additional improvements and fixes, such as new flash programming options, relaxed flash algorithm requirements, updated Zephyr RTOS thread state definitions, and expanded architecture support.

**[24-Oct-2025]** \
The v0.40 release introduces major enhancements across GDB Server, Reset Management, and flashing operation. The GDB Server now supports multiple concurrent client connections to the same server, improved logging, and accurate architecture reporting.

**[04-Jul-2025]** \
The v0.37 release marks a significant milestone, introducing built-in support for [CMSIS-Toolbox Run and Debug Management](https://open-cmsis-pack.github.io/cmsis-toolbox/YML-CBuild-Format/#run-and-debug-management), delivering a streamlined method for specifying debug targets, and incorporating critical bug fixes.

**[07-May-2023]** \
The v0.35 release is out that adds the major feature of [Open-CMSIS-Pack debug sequence support](https://pyocd.io/docs/open_cmsis_pack_support.html), and plenty of other improvements and fixes.

**[04-Oct-2021]** \
pyOCD has several new community resources: the [pyocd.io](https://pyocd.io/) website,
a [Slack workspace](https://join.slack.com/t/pyocd/shared_invite/zt-wmy3zvg5-nRLj1GBWYh708TVfIx9Llg),
and a [mailing list](https://groups.google.com/g/pyocd) for announcements.

**[19-Jun-2021]** \
Branch configuration changes: the default branch `master` has been renamed to `main`, and a `develop` branch has been added to be used for active development. New pull requests should generally target `develop`. See [this discussion](/pyocd/pyOCD/discussions/1169) for more information about this change.

**[27-Feb-2021]** \
Python 2 support has been dropped! Version [0.29](/pyocd/pyOCD/releases/tag/v0.29.0) is the last version to support
    Python 2. If there is a critical issue on 0.29 that is a blocker for you and you cannot move to Python 3, please
    raise [an issue](https://github.com/pyocd/pyOCD/issues/new/choose).

**[04-Oct-2020]** \
PyOCD has moved to [its own organization](https://github.com/pyocd/) on GitHub! You will continue to see
    further changes to increase communication and make pyOCD a more independent and open project.
