# Zen Browser

[Zen Browser](https://zen-browser.app) is a free and open-source web browser that was split off of
[Firefox](/wiki/firefox.md) in 2024.
The settings and usage of this browser is largely the same as Firefox'.
This article only addresses things that differ from the normal usage – please refer to the
[Firefox entry](/wiki/firefox.md) for everything else.

## Usage

The following section addresses different uses and add-ons of Zen Browser.

### Enabling Dark/Light Mode 

As explained in a
[reddit post by Nureddinn](https://www.reddit.com/r/zen_browser/comments/1m4jn3y/zen_browser_stuck_at_light_mode/)
the theme of Zen Browser can be changed by right-clicking the sidebar and selecting `Edit Theme`.
In the pop-up configuration window the dark theme can be enabled by clicking the moon, the light
theme by clicking the sun and the system default option by clicking the star.

### Unsynced Windows

Since version 1.18 Zen Browser syncs the tabs and workspaces between its windows by default.
When dragging a tab out of a window or selecting `Move Tab to New Window` an unsynced window (also
called a blank window) is opened instead.
These windows may look like private windows but according to the
[Zen documentation](https://docs.zen-browser.app/user-manual/window-sync) they inherit the container
and cookies of the original workspace.
The tabs in these windows are not restored when restarting the browser.
As explained in [GitHub issue #12171](https://github.com/zen-browser/desktop/issues/12171) this
behaviour is intended even if window sync is disabled.

To open a normal window instead use `Ctrl + N` and select the according tab in the new window with
window sync enabled.

## Troubleshooting 

This section will focus on errors and the fixing of errors of Zen Browser.

### Tabs Opening in Private Windows

When dragging a tab out of a window or selecting `Move Tab to New Window` the new window may appear
to be a private window.
However, it is not a private window but an unsynced window.
These and the opening of a normal synced window are explained in
[a previous section](#unsynced-windows).
