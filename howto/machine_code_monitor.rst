Machine Code Monitor
====================

The Machine Code Monitor is a keyboard-driven tool for inspecting and editing live or frozen C64 memory.

It supports hexadecimal, ASCII, screen-code, binary, and assembly views, plus inline editing, bulk memory operations, file load/save, execution from a selected address, and a debugger that steps the C64's own 6510 and stops it at breakpoints.

Almost every command is a single keypress, and the monitor stays open until you exit it, so you can move freely between views and operations. If you forget a key, press ``F3`` for the on-screen help.

*Applies to: Ultimate-II+, Ultimate-II+L, Ultimate 64, Ultimate 64 II. The original Ultimate 1541-II does not carry the monitor.*

Entry and Exit
--------------

``C=`` denotes the Commodore key. For example, ``C=+O`` means: hold the Commodore key, then press ``O``.

To open the monitor, first open the device menu, then use one of the following:

-  Press ``C=+O``.
-  Press ``F5``, open ``Developer``, then select ``Machine Code Monitor``.

Open the built-in help with ``F3`` or ``?``. It lists every key binding, in three blocks: the views and what
modifies them, the commands that act on memory, and the keys that need ``C=`` or a named key. ``F3``, ``?`` or Back close
it; any other key closes it and then acts as usual.

.. image:: ../media/monitor/help_view.png
   :alt: Monitor built-in help screen listing key bindings

To close the monitor:

-  Press ``C=+O`` again.
-  Press ``RUN/STOP``, ``ESC``, or the C64's top-left ``←`` key when no edit operation or popup is active.

``RUN/STOP``, ``ESC`` and ``←`` are one Back action. Each press closes one active layer, such as the help, a number
expression, a popup, a command prompt or edit mode, and closes the monitor only once nothing is left. In Debug mode
it leaves Debug and stays in the monitor; in Edit mode it leaves Edit first. The breakpoint list also closes with
``C=+P``, and a message box with an ``Ok`` button closes with ``RETURN``. Where ``←`` is data, in ASCII and Screen
editing and in the ASCII and Screen rows of the Number popup, use ``RUN/STOP`` or ``ESC`` instead.

Two shortcuts act on the machine rather than on the view, and both work from a memory view and from edit mode:

+----------+---------------------------------------------------------------------------------------------------+
| Key      | Action                                                                                            |
+==========+===================================================================================================+
| ``C=+R`` | Reset the C64. Outside Debug the monitor closes, and so does an on-device menu drawn on the C64   |
|          | screen.                                                                                           |
+----------+---------------------------------------------------------------------------------------------------+
| ``C=+I`` | Swap the interface between the freeze menu and the HDMI overlay, and close the menu. The setting  |
|          | takes effect the next time the menu opens.                                                        |
+----------+---------------------------------------------------------------------------------------------------+

Neither has a confirmation. A backend that cannot reach a reset reports ``RESET UNAVAILABLE`` and leaves the machine,
the view and edit mode unchanged.

Screen Layout
-------------

The monitor screen has three fixed regions:

Header
~~~~~~

-  Shows the current view, cursor address, and active modes.
-  Mode indicators may include ``Undoc``, ``Range``, ``Frz``, ``Poll``, ``Dbg``, or ``EDIT``.
-  While range selection (``R``) is active in the Screen or Binary view, the header omits the word ``MONITOR``, so that
   the address fits beside the ``Range`` indicator.
-  Each indicator has a fixed slot, counted back from the right edge. ``Undoc`` and ``Range`` share one slot, and
   ``Poll`` and ``Dbg`` share another, so only one of each pair appears at a time.

Body
~~~~

-  Shows the memory region around the current cursor address.
-  The active cursor position is highlighted in reverse.
-  May show popups, such as search results, load/save prompts, completion pickers, or bookmarks.

Footer
~~~~~~

-  Shows the active CPU port mapping and VIC bank. For more details, see :ref:`machine-monitor-cpu-vic-bank-display`.
-  ``CPU0``..\ ``CPU7`` identify the selected CPU memory configuration.
-  ``VIC0``..\ ``VIC3`` identify the selected VIC bank and its base address.
-  When jumping to a bookmark, the footer briefly shows bookmark information.

Example layout, with the ``Undoc``, ``Poll``, and ``EDIT`` mode indicators active in the header:

.. image:: ../media/monitor/layout_example.png
   :alt: Monitor screen layout showing the header, body, and footer regions

Views
-----

The monitor provides five primary views:

===== ======== === ===============================
Key   View     ID  Purpose
===== ======== === ===============================
``M`` Memory   HEX Hexadecimal byte view
``A`` Assembly ASM Disassembly and inline assembly
``B`` Binary   BIN Bit-level byte view
``I`` ASCII    ASC ASCII byte view
``V`` Screen   SCR Screen code view
===== ======== === ===============================

.. _memory--hex-view:

Memory / Hex View
~~~~~~~~~~~~~~~~~

Memory view shows raw bytes in hexadecimal together with a compact printable-character preview.

Example:

.. image:: ../media/monitor/hex_view.png
   :alt: Monitor Memory / Hex view at $0168

Assembly View
~~~~~~~~~~~~~

Assembly view shows decoded 6510 instructions, their instruction bytes, and the memory source used for each row.

The source tag occupies three characters inside the brackets, so the column stays aligned across bank boundaries: ``[RAM]``, ``[BAS]``, ``[CHR]``, ``[I/O]``, and ``[KRN]``. An Ultimate-II+ shows ``[CPU]`` until the monitor has read the 6510's port.

Example:

.. image:: ../media/monitor/assembly_view.png
   :alt: Monitor Assembly view at $E011

Assembly view is also a full inline assembler: in edit mode it offers opcode completion as you type. See :ref:`machine-monitor-inline-assembler`.

Data Regions
^^^^^^^^^^^^

