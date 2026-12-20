# WinBolo replay format

A WinBolo replay (`.wbv`) is a zip archive, written by the server with
minizip, whose archive comment is `WinBolo Log File`. It holds:

| member            | what                                                     |
|-------------------|----------------------------------------------------------|
| `log.dat`         | the game log: header, state snapshots and a tick stream  |
| `attribution.trk` | newer servers only; a record of who did what, where      |
| `scripts.json`    | WinBolo 2.1, a round that ran scenario scripts only: what they were |
| `heights.dat`     | WinBolo 2.3 builds with ground heights enabled, on maps with relief only |

The optional `heights.dat` holds 65,536 bytes. Byte `x * 256 + y` is the
height of that square in eighths of a wall. The viewer plays the map
flat and exports it flat. Heights leave `log.dat` unchanged.

The layout of `log.dat` is that of `log.c` in the WinBolo source (John
Morrison, 1998-2008, GPL v2, e.g. the [milki/winbolo](https://github.com/milki/winbolo)
mirror). The changes of **log version 2** were first worked out by
inspection of replays written by WinBolo 2.0.3, whose source is not
public, and then checked against John Morrison's own specification of the
2.03 format, which named the new events and the attribution track's
records; this document follows his names. Where it says "public source"
it means the last GPL release, which writes log version 0. **WinBolo 2.1**
is open source again (GPL v3), and its additions below are from its
`log.c` and `docs/replay-format.md`, checked against replays recorded with
its dedicated server.

All multi-byte integers are big-endian unless stated. Strings are Pascal
strings: a length byte, then that many bytes. WinBolo 2 writes names and
chat in UTF-8; the classic program wrote the Windows code page, near
enough always cp1252, and the parser reads anything that is not valid
UTF-8 as that.

## Header

```
"WBOLOMOV"           8 bytes, no terminator
version              1 byte; 2, or 3 from WinBolo 2.1 (the public source writes 0)
map name             Pascal string; the map loaded when the log began
game type            1 byte: 1 open, 2 tournament, 3 strict, 4 scripted (2.1)
hidden mines         1 byte, boolean
AI                   1 byte (allow computer tanks: 0 no, 1 yes, 2 yes with advantage, 3 full)
password             1 byte, boolean
max players          1 byte
WinBolo version      3 bytes, major.minor.revision
server address       4 bytes IPv4, then 2 bytes port (2.03 writes zeros)
game creation time   4 bytes, unix seconds by the server's clock; when the server
                     started, not this game: it survives a return to the lobby
WinBolo.net key      32 bytes: the game's WinBolo.net server key
```

The first snapshot follows immediately.

## The tick stream

One log tick is one server tick of 20 ms (`SERVER_TICK_LENGTH` in the
public source), so 50 ticks make a second. Measured: two chat messages
typed a stopwatch minute apart sit 2973 ticks apart in the log. The stream is a sequence of
records, each starting with a type byte:

| type | record                | payload                                              |
|------|-----------------------|------------------------------------------------------|
| 0    | quit                  | one more byte, also 0; the log ends here             |
| 1    | no events             | 1 byte: that many ticks passed with nothing to log   |
| 2    | no events, long       | 2 bytes, **little-endian**: as above, 256 or more ticks |
| 3    | events                | 1 byte: the number of events in this tick, then them |
| 4    | events, long          | 2 bytes, **little-endian**: as above, 256 or more events |
| 5    | snapshot              | the full game state, below; takes no tick            |

An events record is one tick. A no-events record is that many ticks. A
snapshot takes no tick and describes the state after the events before
it. The server writes a snapshot at the start and then every 125 ticks
(2.5 s; 600 in the public source), skipping the write when nothing has
happened since the last one.

The two long counts are little-endian, unlike every other number in the
stream. The 2.03 specification and WinBolo 2.1's own replay-format.md say
big-endian, but `log.c` takes the bytes of `htons(count)` by shifting,
which undoes the `htons` on the little-endian hosts every server runs on
(WinBolo's viewer reads them back with the mirror-image mistake, so it
agrees). The bytes confirm it for the no-events count: read
little-endian, every such count in three logs is 256 or more, as a
writer that uses the short record up to 255 produces, and read
big-endian they are noise. Reading it big-endian turns a five-second
wait into minutes. No replay seen has a long events record (the most
events in one tick is 76), so the events count rests on the source.

**A snapshot splits the tick it is written in.** The server writes the
periodic snapshot partway through a tick, after that tick's positions and
shells are queued: it flushes them as an events record of their own,
writes the snapshot, and the tick's own record follows it. So nearly
every snapshot in play sits between an events record and a no-events
record of 1 (from 2.1, an events record holding the ServerTick), and the
two halves are one tick: a shell in flight across the snapshot moves one
step, not two. The parser counts the first record after a snapshot that
an events record precedes as continuing that record's tick: a no-events
count loses one, so a bare 1 takes no tick, and an events record shares
the flushed record's tick. A snapshot that a no-events record precedes
was written in a tick with nothing queued, and the records after it count
in full. The one case this gets wrong is an events record before the
snapshot that was the previous tick's own, written when the snapshot's
tick had queued nothing; the two are written alike. From 2.1 the
ServerTick after the snapshot settles it (below); before 2.1 it costs a
tick, now and then. Read this way, 2.1's own clock agrees with the count
exactly, and so, as near as it can be matched, does the attribution
track's in older logs. A reader that counts every record runs 0.8 %
fast, six seconds over a thirteen-minute round; the official viewer
does, and also counts the snapshot record itself and every no-events
record as a tick more, so its clock runs 2 to 3 % ahead of the game's.

### Version 2 changes to the stream

- **No obfuscation.** The public source XORs every byte of the stream with
  a rolling key (the previous event's type number, seeded from the
  creation time). Version 2 writes plain bytes.
- **Events are length-prefixed.** Each event is a type byte, a 2-byte
  payload length, then the payload. The public source had no length, so
  a reader had to know every type's size; now unknown types can be
  skipped, and the parser does so, keeping their payload raw.
- **New event types** appear, for the lobby, votes and spectators. See
  below. A reader should skip any type it does not know by its length:
  2.1 adds types 53 to 69, later servers 70 to 77, and more may follow.

### Version 3 and WinBolo 2.1

Version 3 changes one event's shape: PillSetHealth carries the pillbox and
its armour in a byte each, armour having outgrown a nibble. Nothing else
in the framing changed. WinBolo 2.1 writes version 3 and adds, without a
version change of their own:

- **Event types 53 to 69** (below): the lobby's settings, smart pings,
  tank stocks and modifiers, and what a scenario script does to the world
  and shows the players.
- **Pillboxes, bases and starts come and go.** A scenario can add and
  remove them mid-round (EntityChange). A removal leaves a tombstone: the
  item keeps its number and its record, and the list's count stays, so the
  snapshot still lists it. Which items are on the map is said by an
  **EntityMasks record after every snapshot**, written as an events record
  holding that one event; it is written straight after the snapshot and
  takes no tick. It is left out when everything is on the map, so a
  reader starts each snapshot with every item on the map and applies the
  masks when they come.
- **ServerTick**, the server's own tick (100 a second, two to one of the
  log's), in the record after every snapshot and every 250 server ticks.
  It names the tick the record after a snapshot is, settling the one case
  the snapshot rule above cannot.
- **Sound events** are written, for gunfire, farming, building, mines
  laid and going off, explosions and builders dying. No earlier server
  wrote any.
- **Snapshots** add each tank's stocks to its player record, and a seat
  can be held before its tank is built (below).

## Events

Type numbers are the public `logitem` enum's. Payload fields are the
arguments `logAddEvent` was given, in order; "nibble(a, b)" is one byte
with a in the high nibble and b in the low.

| type | name              | payload                                                       |
|------|-------------------|---------------------------------------------------------------|
| 1    | PlayerJoined      | slot, 4 bytes, name. In version 0 the 4 bytes were the player's IPv4 address; from version 1 they are a two-letter country code, an account flags byte (bit 0 a WinBolo.net account, bit 1 a Steam account, bit 5 a bot) and a reserved zero |
| 2    | PlayerQuit        | slot                                                          |
| 3    | PlayerLocation    | slot, mx, my, nibble(px, py), nibble(direction 0-15, on boat). mx = my = 0 is a tank not in the world (dead, or in the lobby). Only logged when something changed |
| 4    | LgmLocation       | nibble(slot, frame), mx, my, nibble(px, py). Logged every tick the man is out of the tank; frames 0-2 walk, 3 is the parachute, whose position is its tile's corner (below) |
| 5    | MapChange         | x, y, terrain (file terrain codes, below)                     |
| 6    | Shell             | mx, my, nibble(px, py), frame. Logged every tick for every shell and explosion: frame 9-24 is a shell flying in direction frame - 9; frame 8 down to 1 is an explosion animating; the stages step down every third tick on a clock shared by all explosions, so the first stage a burst is logged at may be 8 or 7. The client draws stage s with its EXPLOSION(9 - s) tile: stage 8 is a tiny spark, the fireball is largest at stage 5, and stages 4 to 1 are a thinning scatter of sparks. Tank-hit debris and landing tank wreckage are logged at stage 8 every tick as they fly, so they appear as moving sparks |
| 7-17 | Sound*            | x, y of the sound: build, farm, shoot, hit tank, hit tree, hit wall, mine lay, mine explode, explosion, big explosion, man die. None occur in the sample; WinBolo 2.1 writes them |
| 18   | MessageServer     | text                                                          |
| 19   | MessageAll        | slot, text                                                    |
| 20   | MessagePlayers    | slot, recipient, text. Logged once per recipient, the sender included, a few ticks apart |
| 21   | ChangeName        | slot, name                                                    |
| 22   | AllyRequest       | slot, other slot                                              |
| 23   | AllyAccept        | slot, other slot                                              |
| 24   | AllyLeave         | slot                                                          |
| 25   | BaseSetOwner      | base, owner (0xff neutral), migrate flag                      |
| 26   | BaseSetStock      | base, shells, mines, armour                                   |
| 27   | PillSetOwner      | pill, owner (0xff neutral), migrate flag                      |
| 28   | PillSetHealth     | nibble(pill, armour); in version 3, pill, armour              |
| 29   | PillSetPlace      | pill, x, y                                                    |
| 30   | PillSetInTank     | nibble(pill, in tank)                                         |
| 31   | SaveMap           | slot (never written by the public source)                     |
| 32   | LostMan           | slot                                                          |
| 33   | KillPlayer        | killed slot, killer slot                                      |
| 34   | PlayerRejoin      | slot                                                          |
| 35   | PlayerLeaving     | slot                                                          |
| 36   | PlayerDied        | slot                                                          |

Shells carry no identity: the server writes its whole list of shells and
explosions every tick, in list order. They can still be followed, because
the server's view is exact and restated every tick: a shell moves 32
world units (an eighth of a tile) along its heading per tick; its first
logged position is most of a tile out from the centre of the tank or
pillbox that fired it, along its heading; and when it dies its flight
positions stop and a fresh burst (stage 8 or 7, the stages then stepping
down every third tick) appears. Where the burst
appears says what happened, because `shellsCalcCollision` snaps a hit on
a square's contents (a pillbox, alive or dead; a building or tree; the
shore, for a shell fired from a boat) to that square's centre: such a
burst's corner pixel is the square's origin, and the square's pillbox, if
it has one, is what was hit. A burst anywhere else is at the shell's own
position: a tank hit if a tank (other than the shooter's) is within a
tile, else the shell falling at the end of its range, which bursts on
its last logged position one tick later. The viewer's engine links these
into tracks, giving each shell an owner and each burst a cause. Bursts
with no track leading in are mine explosions and landing tank wreckage,
which use the same frames. Both explosion sites in `shells.c` write the
same frames, so nothing in the burst itself says.

A tank hit need not burst on the tank. The 2.0.3 and 2.1 servers
compensate for lag: they test a player's shell against the tanks as the
shooter's screen showed them, up to 14 ticks before, so the shell can
burst where its victim was rather than where the log has it, most often
a tile or so behind it. Measured against the attribution tracks of 26
replays from 2.1, 8 % of all shell hits on tanks burst out of the
victim's reach. The victim then shows only in its stocks: 2.1 writes a
TankSetStock with the armour lowered in the burst's tick, for all but 3 of
10,787 hits, and the engine takes a tank within 2 tiles that lost armour
or died in that tick as the one hit. Logs before 2.1 have no stocks, and
there such a hit still reads as a fall unless it killed. WinBolo's source
since late October 2026 moves the burst onto the tank where it is now,
so the release after 2.1 will log it there.

WinBolo 2.1 makes the speed and the start a scenario's to change: the
`shell_speed` rule (32 world units a tick, classically) and
`shell_start_add` (the steps a shell is moved on before it is first
logged, classically 5). A shell keeps the speed it was fired at. The
engine starts from the rules `scripts.json` says the round opened with
and follows RuleSet events, predicting each track at its own speed and
looking for a new shell's muzzle that many steps behind it; under the
classic rules it matches exactly as before.

A shell's life is fixed when it is fired, and shows in its age at a fall:
a tank shell lives 4 × gunsight − 5 logged ticks, the gunsight being 2 to
14 half-tiles (so 3 ticks at the shortest setting, 51 at the longest, in
steps of 4, landing half a tile further each notch), and a pillbox shell
63 (8.5 tiles at an eighth of a tile per tick, less the same 5). The 5
are the ticks between firing and the first logged position, during which
the shell already travels most of a tile. Measured from a replay of
fourteen shots stepping through every setting.

A death by a shell is logged as KillPlayer (killed, killer) together
with PlayerDied, the killer being NEUTRAL (255) for a pillbox, and the
dead tank's position is logged as 0,0 at the end of that tick. A tank
in deep water is logged as killed by itself (killer equal to killed),
again with PlayerDied, whether it drove in or its boat was shot from
under it; in the latter case the shell's burst on the tank and the
tank's on-boat flag dropping come a tick or two before. A tank killed
by its own mine is logged the same way, killed by itself; the mine's
change to a crater is logged earlier in the same tick. A boat left at the shore is a terrain
change from river to boat, and back to river when a tank takes it. A death
by a mine logs no event at all: the tank's position simply goes to 0,0
(the wreckage bursts and the crater they leave are logged, and the tank
respawns a few seconds later). Mines are logged as terrain changes to
the mined codes whether or not the game hides them, so a replay shows
every mine. An
alliance accepted by a member of an existing group joins the newcomer to
the whole group: every member's ally list then names all the others.

Pill and base numbers are 0-based. Positions are the object's centre:
square mx plus px sixteenths, so a tank parked on a square's middle has
px = py = 8. The exception is an explosion frame of a Shell event, whose
position is the top-left corner of the 16-pixel explosion tile: a shell's
burst is logged at the shell's position less half a tile (`TANK_SUBTRACT`
in `shells.c`), and the client draws every explosion frame with its corner
at the logged point, so the visible centre is half a tile down and right
of it. The parachute frame of an LgmLocation is the same: `lgmGetMX` and
its siblings take half a square off the man's place on that frame, so the
log holds the corner of the parachute's tile and the man is half a tile
down and right of it. Directions are 16-way, 0 north, clockwise. The public source
writes KillPlayer or PlayerDied for a death; version 2 writes both in the
same tick.

