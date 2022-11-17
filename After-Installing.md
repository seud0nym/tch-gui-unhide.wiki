<a name="cache"></a>

## Clear Your Browser Cache

This should not be necessary, but if you do not see the updated logo and icons, you will probably need to clear cached images and files from your browser to correctly apply the updated style sheets.

<a name="cards"></a>

## Optional Card Sequencing

`tch-gui-unhide-cards` is an interactive script that allows you to re-order and change the visibility of the cards. When you execute it, it will display the current card configuration. Follow the on-screen prompts to re-order and hide/show cards.

**NOTE:** You must execute `tch-gui-unhide` *BEFORE* running `tch-gui-unhide-cards`!

You execute the script like so:
```
./tch-gui-unhide-cards
```

The screen will then look something like this:
```
tch-gui-unhide-cards

 1 CPU                  2 RAM                  3 WAN Download         4 WAN Upload
 5 DJA0230              6 Broadband            7 Internet Access      8 Mobile
 9 Wi-Fi               10 Wi-Fi Boosters      11 Local Network       12 Devices
13 WAN Services        14 Firewall            15 QoS                 16 Telephony
17 Diagnostics         18 Management          19 Packages            20 Content Sharing
21 Printer Sharing     22 Parental Controls   23 IP Routing          24 Time of Day
25 Relay Setup         26 Eco Settings        27 System Extras       28 NAT Helpers
29 (xDSL Config)

NOTE: Titles in () indicate hidden cards. They will always appear above after the last visible card.
NOTE: 'CWMP' card is only visible if CWMP has NOT been disabled
NOTE: 'CPU' and 'RAM' chart cards REQUIRE the 'DJA0230' card to be VISIBLE
NOTE: 'WAN Download' and 'WAN Upload' chart cards REQUIRE the 'Broadband' card to be VISIBLE
NOTE: 'Internet' card is NOT visible on bridged devices
NOTE: 'Mobile' card is only visible if supported by device and has not been disabled
NOTE: 'xDSL Config' card is only visible on DSL connections

OPTIONS: A single card number between 1 and 29 (you will then be able to choose to move, hide or unhide the card)
         d = order cards by the default sequence
         m = hide all optional feature cards
         v = make all cards visible
         s = order cards by a suggested sequence
         u = undo changes
         a = apply changes and quit
         q = quit without applying changes

Enter one of 1-29/d/m/v/s/u/a/q:
```

This screen displays the cards in the currently configured sequence. Any hidden cards are shown after all visible cards, with their titles in brackets.

When this screen is displayed, you have the following options available:
- *Card number*
    - Enter a card number (between 1 and 24) to access a sub-menu that offers the following options:
        - h
            - Hide the selected card
        - u
            - Unhide the selected card (make it visible)
        - Card number
            - Move the card to the specified position
    - e.g. 
        - To move the *Diagnostics* card to the last position, you would enter *13*, and then *23*. 
        - To hide the *Printer Sharing* card, you would enter *16* and then *h*.
    - To exit from the sub-menu without making a change, just press Enter.
- *d*
    - Re-orders the cards into the stock sequence. All cards are also made visible.
- *m*
    - A minimal card list that hides all optional feature cards.
- *s*
    - Re-orders the cards into a suggested sequence, and hides some rarely used cards.
- *u*
    - Reverts any changes that you have not yet applied during this execution.
- *a*
    - Applies the changes you have made.
- *q*
    - Quits the scripts without saving any changes.