``$D000-$DFFF`` is shown as ``DATA`` rows of two bytes each when either I/O or Character ROM is banked in. I/O reads
live registers, so decoding it would change the instruction length, and with it the address of every row below, on
each redraw. Character ROM is stable, but it holds character bitmaps that never were code. With RAM banked in, the
same addresses are disassembled normally: the rule follows the banked source, not the address range. Rows tagged
``[CPU]`` are disassembled.

.. image:: ../media/monitor/asm_data_rows.png
   :alt: Monitor Assembly view showing $D000 as DATA rows of two bytes

The rows are grouped from the start of the region, so where a ``DATA`` row begins does not depend on how the view
arrived there. ``$D000-$DFFF`` is 4096 bytes and divides into 2048 rows of two; a region whose length is odd ends
with a row of one byte.

A ``DATA`` row is edited in Assembly view like any other row. ``E`` enters edit mode and the cursor sits on the first
byte. Each displayed byte is its own edit position, two hex digits complete one, and ``LEFT``/``RIGHT`` step from
byte to byte and on into the row above or below. There is no opcode picker on a ``DATA`` row, because there is no
mnemonic to pick. ``[I/O]`` is writable. A write to a ``[CHR]`` row goes to the RAM
underneath, so the displayed ROM byte does not change. The same bytes can also be edited in Memory view with ``M``.

``DEL`` clears a ``DATA`` row's bytes to ``$00``. On a decoded instruction it still writes ``NOP``, which is what
keeps the code around it runnable; ``NOP`` means nothing in a region that is not code.

The two-byte row is how the bytes are shown, not what a range is made of. A range anchored with ``R`` on a ``DATA``
byte covers the bytes between its ends: anchoring on ``$D001``, moving right to ``$D002`` and pressing ``R`` copies
those two bytes and nothing else. A range that starts on a decoded instruction still takes that instruction whole, so
a range may cross between code and data without either end losing bytes. In edit mode, ``C=+C``, ``N`` and ``R`` on
a ``DATA`` row take the byte under the cursor; ``N`` and ``R`` are available there from the second byte of a row.

Binary View
~~~~~~~~~~~

Binary view shows each byte as eight bits, using ``.`` for a cleared bit and ``*`` for a set bit. It is useful for inspecting registers, character glyphs, sprite data, and other bit-oriented memory.

Because C64 sprite data uses 3 bytes per row, binary view supports multiple ``W``\ idth modes for viewing bytes in different groupings.

The top status line shows the current byte address followed by the selected bit number, for example ``$DC00/7``. Bit 7 is the most significant bit on the left, and bit 0 is the least significant bit on the right.

Example:

.. image:: ../media/monitor/binary_view.png
   :alt: Monitor Binary view at $DC00

Cycling the ``W`` width mode to ``3S`` makes each row span the full 24 bits of a sprite line, so consecutive rows display a C64 sprite as a bitmap. Here a sprite stored at ``$2400``:

.. image:: ../media/monitor/binary_sprite.png
   :alt: Binary view in 3S sprite mode showing a 24 by 21 sprite bitmap

ASCII View
~~~~~~~~~~

Use ASCII view when the bytes are intended to be printable ASCII rather than C64 screen codes.

Behavior:

-  Bytes ``$20-$7E`` are shown as their normal ASCII characters.
-  All other bytes are shown as ``.``.
-  Typing a printable ASCII character writes that character's byte value.
-  Lowercase ASCII is preserved.

Example:

.. image:: ../media/monitor/ascii_view.png
   :alt: Monitor ASCII view at $A000

Screen View
~~~~~~~~~~~

Use Screen view when the bytes represent C64 screen codes, for example when viewing screen RAM, which by default starts at ``$0400``.

Screen view is for screen-code bytes, not PETSCII text.

The header shows the active screen charset mode:

-  ``MONITOR SCR U/G $xxxx`` for **Uppercase/Graphics**
-  ``MONITOR SCR L/U $xxxx`` for **Lowercase/Uppercase**

The active mode is changed with ``U``; see :ref:`machine-monitor-view-modifiers`.

Screen ``U/G``
^^^^^^^^^^^^^^

-  Displays ``$00`` as ``@``.
-  Displays ``$01-$1A`` as ``A-Z``.
-  Typing ``A-Z`` or ``a-z`` writes ``$01-$1A``.

Screen ``L/U``
^^^^^^^^^^^^^^

-  Displays ``$01-$1A`` as ``a-z``.
-  Displays ``$41-$5A`` as ``A-Z``.
-  Typing ``a-z`` writes ``$01-$1A``.
-  Typing ``A-Z`` writes ``$41-$5A``.

Example:

.. image:: ../media/monitor/screen_view.png
   :alt: Monitor Screen view at $0400

Because the monitor is rendered with the firmware UI font rather than the live C64 character set, graphics bytes are shown with readable fallback glyphs instead of exact C64 glyph shapes.

.. _machine-monitor-view-modifiers:

View Modifiers
--------------

Some keys modify the current view instead of switching to another view.

``U``: View-Specific Toggle
~~~~~~~~~~~~~~~~~~~~~~~~~~~

``U`` is context-sensitive:

+-------------+----------------------------------------------------------------------+
| View        | ``U`` behavior                                                       |
+=============+======================================================================+
| Assembly    | Toggles undocumented opcodes                                         |
+-------------+----------------------------------------------------------------------+
| Screen      | Toggles the monitor-local screen charset between ``U/G`` and ``L/U`` |
+-------------+----------------------------------------------------------------------+
| Other views | Shows the popup ``UNDOC IN ASM, CASE IN SCR``                        |
+-------------+----------------------------------------------------------------------+

In Assembly view, enabling undocumented opcodes affects how bytes are decoded and how assembly completion behaves.

In Screen view, ``U`` changes only the monitor-local interpretation of screen codes. It does not change the live C64 character set.

``W``: Width Mode
~~~~~~~~~~~~~~~~~

``W`` is view-dependent:

======== ======================================
View     ``W`` behavior
======== ======================================
Memory   Cycles ``8 <-> 16`` bytes per row
Binary   Cycles ``1 -> 2 -> 3 -> 3S -> 4 -> 1``
ASCII    Fixed-width, 32 bytes per row
Screen   Fixed-width, 32 bytes per row
Assembly Variable-width, 1 to 3 bytes
======== ======================================

Binary width details:

-  ``1``, ``2``, and ``3`` show one, two, or three bytes as bit fields with a trailing hex preview.
-  ``3S`` shows three bytes as one continuous 24-bit sprite-style row, with a hex preview.
-  ``4`` shows four bytes as one continuous 32-bit row without a trailing hex preview.

Navigation and Context
----------------------

-  ``J``: jump to an address.
-  ``G``: execute from an address. Where the menu holds the machine frozen, the monitor closes; over Telnet and in an
   overlay on a running machine it stays open.
-  ``F1`` or ``Shift+Space``: page up.
-  ``F7`` or ``Space``: page down.
-  ``Enter``: in Assembly view, follow the target of a jumpable instruction, or return to the most recent saved source location when the current instruction is not jumpable and the follow stack is non-empty.
-  ``O``: cycle CPU port banking, ``CPU0``..\ ``CPU7``.
-  ``Shift+O``: cycle the VIC bank override.
-  ``Z``: toggle freeze when the backend supports it.
-  ``P``: toggle poll mode in the local monitor. Poll mode is unavailable over telnet.

Addresses in command prompts are hexadecimal.

Follow/Return
~~~~~~~~~~~~~

Follow code flow in the Assembly view:

-  ``Enter`` follows the resolved target when the cursor is on a jumpable instruction such as ``JMP``, ``JSR``, ``BEQ``, ``BNE``, ``BCC``, ``BCS``, ``BMI``, ``BPL``, ``BVC``, or ``BVS``. For ``JMP`` indirect the monitor reads the vector and follows the
   address stored there; as on the 6510, a vector at ``$xxFF`` takes its high byte from ``$xx00``.
-  ``Enter`` returns to the most recent saved source location when the current Assembly instruction is not jumpable and the follow stack is non-empty.
-  The follow stack holds up to 10 return locations. When it is full, the oldest entry is discarded and the newest 10 are kept.
-  After each successful follow or return, the bottom row shows a compact zero-based follow-stack status for about 2 seconds, for example ``F1 JMP $E000`` and ``F0 RET $A000``.

.. _machine-monitor-cpu-vic-bank-display:

CPU and VIC Bank Display
~~~~~~~~~~~~~~~~~~~~~~~~

The footer summarizes the selected CPU-visible memory configuration and VIC bank, for example ``CPU7 $A:BAS $D:I/O $E:KRN VIC0 $0000``.

``CPU0``..\ ``CPU7`` are shorthand for the three 6510 port memory-configuration bits at ``$0001``: ``LORAM``, ``HIRAM``, and ``CHAREN``.

In the normal no-cartridge configuration, the footer fields have these possible values:

====== =============== =========================
Field  Address range   Values
====== =============== =========================
``$A`` ``$A000-$BFFF`` ``BAS``, ``RAM``
``$D`` ``$D000-$DFFF`` ``I/O``, ``CHR``, ``RAM``
``$E`` ``$E000-$FFFF`` ``KRN``, ``RAM``
====== =============== =========================

======= ===========================
Value   Meaning
======= ===========================
``BAS`` BASIC ROM
``I/O`` I/O registers and Color RAM
``CHR`` Character generator ROM
``KRN`` KERNAL ROM
``RAM`` RAM
======= ===========================

``VIC0``..\ ``VIC3`` show the selected VIC bank controlled through CIA 2 port A at ``$DD00``, with base address ``$0000``, ``$4000``, ``$8000``, or ``$C000``.

Cartridges can further affect the CPU-visible memory map through the expansion-port ``GAME`` and ``EXROM`` lines.

The monitor tracks two CPU banks: the one the running 6510 executes from, taken from ``$0001``, and the one selected
with ``O`` for the view. While they match, the footer shows a single ``CPUx``. While they differ it shows both, as
``CxOy``, where ``Cx`` is the executing bank and ``Oy`` is the view bank::

   CPU7 $A:BAS $D:I/O $E:KRN VIC0 $0000
   C7O5 $A:RAM $D:I/O $E:RAM VIC0 $0000

The two differ where the monitor does not own the machine, so the running program keeps its own banking while ``O``
moves the view. In UI Freeze mode the machine is stopped and the two stay in step.

After ``Reset C64`` from the task menu, the file browser or the REST API, the next monitor open syncs its view bank to
the executing bank. ``C=+R`` inside the monitor, like closing and reopening, keeps a view bank chosen with ``O``.

An Ultimate-II+ has no monitor-selectable CPU bank. It reports the executing bank instead, in the same fields, as
soon as it has read the 6510's port. Until then its footer carries the VIC bank alone::

   CPU VIEW  VIC0 $0000

Editing
-------

All views support editing:

-  ``E``: enter edit mode.
-  ``C=+E`` or ``RUN/STOP``: leave edit mode.

Edit behavior is view-specific:

+----------+----------------------------------------------------------------------------------+
| View     | Edit behavior                                                                    |
+==========+==================================================================================+
| Memory   | Type two hex nibbles to write one byte                                           |
+----------+----------------------------------------------------------------------------------+
| ASCII    | Type printable ASCII characters directly                                         |
+----------+----------------------------------------------------------------------------------+
| Screen   | Type screen characters using the active Screen charset mode                      |
+----------+----------------------------------------------------------------------------------+
| Binary   | Type ``0`` or ``Space`` to clear the selected bit; type ``1`` or ``*`` to set it |
+----------+----------------------------------------------------------------------------------+
| Assembly | Edit instructions inline with mnemonic completion and direct operand typing      |
+----------+----------------------------------------------------------------------------------+