A builder killed out of his tank is logged as LostMan, early in the
tick, before its positions: where he died is his LgmLocation of the tick
before. A builder killed in the tick he steps out has none, having never
been out at the end of a tick, and died at his tank, where he sets out
from (2.1's SoundManDie, where there is one, names the tank's square).
His replacement parachutes in: from that tick the man's frame is 3, his
position jumps to the middle of a start square chosen at random, and he
flies to where his tank was when he died (`lgmKill`), not to where it has
gone since. He lands once he is within `lgm_arrive_tolerance` (16 world
units) of that place on both axes, and walks the rest. Each log tick he
covers `lgm_helicopter_speed` world units, 3 classically, which is a
square in 85 ticks; the Mac Bolo Rules mod sets 2. Until WinBolo 2.2.2 the
server re-aimed him every tick and rounded the step to whole units on each
axis, which left him a handful of headings to fly on and a speed that
depended on which he had: in the sample (2.0.3), 20 flights run from 2.84
to 3.59 units a tick and bow up to 1.8 squares off the straight line.
From 2.2.2 the server keeps the fraction of a unit, the rule may be any
number from 0.01 to 255, and a step that would pass the landing place
stops on it. Measured in two replays from 2.2.2, five flights under the
classic rule fit 2.9998 to 3.0000 units a tick and four under the mod's
2.0000 to 2.0001, on headings all round the compass, and no logged point
is further off the straight line than the log's own 16-unit pixel allows.

