By default, `tch-gui-unhide` will keep a "Telstra" theme, very similar to the default Telstra theme.

You can change the theme, colour variation and icon visibility from within the GUI (in the *Management* screen).

You can also alter the theme by re-running the `tch-gui-unhide` script with the `-T`, `-t`, `-c` and/or `-i` parameters:
- The `-T` parameter bypasses all processing *except* the application of the theme. Without this option, the entire script will be re-applied with the selected theme.
- The `-t` parameter has 3 options: 
    - `-tl` for the light theme,
    - `-tn` for the night (dark) theme, 
    - `-tt` for the Telstra Classic theme, or 
    - `-tm` for the Telstra Modern theme.
- The `-c` parameter specifies a highlight colour for the selected theme. 
    - There are 5 colour choices: 
        - blue (`-cb`), 
        - orange (`-co`), 
        - green (`-cg`), 
        - purple (`-cp`) or 
        - monochrome (`-cm`). 
    - If no theme has been previously applied, the default colour for the light theme is monochrome, and blue for the night theme.
    - The `-c` option is *ignored* for the Telstra themes: the highlight colour is always blue.
- The `-i` parameter controls whether or not the background icons on the cards will be displayed. If no theme has been previously applied, the default is no icons for the light theme, and icons visible for the night theme.
    - `-iy` makes the icons visible; 
    - `-in` hides them.
- The `-l` parameter turns off theming and de-branding of the Telstra landing page (Smart Modem Gen 2/3).

When you re-run the script without specifying a theme, it will default to the previously select theme, or the "Telstra" theme when run the first time or immediately after running the script with the `-r` option to revert all GUI changes.

## Default Card Layout

The default card layout is for a maximum of 4 cards across the screen (although it can be less on smaller screens). You can increase this to 5 cards across by running `tch-gui-unhide` with the `-a5` option

## Custom Logo

If a file named logo.gif file exists in one of:

- the current directory,
- /root, or
- the USB drive, or
- in a "logo" (case-insensitive) directory in one of those places,

when you run `tch-gui-unhide`, the default logo will be replaced with that custom logo in _all_ themes. 

A custom logo will be ignored if you specify the `-L` option when you run `tch-gui-unhide`.