In edit mode, ``Space`` remains view-specific data entry and does not page.

``DEL`` is logical delete, not raw backspace:

============ =====================================================================================
View         ``DEL`` behavior
============ =====================================================================================
Memory       Writes ``$00`` and advances
ASCII/Screen Writes a space
Binary       Clears the selected bit
Assembly     Replaces the current instruction with ``NOP`` bytes; clears a ``DATA`` row to ``$00``
============ =====================================================================================

In Memory view, ``DEL`` first rolls back a half-typed nibble. In Assembly view, ``DEL`` first undoes what you have
typed on the current instruction. Moving to another address discards a half-typed digit; in Assembly view, a digit
that is already written stays in memory.

.. _machine-monitor-inline-assembler:

Inline Assembler
~~~~~~~~~~~~~~~~~

Assembly view is a full inline assembler, not just a disassembler. In edit mode, typing the first letter of a mnemonic opens an opcode completion drop-down beside the current instruction. The drop-down lists every matching opcode together with its addressing mode, and narrows as you type:

.. image:: ../media/monitor/asm_opcode_completion.png
   :alt: Opcode completion drop-down in the inline assembler

-  Each further mnemonic letter narrows the list. The drop-down header shows the typed prefix and the number of remaining matches.
-  ``Up`` and ``Down`` move through the candidates.
-  Once the three-letter mnemonic is complete, type the operand directly, for example ``#$00`` or ``$D020``.
-  ``Return`` on a list entry writes its opcode byte; the operand keeps the old bytes until you type over them. If you
   typed an operand, ``Return`` assembles the whole instruction.
-  ``RUN/STOP`` closes the drop-down and leaves the instruction unchanged.

Undocumented opcodes appear in the drop-down only when they are enabled with ``U``; see :ref:`machine-monitor-view-modifiers`.

Selection and Clipboard
-----------------------

-  Copy the current byte with ``C=+C``.
-  Paste the clipboard at the cursor with ``C=+V``.
-  Toggle range mode with ``R``.

Range mode anchors the current address. The selected span runs from the anchor address to the current cursor address, inclusive.

While range mode is active:

-  ``C=+C`` copies the selected span and exits range mode.
-  Pressing ``R`` again also copies the selected span and exits range mode.

Number Tool
-----------

-  Open the number tool with ``N``.

The number tool is a compact base-conversion and overwrite popup for the current target. It shows the same value in these forms:

-  Hex
-  Decimal
-  Binary
-  ASCII
-  Screen code

.. image:: ../media/monitor/number_tool.png
   :alt: Monitor Number tool showing one byte in five forms

In Assembly view, the number tool targets the operand of the current instruction; for an instruction without an operand it targets the byte after the instruction. On a ``DATA`` row it targets the byte under the cursor.

The ASCII and Screen rows in the number tool use the same mappings as the ASCII and Screen views.

``Up`` and ``Down`` select a row, and typing builds a new value in that row's notation. ``DEL`` removes the last typed
character; with none left, the popup previews the target.

Calculator
~~~~~~~~~~

In the Number popup, press ``+``, ``-``, ``*``, or ``/`` to open the calculator. The expression is initialized with the current value and the selected operator.

.. image:: ../media/monitor/calculator.png
   :alt: Monitor Number tool calculator evaluating an expression

Press ``Return`` or ``=`` to evaluate the expression. Press ``RUN/STOP`` to cancel. On success, the popup returns to the compact conversion layout and refreshes all rows with the result.

Expressions may contain one or more values separated by ``+``, ``-``, ``*``, or ``/``. \* and / are evaluated before + and -. Division is unsigned integer division and truncates toward zero.

Examples:

.. code:: text

   42
   $1000+4
   $2000/16
   %1010*3
   1+2/3
   2+3*4

Formal EBNF grammar:

.. code:: ebnf

   expr     = term, { ("+" | "-"), term } ;
   term     = value, { ("*" | "/"), value } ;
   value    = hex | decimal | binary ;

   hex      = "$", hex_digits ;
   decimal  = decimal_digits ;
   binary   = "%", binary_digits ;

Memory Operations
-----------------

The monitor includes direct bulk memory commands:

+-------+----------+---------------------------------------------+-----------------------------------------------------------------------+
| Key   | Command  | Syntax                                      | Result                                                                |
+=======+==========+=============================================+=======================================================================+
| ``F`` | Fill     | ``start-end,value``                         | Fill an inclusive range with one byte                                 |
+-------+----------+---------------------------------------------+-----------------------------------------------------------------------+
| ``T`` | Transfer | ``start-end,dest[,code-start-code-end]``    | Copy a range to a destination, optionally relocating operands         |
+-------+----------+---------------------------------------------+-----------------------------------------------------------------------+
| ``C`` | Compare  | ``start-end,dest``                          | Compare a range against another location and list differing addresses |
+-------+----------+---------------------------------------------+-----------------------------------------------------------------------+
| ``H`` | Hunt     | ``start-end,bytes`` or ``start-end,"text"`` | Search for a byte sequence or quoted ASCII string                     |
+-------+----------+---------------------------------------------+-----------------------------------------------------------------------+

``Fill``, ``Transfer``, ``Compare``, ``Hunt`` and ``Save`` all treat ``start-end`` as inclusive of both ends,
including the full ``0000-FFFF`` range.

``Transfer`` takes an optional fourth field naming the range to scan for pointers into the block being copied::

   T C000-C0FF,C100,C000-C07F

Absolute, absolute-indexed and indirect operands pointing inside the copied source range are then adjusted to the
corresponding destination address. Relative branches, zero-page operands and references outside the copied range are
left unchanged. Without the fourth field, ``Transfer`` copies the bytes and changes
nothing.

The scan range is independent of the range being copied. It may be shorter than the copy, longer than it, or
somewhere else entirely, which is what lets a pointer that is not itself moving be brought with the block::

   T C000-C005,C010,C000-C008