### Version 2 events

The lobby, votes and spectators. A replay opens in the lobby: every
snapshot there is an empty map with no slots in use, and only roster,
chat and vote events are written. LobbyExit marks the game starting; the
next snapshot, a tick later, is the first with the real map and players,
and the first tank position follows a tick after that.

| type | name            | payload                    | what                                          |
|------|-----------------|----------------------------|-----------------------------------------------|
| 37   | LobbyEnter      | none                       | the lobby opens; tick 0 of every log, and again after a vote returns to it |
| 38   | LobbyExit       | none                       | the game begins                               |
| 39   | PlayerReady     | slot                       | a player toggles ready in the lobby           |
| 40   | PlayerUnready   | slot                       | and back                                      |
| 41   | TeamSet         | slot, team                 | a player's lobby team                         |
| 42   | CountdownStart  | none                       | the countdown begins; always 250 ticks (5 s) before LobbyExit |
| 43   | CountdownCancel | none                       |                                               |
| 44   | MapSkipVote     | slot                       | a vote to skip the map                        |
| 45   | MapSkipApplied  | map name                   | the map was skipped for this one              |
| 46   | BalanceApplied  | none                       | the teams were auto-balanced                  |
| 47   | GameVoteStart   | kind, caller, team         | a vote is called; kind 1 is a return to the lobby, 2 a surrender; team 0 puts it to everyone |
| 48   | GameVoteCast    | kind, slot, vote (1 yes)   | a player votes; the caller's own vote comes with the call |
| 49   | GameVoteEnd     | kind, result (1 passed)    | the vote resolves; a passed vote returns the server to the lobby |
| 50   | SpectatorJoined | spectator, 4 bytes, name   | shaped like PlayerJoined; spectators have their own numbering |
| 51   | SpectatorLeft   | spectator, name            |                                               |
| 52   | SpectatorChat   | spectator, text            | reserved in 2.03, written for lobby chat in 2.3 |

