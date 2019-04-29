# Overview

Midilights is how Light Show controls light strands with a MIDI keyboard or a
computer keyboard.  This feature is used at countless outreach events because
it is easy to setup, use, and talk about.

Note that the `Effect` column present in each mapping table does nothing as of
right now.

# Step-by-Step Guide

## Initial

1. Plug in the MIDI keyboard (if using one) and DMX controller to USB ports on the laptop that
   is going to run Gallium.
  
1. Open Gallium and navigate to the Midilights page using the sidenav.

1. Select the DMX controller that is plugged into the laptop as the DMX device.
   On the Midilights page, select either [Use MIDI](#midi-keyboard) or [Use Keyboard](#keyboard) for using
   the MIDI keyboard or the computer keyboard respectively.

## MIDI Keyboard

Follow these steps if you are using a MIDI keyboard.

1. Select the keyboard plugged in earlier from the dropdown and click `Set`.

1. Choose whether you want Gallium to [automatically map channels](#automatic-mapping) for you OR
   choose [manually](#manual-mapping) which DMX channels correspond to each key.

### Automatic Mapping

1. Input the number of DMX channels being used (the number of strands you
   plugged into the box) and click `Set`.  If you skipped any channels in the
   box (because they were dead or otherwise), put these into the next input box
   separated by commas. 

   Example:
   ```
   3,5,7
   ```

1. Click `Submit`.

### Manual Mapping

1. Choose whether Gallium should give you an [entire octave to
   set](#repeat-mapping-for-one-octave-across-all-octaves) (from C to B) or if you
   want to pick only a [certain
   range](#choose-key-range-and-individually-set-octaves) and set those
   channels.  For example, if you wanted to only map D# to A#, you would select
   `Choose key range and individually set octaves`

   Note that Gallium will repeat whatever mapping you choose across octaves if
   less than the entire keyboard is selected as the range.

#### Repeat mapping for one octave across all octaves

Gallium will present you with a table for all the keys in 1 octave. 

1. In each row, input which DMX channel(s) the key should be mapped to.  Note
   that you _can_ map a note to more than one DMX channel.  If you choose to
   map to more than one DMX channel, separate the channels with commas like so:

   ```
   2,5,8
   ```

1. Click `Submit`.

#### Choose key range and individually set octaves

1. When prompted, press the lowest note on the keyboard you wish to map.  After
   that, press the highest note on the keyboard you wish to map.

1. In each row, input which DMX channel(s) the key should be mapped to.  Note
   that you _can_ map a note to more than one DMX channel.  If you choose to
   map to more than one DMX channel, separate the channels with commas like so:

   ```
   2,5,8
   ```

1. Click `Submit`.

## Keyboard

Gallium will present you with a table to input key mappings.

1. To add a mapping to a key, type the key you wish to be mapped in the `Key`
   column.  

1. In each row's DMX column, input which DMX channel(s) the key should be mapped to.  Note
   that you _can_ map a note to more than one DMX channel.  If you choose to
   map to more than one DMX channel, separate the channels with commas like so:

   ```
   2,5,8
   ```

1. Click `Submit`.