Here the first two instructions are copied to ``$C010`` while the scan covers a third instruction that stays where it
is. An instruction wholly inside the copy is rewritten in the copy, because that is the version being relocated. An
instruction wholly outside it is rewritten where it stands. An instruction whose three bytes straddle the end of the
copy is left alone, since writing its operand would put one byte in the copy and the other in the original.

``Hunt`` prompts for a range followed by a byte sequence or quoted text:

.. image:: ../media/monitor/hunt_search.png
   :alt: Monitor Hunt search prompt

``Hunt`` and ``Compare`` list their results in a picker. Its header shows the selected match and the number of
matches, for example ``Hunt results  1/20``:

.. image:: ../media/monitor/hunt_results.png
   :alt: Monitor Hunt result picker

-  ``Return``: jump to the selected match.
-  ``RUN/STOP``: close the picker.

A command prompt accepts only characters that can occur in the command being entered; other keys are ignored. Parsing
and validation still happen on ``Return``. On Fill and Transfer, ``Return`` on the untouched placeholder
closes the prompt without running the command.

Debugger
--------

Debug mode runs your program on the C64's own 6510 under your control. You can execute it one instruction at a time, stop it at breakpoints, and see the CPU registers after every stop. Debug works in the Assembly view, and the other monitor commands stay available between stops.

To stop a program, the debugger writes a temporary ``BRK`` where execution should stop, and puts the original byte back at the stop. A breakpoint therefore needs memory the debugger can write to: RAM, and on the Ultimate 64 also BASIC and KERNAL ROM (see `Hardware Support`_).

Quick Start
~~~~~~~~~~~

This example uses a short program at ``$C000``:

.. code:: text

   C000  LDA #$2A
   C002  LDX #$05
   C004  LDY #$03
   C006  JSR $C020
   C009  NOP
   C00A  JMP $C000
   ...
   C020  INX
   C021  RTS


#. Open the monitor and press ``D``. The header shows ``Dbg``.
#. Press ``J``, type ``C000`` and press ``RETURN``.
#. Press ``T``. ``LDA #$2A`` runs. The two rows above the footer show the CPU registers, and the next instruction is marked ``>LDX #$05<``.
#. Press ``T`` twice. The program stops on the ``JSR``.
#. Press ``D`` to run the subroutine and stop at ``$C009``. To go through it instead, press ``T`` to enter it and ``U`` to return.
#. Move the cursor to ``$C00A`` and press ``P`` to set a breakpoint. Move the cursor back to the marked instruction and press ``G``.
#. Press ``RUN/STOP`` to leave Debug.

Starting and Leaving Debug
~~~~~~~~~~~~~~~~~~~~~~~~~~

``D`` starts Debug in the Assembly view. It turns Poll off, because ``P`` sets breakpoints. Starting Debug runs nothing.

Until the first stop the CPU registers are unknown and shown blank. ``T``, ``D`` and ``G`` start at the cursor address. ``K`` starts where Debug started and runs to the cursor. Moving the view with the cursor keys, ``J``, a bookmark or a follow does not change where execution starts. After a stop, ``T``, ``D``, ``U``, ``G`` and ``K`` continue from the stop.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Key
     - Effect
   * - ``C=+D``
     - Leave Debug.
   * - ``←``, ``RUN/STOP``, ``ESC``
     - Leave Debug. In Edit mode, the first press leaves Edit.
   * - ``C=+O``
     - Leave Debug and close the monitor.
   * - ``C=+R``
     - Reset the C64. Debug stays on, with blank registers.


The menu button, and disconnecting the Telnet client, close the monitor and leave Debug.

Only one session can debug at a time. Another session gets ``DEBUG IN USE`` until the owner leaves Debug or closes its monitor.

Debug Keys
~~~~~~~~~~

.. list-table::
   :header-rows: 1
   :widths: 14 22 64

   * - Key
     - Command
     - What it does
   * - ``T``
     - Step Into
     - Execute one instruction. On a ``JSR``, stop at the first instruction of the subroutine.
   * - ``D``
     - Step Over
     - Execute one instruction. On a ``JSR``, run the subroutine and stop at the instruction after the ``JSR``.
   * - ``U``
     - Step Out
     - Run until the current subroutine returns.
   * - ``G``
     - Continue
     - Run until an enabled breakpoint.
   * - ``K``
     - Continue To Cursor
     - Run until the Assembly cursor address.
   * - ``P``
     - Breakpoint
     - Set or clear a breakpoint at the cursor address.
   * - ``C=+P``
     - Breakpoint list
     - Open the list of all breakpoints.
   * - ``RETURN``
     - Follow / Return
     - Show the target of a ``JSR``, ``JMP`` or branch, or go back. Nothing is executed.
   * - ``F3`` / ``?``
     - Help
     - Show the Debug help screen.


Outside Debug, ``T``, ``U``, ``G`` and ``P`` are Transfer, the undocumented-opcode toggle, Go and Poll. All other keys keep their normal meaning. In Edit mode, keys are data or ordinary monitor commands, not Debug keys.

Reading the Screen
~~~~~~~~~~~~~~~~~~

.. image:: ../media/monitor/debug_paused.png
   :alt: Assembly view in Debug mode, stopped on a JSR, with the CPU registers above the footer

While the program is stopped, the next instruction is marked with brackets, for example ``>LDA $07<``. The marker stays on that instruction while you scroll.

-  On a marked ``JSR``, absolute ``JMP`` or taken branch, the target address is shown in the accent color.
-  A marked ``RTS`` shows its return address, for example ``RTS $E5D2``, or ``RTS $????`` with an empty stack.
-  The ``[BRKn]`` marker of an enabled breakpoint is shown in the accent color.

After each step the view follows the program counter. After a jump, the new instruction is shown three rows from the top.

The two rows above the footer show the CPU state:

.. code:: text

   PC   AC XR YR SP NV-BDIZC IRQ  NMI
   C006 2A 05 03 F3 00110100 EA31 FE47


.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Field
     - Meaning
   * - ``PC``
     - Program counter: the address of the next instruction
   * - ``AC`` / ``XR`` / ``YR``
     - Accumulator, X register and Y register
   * - ``SP``
     - Stack pointer. The stack is at ``$0100`` + ``SP``
   * - ``NV-BDIZC``
     - Status register, one digit per flag from bit 7 to bit 0. Set flags are highlighted in the label row.
   * - ``IRQ``
     - IRQ vector at ``$0314/$0315``
   * - ``NMI``
     - NMI vector at ``$0318/$0319``


In the example, ``-`` and ``B`` are 1 because the program is stopped by a ``BRK``, and ``I`` is 1 because interrupts are disabled.

Stepping and Running
~~~~~~~~~~~~~~~~~~~~

The CPU executes from the memory banked in through ``$01``, not from the bank selected with ``O``. After each stop on an Ultimate 64, the view switches to the bank the CPU is using.

-  ``T`` executes one instruction. An ``RTS`` goes to the address on the stack. Outside a subroutine entered with
   ``T``, it is refused when that address does not follow a ``JSR``.
-  ``D`` runs a ``JSR`` as one step, including calls into KERNAL or BASIC. For any other instruction it does the same as ``T``.
-  ``U`` needs a stop first. After ``T`` into subroutines it works at any depth. After a breakpoint or ``K`` inside a subroutine it works while the return address is on top of the stack. Otherwise it shows ``NOT IN SUBROUTINE``.
-  ``G`` runs until an enabled breakpoint. With no enabled breakpoint, the program runs freely and Debug ends; on the C64 or HDMI screen the monitor also closes.
-  ``K`` runs until the cursor address, or an earlier enabled breakpoint.
-  ``U``, ``G`` and ``K`` step past a breakpoint the program is stopped on. It stays set, and stops the program the next time it gets there. If it is on a ``BRK`` or an undocumented opcode, it stays unarmed for that whole run, and ``G`` is refused when no other breakpoint is enabled.

On the Ultimate 64, a ``BRK`` in the program also stops ``G`` and ``K``.

If no breakpoint is reached within a few seconds, the debugger shows ``DEBUG TIMEOUT``.

While the debugger waits, ``RUN/STOP``, ``ESC``, ``C=+D`` or ``C=+O`` shows ``DEBUG CANCELLED`` and Debug stays on. ``C=+R`` resets the C64. After a timeout or cancel the program runs on; while the menu on the C64 screen holds the machine frozen, it runs once the menu closes.

Where You Can Step
~~~~~~~~~~~~~~~~~~

Code in ROM, and in RAM under ROM, is limited until the program has stopped once:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Program counter is in
     - Available before the first stop
   * - RAM or I/O space
     - All but ``U``, and ``T`` / ``D`` on ``RTS`` or ``RTI``
   * - RAM under BASIC, KERNAL or I/O
     - All but ``T`` and ``U``, and ``D`` on ``RTS`` or ``RTI``
   * - BASIC or KERNAL ROM
     - ``G``, ``K``, and ``D`` on a ``JSR``


``T``, ``D``, ``U`` and ``K`` write their own ``BRK`` into I/O space. Cartridge RAM at ``$DE00-$DFFF`` can execute it. A register changes instead, and the debugger shows ``PATCH FAILED`` if it does not read back ``$00``.

To get the first stop, set a breakpoint, move the cursor to where execution should start and press ``G``, or use ``D`` on a ``JSR``.

In ROM and in RAM under ROM, the debugger carries out simple instructions itself while the CPU waits. No interrupt is taken during such a step. An I/O access happens once, so ``INC $D019`` writes the register once instead of twice, and an indexed read that crosses a page makes no extra dummy read. An instruction that writes ``$01`` runs on the 6510 and changes the banking.

While the menu on the HDMI or C64 screen holds the machine frozen, ``D`` on a ``JSR`` into ROM and ``U`` from ROM are completed one instruction at a time. This stops early at an enabled breakpoint, at a ``BRK`` or undocumented opcode, or after 8192 instructions. Press ``U`` to finish the subroutine, or ``G``.

On an Ultimate-II+ or II+L cartridge, the debugger can only stop and step code in RAM.

Breakpoints
~~~~~~~~~~~

.. image:: ../media/monitor/debug_breakpoint_row.png
   :alt: Assembly rows in KERNAL with one numbered and one labelled breakpoint

There are 10 breakpoints, numbered ``0`` to ``9``.

-  ``P`` sets a breakpoint at the cursor address, or clears the one that is there. If all 10 are in use, it shows ``NO FREE BRK SLOT``.
-  A row with a breakpoint shows ``[BRKn]``, or the breakpoint's label, before its memory tag, for example ``[BRK0][BAS]`` or ``[LOOP][BAS]``.
-  Only enabled breakpoints stop the program.
-  Breakpoints stay set through a reset, leaving Debug and closing the monitor. They are cleared when the device is switched off.

Breakpoints Under ROM and I/O
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

At ``$A000-$BFFF``, ``$D000-$DFFF`` and ``$E000-$FFFF``, a breakpoint belongs to the memory selected with ``O`` when you set it, as shown by the memory tag. ``$E000`` in KERNAL and ``$E000`` in RAM are separate breakpoints. A breakpoint stops the program only while the program has that memory banked in. A breakpoint in I/O is refused with ``PATCH FAILED`` when the program is run.

An Ultimate-II+ or II+L cartridge has no ``O`` selection: at ``$A000-$BFFF`` and ``$E000-$FFFF``, a breakpoint belongs to the memory the CPU has banked in when you set it. A breakpoint in RAM there is also refused with ``PATCH FAILED`` if the program is run while ROM is banked in. RAM under I/O cannot have a breakpoint on a cartridge.