The vote kinds are read from the replays (a game ended by a vote to
return to the lobby: 47 = 1,0,0; 48 = 1,0,1; then 48 = 1,1,1 and 49 = 1,1
when the other player voted; games ended by surrender: 47 = 2,3,1 and 48
= 2,3,1 together, 49 = 2,1 five seconds later). SaveMap (31) is never
written by 2.03 according to the specification, although the viewer
handles it if it appears.

### WinBolo 2.1 events

"Blob" is a length byte and that many binary bytes. A destination is a
team (0 everyone, else 1-15) and a player (255 everyone); the viewer, as
an observer, treats every line as public. Server ticks are 100 a second.

| type | name             | payload                                    | what |
|------|------------------|--------------------------------------------|------|
| 53   | GameSettings     | blob                                       | every lobby setting, when the lobby opens, the round starts and a setting changes: view policies, decays, game type, AI, flags, time limit, lobby locks, smart pings, positional sound. The blob grows at its end: a byte past a shorter one reads as 0 |
| 54   | Ping             | player, kind, x, y (2 bytes each)          | a smart ping; kind 0 standard, 1 caution, 2 assist me, 3 attack, 4 on my way, 5 bot command; x, y in world units, 256 to the square |
| 55   | TankSetStock     | player, shells, mines, armour, trees       | a tank's stocks, when any changes |
| 56   | TankSetModifiers | player, blob                               | a scenario's speed, acceleration, turn, reload, damage dealt and taken, each a percentage (0 the classic tank); a blob of 8 carries a speed past 255 as 2 more bytes |
| 57   | EntityChange     | kind, index, on map, blob                  | kind 0 a pillbox (x, y, owner, armour, speed, in tank), 1 a base (x, y, owner, armour, shells, mines), 2 a start (x, y, direction) joins or leaves the map. An add past the end leaves the numbers it skips off the map |
| 58   | EntityMasks      | pills, bases, starts (2 bytes each)        | after a snapshot: bit i set, item i is on the map |
| 59   | ServerText       | team, player, text                         | a line a scenario sent; the server's own lines are still MessageServer |
| 60   | GameTimeSet      | time (4 bytes, signed)                     | a scenario set the round's time left, in server ticks |
| 61   | RuleSet          | rule (2 bytes), blob                       | a scenario changed rule `rule` of the server's rules table; the blob is the new value as an 8-byte big-endian double |
| 62   | ScnPanel         | panel and script, team, player, list length (2 bytes), list | a scenario's panel: low nibble the panel (always 0), high nibble which script drew it; the list is drawing primitives, empty to clear |
| 63   | ScnScore         | kind, target, score (4 bytes, signed), label | a scenario's score for a player (kind 0) or a team (1) |
| 64   | ScnAnnounce      | team, player, time (2 bytes), text, then x, y if placed | a big line across the view for that many server ticks; empty text is the clear. x, y are 0-254 across and down the view |
| 65   | ScnMarker        | id, kind, team, player, blob of x, y, player, colour | a map marker on a square (kind 0) or following a tank (1), or the clear (2) |
| 66   | ScnHint          | player, verb                               | an order a scenario gave a bot; only its verb is recorded |
| 67   | ServerTick       | tick (4 bytes)                             | the server's tick at this record; see the tick stream |
| 68   | ScnStatus        | team, player, countdown end (4 bytes), text | a scenario's status line, with a countdown to a server tick (0xffffffff none); empty text is the clear |
| 69   | VoiceEveryone    | on                                         | voice chat goes to every player rather than to allies alone |

