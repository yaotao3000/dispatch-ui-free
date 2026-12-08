# Dispatch UI — Free Godot Pause Menu

可独立使用的 Godot 原生暂停菜单、日间主题和五枚 SVG 控件图标，附可运行源码。MIT 许可，可商用和修改，保留许可证即可。完整商品在 [itch.io](https://yaotao3000.itch.io/dispatch-ui?utm_source=github&utm_medium=readme&utm_campaign=dispatch-free)。下面提供英文接入说明。

A small, editable pause-menu scene and day Theme for Godot 4.6+, with five SVG control icons and a runnable source project. This free sample works independently. No plugin or additional font files are required.

![Actual sample running in Godot](media/sample.png)

## Try the sample

[Run the free browser preview](https://yaotao3000.github.io/dispatch-ui-free/) without installing Godot. It runs the actual sample; buttons show their emitted signals. The first load downloads about 40 MB and requires WebAssembly and WebGL 2. For editable source, follow the steps below.

1. [Download the free source ZIP](https://github.com/yaotao3000/dispatch-ui-free/releases/download/0.1.0/dispatch-ui-free-0.1.0.zip) and extract it.
2. Import `project.godot` in Godot 4.6 stable or 4.7.2 stable.
3. Press F5. Use Tab / Shift+Tab to move focus and Enter / Space to activate a button. The status text shows the emitted signal.

The buttons emit signals. The sample does not pause, save or exit a game.

## Add the menu to an existing project

1. Copy `dispatch/` into your project as `res://dispatch/`. Keep the paths during the initial import.
2. Set your UI root Control's Theme to `res://dispatch/themes/day.tres`.
3. Instance `res://dispatch/components/pause_menu.tscn` under that root.
4. Connect `resume_requested`, `settings_requested` and `exit_requested` to the behavior owned by your game.
5. Call `focus_first()` after showing the menu if it should receive keyboard focus.

The menu extends `PanelContainer`, so you can place it in your own layout. Keep `dispatch/LICENSE` when copying it into a project. See `sample.gd` for a minimal signal-connection example.

## Compatibility and scope

Verified on macOS / Apple M1 using the Compatibility renderer with Godot 4.6 stable and 4.7.2 stable. Checks cover fresh ZIP import, the sample's focus/signal self-check and actual rendered output. The larger kit also passed clean-project integration and engine-generated keyboard events. The free sample Web preview was also checked in desktop Chrome on the same Mac: all three buttons, Tab / Shift+Tab focus and Enter / Space activation worked through automated native input. These checks do not establish support for Windows, Linux, other browsers, mobile, gamepads or full-kit exported builds. Human physical keyboard input was not separately verified.

The sample uses a 960×640 canvas with canvas scaling. The host game provides pause state, preferences, audio changes, saving and quitting.

## Optional full kit

The [free Paper Theme sample](https://small-hours-assets.vercel.app/downloads/dispatch-ui-0.2-free-sample.zip) is a separate 0.2 project with one complete style and 16 scene examples. The pause-menu sample in this repository remains available above.

[Dispatch UI 0.2 on itch.io](https://yaotao3000.itch.io/dispatch-ui?utm_source=github&utm_medium=readme&utm_campaign=dispatch-free) costs US$4.90 or more and includes 30 ready-to-assign Godot Themes. The separate [eight-system Godot 4.6 bundle](https://itch.io/s/230500/small-hours-godot-46-systems-launch-sale) is US$14.90 through December 19, 2026 at 16:00 UTC (December 20 at 00:00 Beijing time).

## More Godot examples from Small Hours

Building a 2D map? The [clickable map markers tutorial and free Godot project](https://small-hours-assets.vercel.app/guides/godot-map-markers?utm_source=github_dispatch_map) include four PNG markers and show how to update a label when a marker is clicked.

**Putting a world map together?** [Play the complete Godot world map and download its editable project](https://small-hours-assets.vercel.app/guides/godot-world-map?utm_source=github_dispatch_map). It shows a route made from tiles, terrain symbols and a locked destination. The guide includes the asset list and the November sale link.

## License, provenance and feedback

MIT; copyright 2026 yaotao3000. Commercial use, modification and redistribution are allowed with the included license notice. Code, styling, SVG icons and documentation were made with AI assistance. The preview is actual Godot output. No competitor assets or extra font files are included.

If installation or focus navigation fails, open an issue with your Godot version, operating system, the exact reproduction steps and the relevant error message. Please remove private project data from logs. English and Chinese reports are welcome.