If it is not banked in when you set the breakpoint, the monitor shows ``BRK <memory>, CPU <memory>; not mapped now``: the memory of the breakpoint, then the memory the CPU has at that address.

Breakpoints in ROM
^^^^^^^^^^^^^^^^^^

On the Ultimate 64 the debugger patches the ROM copy in the device's memory, never the flash, while the program runs, and restores the bytes at each stop.

An Ultimate-II+ or II+L cartridge cannot change the C64's ROM. While a breakpoint in ROM is enabled, ``D``, ``U``, ``G`` and ``K`` show ``BRK $xxxx IN ROM BLOCKS DEBUG``. Clear or disable it.

Breakpoint List
^^^^^^^^^^^^^^^

.. image:: ../media/monitor/debug_breakpoints.png
   :alt: Breakpoint list with two breakpoints set

``C=+P`` opens the list, in Debug and, once a breakpoint is set, outside it. Each slot shows ``SET``, ``OFF`` or ``EMPTY``. The help row uses the short names shown in brackets.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Key
     - Action
   * - ``Up`` / ``Down``
     - Select a slot
   * - ``RETURN``, ``0``-``9``
     - Show the breakpoint's address (``Jmp``)
   * - ``S``
     - Set the slot to the cursor address and enable it (``Set``)
   * - ``L``
     - Give the breakpoint a label of up to 4 characters (``Lbl``)
   * - ``E``
     - Enable or disable the breakpoint (``Enbl``)
   * - ``DEL``
     - Clear the breakpoint (``Res``)
   * - ``←``, ``RUN/STOP``, ``ESC``, ``C=+P``
     - Close the list
   * - ``C=+O``
     - Close the monitor


Showing a breakpoint moves the view and selects its memory bank. The program stays stopped where it was.

Memory the Debugger Uses
~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Range
     - Used for
   * - ``$0314-$0319``
     - Interrupt vectors. The debugger redirects BRK and NMI while it needs them.
   * - ``$0340-$035C``
     - Work area for executing single instructions.
   * - ``$035D-$03FB``
     - The debugger's own code and the saved CPU registers.


The debugger also changes the vectors at ``$FFFA`` and ``$FFFE`` temporarily and uses a few stack bytes below ``SP``. Keep no data in ``$0340-$03FB``. Leaving Debug while the program is stopped puts back what the debugger wrote there, except ``$035D-$0377`` and ``$0387-$0389``, which the CPU runs to return to the program. A breakpoint in ``$0314-$0319`` or ``$0340-$03FB`` is refused with ``PATCH FAILED`` when the program is run.

Debug Messages
~~~~~~~~~~~~~~

The two messages that start with ``Step`` appear on the bottom row. All others appear in a popup.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Message
     - Meaning
   * - ``Step Into: run to a breakpoint 1st``
     - ``T`` in ROM or RAM under ROM before the first stop. Set a breakpoint and press ``G``.
   * - ``Step Over: run to a breakpoint 1st``
     - ``D`` on an instruction in ROM, other than a ``JSR``, before the first stop.
   * - ``UNSUPPORTED OPCODE``
     - ``T`` or ``D`` met an undocumented opcode. The program stays stopped.
   * - ``UNSAFE TARGET``
     - The next instruction is a ``BRK``, or an ``RTS`` / ``RTI`` before the first stop.
   * - ``NOT IN SUBROUTINE``
     - ``U`` found no caller, or ``T`` / ``D`` met an ``RTS`` with no matching ``JSR`` outside a subroutine entered with ``T``. Set a breakpoint at the return address and press ``G``.
   * - ``RETURN NOT REACHED``
     - ``U`` did not stop at the caller.
   * - ``PATCH FAILED``
     - A breakpoint is in I/O, the address is in a reserved range or is RAM under a banked-in ROM on a cartridge, or memory did not accept the ``BRK``.
   * - ``NO FREE BRK SLOT``
     - All 10 breakpoints are in use.
   * - ``BRK <memory>, CPU <memory>; not mapped now``
     - The breakpoint is set in memory the CPU does not have banked in.
   * - ``DEBUG TIMEOUT``
     - No breakpoint was reached in time.
   * - ``DEBUG CANCELLED``
     - You stopped waiting with a key.
   * - ``DEBUG NOT SUPPORTED``
     - This device cannot do it, for example stepping ROM code on a cartridge.
   * - ``BRK $xxxx IN ROM BLOCKS DEBUG``
     - A cartridge has an enabled breakpoint in ROM. Clear or disable it.
   * - ``DEBUG IN USE``
     - Another session has the debugger.


Leaving Debug
~~~~~~~~~~~~~

When you leave Debug, the program continues from where it stopped. The debugger removes every ``BRK`` it wrote and restores the vectors and ``$00`` / ``$01``.

-  With KERNAL and I/O banked in, interrupts are enabled, so the cursor, keyboard and jiffy clock keep working.
-  With KERNAL banked out (bit 1 of ``$01`` clear) or the character ROM banked in (bit 2 clear), the interrupt flag
   stays as the program had it.

To keep interrupts disabled in a program with KERNAL and I/O banked in, for example between ``SEI`` and ``CLI`` in a raster routine, do not leave Debug there. Set a breakpoint after the ``CLI`` and press ``G``.

Debug Help
~~~~~~~~~~

.. image:: ../media/monitor/debug_help.png
   :alt: Debug mode help screen

``F3`` or ``?`` shows the Debug help screen while Debug is active.


Hardware Support
~~~~~~~~~~~~~~~~

The monitor is built into the Ultimate-II+, the Ultimate-II+L, the Ultimate 64 and the Ultimate 64 II. The original Ultimate II does not have it.