The viewer applies 57 and 58, puts 59 on the message wire with the
server's other lines, follows the shell rules of 61 (above), and draws
nothing else of these: pings, scores, panels, announcements and markers
are what a scenario shows its players, not the world.

WinBolo's own viewer ignores a record outside the server's limits, and
the parser keeps such a record's bytes as `raw`, with a warning, rather
than decode part of it: a destination's team past 15 or player past 15
(other than 255); a ping, stocks, modifiers or hint for no slot; a
modifiers blob other than 6 or 8 bytes; an EntityChange of a kind past 2,
an index past 15 or a record too short for its kind; a RuleSet value not
8 bytes or not finite; a panel other than 0, or a list past 1017 bytes or
one that does not parse (below); a score for team 0 or past 15, or a label
past 15 bytes; an announcement or status line past 128 bytes; a marker id
or colour past 15, a kind past 2, a placement not 4 bytes, or a follow
marker on no slot; a hint verb past 63 bytes; a VoiceEveryone past 1; a
GameSettings blob longer than its event; and, from the servers after 2.1,
lag for no slot or an OverrunStats of version 0 or with an invalid bot slot. The event's own length
still frames it, so the next event reads as ever.

A RuleSet's rule is an index into WinBolo's `SIM_RULE_LIST`
(`sim_rules_names.h`), whose order is the index and which only grows at
its end; the parser names it as `rule_name` (`shell_speed` is 63,
`shell_start_add` 64) and leaves an index it does not know unnamed.

