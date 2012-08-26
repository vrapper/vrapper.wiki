Here is a list of name-related things I (Krzysiek) don't quite like. I'd like to clean those things up some day, but first they need to be enlisted and discussed. Yes, I'm the father of most of those monsters :->

This list is very incomplete

 * is suffixing all service getters of Platform with Service a good idea? Rather not.
 * minibuffer != status line
 ** they just happen to be in the same place in Vim *sometimes*
 ** :set ls=2 or split a window horizontally in your Vim and you'll see the difference
 * most of the motions suffixed with Left/Right should use Forward/Backwards
 ** it makes more sense and is more Vim-compatible
 * we use name "keymap" for two things
 ** stuff that maps keys to other stuff (e.g. commands), used by modes
 *** it's probably the one that needs better name
 ** stuff that supports :map commands and uses other kind of keymap internally