.. list-table::
   :header-rows: 1
   :widths: 40 25 35

   * - Capability
     - Ultimate 64 / 64 II
     - U2+ / U2+L cartridge
   * - Memory view, edit, fill, compare
     - Yes
     - Yes
   * - ``G`` jump to address
     - Yes
     - Yes
   * - Stepping and breakpoints in C64 RAM
     - Yes
     - Yes
   * - Stepping and breakpoints in BASIC / KERNAL ROM
     - Yes
     - No, the cartridge cannot change the C64's ROM
   * - Memory tag per row (``[KRN]``, ``[RAM]``, ...)
     - Yes
     - Yes, once the monitor has read ``$01``; ``[CPU]`` until then
   * - CPU bank selection with ``O``
     - Yes
     - No; the footer shows the CPU's banking instead
   * - VIC bank selection with ``SH+O``
     - Yes
     - Yes
   * - Freeze toggle (``Z``)
     - Yes
     - No
   * - REST ``/v1/machine`` memory API
     - Yes
     - Yes


The debugger cannot stop on a condition, watch a memory address for changes, or record the instructions it ran.

On a cartridge, the debugger starts a program that is not stopped through the cartridge's NMI line. In a C64 Ultimate, set ``C64 and Cartridge Settings`` > ``Cartridge Preference`` to ``External`` and restart the C64 Ultimate; otherwise it does not pass the cartridge's NMI to the 6510, and steps do not start.

File I/O
--------

-  ``L``: load a file into memory.
-  ``S``: save memory to a file.

Files may exist directly in the Ultimate filesystem or inside a disk image such as ``.D64``.

The Load and Save file picker ignores ``C=+O``, ``C=+R`` and ``C=+I``. Load and Save use the whole file name, up to 127
characters.

Load
~~~~

Load is a two-step flow:

1. Pick a file.
2. Enter load parameters.

In the file picker, select an existing file by pressing ``ENTER`` on it, then choosing ``Select`` from the context-sensitive menu.

.. image:: ../media/monitor/load_picker.png
   :alt: Monitor Load file picker

.. image:: ../media/monitor/load_select.png
   :alt: Choosing Select from the Load context menu

Load syntax:

.. code:: text

   [PRG|AAAA],[Offset],[Len|AUTO]

Default:

.. code:: text

   PRG,0000,AUTO

This loads the whole file to the start address stored in its first two bytes.

.. image:: ../media/monitor/load_params.png
   :alt: Monitor Load parameters prompt

Fields:

+---------------------+---------------------------------------------------------------------------------+
| Field               | Meaning                                                                         |
+=====================+=================================================================================+
| ``PRG`` or ``AAAA`` | Use the two-byte load address from the PRG file, or load to an explicit address |
+---------------------+---------------------------------------------------------------------------------+
| ``Offset``          | Bytes to skip: after the PRG header with ``PRG``, else from the file start      |
+---------------------+---------------------------------------------------------------------------------+
| ``Len`` or ``AUTO`` | Load the automatically determined length, or load an explicit byte count        |
+---------------------+---------------------------------------------------------------------------------+

Examples:

+--------------------+---------------------------------------------------------+
| Input              | Meaning                                                 |
+====================+=========================================================+
| ``PRG``            | Load a PRG to its embedded load address                 |
+--------------------+---------------------------------------------------------+
| ``0801``           | Load the whole file, header included, to ``$0801``      |
+--------------------+---------------------------------------------------------+
| ``PRG,1000``       | Skip ``$1000`` bytes after the PRG header               |
+--------------------+---------------------------------------------------------+
| ``0801,0002,0010`` | Load ``$0010`` bytes from offset ``$0002`` to ``$0801`` |
+--------------------+---------------------------------------------------------+

Save
~~~~

Save is a two-step flow:

1. Enter the byte range to save.
2. Pick or create the destination file.

Save syntax:

.. code:: text

   0800-9FFF

The range is inclusive. Save writes a normal PRG file with a two-byte load address header.

.. image:: ../media/monitor/save_range.png
   :alt: Monitor Save range prompt

In the file picker, pick an existing file, or choose ``<< Create New File >>`` to write a new file. The monitor asks
before it overwrites a file; answering ``No`` leaves the file unchanged and returns to the monitor.

.. image:: ../media/monitor/save_picker.png
   :alt: Monitor Save destination picker

Selecting ``<< Create New File >>`` prompts for the new file name:

.. image:: ../media/monitor/save_filename.png
   :alt: Monitor Save new file name prompt

Bookmarks
---------

The monitor has 10 persistent bookmark slots.

-  List bookmarks with ``C=+B``.
-  Jump directly to a slot with ``C=+0`` .. ``C=+9``.

Each bookmark stores:

-  Label
-  Address
-  View ID
-  View width or width mode where applicable
-  CPU bank
-  VIC bank

Bookmark popup controls:

=============== =================================================
Key             Action
=============== =================================================
``Up``/``Down`` Select a slot
``Return``      Restore the selected slot
``S``           Store the current location into the selected slot
``L``           Edit the label
``DEL``         Reset the slot to its default
``0``..\ ``9``  Jump directly to that slot
=============== =================================================

Default slots are aimed at common C64 locations:

.. image:: ../media/monitor/bookmarks.png
   :alt: Monitor bookmarks popup with default slots

Additional Notes
----------------

Use **UI Freeze** mode when the monitor output must be captured in the video stream.

Use **UI Overlay on HDMI** mode when polling is needed to observe live changes. It exists on the Ultimate 64 and needs
a connected HDMI display; without one the menu opens in UI Freeze mode.

While the machine is frozen, the firmware's own menu is using screen RAM, the 2 KB above it, and color RAM for its
display. The monitor reads and writes those three ranges, ``$0400``-``$07FF``, ``$0800``-``$0FFF`` and
``$D800``-``$DBFF``, in the copy taken at freeze time, which is put back when the machine unfreezes. What you see and
edit there is the frozen program's memory rather than the menu on the screen in front of you, and an edit lands in
the program when it resumes.

To switch between UI Freeze and UI Overlay modes:

1. Exit the monitor.
2. Press ``C=+I``.
3. Reopen the monitor.