A panel's list is the display list of WinBolo's `scenario_panel.h`,
read as its `scnPanelParse` reads it: primitives one after another, an
opcode and fixed operands each, multi-byte operands big-endian. The
parser returns them as `items`, beside the bytes as `list`:

| op | primitive | operands |
|----|-----------|----------|
| 1  | rect      | x, y, w, h, colour, fill (0 or 1) |
| 2  | line      | x0, y0, x1, y1, colour |
| 3  | text      | x, y, colour, size, align, length, then that many bytes (at most 48, none a control byte) |
| 4  | name      | x, y, colour, size, align, player slot |
| 5  | sprite    | x, y, tile |
| 6  | bar       | x, y, w, h, colour, value (2 bytes), max (2 bytes) |
| 7  | timer     | x, y, colour, size, align, mode (0 down, 1 up), server tick (4 bytes) |

Coordinates are in a square of 128 units; colours are 0-15 of the
panel's palette; size is 0 small or 1 normal and align 0 left, 1 centre
or 2 right. A text, name or timer at the large size is written at normal
size and followed by a size mark, a rect of 2, 0, 0, 0, 0, 0, which the
parser folds back in as size 2; a mark anywhere else refuses the list. A
list holds at most 128 primitives, a mark counting as one.

### Events after 2.1

These events still use log version 3. The viewer uses the timing records
in the lag summary and the pause records on the message wire.

| type | name         | payload | what |
|------|--------------|---------|------|
| 70   | MapName      | map name | the map the round is played on, when it starts. A log that opens in the lobby names the map then loaded in its header; the server's "Map changed to" lines follow every change after that, so the header and those lines already say the same |
| 71   | PlayerLag    | player, RTT (2 bytes, ms), rewind | a player's round trip to the server and the lag compensation, in log ticks, its last input was given (at most 14). Written for each player at the round's start, at every snapshot, every second, and when either moves by 20 ms or 2 ticks; bots too, at about 0. Later fields may follow the four |
| 72   | OverrunStats | 44 bytes, then 13 per bot, then hosts in v2 | the server's frame timing and its bots' think times, every 30 s and at round end (flag bit 0). The parser keeps as many bot timings as fit |
| 73   | BotHostData | version, kind, host, then fields by kind | optional bot placement measurements and decisions |
| 74   | BuilderCheck | 23 bytes | how the server tested whether a shell hit a builder |
| 75   | SlowTick | 34 bytes | one server frame that ran long or started late |
| 76   | Pause | target, who, reason | the bots or the game paused |
| 77   | Resume | target, who, reason, length (4 bytes) | the pause ended after this many milliseconds of wall time |

### WinBolo 2.3

The release adds events 73–77 and extends three existing records.
**GameSettings** (53) gains byte 17 of its blob, `pauses_per_player`
(0–3, zero when absent). **RuleSet** (61) gains index 158,
`pill_start_from_map`. Builds with ground heights enabled also have 159–161,
`height_slope_speed`, `height_step_block` and `height_sight`, in that order.

**OverrunStats** (72) version 2 appends one host byte per bot in bot
order, then a host count and that many Pascal names (up to 16 names of
31 bytes each). A bot's `host` is 0 for the server, 1 for the first entry
of `host_names`, and so on. Unknown hosts and indexes past the table read
as 255. The parser omits the host fields for version 1 or an incomplete
table. The largest complete record is 781 bytes.

**BotHostData** (73) uses the server's own host numbers, independent of
the OverrunStats table. Host 0 is the server. The first three bytes give
the version, kind and host. The remaining fields follow `bothost_record.h`.
Widths in parentheses are bytes, otherwise each number takes one byte.

| Kind | Fields |
|------|--------|
| 1 Host | player, Pascal host name |
| 2 Probe | bots, slots, limit, thinks (2), overruns (2), flags, bad probes, probes. Version 2 adds window rate (2), version 3 ceiling and starting limit |
| 3 Reading | free CPU, bot CPU, bots, flags |
| 4 Decision | decision, limits before and after, bad probes, probes, flags, predicted free CPU (signed 2), cost (2), average free CPU (2), lowest clean, highest bad, seat, destination host, Pascal reason. Version 2 adds source and destination rates (2 each), moves, rule, stay and required stay (2 each, seconds) |
| 5 CPU | displayed CPU (4), source, budget (4), bot CPU, bots, overrun rate (2), free CPU, slots |

The parser keeps byte codes (255 for no value) and seconds (65535 for
unknown). It converts the scaled percentages to percent, with `null` for
unavailable readings. Probe and decision rates are in hundredths, CPU
display and budget in thousandths, and the other scaled fields in tenths.

**BuilderCheck** (74) begins with nine bytes giving the version, builder,
shooter, pillbox, result, flags, blast shape, builder rewind and shell
rewind. A pillbox shot has shooter 255, a tank shot pillbox 255. Results
0–3 mean survived, died, death refused by the scenario, and untested.
Flag bits 0–4 give the solid-square rule, same square, rewound position,
builder in tank and hit on a map object. Seven 2-byte values follow,
all in world units (256 per square). They give the blast, tested and
present positions as x/y pairs, then the pill range.

**SlowTick** (75) starts with version and flags (bit 0 long, bit 1 late).
Four 4-byte numbers give the server tick at frame start, frame duration,
gap between starts and time from the previous frame's end. Eight 2-byte
times cover receive, lock wait, bots, simulation, scenario, recording,
send and other work. Times are tenths of a millisecond on disk. The
parser returns milliseconds. The record usually arrives one entry late,
so the viewer uses the frame's own tick and the last ServerTick (67)
to locate it, falling back to the preceding entry without a marker.

**Pause and Resume** (76–77) target either the bots (0) or the game (1).
The actor is a player slot, the console (254) or nobody (255). Reasons
1–6 mean manual, waiting for a human, player request, time limit, the
pausing player left, and single player. A game pause stops the clock,
so both records usually share a tick. Only `Resume.length_ms` says how
long it lasted. A bot pause leaves the game running.

The server drains waiting records in order after a pause, deferring
periodic snapshots while they wait. When closing the log it writes any
remaining events, including an unmatched Pause and the round-end timing,
in ordinary event blocks before the quit record.

## Snapshots

```
start delay          4 bytes, ms until the game starts
game length          4 bytes, ms; no limit is 0 by the specification, 0xffffffff in every replay seen
pills                length byte, then: count, and per pill
                       x, y, armour, owner, speed, in tank, reload, just seen, cool down
bases                length byte, then: count, and per base
                       x, y, owner, armour, shells, mines, refuel time, base time (2 bytes,
                       little-endian, like the stream's long counts), just stopped
starts               length byte, then: count, and per start x, y, direction
map                  run-length rows, as in a BMAPBOLO map file, ending with the 04 FF FF FF run
players              16 records, each a length byte then:
                       slot, in use; and when in use:
                       mx, my, nibble(px, py), frame, on boat,
                       man mx, my, nibble(px, py), frame,
                       name (Pascal), location (Pascal, free text; the country code in version 2),
                       ally count, ally slots,
                       and from WinBolo 2.1: shells, mines, armour, trees
```

The tank's frame is its direction, plus 16 when on a boat. WinBolo 2.1
can hold a seat before its tank is built (a scenario keeping seats for
its bots, say); such a record is in use with nothing after the flag. The map's
rows use the nibble run-length code of `bolo_map.c`: each run is a length
byte (the whole run's size), y, start x, end x, then nibbles, high first,
where a nibble 0-7 introduces that many plus one literal terrain nibbles
and 8-15 repeats the next nibble that many minus six times. Squares no run
covers are deep sea.

Terrain codes (map file and MapChange alike): 0 building, 1 river,
2 swamp, 3 crater, 4 road, 5 forest, 6 rubble, 7 grass, 8 shot building,
9 boat, 10-15 the mined forms of 2-7, 255 deep sea.

## scripts.json

WinBolo 2.1 adds this member when the round ran scenario scripts: JSON
naming the map, whether mods were on, the rules and regions the round
opened with, and each script with its manifest. The parser returns it as
`scripts`.

## attribution.trk

The server's own record of who did what to whom, written only by
server-side recordings, and the raw material for post-game statistics.
It is not needed to play a replay back. Its layout is from John
Morrison's specification: **everything in it is little-endian**, an image
of the server's packed structures.

```
"WBAT"               4 bytes, no terminator
version              1 byte; 2, or 3 from WinBolo 2.2.1 (adds the team record)
truncated            1 byte; 1 if the 64 MB per-round cap dropped records
slot count           2 bytes; 16
slot identities      16 × 66 bytes: bot (1 byte), team (1 byte; in version 3 the slot's last team),
                     name (64 bytes, NUL-padded)
record count         4 bytes, at offset 1064
records              type byte, 4-byte tick, then a fixed payload by type
```

Record ticks are the server's internal 10 ms steps, twice the log's rate,
counted from the start of the round, and the offset is not stored. With
each snapshot's split tick counted once (above) they match the log's ticks
exactly: from LobbyExit in 2.0.3 logs, where the lobby countdown precedes
it, and five seconds after LobbyExit in 2.0.2 logs, which write LobbyExit
as the countdown starts and hold the tanks placed but still until it
ends. Records carry no length, so a reader that meets a type it does not
know must stop.

| type | name     | payload                                                                  |
|------|----------|--------------------------------------------------------------------------|
| 1    | damage   | source (0 unknown, 1 shell, 2 mine), target (0 tank, 1 pill, 2 base), target index, attacker, amount (2 bytes), destroyed, x, y |
| 2    | kill     | killer, killed, death cause, carried pills, trees wasted, x, y            |
| 3    | capture  | target (0 pill, 1 base), target index, new owner, previous owner, class (0 was neutral, 1 from an enemy, 2 from an ally), x, y |
| 4    | lgm lost | victim, killer, x, y                                                     |
| 5    | action   | player, action (0 farm, 1 build, 2 lay mine, 3 fire), x, y               |
| 6    | pickup   | picker, pill index, x, y: a dead pillbox scooped up                      |
| 7    | team     | version 3: player, team. The player's team from this tick on: one for each player in the game at the round's start, then one at every change (an alliance made or left, a join, a script) |

A player field of 255 is no one: splash and chain damage has no attacker,
an environmental death no killer. `amount` is the armour a hit removed;
`destroyed` is set when it took a pillbox to zero. The death cause,
carried pills and trees wasted are server-internal values that appear
nowhere else. Squares are 0 when unknown.
