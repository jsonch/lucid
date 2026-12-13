# Lucid Next Language Reference

Lucid Next is a language for programming packet-processing switches. A
program parses packets into typed headers, handles events, keeps a little
persistent state, and sends packets out of ports. Everything except header
fields and packet payloads is resolved at compile time, so a program
compiles to straight-line, first-order code.

Programs use the `.lcd` extension. Commands in this reference are written
`lcd <cmd>`, short for `node lcd.js <cmd>`. Run `node lcd.js --help` for
the full list, or see About > commands in the web IDE.

Part 1 covers everything a single-switch program needs. Part 2 covers
structuring larger programs. Part 3 covers programs of several switches.
Part 4 covers externs and compiling to C and Lucid.

## Contents

- [Part 1: Writing a program](#part-1-writing-a-program)
  - [A complete program](#a-complete-program)
  - [Running programs](#running-programs)
  - [Declarations](#declarations)
  - [Types](#types)
  - [Statements and expressions](#statements-and-expressions)
  - [Ports and parsers](#ports-and-parsers)
  - [Builtins](#builtins)
  - [Memops](#memops)
  - [Global access order](#global-access-order)
  - [Tables and actions](#tables-and-actions)
  - [Event arrays](#event-arrays)
- [Part 2: Structuring programs](#part-2-structuring-programs)
  - [Stages](#stages)
  - [References](#references)
  - [Vectors and loops](#vectors-and-loops)
  - [Globals and constructors](#globals-and-constructors)
  - [Passing functions and state](#passing-functions-and-state)
  - [Libraries](#libraries)
  - [Nested events](#nested-events)
- [Part 3: Multiple switches](#part-3-multiple-switches)
  - [Nodes and wires](#nodes-and-wires)
  - [The model](#the-model)
  - [Constructs](#constructs)
  - [Ports](#ports)
  - [Receiving](#receiving)
  - [Sending](#sending)
  - [Connecting ports](#connecting-ports)
  - [Omitted types](#omitted-types)
  - [Nodes inside nodes](#nodes-inside-nodes)
  - [Scope](#scope)
  - [Events and handlers](#events-and-handlers)
  - [Comptime values with a packet](#comptime-values-with-a-packet)
  - [Compile-time checks](#compile-time-checks)
  - [Running and compiling](#running-and-compiling)
  - [Limits](#limits)
  - [Node templates](#node-templates)
  - [Locations and mobile references](#locations-and-mobile-references)
- [Part 4: Externs and compiling](#part-4-externs-and-compiling)
  - [Externs](#externs)
  - [Compiling to C](#compiling-to-c)
  - [Compiling to Lucid](#compiling-to-lucid)

# Part 1: Writing a program

## A complete program

```
include <test_byte_ports.lcd>;
include <memops.lcd>;

uint16 PING_ETY = 0x666;

type eth_t = { uint48 dmac; uint48 smac; uint16 ety; };

global IntArray.t seen = IntArray.create(16);

// A background event: carried inside a packet, tagged so it can be dispatched.
event ping(eth_t eth, uint32 n);

handle ping(eth_t eth, uint32 n) {
  IntArray.setm(seen, n, memops.incr, 1);
  match n with
    | 0 -> drop();
    | _ -> generate_port(ingress_port(), ping(eth, n - 1));
}

// Any other packet: the parser continues to this event with what it read,
// and the handler sends the packet on as a value, with no tag.
event passthrough(eth_t eth, bitstring payload);

handle passthrough(eth_t eth, bitstring payload) {
  generate_port(test_ports[0], (eth, payload));
}

parser main(bitstring pkt) {
  eth_t eth = read(pkt);
  match eth.ety with
    | PING_ETY -> continue dispatch_event(pkt);   // a tagged event follows the header
    | _ -> continue passthrough(eth, pkt);
}
```

The first line gives the program ports: eight of them, carrying bytes
(see [Ports and parsers](#ports-and-parsers)). A packet arrives on one
and goes to `main`. The parser reads headers, decides where the packet
goes, and transfers control with `continue`. Control ends in a handler,
which may update state and send packets.

## Running programs

`lcd check prog.lcd` reports a program's errors: it type checks it and
runs every stage of `lcd compile`, printing nothing but `ok`. `lcd run prog.lcd < prog.in`
compiles and interprets it, reading one JSON object per line. Lines
starting with `#` are comments, and blank lines are ignored.

```
{"port": 1, "bytes": "000000000002 000000000001 0800 ..."}   a packet arriving on port 1
{"port": 1, "event": "ping", "args": [{"dmac": 2, "smac": 1, "ety": 0}, 3]}
                                                              run an event's handler directly
{"port": "reqs", "value": {"a": 20, "b": 22}}                 a value, on a port typed with one
{"get": "seen"}                                               print a global
{"set": "seen", "index": 0, "value": 9}                       write an array cell
{"time": 7500}                                                advance the clock
{"config": {"latency_ns": 1000}}                              set the platform latency
```

A `config` line applies to the lines after it: what the lines above it
started runs to its end first.

A line is handled when it is read, and what it makes the program send
is printed before the next line is read. So another process can drive
a program through `lcd run`'s input and output, a line at a time. Any
line may carry `"id": X`, and a line may be an id alone. Once such a
line is handled, the interpreter prints `{"idle": X}` if nothing is
scheduled: everything the lines so far led to has run and is printed
above it. After a line with a time, something may be scheduled for
later; it then prints `{"waiting": X, "until": T}`, with the time of
the earliest.

A packet or an event arrives on a port of the program, named by its
number or its name (`"port": "inside"`): a line with no port, or with a
port the program does not declare, is an error. For an event line the
port is what `ingress_port()` returns in the handler. The library's test ports, 1 to 8, are there for a program
that includes them (below).

Packet bytes are hex in network order and may contain spaces. Event
arguments are given in order: a record as an object with its fields by
name, a comptime argument by name (`"args": ["seen", 3]`), and a nested
event as `{"event": "e", "args": [..]}`. A `"value"` is for a port typed
with a value and no bytes after it (`port p : req_t;`), and is written
as an output line shows one: a record as an object or as a list of its
fields in order, a tuple or a vector as a list. An integer too large for a
machine integer is written as a string (`"0xffffffffffffffff"`).

Globals are named as in the lowered program (`lcd compile` shows it): an
array inside a global record or vector is `g_a` or `rows_1`.

The output is also one JSON object per line. Each `printf` prints
`{"print": "text"}` as it runs. Each packet sent with `generate_port`
prints its port, its event name, the decoded arguments, and the bytes,
or for a sent value, `{"port": 1, "value": [...], "bytes": "..."}`; a
declared port prints by name (`"port": "out"`). A `get` prints the
global's value. `lcd run -v` traces every parser, handler, read, and
generate on stderr, and says why a packet was dropped. Without it, the
packets that did not parse at a node with no handler of `Parse.failure`
are counted, and the count is printed on stderr when the input ends.

**Time.** Every node has a clock in nanoseconds, starting at 0, and an
event is stamped when its node dequeues it. A line may carry `"time": T`,
its arrival time: the clock advances to T, running whatever was due by
then (delayed events, recirculations), and then the line's event is
handled. If T is earlier than the clock, the event is handled at the
clock's value. A line without a time arrives after everything scheduled
so far, and everything it leads to is run before the next line is read,
delayed and self-generated events too: the clock goes forward as far as
they need. So a program that never mentions time needs none. A generated event leaves after the larger of its
`Event.delay` and the platform latency (`"latency_ns"`, 600 ns by
default): a self-generated event arrives then, and an event sent over a
wire arrives `"link_ns"` (0 by default) after that.

What the interpreter runs is the lowered IR, which `lcd ir` prints: one
node at a time, first-order and typed, with constants folded and every builtin call, generate, and read explicit.

## Declarations

Declarations must appear before they are used. An event must be declared
before its handler and before any use, but the handler may come later.

| Form | Meaning |
|---|---|
| `T x = e;` | A top-level binding: a compile-time value, evaluated once when the program is checked. Usable in match patterns (a vector as a pattern, named or written out as `[a; b]`, takes any of its elements), as a vector length, and as a comptime argument. See [Stages](#stages). |
| `type t = { T f; ... };` | A record type, packed on the wire with no padding. Cannot contain bitstrings. A record containing functions, globals, or `comptime` fields is a comptime record. |
| `type t = T;` | A type alias. |
| `global T x = e;` | Persistent state. `T` must be a global type such as `IntArray.t`, or a record or vector containing one. The initializer runs once, at compile time, and may allocate. See [Globals and constructors](#globals-and-constructors). |
| `global T x@3 = e;` | A global with a fixed number, for a reference to it sent from the outside world. See [A reference's number](#a-references-number). |
| `event e(params);` | A message. On the wire: a 16-bit tag, then the parameters. |
| `event e@7(params);` | An event with a fixed tag, for interfacing with the outside world. |
| `handle e(params) { ... }` | The handler for event `e`, with the same parameters. One per event per node. The name may be qualified (`handle proto.resp`). |
| `event e(params) { ... }` | An event declaration and its handler in one. Also with `@tag`. |
| `parser p(params) { ... }` | A parser: reads packet bits and transfers control. See [Ports and parsers](#ports-and-parsers). |
| `fun T f(params) { ... }` | A function, inlined at each call. |
| `comptime fun T f(params) { ... }` | A function evaluated at compile time; every parameter and the result are comptime. |
| `memop T f(T m, U x) { ... }` | One atomic read-modify-write on an array cell. See [Memops](#memops). |
| `action R f(I x)(M y) { ... }` | A table action. See [Tables and actions](#tables-and-actions). |
| `external port p;`, `recirc port r;`, `port p;` | A port of this switch: one whose other side is the outside world, the switch itself (`generate(e)` sends there), or whatever the node around this one connects it to. `port[n] ps;` is a vector of them. See [Ports and parsers](#ports-and-parsers). |
| `inport p;`, `outport p;` | A one-way port; `port p;` is a pair of the two. See [Nodes and wires](#nodes-and-wires). |
| `port p : T;` | What the port carries: `event{a, b}`, `event`, `bitstring`, a value's type such as `uint32` or a record, or a tuple of values that may end in `bitstring`. See [Nodes and wires](#nodes-and-wires). |
| `Port.set_parser(p, f);` | Give port `p` (or every port in a vector) its own entry parser. |
| `a.p <-> b.q;`, `a.o -> b.i;` | A wire: two `port`s joined, or an `outport` to an `inport`; two vectors of one length element by element. See [Nodes and wires](#nodes-and-wires). |
| `handle m.e = m.e;` | The node's handler for `m.e` is the one module `m` declares. See [Nodes and wires](#nodes-and-wires). |
| `include <f.lcd>;` | Splice in a built-in library file (`lcd stdlib` lists them: `tofino_eth_base.lcd`, `memops.lcd`, `tables.lcd`, `test_ports.lcd`, `test_byte_ports.lcd`). A file is included once. |
| `include "f.lcd";` | Splice in your own file, searched for next to the including file and then in `-I` directories. Included once, however its path is written (`lib/a.lcd`, `x/../lib/a.lcd`); later includes of it add nothing. |
| `module m { ... }` | A namespace, whose members are referred to as `m.x`. Modules hold no state, and a module cannot refer to a global or a port of the scope around it: state reaches a module as an argument. A module is declared in one block: a second `module m` is an error, as is a second `node n`, or a node and a module of one name. |
| `parser main = p;`, `fun f = e;` | Bind a name to a function-like; sugar for `auto x = e;`. `parser main = p;` makes `p` the entry point. |
| `eventset s = {a, b};` | A named set of events, usable as a type. See [Nested events](#nested-events). |
| `event e(.., event payload);` | An event carrying another event as its last parameter. See [Nested events](#nested-events). |
| `node n { ... }` | A named switch, which may contain others. See [Nodes and wires](#nodes-and-wires). |
| `extern "f.js";`, `extern "f.c";` | A file implementing a module's externs, in JavaScript or C; a module may name both. See [Externs](#externs). |
| `extern fun T f(params);` | A function implemented in the module's extern file. |
| `extern global type t;` | An opaque global type whose values are handles owned by the extern file. |
| `extern constr t f(params);` | A constructor of an extern type, callable only in a global initializer or comptime function. |
| `extern parse T f(bitstring pkt, params);` | A custom read for parsers. |
| `Sys.inst_id X = Sys.fresh_inst_id();` | A compile-time id naming a resource shared between nodes. |

## Types

- `bool`, and unsigned integers of any width: `uint8`, `uint16`, `uint32`, `uint48`, `uint128`, and so on.
- `port`: a port of this switch. See [Ports and parsers](#ports-and-parsers).
- `bitstring`: the unread rest of a packet. Only parsers can read it.
- Tuples `(T1, T2)`, written the same way as values: `(a, b)`.
- Records, declared with `type`, built as `t { f = e; ... }`, and accessed as `x.f`.
- `T[n]`: a vector of `n` values of type `T`, where `n` is comptime. See [Vectors and loops](#vectors-and-loops).
- `IntArray.t`: a persistent array of `uint32` cells.
- `EventArray.t`: cells that each hold an event until it is released. See [Event arrays](#event-arrays).
- `ExactTable.t<<K, I, M, R>>`, `TernaryTable.t<<K, I, M, R>>`: match tables. See [Tables and actions](#tables-and-actions).
- `action<<I, M, R>>`: the type of a table action.
- `fun<<T1, T2>>`, `parser<<...>>`, `handle<<...>>`: the types of function-likes, for parameters. A fun's type ends with its result when it has one: `fun<<T1, T2 -> R>>`.
- `event{a, b}`, or a named `eventset`: an event value that is one of the listed events. Bare `event` means any event that does not itself carry a bare `event` parameter. `event{auto}`: an event set the compiler infers; on an event's parameter, one set for the whole program. See [Nested events](#nested-events).
- `auto`: let the compiler infer this type. `'h` is an inferred type that must be the same everywhere it appears in one declaration.
- `comptime T`: marks a parameter, local, record field, or function result as holding a compile-time value. This is a stage, not a type. See [Stages](#stages).

Integers are big-endian at their declared width, and arithmetic wraps at
that width. Literals may be decimal or `0x` hex of any length. A `bool`
is one bit. Tuples and records are laid out field by field with no
padding.

## Statements and expressions

```
T x = e;                          declare a local
comptime T x = e;                 declare a comptime local (substituted away)
f(args);                          call a function or builtin
continue p(args);                 transfer control (parsers only; never returns)
return e;   return;               leave a function
match e with                      branch on literals, top-level names, _, and tuples of those,
  | 0 -> stmt;                      or on an event value (see Ports and parsers)
  | (SOME_CONST, _) -> { stmts }
  | _ -> { stmts }
if (c) { stmts } else { stmts }   branch on a boolean; the else is optional
for (i < n) { stmts }             repeat for i = 0 .. n-1; n is comptime, and so is i
{ stmts }                         a block
```

Expressions have integer and boolean literals, `+ - & |`, the shifts
`<< >>`, comparisons, `&& || !`, field access, tuples, records, calls,
vector literals `[a; b; c]`, comprehensions `[e for i < n]`, indexing
`v[i]`, and the integer cast `(uintN) e`. A cast to a narrower width
keeps the low bits, and a cast to a wider one zero-extends. A literal in
a cast has the cast's width when it fits: `(uint64) 0x100000001` keeps
every bit.

A shift keeps the width of the value shifted: bits shifted out are lost,
and `>>` fills with zeros. The amount must be comptime (a literal, a
constant, or a comptime parameter or local), as on Tofino, and less than
the width. Cast first to shift into a wider integer:

```
uint32 teid = ((uint32) b0 << 24) | ((uint32) b1 << 16) | ((uint32) b2 << 8) | (uint32) b3;
```

From loosest to tightest: `||`, `&&`, comparisons, `|`, `&`, the shifts,
`+ -`, then casts and `!`. So `a & b << 2` is `a & (b << 2)` and
`a + b << 2` is `(a + b) << 2`.

## Ports and parsers

**Ports.** A port is a handle, not an integer: `+ - &` and casts on a
port are errors, and a number is not a port. A port may be held in a
local, compared (`==`, `!=`), matched against port names, printed (`%d`
gives its value), and carried in an event or a sent value. Its value
is a 16-bit number: its node's number above the port's own, which in a
program of one node is the port's number.

Every port a program receives on or sends to is one it declares. The
word in front says what is on the other side of the port:

```
external port inside;            // port 1: the outside world, a device bound when the program starts
external port[4] ifs : bitstring;   // ports 2 to 5, carrying bytes (the default is events)
recirc port r;                   // port 6: the program itself; what it sends to r comes back in on r
```

A plain `port p;` is for a node, whose other side the node around it
connects (see [Nodes and wires](#nodes-and-wires)); a program with no
nodes has no use for one.

Ports are numbered from 1, in declaration order. The number names the
port outside the program: in an input file, and where a compiled
program's ports are bound. In the program a port is named, and a number
is not a port: `generate_port(1, e)` is an error. Ports compare with
`==` and `!=` (`p != ingress_port()`), a `match` on a port takes port
names as patterns, and `printf`'s `%d` prints a port's number.
A port read from a packet or received in an event (`port p =
read(pkt);`, an event's `port` parameter) is the port with the number
read; a send to one that is none of the program's sends nothing. A vector may be built from ports already declared: `port[2]
both = [inside; r];`.

**Recirculation.** `generate(e)` sends to the program's recirc port, so
a program that generates to itself declares one (`lcd check` reports it
otherwise). A program may declare several; `generate(e)` needs exactly
one, and any of them is reached with `generate_port`. A recirc port
needs no parser: only the program's own sends reach it, so it dispatches
the events sent to it, and bytes (a `bitstring`) sent to it as an event.
To read something else there, a value behind a header of your own for
instance, give it a parser with `Port.set_parser`.

**Test ports.** Two library files declare ports for tests and small
examples. `include <test_ports.lcd>;` gives eight external ports
(`test_ports[0]` to `test_ports[7]`, numbered 1 to 8) and a recirc port
(`test_recirc`, 9); they carry events, so a program of events and
handlers needs nothing else: its inputs arrive on ports 1 to 8,
`generate_port(test_ports[1], e)` sends, `generate(e)` recirculates. `include
<test_byte_ports.lcd>;` gives the same ports carrying bytes, for a
program with a `parser main` or one that sends packets. An element of a
vector of ports prints as `"test_ports_0"` in the output; an input may
name it that way, as `"test_ports[0]"`, or by its number. A program that
includes neither and declares no ports has none: a send to a port, a
`generate(e)`, or an input line is then an error that says so.

**What a port carries, and entry parsers.** A port may say what is sent
on it: `external port p : bitstring;` (bytes), `: event{a, b}` or `:
event` (events), `: T` or `: (T1, .., Tn)` (a value, or several), `:
(T1, .., bitstring)` (values in front of bytes).
With no type written a port carries events, which go to their handlers
by tag with no parser. Any other port is read by a parser:
`Port.set_parser(p, f);` at the top level gives port `p` (or every port
in a vector) the parser `f`, whose parameters are the port's type; it
must come after both the port and the parser, and each port's parser can
be set only once. `parser main(bitstring pkt)` is the parser of every
`bitstring` port that has none of its own. A `bitstring` port with
nothing to read it is an error, and so is a `main` beside event ports
with no `bitstring` port. (A recirc port has the parser described
above.) See [Nodes and wires](#nodes-and-wires) for the full rules.

```
parser from_inside(bitstring pkt) { eth_t eth = read(pkt); continue outbound(eth, pkt); }
parser from_outside(bitstring pkt) { eth_t eth = read(pkt); continue inbound(eth, pkt); }
Port.set_parser(inside, from_inside);
Port.set_parser(outside, from_outside);
```

**What a parser may do.** A parser body is a sequence of bindings
followed by one step. A binding is either `T x = read(pkt);` or `T x =
e;`, where `e` is a variable, a field chain, a literal, or a tuple or
record of those. A step is one of:

- `continue p(args)`, to another parser or to an event, with arguments of the same forms plus the packet;
- `drop()`;
- `match e with` on such a value (or a tuple of them), whose arms are blocks of the same shape.

Parsers have no assignment, `if`, loop, `printf`, `generate`, operator,
cast, or other call, and no `read` outside a binding. Nothing may follow
the step, and every block ends in one. To skip a field, read it into a
local you never use. Functions and parsers may not call each other in a
cycle; only events can loop.

**Reading an event.** A parser may read an event, `event e = read(pkt);`
for any event or `event{a, b} e = read(pkt);` for one of a set, and must
then either match it right away, pass it straight to a continue, or
continue to it (`continue e;`). Nothing more is parsed after it. An
event pattern names the event and its fields:

```
parser main(bitstring pkt) {
  eth_t eth = read(pkt);
  event e = read(pkt);
  match e with
    | resp_wire(i, _) -> continue resp(eth.smac, i, 0);   // pass on what was read before it
    | _ -> drop();
}
```

A field pattern is a name, bound in the arm, or `_`. Each event may be
named once. Over bare `event` a `_` arm is required; over a set, every
member not named needs one. The `_` arm is for any other event of the
type read: a set's other members, or for bare `event` any other event.
It is an arm like the others. It may continue to an event with what was
read before the event (`| _ -> continue other(kind);`); the packet
stands after the tag there, the event's fields unread. It may pass the
event on, as the arm's whole body (`| _ -> continue wrapped(kind, e);`),
and the event is then read in full. An inner event is its
event's last field: name it (it cannot be `_`), then match it inside the
arm or pass it to a continue. A payload (a `bitstring` field) bound in
a pattern is the rest of the packet, and the parser may go on reading
from it: `| wrap(x, pl) -> { hdr_t h = read(pl); ... }`.

Passed straight to a continue, as in `continue recv_from(7, e);`, the
event is passed on whichever event of its type it is: any member of its
set, or for bare `event` any event.

`continue e;` goes on to the handler of the event `e` is. Over a set,
every member needs a handler in the node, or it is a compile error.
Over bare `event` the node takes the events it has handlers for, and
an event it has none for is dropped. `continue dispatch_event(pkt)` is
`event e = read(pkt); continue e;`.

**A packet that does not parse.** A packet does not parse when it is
too short for what the parser reads, when a custom read refuses it, or
when it has a tag outside a set where a set is read (at `event{a, b} e
= read(pkt);`, in an event's parameter typed with a set, and on a port
typed with a set), or a tag no event has. It runs the node's handler of the built-in event
`Parse.failure`, if the node has one:

```
handle Parse.failure() {
  printf("a packet on port %d did not parse", ingress_port());
}
```

The handler takes no arguments and has nothing of the packet; it may
count, and generate events. A node with no such handler drops the
packet and counts it. The count is printed on stderr when the program
stops, by `lcd run`, `lcd replay` and a compiled program alike, when
there were any: `dropped: 2 packets that did not parse (the program
has no handler of Parse.failure)`. `lcd run` on a multi-node program
names the node. Under the DPDK drivers it is in the count `dropped:
parse`, with the packets the parser dropped. The page shows no count.

With `--strict`, a node that takes bytes nothing has checked (on an
external port, or a port that carries bytes) and has no handler of
`Parse.failure` is a compile error.
`Parse.failure` is declared by the language, with tag 65535, in a
program that has a handler of it. It has no form in Lucid yet (see
[Compiling to Lucid](#compiling-to-lucid)).

A packet the parser drops (`drop();`) is the program's choice, and is
not a failure: that includes an event of the set read that the match
leaves to its `_` arm. Where a port carries plain `event`, or a parser
dispatches, an event the node has no handler for is dropped: the node
does not take it. A tag no event has does not parse, wherever an event
is read.

**Matching an event in a handler.** A handler or a function may match on
an event value with the same patterns, for instance to act on an event
that a lower layer passed up:

```
event recv_from(uint48 addr, event m);
handle recv_from(uint48 addr, event m) {
  match m with
    | msg(i) -> printf("msg %d from %d", i, addr);
    | _ -> generate(m);                   // anything else, passed on
}
```

The same coverage rules apply, but here `_` may do anything, using the
matched value by its name, and an inner event may be ignored with `_`.
A match on a function's `auto` parameter needs a `_` arm. An event with
an `auto` parameter (a family, see [Stages](#stages)) cannot be named in
a pattern. On an `event{auto}` parameter, a match without `_` limits the
set it infers (see [Nested events](#nested-events)).

## Builtins

| Builtin | Where | Meaning |
|---|---|---|
| `read(pkt)` | parsers | Read a value of the declared type: `eth_t eth = read(pkt);`. |
| `continue dispatch_event(pkt)` | parsers | Read an event tag and run that event's handler on the parameters that follow. |
| `continue e;` | parsers | Go on to the handler of the event read into `e`. |
| `handle Parse.failure() { .. }` | nodes | The node's handler for a packet that does not parse. |
| `generate_port(p, e)` | handlers, functions | Serialize event `e` (its tag, then its fields) and send it out of port `p`. `e` may also be a value, sent with no tag: see below. |
| `generate(e)` | handlers, functions | Serialize event `e` (or a value) and send it to this switch's recirc port (`recirc port r;`), where it arrives after the current packet. |
| `drop()` | anywhere | Stop processing this packet. |
| `ingress_port()` | anywhere | The port the current packet arrived on. |
| `Sys.time48()`, `Sys.time32()` | handlers, functions | The current event's timestamp in nanoseconds (48 bits, or the low 32). Every read during one event sees the same value. |
| `Event.delay(e, d)` | handlers, functions | Event `e`, sent `d` nanoseconds (32 bits) after the generate that sends it. Only on an event a generate sends directly, never on one nested in another. |
| `printf("fmt", args...)` | handlers, functions | Interpreter output: `%d` an integer, `%b` a boolean, `%%` a percent sign. A string literal can only be a printf argument. |
| `IntArray.create(n)` | top-level initializers | A new array of `n` zeroed cells; `n` is comptime. |
| `IntArray.get(a, i)`, `IntArray.set(a, i, v)` | handlers, functions | Read or write a cell. |
| `IntArray.length(a)` | handlers, functions | The number of cells. A constant in the compiled program, and not a use of the array. |
| `IntArray.setm(a, i, f, x)` | handlers, functions | `a[i] = f(a[i], x)`, for a memop `f`. |
| `IntArray.getm(a, i, f, x)` | handlers, functions | `f(a[i], x)`, leaving the cell unchanged. |
| `IntArray.update(a, i, fget, x, fset, y)` | handlers, functions | Returns `fget(a[i], x)` and sets `a[i] = fset(a[i], y)`, both on the old value. |
| `ExactTable.create(n, [actions], default, arg)` | top-level initializers | A table of `n` entries. Likewise `TernaryTable.create`. |
| `ExactTable.lookup(t, key, marg)` | handlers, functions | Run the first matching entry, or the default. Likewise `TernaryTable.lookup`. |
| `ExactTable.install(t, key, acn, iarg)` | handlers, functions | Append an entry, unless one is already there with the same key (and mask). `TernaryTable.install(t, key, mask, acn, iarg)` also takes a mask. |
| `ExactTable.update(t, key, acn, iarg)` | handlers, functions | Replace the entry's action and argument; nothing if there is no such entry. `TernaryTable.update(t, key, mask, acn, iarg)` also takes a mask. |
| `ExactTable.remove(t, key)` | handlers, functions | Take the entry out; nothing if there is no such entry. `TernaryTable.remove(t, key, mask)` also takes a mask. |
| `IntArray.create_shared(id, n)`, `IntArray.open_shared(id, n)` | top-level initializers | An array shared between nodes. Tables have the same pair. See [Externs](#externs). |
| `EventArray.create(n, e)` | top-level initializers | An array of `n` cells, each holding the event `e`. See [Event arrays](#event-arrays). |
| `EventArray.set(a, i, e)` | handlers, functions | Cell `i` holds the event `e`, with its payload. What it held is gone. |
| `EventArray.release(a, i)` | handlers, functions | Cell `i`'s event is generated to this switch's recirc port, and the cell holds the array's first event again. |
| `Bitstring.length(b)` | handlers, functions | The payload's length in bytes, 32 bits: what it is now, after any extern that changed it. See [Externs](#externs). |

Every builtin is also available by its module name (`Sys.generate`,
`Sys.drop`, and so on). A declaration named `generate` shadows the bare
name but never `Sys.generate`.

**Sending values.** `generate_port(p, v)` with `v` not an event sends
`v`'s bytes with no tag, as a packet looks on a wire. A tuple sends its
elements in order: `generate_port(p, (eth, ip, payload))` sends two
headers and then the payload, and `(hdr, e)` sends the header and then
event `e`'s tag and fields. A value may hold integers, booleans, records,
tuples, and vectors, and may end in an event or a `bitstring`; the rest
must total whole bytes. A port, or a reference to a global or a function, is
sent as its value, 16 bits, wherever it is in what is sent: a part of
its own, or inside a record, a tuple or a vector.
To handle such a packet, a parser reads it and continues to an ordinary
event, as `passthrough` does in [A complete program](#a-complete-program).
`generate(v)` sends a value to this switch's recirc port, which
then needs a parser of its own that reads that layout
(`Port.set_parser`).

There is no hash builtin. Key a table on a tuple of fields, or write a
hash as an extern.

## Memops

A switch touches each piece of state once per packet, in one atomic
read-modify-write. A memop is that operation, written as a function:

```
memop uint32 incr(uint32 m, uint32 x) { return m + x; }
memop uint32 max(uint32 m, uint32 x) { if (m < x) { return x; } else { return m; } }

IntArray.setm(counts, i, incr, 1);                       // counts[i] += 1
uint32 old = IntArray.update(peaks, i, get, 0, max, n);  // read the old peak, store max(old, n)
```

A memop takes the cell's current value and one argument, and returns the
cell's type. Its body is a single `return`, or an `if`/`else` whose
branches are such bodies. The expressions may not call anything and may
use each parameter at most once, so the memop compiles to one
instruction. A memop is never called directly; it is passed to `setm`,
`getm`, or `update`. Memops are comptime values, so they can sit in
records and be passed through modules.

The built-in library `memops.lcd` has the common ones: `get`, `put`,
`incr`, `decr`, `max`, and `min`.

## Global access order

A packet passes through the pipeline once, and each global lives in one
stage. So on any control path, a handler may touch each global at most
once, and in declaration order. The compiler checks this after inlining,
so the rule applies across library functions and unrolled loops: a
function that loops over a vector of arrays touches each element once,
and calling it twice in one handler is an error. Different `match` arms
may touch different globals. Arrays inside a global record, and the
elements of a global vector, count separately, ordered by field and by
index. A table lookup and a table install are each an access.

The order is that of the declarations, unless an `order` says another.
`order` comes directly after a run of `global` declarations, names each
of them once, and gives their order in the pipeline; the run keeps its
place among the node's other globals. It is for a global whose
initializer names one that it is used before: a table whose entries
refer to arrays is looked up first, and its default entry names an
array, which has to be declared before the table.

```
global IntArray.t misses = IntArray.create(1);
global IntArray.t hits = IntArray.create(1);
global ExactTable.t<<uint32, IntArray.t, uint8, IntArray.t>> which = ExactTable.create(8, [counter], counter, misses);
order which, misses, hits;

handle hit(uint32 key) {
  IntArray.t c = ExactTable.lookup(which, key, 0);   // the table first
  IntArray.setm(c, 0, memops.incr, 1);               // then the array it gives
}
```

```
handle bump(uint32 i) {
  uint32 n = IntArray.get(hits, i);
  IntArray.set(hits, i, n + 1);       // error: hits accessed twice; use setm
}
```

When a packet needs two passes over the same state, the first handler
generates an event that does the second pass. For example, a handler can
look a key up in a table and, on a miss, generate an install event (see
[Tables and actions](#tables-and-actions)).

## Tables and actions

A table is a match statement whose branches are added at run time. An
`ExactTable.t` compares the whole key, and a `TernaryTable.t` compares
under a mask stored with each entry. An entry holds a key, an action,
and the action's install-time argument. `lookup` runs the first matching
entry (in install order), or the table's default, on the stored argument
and the lookup's match-time argument, and returns the result.

An action has two parameter lists, install-time then match-time, and its
body is one `return` with no calls:

```
type res_t = { uint32 val; bool found; };
action res_t hit(uint32 x)(uint32 a) { return res_t { val = x + a; found = true; }; }
action res_t miss(uint32 unused)(uint32 a) { return res_t { val = a; found = false; }; }

global ExactTable.t<<uint32, uint32, uint32, res_t>> t = ExactTable.create(4, [hit; miss], miss, 0);
global TernaryTable.t<<(uint32, uint16), uint32, uint32, res_t>> pfx = TernaryTable.create(4, [hit; miss], miss, 0);

handle put(uint32 k, uint32 v) { ExactTable.install(t, k, hit, v); }
handle get(uint32 k, uint32 a) { res_t r = ExactTable.lookup(t, k, a); }
handle put_prefix(uint32 k, uint16 p, uint32 v) { TernaryTable.install(pfx, (k, p), (0xffffff00, 0), hit, v); }
```

An action is passed by name, never called. A table is a global like an
array: it counts as one access per packet, and `{"get": "t"}` in an
input prints its entries.

**Installing later.** To install from a handler that has already touched
the table, generate an install event from the built-in library
`tables.lcd`:

```
include <tables.lcd>;
handle tables.exact_install = tables.exact_install;       // the program's handlers: the library's
handle tables.ternary_install = tables.ternary_install;
generate(tables.exact_install(t, hit, key, iarg));
generate(tables.ternary_install(pfx, hit, key, mask, iarg));
```

The install runs when the event is handled, after the current packet.
The event carries the table and action as comptime parameters, so each
table-and-action pair gets its own handler and tag, and only the key and
data travel. Because the event recirculates, the program must declare a
recirc port. `lcd compile
--manifest` lists these events with their tags, for a control program.

Both kinds of table translate to Lucid's `Table.t`. Lucid's Tofino
compiler rejects installs in the data plane, where a control program
installs entries instead, so a program that only looks up compiles for
the Tofino. See examples/table_lib.lcd.

## Event arrays

This section covers event arrays: globals whose cells hold events
until the program releases them.

### What an event array is

An event array is a global with a fixed number of cells. A cell holds
one event: its name, its parameters and its payload. A program puts an
event in a cell, and later releases the cell. A released event is
generated to the switch itself and handled by its own handler, as an
event sent with `generate(e)` is.

A program never reads a cell. What it needs to know about the events
that are waiting, it keeps in state of its own, such as an `IntArray`.
A waiting event is seen again when it is released.

### A reorder buffer

`data(seq, p)` is sent on in the order of its sequence numbers, from 0.

```
include <memops.lcd>;

event data@1(uint32 seq, bitstring p);
event none@2();

external inport rx : event{data};
external outport tx : event{data};
recirc port r;

global IntArray.t next = IntArray.create(1);
global EventArray.t buf = EventArray.create(8, none());

// the number that is due: one more, once the event with that number has come
memop uint32 step(uint32 due, uint32 seq) { if (due == seq) { return due + 1; } else { return due; } }

handle data(uint32 seq, bitstring p) {
  uint32 due = IntArray.update(next, 0, memops.get, 0, step, seq);
  if (seq == due) {
    generate_port(tx, data(seq, p));              // due: it is sent
    EventArray.release(buf, (seq + 1) & 7);       // and the next one is let go, if it is waiting
  } else {
    if (seq > due) {
      EventArray.set(buf, seq & 7, data(seq, p)); // early: it waits in the cell of its number
    }
  }
}

handle none() { }                                 // a release found nothing waiting
```

An event that comes early waits in a cell. An event that comes when it
is due is sent, and the cell of the next number is released. What
waited there comes back as a `data` event, finds itself due, is sent,
and releases the cell after it. The run ends at a cell with nothing
waiting.

### The calls

| call | where | does |
|---|---|---|
| `EventArray.create(n, e)` | a global's initializer | Makes an array of `n` cells, each holding the event `e`. `n` is comptime. `e` is a constant event with no payload. |
| `EventArray.set(a, i, e)` | handlers, functions | Cell `i` holds the event `e`. The event the cell held is gone. |
| `EventArray.release(a, i)` | handlers, functions | The event in cell `i` is generated to the switch's recirc port. The cell holds the array's first event again. |

The event given to `create` stands for a cell with nothing waiting.
No cell is ever empty: a release always generates an event, and a
release of a cell with nothing waiting generates that first event. Its
handler runs, which is how a program learns that nothing waited.

The array's type is `EventArray.t`. A cell holds any event the switch
has a handler for, and one array may hold events of several kinds.

### What a program can count on

- **A stored event is whole.** The cell has the event's parameters and
  its payload as they were at the `set`. What the handler does to the
  payload afterwards, with an extern, does not reach the cell.
- **A `set` replaces.** An event stays in its cell until the cell is
  released or set again. An event that is replaced is not handled.
- **A release takes the event out.** A stored event is handled once
  for each time it was stored, or not at all.
- **Released events keep their order.** Events released one after
  another are handled in that order.
- **The calls take effect in the order their handlers run.** A `set`
  by one handler is there for a `release` by a handler that runs
  after it.
- **A released event arrives on the recirc port.** In its handler,
  `ingress_port()` is that port. Nothing else tells it from an event
  of the same name that just arrived: a program that must tell the
  two apart stores a different event than it receives.
- **Arrays are apart.** An event put in two cells, or two arrays, is
  two events, each released by itself.

### A release is asynchronous

A release does not run the event's handler. It sends the event, and
the handler that released it goes on and finishes. The event is
handled later, in its turn, and other events may be handled before
it, among them events that arrive from outside in the meantime.

So a program cannot count on a released event being handled before
the next arrival. The same is true of `generate(e)`. Two ways of
writing a program follow from it:

- **Decide from state, where the decision is made.** The reorder
  buffer's handler reads and advances the number that is due in one
  step, when an event comes. It does not wait for a released event to
  do it.
- **Give a waiting event a cell that no arrival will take first.**
  The reorder buffer keys the cell by the sequence number. Two events
  that share a cell, the second stored before the first is released,
  leave only the second.

A handler's own outputs leave before what it releases: `generate_port(tx,
..)` then `release(..)` sends the generated event first, and the
released one after it has come back and been handled.

### Checks on an event array

| | |
|---|---|
| a recirc port | The switch declares one (`recirc port r;`). |
| an event that is stored, or given to `create` | The switch has a handler for it. It is not a delayed event (`Event.delay`). |
| uses in a handler | One for each array on a control path, and arrays in the order they are declared, as for any global. A handler sets a cell of an array or releases one, not both. |
| an index | 32 bits. Past the array's end, it is a run-time error in the interpreter; a compiled program drops the `set` or the `release` and counts it. |

A program keeps the index in range itself, as the example does with
`& 7`.

### In the interpreter

A line `{"get": "buf"}` prints the events in an array's cells.

### In a compiled program

- **A cell holds the event's packet buffer**, with the event written
  in it as it would be sent.
- **A `set` is an output, as a generate is.** Under the DPDK drivers a
  handler's first output takes the buffer its event arrived in, and
  nothing is copied; a later output of the same handler gets a fresh
  buffer with the payload copied into it. So a handler that only
  stores its event copies nothing. The raw-socket and pcap drivers
  copy the payload for every output, a `set` included.
- **A `release` moves the buffer** to the queue of events the switch
  has sent itself. The payload is not copied. A release of a cell
  with nothing waiting writes the array's first event into a fresh
  buffer.
- **Memory.** The program's pool of packet buffers is larger by one
  buffer for each cell.
- **What is dropped**, and counted: a released event, when the queue
  of events the switch has sent itself is full, as any such event is;
  an output that needs a fresh buffer when none is free.
- A program that replaced events in their cells says how many when it
  stops: `event arrays: N events overwritten in their cells`.

### Limits of event arrays

- No call reads a cell, or tells whether an event is waiting in it.
- An array belongs to one switch. Two nodes do not share one.
- A switch has at most 32 event arrays, each of at most 16,777,215
  cells.
- A program with an event array does not compile to Lucid (the
  Tofino). The interpreter and the C backend have them.

# Part 2: Structuring programs

## Stages

A program runs in two stages. This section covers what is evaluated
when the program is compiled, how `comptime` marks it, and what the
compiler specializes.

### Two stages

*Comptime* is when the program is compiled. *Runtime* is when packets
arrive. Every binder (a parameter, a local, a record field, a function
result) belongs to one stage: runtime unless marked `comptime`.

```
uint32 K = 3;                                              // a top-level binding: comptime
fun void f(comptime uint32 n, uint32 x) { .. }             // n is comptime, x runtime
comptime uint32 mask = n - 1;                              // a comptime local
type cfg_t = { comptime uint32 slot; fun<<uint32>> out; }; // a comptime field
fun comptime IntArray.t pick(comptime bool b) { .. }       // a comptime result
```

Comptime without the mark: a top-level binding, a `global`, and the
locals of a `comptime fun`.

A comptime binder is given a *comptime expression*:

- a literal;
- the name of a port, a global, a function, or a top-level binding;
- a comptime parameter or local;
- arithmetic on those; a tuple, record or vector built from them; a
  field of a comptime record; an element of a comptime vector;
- a call of a function whose result is comptime, with comptime
  arguments where its parameters are.

A comptime local is never assigned. A record with a comptime field is a
comptime record: a binder of its type is comptime, and marked so.

A comptime value has no bits at run time and is never on a wire.

### What must be comptime

- The length of a vector, the bound of a loop, a vector index, and a
  shift amount.
- A pattern of a `match`.
- The list of actions a table is made with.
- The ports of a wire and of `Port.set_parser`.
- A binder of a handler's type (`handle<<..>>`). An event is the
  handler chosen at run time.

A parameter whose type is a type variable (`'c x`, `auto x`) is runtime
unless marked.

### Specialization

The compiler makes a copy of a function, a parser, or a handler for
each combination of comptime arguments it is used with, with the
arguments written in. Functions and parsers are then inlined where they
are called, so no call remains.

```
uint32 K = 3;
comptime fun uint32 plus(uint32 x, uint32 y) { return x + y; }
uint32 SIZE = plus(K, 5);                                  // 8

global IntArray.t[K] rows = [IntArray.create(SIZE) for i < K];

fun void add(comptime uint32 k, comptime IntArray.t[k] rs, uint32 key) {
  comptime uint32 mask = SIZE - 1;
  for (i < k) { IntArray.setm(rs[i], key & mask, memops.incr, 1); }
}

handle go(uint32 x) { add(K, rows, x); }
```

`lcd compile` shows the result, with nothing comptime left: the loop is
unrolled, and each `rs[i]` is the array it names.

```
handle go(uint32 x) {
  uint32 key__1 = x;
  IntArray.setm(rows_0, key__1 & 7, memops.incr, 1);
  IntArray.setm(rows_1, key__1 & 7, memops.incr, 1);
  IntArray.setm(rows_2, key__1 & 7, memops.incr, 1);
}
```

`for (i < n)` runs its body once for each `i` from 0 to `n - 1`, with
`i` a comptime local.

### Events with comptime parameters

A handler runs later than the code that sends its event, so it cannot
be inlined. An event with a comptime parameter becomes one event for
each argument it is used with, each with its own number and its own
copy of the handler. The comptime argument is not carried.

```
event count(comptime IntArray.t a, uint32 i);
handle count(comptime IntArray.t a, uint32 i) { IntArray.setm(a, i, memops.incr, 1); }

handle go(uint32 x) {
  generate(count(evens, 0));
  generate(count(odds, 1));
}
```

```
event count__1@1(uint32 i);
event count__2@2(uint32 i);
handle count__1(uint32 i) { IntArray.setm(evens, i, memops.incr, 1); }
handle count__2(uint32 i) { IntArray.setm(odds, i, memops.incr, 1); }
```

The copies are numbered in the order they are made. Such an event
cannot be given a fixed number (`event e@5(..)`). `lcd compile
--manifest` lists each copy with its number and its comptime arguments.
An input to `lcd run` names a copy by the event and its comptime
arguments (`"event": "count", "args": ["evens", 3]`), or by the copy's
own name (`"event": "count__1"`).
An event with an `auto` parameter is copied in the same way, for each
type it is used with.

### Comptime or runtime, for a reference

A binder of a reference type (a port, a global, a function) can be
either, and the two compile differently:

| | `comptime IntArray.t a` | `IntArray.t a` |
|---|---|---|
| the argument | a comptime expression: a name | any expression |
| the code | a copy for each argument | one copy |
| a use of `a` | of the array named | a `match` over the arrays it can be |
| in an event | an event for each argument; nothing carried | one event; a 16-bit number carried |
| an event from outside | arrives as one of the copies, by its event number | carries a number, which the handler matches by name |

```
event bump(IntArray.t a, uint32 i);                  // one event, the array chosen at run time
handle bump(IntArray.t a, uint32 i) {
  match a with
    | [evens; odds] -> IntArray.setm(a, i, memops.incr, 1);
    | _ -> { }
}
```

### Comptime functions

`comptime fun` marks every parameter and the result comptime. The
compiler evaluates a call of one while it checks the program, so the
result can be used in a type: a vector's length, a loop's bound. A
top-level initializer calls only such functions, and the builtins that
make globals.

`fun comptime T f(..)` marks only the result. A call of it is a
comptime expression when its comptime arguments are, and is replaced by
its value when it is inlined; the result can be used as a value, not in
a type. Such a function returns on comptime control flow only.

```
fun comptime IntArray.t pick(comptime bool second) { if (second) { return b; } else { return a; } }
IntArray.t arr = pick(false);                        // arr is the global a
```

## References

Some values are references: a value that stands for a declared port,
global or function. This section covers which types are reference
types, what a program can do with a reference, and how a use of one is
compiled.

### Value types and reference types

A value of a value type is its bits: `uint32`, `bool`, a record, tuple
or vector of those, an event.

A value of a reference type refers to something the program declares:

| type | refers to |
|---|---|
| `port` | a declared port |
| `IntArray.t`, `ExactTable.t<<..>>`, `TernaryTable.t<<..>>`, an extern global type | a `global` of that type |
| `fun<<T1, T2 -> R>>` | a function with those parameters and that result (`fun<<T1, T2>>` for none) |
| `parser<<T1, T2>>` | a parser |
| `memop<<T1, T2>>` | a memop |
| `action<<I, M, R>>` | an action |

The name of a port, global or function is an expression of its
reference type. There is no syntax to make a reference or to follow
one: a reference is used by passing it to a builtin, or by calling it.

### What a reference can do

A reference can be:

- held in a local, a record field, a tuple or a vector;
- assigned, and passed to and returned from a function;
- compared with `==` and `!=`;
- matched against names;
- printed with `%d`, as a number;
- stored in a table's entry (an `IntArray` holds integers only);
- carried in an event, or in a value sent, at any depth.

```
global IntArray.t evens = IntArray.create(4);
global IntArray.t odds = IntArray.create(4);

handle count(uint32 x) {
  IntArray.t a = evens;                         // a reference to evens
  if ((x & 1) == 1) { a = odds; }               // or to odds
  IntArray.setm(a, x & 3, memops.incr, 1);      // on whichever it is
}
```

### Using a reference

| reference | use |
|---|---|
| a port | `generate_port(p, e)` |
| a global | a builtin of its type, or an extern function of its module: `IntArray.setm(a, ..)`, `ExactTable.lookup(t, ..)` |
| a fun | a call: `f(x)` |
| a parser | `continue p(..)`, in a parser |
| a memop, an action | passing it to a builtin: `IntArray.setm(a, i, m, x)`, `ExactTable.install(t, k, act, v)` |

The compiler defunctionalizes references. A reference is represented by
a number, 16 bits, and a use of one becomes a `match` on the number
with one arm for each thing the reference can be, the use of that thing
in the arm. `lcd compile` shows it; for `count` above:

```
handle count(uint32 x) {
  uint16 a = (uint16) 1;
  if (x & 1 == 1) { a = (uint16) 2; }
  match a with
    | 1 -> { IntArray.setm(evens, x & 3, memops.incr, 1); }
    | 2 -> { IntArray.setm(odds, x & 3, memops.incr, 1); }
}
```

What a reference can be is found by the compiler, from what the program
assigns, passes and sends to it. A record has this for each of its
fields. When a reference can be one thing, the use is of that thing and
there is no `match`.

### An array's length

`IntArray.length(a)` is the number of cells of the array `a`, named or
held in a reference. It is not a use of the array: a handler may ask
for it any number of times, before or after the array's one use.

```
handle read(IntArray.t a, uint32 i) {
  match a with
    | [evens; odds] -> reply(IntArray.get(a, i & (IntArray.length(a) - 1)));
    | _ -> reply(0);
}
```

In the compiled program it is a constant. Inside a use of the same
reference, as above, it is the length of the array in each arm of the
use's `match`; on its own it is a `match` that gives a constant for
each array the reference can be.

### Matching on a reference

A `match` on a reference tests which thing it is. A pattern is a name,
or a vector of names for any of them, named or written out. In an arm
the reference is known to be what the pattern names; in a later arm it
is known not to be.

```
IntArray.t[2] counters = [evens; odds];

handle bump(IntArray.t a, uint32 i) {
  match a with
    | counters -> IntArray.setm(a, i, memops.incr, 1);    // evens or odds
    | _ -> printf("reference %d is not a counter", a);
}
```

The scrutinee can be a local, a field of a local's record
(`match job.into with ..`), or `ingress_port()`.

### Rules

- **A global is used once.** A handler uses each global at most once on
  a path, and in order. A use of a reference counts as a use of each
  global it can be, so one reference is used once: read and write
  through it with a single call (`IntArray.update`), not two.
- **A reference from outside may refer to nothing.** An event that
  arrives on an external port carries whatever number was written. A
  port that is no port of the program is one on which nothing is sent.
  A global or a function is used only in the arm of a `match` that
  names it, as in `bump` above.
- **A function that is a value is a module's.** A fun, parser, memop or
  action that is held, stored or sent is declared in a module, and has
  no `comptime` parameter or result. One declared outside a module is
  passed as a `comptime` argument.
- **No recursion.** A function cannot come to call itself, by name or
  through a reference.
- **A table's actions are named.** The list of actions given to
  `ExactTable.create` is written out; which of them an entry has is
  chosen when it is installed.

### In events and tables

An event's parameter of a reference type carries the reference's
number. The event is one event whatever is passed.

A table's entry holds a reference when its action's install-time
parameter or its result has a reference type. What a lookup returns can
be anything an install put in the table, or its default entry.

A record of a function and the state it works on is a continuation:

```
module ops {
  fun uint32 twice(uint32 x) { return x + x; }
  fun uint32 next(uint32 x) { return x + 1; }
}
global IntArray.t total = IntArray.create(1);
global IntArray.t last = IntArray.create(1);

type job_t = { fun<<uint32 -> uint32>> work; IntArray.t into; };

event finish(job_t job, uint32 x);

handle start(uint32 x) {
  job_t job = job_t { work = ops.twice; into = total; };
  if (x > 9) { job = job_t { work = ops.next; into = last; }; }
  generate(finish(job, x));
}

handle finish(job_t job, uint32 x) {
  match job.into with
    | [total; last] -> {
      match job.work with
        | [ops.twice; ops.next] -> IntArray.set(job.into, 0, job.work(x));
        | _ -> printf("no such function");
    }
    | _ -> printf("no such array");
}
```

The two matches are there because `finish` can also arrive from
outside.

## Vectors and loops

A vector `T[n]` holds `n` values of one type, and `n` is comptime: a
literal, a top-level binding, or a comptime parameter or local. Vectors
are built as literals `[1; 5; 6]` or comprehensions `[e for i < n]`, and
read as `v[i]`. They are immutable, and a vector of globals is itself a
global.

```
uint32 K = 3;

global IntArray.t[K] rows = [IntArray.create(8) for i < K];
uint32[K] masks = [7; 3; 1];

fun void add(comptime uint32 k, IntArray.t[k] rows, uint32[k] masks, uint32 key) {
  for (i < k) {
    uint32 idx = (key + i) & masks[i];
    IntArray.setm(rows[i], idx, memops.incr, 1);
  }
}

handle process(eth_t eth) { add(K, rows, masks, eth.key); }
```

`for (i < n)` runs its body for `i` from 0 to `n - 1`, with `i` a
comptime local usable as an ordinary integer. A vector index must be
comptime: a literal, a loop variable, or an expression of comptime
values such as `m[at + 1]`. It is never out of range: a loop variable
bounded by the vector's length always fits, and any other index is
checked against the length, once both are known (for a comptime
parameter, in each copy made for a call). An index in a
branch that a comptime `if` or `match` does not take is not checked: the
branch is dropped, so one function can pick between two vectors by a
comptime offset. A length may name a
comptime parameter, as `k` does above, so one function works for any row
count; the checker matches `IntArray.t[k]` only with a vector of exactly
that length. Inlining unrolls every loop and comprehension, so the
lowered program has only literal lengths and indices.

## Globals and constructors

An array is a *handle*: `IntArray.create(n)` runs at comptime and returns
the name of a piece of runtime state. A top-level binding whose type
holds such state (an `IntArray.t`, or a record or vector containing one)
must be declared `global`, and only a global's initializer may allocate.
Each array it allocates becomes a separate piece of state, named after
the global plus the field path when the global is a record or vector.

This is how a module defines its own kind of state: a record type that
holds arrays and comptime parameters, and a constructor, a comptime
function that allocates one. Each `global` of the type is a separate
instance.

```
module foo {
  type t = { IntArray.t a; IntArray.t b; comptime uint32 n; };

  comptime fun t create(uint32 n) {
    return t { a = IntArray.create(n); b = IntArray.create(n); n = n; };
  }

  fun void bump(comptime t x, uint32 i) {
    for (j < x.n) { .. }                     // x.n is comptime: it can bound a loop
    IntArray.setm(x.a, i & (x.n - 1), memops.incr, 1);
  }
}

global foo.t g = foo.create(4);
global foo.t h = foo.create(2);
```

In the lowered program, `g` and `h` are replaced by four arrays: `g_a`,
`g_b`, `h_a`, and `h_b`. Every field of a global record is comptime, so
`x.n` is usable as a value without a marker; marking it `comptime` also
lets it bound loops and size vectors.

**The creation rule.** `IntArray.create` and the like are *creators*:
each call makes one handle. A creator may be called only in
a top-level initializer or in the body of a comptime function. A
function that calls a creator (directly or indirectly) is itself
creating, with the same restriction. So a constructor is a comptime
function, a handler can never call one, and everything a program creates
is named. Comptime code creates state but never writes cells, since not
every target can persist initial contents.

## Passing functions and state

Functions, parsers, and globals can be passed as arguments. This is how
modules compose: a lower layer takes the upper layer's parser, an upper
layer takes the lower layer's send function, and a library takes the
array it should operate on.

```
module ip {
  type underlay_t = auto;                              // whatever headers sit below ip
  type send_t = fun<<port, (underlay_t, ip_t), bitstring>>;

  event process(comptime send_t send, underlay_t under, ip_t ip, bitstring payload);

  parser start(comptime send_t send, underlay_t under, bitstring pkt) {
    ip_t ip = read(pkt);
    continue process(send, under, ip, pkt);
  }

  handle process(comptime send_t send, underlay_t under, ip_t ip, bitstring payload) {
    send(ingress_port(), (under, ip), payload);
  }
}
```

A `type t = auto;` alias in a module is a single type for the whole
program, chosen by how the module is used; using the module with two
different types is an error.

The usual way to hand a module a whole context in one argument is a
record holding functions together with the state they work on. Its
fields can be called, continued to, and used directly:

```
module lib {
  type ctx_t = { fun<<port, eth_t, bitstring>> send; IntArray.t counts; };

  event process(comptime ctx_t ctx, eth_t eth, uint32 idx, bitstring pl);

  handle process(comptime ctx_t ctx, eth_t eth, uint32 idx, bitstring pl) {
    IntArray.setm(ctx.counts, idx, memops.incr, 1);
    ctx.send(ingress_port(), eth, pl);
  }
}

parser main(bitstring pkt) {
  eth_t eth = read(pkt);
  lib.ctx_t c = lib.ctx_t { send = send_same; counts = a; };
  continue lib.process(c, eth, 0, pkt);
}
```

Such a record can also be a top-level binding (`lib.ctx_t c = lib.ctx_t
{..};`) used by name.

## Libraries

A library is a file of declarations, usually one module, brought in with
`include`. Since function-likes are comptime values, a program can bind a
library's parser as its entry point and a library's function in place of
a builtin:

```
include <test_byte_ports.lcd>;
include <tofino_eth_base.lcd>;
parser main = tofino_eth_base.main;              // the library's parser is the entry point
fun generate = tofino_eth_base.generate_event;   // and its framing generate replaces the builtin

event foo(uint32 i);

handle foo(uint32 i) {
  match i with
    | 0 -> drop();
    | _ -> generate(foo(i - 1));
}
```

The built-in library `tofino_eth_base.lcd` puts an Ethernet header in
front of every tagged event, and its `main` dispatches events and drops
everything else. Including it changes nothing by itself: the program
says what it uses. `parser main = tofino_eth_base.main;` makes the
library's parser the entry. `fun generate = tofino_eth_base.generate_event;`
(and likewise `generate_port`) makes every `generate` in the program the
framing one; a value sent as it is then goes through
`Sys.generate_port(p, v)`, and a delayed event through
`tofino_eth_base.generate_event_delay(e, d)`. In a program with nodes each
node writes these lines for itself. Inside a library, builtins are written `Sys.generate`,
`Sys.drop`, and so on, so a program's own `generate` binding cannot
capture them. Using a bare builtin name before a binding of that name is
an error. `lcd stdlib f.lcd` prints a built-in library file.

## Nested events

An event may carry another event, and the parameter's type says which
ones: an *event set*, written `event{a, b}` or named with `eventset`. A
constructor application `a(1, 2)` has the singleton type `event{a}`, and
a value fits a parameter when its set is contained in the parameter's.
So `w(3, a(1, 2))` checks against `event w(uint32 d, event{a, b} ev)`,
and `w(3, c(0))` does not.

```
event base1(uint32 x, uint32 y);
event base2(uint32 x, uint32 y);
eventset base = {base1, base2};
event b(uint32 bdst, base ev);
handle b(uint32 bdst, base ev) { generate(ev); }   // ev is one of base1, base2
event c(uint32 cdst, event{b} ev);                  // a b, and only a b
```

The rules:

- An event-typed parameter must be the last one. Like a `bitstring` payload, it is the event's variable-size tail.
- An event is not held inside a value: a record's field and a vector's element cannot have an event type. A value sent with an event behind a header, `generate_port(p, (hdr, e))`, is allowed.
- A set names at least one event, and names each event once. A set's members are events, not other sets.
- No event may contain itself through its sets. So bare `event`, the largest set, excludes events that themselves have a bare `event` parameter, and such an event cannot be passed to another event. To nest one, give its parameter a set, e.g. `event wrap(event{ping} inner)`. A sent value may still carry it: `generate_port(p, (hdr, wrap(..)))`.
- A local declared `auto` takes the exact set of its initializer. A handler's parameter has the same set as the event's.
- `event{auto}` on an event's parameter infers the set from the whole program. The event stays one event with one tag, and its set is every event the program passes there: with `tx(1, req(3))` and `tx(2, resp(9))`, it is `event{req, resp}`. Two things cap the set: a match without `_` on the parameter caps it at the events the match names, and passing the parameter to a parameter with a written set caps it at that set. A capped set is exactly the cap, an interface (a packet from outside may carry any of its events), and a construction that passes any other event is an error, reported at the construction. A set that nothing caps and nothing is passed to is empty, which is an error. Unlike an event with a bare `event` parameter, such an event can itself be nested, though not in itself.
- An event's plain `auto` parameter makes a family, one copy per type (see [Stages](#stages)), for values such as headers. It may not hold an event: declare it `event{auto}`.
- A function alias used with two events (`fun send = fwd;`, then `send(req(1)); send(resp(2));`) accepts both.

On the wire, a nested event is its tag and fields, so `b(7, base1(1, 2))`
is `b`'s tag, `7`, `base1`'s tag, `1`, `2`. A handler receives the
nested event as a value it can generate onward, nest again, or match on
(see [Ports and parsers](#ports-and-parsers)).

An event value may be built in branches: a local assigned in the arms
of an `if` or a `match` (`event{a, b} x; if (c) { x = a(1); } else { x =
b(2); } generate(x);`), or a function returning different events on
different paths. Using such a local on a path where nothing was assigned
to it is an error.

`lcd c` compiles nested events by flattening them into first-order
events: `lcd ir --flatten` prints the flattened program, and `lcd run
--flatten` runs it. In Lucid, an event may be nested only in a sent
value (see [Compiling to Lucid](#compiling-to-lucid)).

# Part 3: Multiple switches

## Nodes and wires

A program may describe several switches. A `node` is a named switch: it
has ports, state, parsers and handlers of its own, and may contain other
nodes. A program with no `node` is a single node. The compiler checks
the whole system as one program, then produces an ordinary single-switch
program for each node that runs. examples/nodes.lcd is a complete
multi-node program. Here are two switches: `a` is told to start, asks
`b`, and prints `b`'s answer.

```
module proto { event start(uint32 i); event req(uint32 i); event resp(uint32 i, uint32 r); }

node a {
  external inport ctl : event{proto.start};
  outport to_b   : event{proto.req};
  inport  from_b : event{proto.resp};

  handle proto.start(uint32 i) { generate_port(to_b, proto.req(i)); }
  handle proto.resp(uint32 i, uint32 r) { printf("resp %d -> %d", i, r); }
}

node b {
  inport  from_a : event{proto.req};
  outport to_a   : event{proto.resp};

  handle proto.req(uint32 i) { generate_port(to_a, proto.resp(i, i + 1)); }
}

a.to_b -> b.from_a;
b.to_a -> a.from_b;
```

- Each `node` is a switch with its own ports and handlers.
- A port has a direction (`inport`, `outport`) and a type
  (`event{proto.req}`: it carries the event `proto.req`).
- `external` means the port's other side is outside the program. The
  other ports are joined by the two wires at the bottom.
- The events are in a module because both nodes use them.

Run it with `lcd run` and the input line

```
{"node": "a", "port": "ctl", "event": "proto.start", "args": [3]}
```

It prints `{"node":"a","print":"resp 3 -> 4"}`.

## The model

1. A program is a tree of nodes. A node is a switch: ports, state,
   parsers, handlers, and possibly nodes inside it. The program itself
   is the outermost node.
2. A node's state and ports are its own. No other node's code refers
   to them.
3. A port has a direction and a type. The type says what may be sent
   through it and how what arrives is read.
4. Every port has exactly one thing on its other side.
5. The compiler checks the whole system, then produces one program for
   each node that runs.

## Constructs

| written | meaning |
|---|---|
| `node n { ... }` | a switch, which may contain others |
| `inport p;`, `outport p;`, `port p;` | a port: receiving, sending, or both |
| `external`, `recirc` in front | what is on the port's other side: the outside, or the node itself |
| `port p : T;` | what the port carries: events, bytes, a value, or values in front of bytes |
| `port[n] ps;` | a vector of ports |
| `a.o -> b.i;`, `a.p <-> b.q;` | a wire: an outport to an inport, or two `port`s joined |
| `Port.set_parser(p, f);` | the parser that reads what arrives on `p` |
| `handle m.e = m.e;` | this node's handler for `m.e` is the one module `m` declares |
| `module m { ... }` | definitions with no state, which nodes can share |

## Ports

A port is declared in a node's body and belongs to that node. Its
declaration gives three things.

**Direction.**

| | |
|---|---|
| `inport p;` | the node receives on `p` |
| `outport p;` | the node sends on `p` |
| `port p;` | both: an inport and an outport under one name and number |

**What is on its other side.**

| | |
|---|---|
| `external` in front | outside the program: a device bound when the program starts |
| `recirc port r;` | the node itself: what it sends to `r` comes back in on `r` |
| neither | whatever the node around this one connects it to |

**Type**, after a colon: what is sent through it.

| `port p : T;` | carries | read by |
|---|---|---|
| `event{a, b}`, or `event` for any event | those events | their handlers, by tag |
| `bitstring` | bytes | the port's parser `f(bitstring pkt)`, or the node's `main` |
| a value's type `T`, or `(T1, .., Tn)` | the value, or the values in order | the port's parser `f(T x)`, or `f(T1 x1, .., Tn xn)` |
| `(T1, .., bitstring)` | values, then bytes | the port's parser `f(T1 x1, .., bitstring pkt)` |

A value here is an integer, a boolean, or a record, a tuple or a vector
of those: `port p : uint32;`, `: req_t`, `: uint16[4]`, `: (uint8,
hdr_t)`. The values of a port's type total whole bytes. A port, or a
reference to a global, is not part of a port's type: it travels in an
event, or on a `bitstring` port.

Other facts:

- A port typed with a set takes the events of the set and no other.
  A packet arriving on it with any other tag does not parse: it goes to
  the node's handler of `Parse.failure`, or is dropped. A port typed
  plain `event` takes any event its node has a handler for, and drops
  the others; a tag no event has does not parse there either.
- `port[n] ps;` declares a vector of ports. It takes a direction,
  `external`, and a type like any port.
- Ports are numbered from 1 in declaration order. The number names
  the port in an input, and where a compiled program's ports are bound.
  In a program a port is named: a number is not a port.
- A port is a value. It can be held in a local, compared with `==`,
  matched against port names, printed with `%d`, and carried in an
  event's parameter or in a value sent or read, as a part of its own or
  inside a record, a tuple or a vector.
- A port's value is a 16-bit number: its node's number in the top 6
  bits, above the port's own number. Nodes that run are numbered from
  0 in the order of their names, so in a program of one node a port's
  value is its number. `lcd compile --manifest` lists each node's
  number.
- A port that arrives from outside the program is taken to be one of
  the receiving node's: its node part is set to that node's, whatever
  was written. If the node has no port of that number, nothing is sent
  on it. A port sent out of the program is written whole.
- `generate(e)` sends to the node's recirc port. A node may have
  several recirc ports; `generate(e)` requires exactly one.

## Receiving

A port's type determines how the node reads what arrives on it.

- **Event port.** The handler for the arriving event runs. An event
  port takes no parser. A port typed with a set takes only the set's
  events.
- **Any other port.** One parser reads it, and the parser's parameters
  are the port's type: one parameter for a single value, one for each
  component of a tuple, and the packet last where the type ends in
  `bitstring`. `Port.set_parser(p, f);` sets it. The values are read
  before the parser starts and passed as its arguments. A parser for a
  port that carries a value and no bytes has no packet, and bytes that
  arrive after the value are ignored.
- **`parser main(bitstring pkt)`** is the parser of every `bitstring`
  port that has no parser of its own.

Two errors follow from this: a `bitstring` port with no parser in a
node with no `main`, and a `main` in a node whose receiving ports all
carry events.

## Sending

`generate_port(p, v)` sends `v` on an outport or a `port`. The compiler
checks `v` against the port's type:

- on an event port, an event in the port's set;
- on a port typed with a value or a tuple, a value of that type;
- on a `bitstring` port, anything that can be serialized: an event (its
  tag and fields), or a value. A value is an integer, a boolean, a
  record, or a tuple or vector of those, and may end in a `bitstring`
  or an event.

A port chosen at run time is one of a set of ports, and a send on it is
checked for each: the port is the node's own, it can be sent on, and it
carries what is sent. What the port may be:

- `ingress_port()`: the node's ports that receive.
- a local: the ports assigned to it.
- an event's parameter: what the sends that reach the node put there,
  the node's own, another node's over a wire, and its parser's. When
  the event can come from outside the program, also any port of the
  node.
- a port read from a packet: any port of the node when the packet comes
  from outside the program, and any port of the program when another
  node sent it.

A `match` on the port narrows it. In the arm of a port's name it is
that port; in the arm of a vector of ports it is one of them; in a
later arm it is none of the ports named before.

```
external inport a;
external port b;
event ping(uint32 x) {
  match ingress_port() with
    | b -> generate_port(ingress_port(), ping(x + 1));   // here it is b
    | _ -> { }                                           // a: an inport
}
```

A node cannot send on another node's port. It can carry one in an
event, and send it back. Two patterns take a port by its node: `here`
is a port of the node the code runs on, and `loc(p)` a port of the node
at the far end of this node's port `p`.

```
match back with
  | here      -> printf("mine");
  | loc(to_x) -> generate_port(to_x, m.answer(back, n));   // x's: send it back to x
  | _         -> printf("someone else's");
```

`here` and `loc` are words only in a pattern. `loc` of an external port
is an error.

A reference to a global (an array, a table, an extern global) follows
the same rules. An event carries one as a parameter; a node uses only
its own globals, and carries or returns another node's; `here` and
`loc(p)` take one by its node. A reference from outside the program is
one of the receiving node's or names none, and is used in the arm of a
global's name. What a record holds is known for each field, and a
`match` on a field narrows that field.

```
node x {
  handle m.ask(IntArray.t into, uint32 n) { generate_port(to_y, m.ask(small, n)); }
  handle m.answer(IntArray.t into, uint32 n) { IntArray.set(into, 0, n); }   // x's own again
}
node y {
  handle m.ask(IntArray.t into, uint32 n) { generate_port(to_x, m.answer(into, n + n)); }
}
```

## Connecting ports

A port that is neither `external` nor `recirc` is connected by the node
around its node, in one of three ways.

```
module proto { event tick(uint32 n); }
node sw {
  external inport  ctl : event{proto.tick};
  external outport out : event{proto.tick};

  node ingress {
    inport  in   : event{proto.tick};
    outport to_e : event{proto.tick};
    handle proto.tick(uint32 n) { generate_port(to_e, proto.tick(n + 1)); }
  }
  node egress {
    inport  from_i : event{proto.tick};
    outport out    : event{proto.tick};
    handle proto.tick(uint32 n) { generate_port(out, proto.tick(n)); }
  }

  ctl -> ingress.in;                  // forwarding
  ingress.to_e -> egress.from_i;      // a wire between two inner nodes
  egress.out -> out;                  // forwarding
}
```

1. **A wire between two inner nodes.** `x.o -> y.i;` runs from an
   outport to an inport. `x.p <-> y.q;` joins two `port`s. A `port`
   cannot be wired to a one-way port.
2. **Forwarding.** A wire between a port of the node itself and a port
   of an inner node, of the same direction and type. The two become one
   port: the inner one, with the outer port's `external` or wiring. The
   outer node's code does not see its traffic.
3. **The outer node's own code.** The outer node sends into an inner
   inport by naming it: `generate_port(ingress.in, e)`. An inner
   outport (or `port`) that nothing wires delivers to the outer node,
   which reads it with its own handlers or parser.

A wire may name the node's own ports and ports of the nodes directly
inside it, nothing deeper. Two vectors of equal length are wired
element by element.

### Types across a wire

A wire is legal when everything the sender may put on it is something
the receiver reads.

| sender | receiver | |
|---|---|---|
| `event{a}` | `event{a, b}` | ok |
| `event{a, b}` | `event{a}` | error: `b` may arrive |
| `event{..}` | `event` | ok |
| `event` | `event{a}` | error: any event may arrive |
| `event{..}`, `event`, a value or a tuple | `bitstring` | ok |
| `bitstring` | `event{..}`, `event`, a value or a tuple | error: the bytes may have any shape |
| a value or a tuple | the same type | ok; a different type is an error |
| a value or a tuple | `event{..}` or `event`, and the reverse | error |

Equivalently, the types are ordered, and the sender's type must be at
or below the receiver's:

```
event{a}  ⊆  event{a, b}  ⊆  event  ⊆  bitstring
T,  (T1, .., Tn),  (T1, .., bitstring)   ⊆  bitstring
```

## Omitted types

Every port has one type. If none is written, it is the first of:

1. the parameters of the parser set on the port;
2. the type of the port at the other end of its wire, if that port has
   a written type or a parser;
3. `event`.

So an untyped port carries events unless a parser, on it or at the
other end of its wire, gives it another type. To receive bytes, declare
the port `: bitstring` and give it a parser or the node a `main`. A
parser that only dispatches events is one line:

```
parser p(bitstring pkt) { continue dispatch_event(pkt); }
```

`event` with no set means any event; nothing about the events is
checked on such a port.

An untyped recirc port with no parser is not typed by these rules. It
accepts whatever its node sends to it.

## Nodes inside nodes

Each node that runs compiles to its own program. A node runs if it has
no node inside it, or has a handler, a parser, a global, or a port it
does not forward. A node that only forwards is not a program; its ports
are other names for inner ports.

A node can have handlers of its own and nodes inside it:

```
module proto { event pktin(uint32 x); event pktout(uint32 x); }
node sw {
  external inport  sw_in  : event{proto.pktin};
  external outport sw_out : event{proto.pktout};

  node ingress {
    inport  i : event{proto.pktin};
    outport o : event{proto.pktout};
    handle proto.pktin(uint32 x) { generate_port(o, proto.pktout(x)); }
  }

  handle proto.pktin(uint32 x)  { generate_port(ingress.i, proto.pktin(x)); }   // from sw_in
  handle proto.pktout(uint32 x) { generate_port(sw_out, proto.pktout(x)); }     // from ingress.o
}
```

Here `sw` and `ingress` are two programs. `sw`'s program has a port for
its side of each inner port it uses, named `ingress_i` and `ingress_o`
and numbered after the ports `sw` declares.

The program itself is a node: it may have ports, globals and handlers,
with nodes inside it. In input and output lines, `--node`, and the
manifest, its name is `main`.

## Scope

A node sees:

- its own declarations;
- the modules and the node templates of the nodes around it, including
  the program's;
- the ports of the nodes directly inside it.

It sees nothing else: no global, port, function or constant of a node
around it, and nothing of a sibling.

An `extern` is declared in a module of the program, not in a module
inside a node or a node template: what it names is implemented once.

A module holds definitions and cannot refer to a global or a port
except through an argument. It sees what the node it is declared in
sees, minus globals and ports. An event, type, constant or function
used by several nodes goes in a module of a node around them all.

## Events and handlers

- **Declaring an event.** An event that crosses between nodes is
  declared in a module of the program, or of a node around both.
- **Handlers.** A node runs the handlers written in its body, one per
  event, and no others.
- **A module's handler.** A module may declare a handler for an event
  (`event e(...) { ... }` in the module). `handle m.e = m.e;` in a node
  gives that node a handler for `m.e` with the module's body, as if it
  were written there. A program with no nodes does the same to use a
  library's handler.

  ```
  module lib {
    event scan(comptime IntArray.t a, uint32 i) { IntArray.set(a, i, 0); if (i < 3) { generate(scan(a, i + 1)); } }
  }
  node x {
    external inport ctl;
    recirc port r;
    global IntArray.t tbl = IntArray.create(4);
    handle lib.scan = lib.scan;
    event start() { generate(lib.scan(tbl, 0)); }
  }
  ```

- **No handler.** A node that takes a set of events handles each of
  them. It is a compile error for an `inport` or a `port` that carries
  a set (`inport p : event{a, b};`) to name an event its node has no
  handler for; for a node to send itself an event it has no handler
  for, as a constructor or as a value whose set has such an event; and
  for its parser to continue to one. A `port` has one set for both
  directions, so a node that sends some events and takes others
  declares an `outport` and an `inport`. A port typed plain `event`
  asks for nothing: an event that arrives there with no handler is
  dropped.
- **Comptime parameters.** An event with comptime parameters is one
  event per argument value, and a handler is compiled for each. A
  node's handler exists for the values the node can use: plain values,
  and its own ports and globals. Two nodes can each send themselves
  `lib.scan` with their own array. It is an error to send a node an
  event carrying another node's port or global if that node's handler
  uses it; the compiler detects this for sends to a named port.
- **Tags.** Event tags are assigned once for the whole system, one per
  event and one per comptime copy.

## Comptime values with a packet

A component of a port's tuple type may be `comptime`. The port's parser
takes it as a comptime parameter and is compiled once for each value
sent. This passes compile-time context along with an unparsed packet.

```
module lib { type hdr_t = { uint32 seq; }; }
node os {
  external inport[2] from_nw : bitstring;
  outport to_app : (comptime uint32, bitstring);
  event up(comptime uint32 ifc, bitstring pkt) { generate_port(to_app, (ifc, pkt)); }
  parser rx0(bitstring pkt) { continue up(0, pkt); }
  parser rx1(bitstring pkt) { continue up(1, pkt); }
  Port.set_parser(from_nw[0], rx0);
  Port.set_parser(from_nw[1], rx1);
}
node app {
  inport from_os : (comptime uint32, bitstring);
  event work(comptime uint32 ifc, lib.hdr_t h) { printf("seq %d from interface %d", h.seq, ifc); }
  parser entry(comptime uint32 ifc, bitstring pkt) { lib.hdr_t h = read(pkt); continue work(ifc, h); }
  Port.set_parser(from_os, entry);
}
os.to_app -> app.from_os;
```

The compiler decides how the value travels:

- If one combination of values is sent to the port, nothing is added to
  the packet.
- If several are, one byte is added in front to select among them, on
  both ends. A port can be sent at most 255 combinations.

Restrictions:

- A comptime component is an integer or a boolean.
- Its value must be known at compile time where it is sent. A comptime
  parameter of the sending handler qualifies.
- An external port's type has no comptime component.
- A send to a port chosen at run time is not included.

## Compile-time checks

`lcd check` reports all of these.

| | rejects |
|---|---|
| scope | an `extern` in a module inside a node or a node template; a name of a node around this one that is not in a module or a template; a name inside a sibling; anything but a port of an inner node; a module referring to a global or port other than through an argument |
| direction | a send on an inport, or into an inner outport; a parser on an outport, or on an inner inport; `->` not from an outport to an inport; `<->` or forwarding between ports of different direction; a `recirc inport` or `outport` |
| connection | a port with nothing on its other side, or two things; a wire or a forward to an external or recirc port; a port forwarded twice |
| types | a port's type that holds a port, a reference, an event among values, or bytes that are not last, or whose values do not total whole bytes; a send that is not of its port's type; a wire whose sender's type is not at or below its receiver's; forwarding between ports of different types |
| reading | a parser on an event port; a parser whose parameters are not its port's type; a parser whose packet is not its last parameter; a `bitstring` port in a node with no `main` and no parser for it; a `main` beside event ports with no `bitstring` port to read; a port typed with a value or a tuple and no parser; a parser set on a forwarded port |
| handlers | two handlers for one event in a node; `handle m.e = m.e;` for an event whose module declares no handler; an event carrying another node's port or global sent to a node whose handler uses it |
| self-sends | `generate(e)` in a node with no recirc port, or with several; a node sending itself an event it has no handler for, or its parser continuing to one |
| sets taken | an `inport` or a `port` whose set names an event its node has no handler for |
| run-time references | a send on a port that may be another node's, an inport, or a port that does not carry what is sent; a use of a global that may be another node's, or that comes from outside and is not yet matched by name; `here` or `loc(p)` on one known at compile time; `loc` of an external port |
| per program | a global used twice on a path, or out of order; an `order` that is not directly after the globals it names, or does not name each of them once |

Not checked: what arrives on an external port. A port's number read
there that is no port of the node is a port on which nothing is sent.

## Running and compiling

`lcd run` runs every program in one process and delivers across each
wire. An input line names its node, and may name a port as declared:

```
{"node": "a", "port": "ctl", "event": "proto.start", "args": [3]}
{"node": "sw", "port": "ctl", "event": "proto.tick", "args": [1]}     a forwarded port, by its declared name
{"node": "b", "get": "seen"}
```

- A send on a wired port is delivered, not printed. A send on an
  external port is printed.
- A line with no node is for the program itself, `main`.
- An input on an outport is an error.

| command | output |
|---|---|
| `lcd compile` | the whole lowered system, with the `node` blocks, ports and wires |
| `lcd compile --node n` | one program |
| `lcd compile --manifest` | JSON: tags; each program's ports (name, number, kind, direction, declared name) and globals, and its template and arguments if it is made from one; the connections; the external ports |
| `lcd compile --flows` | per wire, the events sent and what the far end accepts |
| `lcd ir --node n`, `lcd c --node n`, `lcd lucid --node n` | one program in the IR, in C, in Lucid |

## Limits

- Each node that runs is its own program. A node with nodes inside it
  is a separate program from them, and a packet passed between them
  crosses a wire.
- A `port` carries the same type in both directions. For different
  types each way, use an `inport` and an `outport`.
- `include` is not supported inside a node.
- A parser cannot `continue e;` for an event it has read into a
  variable; it matches the event and continues to each case.

Two nodes can attach to one array or table by an id
(`IntArray.create_shared`, `open_shared`, extern openers). Each node's
global is its own; the storage is shared at run time.


## Node templates

A node template is a node's body with parameters. A program makes
nodes from it, one at a time or as a vector. This section covers
declaring a template, making nodes, wiring them with loops, and using a
node as a value.

### An example

```
module proto { event foo(uint32 x); }

node worker(comptime uint32 delta) {
  inport  p_in  : event{proto.foo};
  outport p_out : event{proto.foo};
  global IntArray.t seen = IntArray.create(1);
  handle proto.foo(uint32 x) {
    IntArray.set(seen, 0, x);
    generate_port(p_out, proto.foo(x + delta));
  }
}

node pipeline {
  external inport  p_in  : event{proto.foo};
  external outport p_out : event{proto.foo};

  node worker i1 = worker(1);
  node worker i2 = worker(10);

  p_in     -> i1.p_in;
  i1.p_out -> i2.p_in;
  i2.p_out -> p_out;
}
```

`worker` is a template. `pipeline` makes two nodes from it and wires
them. With the input line

```
{"node": "pipeline", "port": "p_in", "event": "proto.foo", "args": [5]}
```

`lcd run` prints `proto.foo(16)` leaving `pipeline` on `p_out`, and
`pipeline.i1.seen` holds 5.

### Syntax

| written | meaning |
|---|---|
| `node t(comptime T x, ..) { .. }` | a template |
| `node t n = t(a, ..);` | a node made from `t` |
| `node t[k] ns = [t(i) for i < k];` | a vector of nodes made from `t` |
| `ns[i]`, `n.p`, `ns[i].p` | a node of a vector; a port of a node |
| `for (i < k) { .. }`, `if (c) { .. } else { .. }` | among declarations: wires for each `i`, or when `c` holds |
| `t`, `t[k]` as a type | a node made from `t`; a vector of them |

### Templates

- **Parameters.** Each is marked `comptime`. Its type is a value type
  (an integer, a boolean, a record, tuple or vector of those) or a
  function type (`fun<<..>>`, `parser<<..>>`, `memop<<..>>`,
  `action<<..>>`). In the body a parameter is a constant, and can be
  used in a type: `node n(comptime uint32 k) { inport[k] ps; }`.
- **The body** is a node's body: ports, globals, events, handlers,
  parsers, modules, wires, `order`, `Port.set_parser`, nodes written in
  place, and nodes made from other templates.
- **Where it is declared.** In the body of a node, at the top of the
  program, or in a module. It is seen where a module declared there
  is: by that node and the nodes inside it. A module's template is
  named through the module, `lib.stage`.
- **What the body sees.** What a node declared in the template's place
  would: its own declarations and parameters, and the modules and
  templates around the template. It sees nothing of the place a node is
  made from it.
- A template does not make a node of itself, directly or through other
  templates.

### Making a node

`node worker i1 = worker(1);` declares the node `i1`, as `global
IntArray.t a = IntArray.create(8);` declares a global: `node`, the
node's type, its name, and a call of the template.

- An argument is a comptime expression, evaluated where the node is
  made. It can use constants, the parameters of a template the
  declaration is in, and the index of a comprehension.
- The node has everything the template's body declares as its own. Two
  nodes made from `worker` have two `seen` arrays. An event or a module
  declared in the body is one for each node.
- It is a node like one written in place. The node around it wires its
  ports by name (`i1.p_in`), and it is named by its path, `pipeline.i1`,
  in input and output lines, `--node` and the manifest.
- A node is made in the body of a node or at the top of the program,
  not in a module.

### Vectors of nodes

```
node worker[3] ws = [worker(i + 1) for i < 3];     // or [worker(1); worker(2); worker(3)]
```

- `ws[i]` is a node and `ws[i].p_in` a port of it. The index is comptime.
- The nodes are named `ws_0`, `ws_1`, `ws_2` wherever a node is named
  by its path. No other declaration beside them has one of those names.
- The length and the comprehension's bound are comptime integers.

### Wires in a loop or under a condition

Among a node's declarations, `for` writes its body once for each index
and `if` writes one of its sides. A template for a chain of `n`
workers:

```
node chain(comptime uint32 n) {
  inport  p_in  : event{proto.foo};
  outport p_out : event{proto.foo};
  node worker[n] ws = [worker(i + 1) for i < n];

  p_in -> ws[0].p_in;
  for (i < n) {
    if (i < n - 1) { ws[i].p_out -> ws[i + 1].p_in; }
    else           { ws[i].p_out -> p_out; }
  }
}

node chain c = chain(3);
```

- The bound and the condition are comptime.
- A `for` or an `if` holds wires, `Port.set_parser` calls, and other
  `for`s and `if`s. It holds no declaration.
- Each wire written is checked as one written out: an index past the
  end of a vector is an error, and so is a port wired twice.

### A node as a value

A node is a comptime value. Its type is the name of its template; a
node written in place has its own name as its type. The node around it
can pass it to a function and hold it in a vector.

```
node adder(comptime uint32 k) {
  inport  p_in  : event{proto.foo};
  outport p_out : event{proto.bar};
  handle proto.foo(uint32 x) { generate_port(p_out, proto.bar(x + k)); }
}

node hub {
  external inport start : event{proto.foo};
  node adder a = adder(1);
  node adder b = adder(2);
  node adder[2] ws = [adder(i + 3) for i < 2];
  adder[3] some = [a; ws[1]; b];                 // a vector of nodes already made

  fun void kick(comptime adder w, uint32 x) { generate_port(w.p_in, proto.foo(x)); }

  handle proto.foo(uint32 x) {
    kick(ws[0], x);
    for (i < 3) { kick(some[i], x); }
  }
  handle proto.bar(uint32 x) { printf("back %d", x); }
}
```

- `w.p_in` is the port `p_in` of the node `w`. Two nodes are compared
  with `==`. Nothing else is done with a node.
- A binder of a node's type is marked `comptime`. A node is not carried
  in an event, held at run time, or passed to a template.
- The type says which ports the node has. Where the template takes the
  length of a vector of ports from a parameter (`inport[k] ps;`), an
  index into it is checked for the node passed.
- A node is named by the node around it, so a function taking one is
  called from that node's code.

### How a template is checked

- The names in a template's body are resolved where the template is
  written.
- Its types, and every other check, are made in each node made from it.
  An error gives the place in the body and the declaration that made
  the node. A template no node is made from is not type-checked.
- Every port of a node made is connected, as for a node written in
  place: wired, forwarded, or used by the code of the node around it.

Errors specific to templates:

| | rejects |
|---|---|
| calls | the wrong number of arguments, or one of the wrong type; an argument that is not comptime; an argument that is or holds a port, a global or a node |
| declarations | a parameter not marked `comptime`; a node whose type is not a template, or not the template called; a template that makes a node of itself; a node made in a module; an `extern` in a template |
| vectors | a different number of calls than the length; a name taken by a node of the vector |
| loops and conditions | a declaration in a `for` or an `if`; a bound or a condition that is not comptime |
| node values | a port the node has not; a binder of a node's type not marked `comptime`; a node where one of another template is expected |

### What is compiled

`lcd compile` prints the nodes made, each written out with its
arguments, and no template, loop or condition. Each node that runs
compiles to its own program, as any node does.

`lcd compile --manifest` gives each node made from a template its
`template` and its `args`:

```
{"node": "c.ws_2", "number": 2, "template": "worker", "args": {"delta": "3"}, ..}
```

### Limits of templates

- A template is not given a port, a global, a node, or another
  template.
- A node's type names one template. There is no type for any node with
  certain ports, so a function takes nodes of one template.
- A function does not make a node or write a wire. Nodes and wires are
  declared in a node's body or a template's.
- An `extern` is declared in a module of the program, not in a
  template.

## Locations and mobile references

A port and a global are at the node that declares them. This document
covers where a reference can be used, where it can be sent, how the
compiler checks it, and what a program can ask about a reference's
node.

### Located and mobile

The *location* of a port or a global is the node whose body declares
it. A program with no nodes is one node, and everything in it is there.

- A reference to a port or a global is *located*: it is used only at
  its location. A use is a send on the port, or a builtin on the
  global.
- A reference to a function (a fun, a parser, a memop, an action) is
  *mobile*: it is used at any node. A function that is a value is
  declared in a module, and a module's code reaches a node's ports and
  globals only through references passed to it.
- A value of a value type is mobile.

Any reference, located or not, can be sent to another node, held there,
compared, and sent on. Only its use is tied to its location.

```
module m {
  event ask(IntArray.t into, uint32 n);
  event answer(IntArray.t into, uint32 n);
}
node sw {
  node x {
    external inport go : event{m.ask};
    outport to_y : event{m.ask};
    inport from_y : event{m.answer};
    global IntArray.t results = IntArray.create(1);
    handle m.ask(IntArray.t into, uint32 n) { generate_port(to_y, m.ask(results, n)); }
    handle m.answer(IntArray.t into, uint32 n) { IntArray.set(into, 0, n); }   // results: x's own
  }
  node y {
    inport from_x : event{m.ask};
    outport to_x : event{m.answer};
    handle m.ask(IntArray.t into, uint32 n) {
      generate_port(to_x, m.answer(into, n + n));    // sent on, not used
    }
  }
  x.to_y -> y.from_x;
  y.to_x -> x.from_y;
}
```

`x` sends `y` a reference to its array. `y` cannot use it, and returns
it with the answer. At `x` it is used.

### The check

A type does not say a reference's location. The compiler finds, for
each reference, the ports or globals it can be, by following every send
from the node that sends it to the handler that receives it. A use is
an error when the reference can be something at another node:

```
node y {
  inport from_x : event{m.ask};
  handle m.ask(IntArray.t into, uint32 n) { IntArray.set(into, 0, n); }
}
```

```
IntArray.set: the global may be sw.x.results, a global of node sw.x,
and this runs on node sw.y; it comes here in what is sent at ..
```

The message names the thing, its node, and the send that brought the
reference to this node. At `x`, in the first program, `into` in
`m.answer` can only be `results`, since the only sends of `m.answer`
that reach `x` carry what `x` sent: the use needs no test.

A send on a port is checked in the same way, for each port the
reference can be, and also that the port can be sent on and carries
what is sent.

### Asking where a reference is from

Two patterns of `match` test a located reference's node:

- `here`: it is at the node this code runs on.
- `loc(p)`: it is at the node at the far end of this node's port `p`.

```
handle m.ask(IntArray.t into, uint32 n) {
  match into with
    | here -> IntArray.set(into, 0, n);                           // one of y's
    | loc(to_x) -> generate_port(to_x, m.answer(into, n + n));    // one of x's: back to x
    | _ -> printf("neither");
}
```

In the arm of `here` the reference is known to be at this node, and in
later arms known not to be. A name is a pattern too, and says which
port or global the reference is; `here` says only that it is one of
this node's. `here` and `loc` are words only in a pattern. They do not
apply to a function, which has no location, and `loc` of an external
port is an error.

### A reference's number

A located reference's number has two parts: the number of its node,
above the number of the port or global within its node. A port's is its
port number. Nodes that run are numbered from 0 in the order of their
names. With 16 bits, 6 are the node's and 10 the rest.

A global's number within its node is 1 to 1023. A declaration can give
it:

```
global IntArray.t first = IntArray.create(4);                      // 1
global IntArray.t hits@10 = IntArray.create(8);                    // 10
global IntArray.t[2] rows@2 = [IntArray.create(16) for i < 2];     // 2 and 3
global IntArray.t last = IntArray.create(4);                       // 4
```

- A declaration that makes several arrays or tables numbers them from
  the number given, in the order they are made.
- A global with no number takes the smallest number no global of its
  node has, in the order declared.
- Two globals of a node with one number is an error, and so is the
  number 0, which names no global.
- A node made from a template has its template's numbers.

The number does not change the order globals are used in.

So a port and a global of two nodes are never the same reference, and
in a program of one node a port's number is its port number. `%d`
prints the whole number. `lcd compile --manifest` lists each node's
number, the number of each of its globals (`global_numbers`), and the
two widths.

### From outside the program

What arrives on an external port was written by something that is not
a node of the program. A located reference in it is taken to be at the
node that receives it: its node part is set to that node's, whatever
was written. So an outside sender names a port or a global of a node by
its number within that node.

Such a reference may still refer to nothing, when the node has no port
or global of that number. A port that is none is one on which nothing
is sent. A global is used only in the arm of a `match` that names it,
or a vector of names; `here` is not enough, since it tests the node and
not the number within it.

A reference written to an external port is written whole, with its
node's number.

### Limits of the check

- A reference's location is not written in its type, and a function is
  checked for it where a program calls it. An error in a library's
  function names the program's send.
- What a table holds is known for the table, not for each entry or each
  field of an entry: a lookup can return anything any entry was given.

# Part 4: Externs and compiling

## Externs

A module may declare functions it does not define, implemented in a
JavaScript or C file that the module names:

```
module hashes {
  extern "hash.js";                      // or "hash.c"
  type pair = { uint32 a; uint32 b; };
  extern fun uint32 mix(uint32 x, uint32 y);
  extern fun pair swap(pair p);
  extern fun uint32 sum(uint32[3] xs);
}

handle go(uint32 x, uint32 y) {
  uint32 m = hashes.mix(x, y);
  hashes.pair p = hashes.swap(hashes.pair { a = x; b = y; });
}
```

Externs are called from handlers and functions, not from parsers or
top-level initializers. Values cross the boundary by value: `bool`,
`uintN`, and records, tuples, and vectors of those. The result may be
`void`. Vector lengths in a signature must be literals or top-level
bindings. examples/hash.lcd, examples/hash.js, and examples/hash.c are a
complete example.

**Both languages.** A module may name a JavaScript and a C source
together (`extern "hash.js"; extern "hash.c";`), implementing the same
functions, so that one program runs interpreted and compiled. The
compiled program links the C source. The interpreter in `lcd.js` and the
page runs the JavaScript one; the native `lcd` loads the C one, or the
JavaScript one with `--js-externs`.

**Extern state.** A module may own state the language never sees
inside: an `extern global type`, whose values are handles. A constructor
makes one in a global initializer, and the module's functions take it as
a parameter. Passing a handle counts as an access to that global for the
[access order](#global-access-order) check.

```
module Acl {
  extern "acl.c";
  extern global type t;
  extern constr t create(uint32 n);
  extern fun void install(t acl, uint32 key, uint32 val);
  extern fun uint32 lookup(t acl, uint32 key);
}

global Acl.t allow = Acl.create(4);
global Acl.t deny = Acl.create(2);

handle get(uint32 k) { printf("%d %d", Acl.lookup(allow, k), Acl.lookup(deny, k)); }
```

A function takes at most one handle, only a constructor returns one (of
its own module's type), and a handle never sits inside a record or
vector.

In C the handle is a pointer to a struct that the module's source
declares, with the type's name and `_s` as the struct's tag. For
`extern global type t` in module `Acl`:

```
typedef struct Acl_t_s { uint32_t n; uint32_t keys[64]; } *Acl_t;

Acl_t Acl_create(uint32_t n) { Acl_t t = calloc(1, sizeof *t); t->n = n; return t; }
```

Keep a node's state in an extern global the node makes, as above: each
global is its own, in every node. What a C source keeps in a `static`
belongs to the process instead. Nodes compiled into one program
(`--driver dpdk-multinode`) share it; nodes compiled apart, and the
nodes of the interpreter, each have their own.

**Payloads.** An `extern fun` with a `bitstring` parameter, called from
a handler, gets the handler's payload and may change it: its bytes, its
length, and where it starts.

- A handler has one payload. After the call, every name the handler has
  for it is the changed payload, `Bitstring.length(b)` is its bytes
  now, and a generate sends it.
- The extern may make the payload longer, up to the room its buffer
  has; shorter; or drop bytes from its front. It cannot add bytes in
  front: an event's own parameters do that.
- An extern whose output is not its input writes the output over the
  input. An event with a trailing `bitstring` that arrives empty gives
  an extern a payload to write into.
- The function's result is free for a value, such as a `bool` for
  whether it succeeded.
- An output made before the call has the payload as it was at its
  statement: a generate, or a `set` of an event array's cell, and then
  an extern on the payload, sends or stores the payload from before
  the extern, and what the handler does after has it as the extern
  left it. A compiled program copies the payload at such an output's
  statement, where it otherwise makes a handler's outputs after the
  handler has run; an output with no extern after it costs nothing
  more.
- An extern that leaves the payload outside its buffer (its start moved
  back, or its end past the buffer's) is a run-time error in the
  interpreter. A compiled program drops the outputs of that event,
  counts it, and says so once.

The room: a compiled program's packet buffer holds 2048 bytes of frame
under the DPDK drivers and 1600 under `rawsock` and `lpcap`, or what
`lcd c --frame-bytes N` gives every buffer (see [Compiling to
C](#compiling-to-c)), and a payload may grow to the buffer's end. In
the interpreter a JavaScript extern has no limit, and a C extern's
payload has room for 2048 bytes, or its own length where that is more.
`lcd run --frame-bytes N` (and `replay`) makes that room N, and refuses
a payload of more than N bytes from a JavaScript extern.

An `extern parse` is a custom read, for a
header the language cannot describe: `vx.hdr h = vx.read_hdr(pkt);`
hands the extern the packet at the cursor, and the extern advances the
cursor by what it consumed or reports a malformed packet, which then
does not parse (see [Ports and parsers](#ports-and-parsers)). Both start on a byte boundary: the event parameters before a
payload, and the reads before a custom read, must total whole bytes.

```
module vx {
  extern "vxlan.js";
  type hdr = { uint8 flags; uint32 vni; };
  extern parse hdr read_hdr(bitstring pkt);
  extern fun void xor_payload(bitstring pkt, uint8 key);
}
parser main(bitstring pkt) { eth_t eth = read(pkt); vx.hdr h = vx.read_hdr(pkt); continue tunneled(eth, h, pkt); }
handle tunneled(eth_t eth, vx.hdr h, bitstring payload) { vx.xor_payload(payload, 0x55); generate_port(test_ports[1], (eth, h, payload)); }
```

**Sharing between nodes.** A constructor that takes a `Sys.inst_id`
creates a resource under that id, and an `extern fun` that takes the id
and returns the handle type opens it from another node. The id is a
compile-time integer minted once with `Sys.fresh_inst_id()`, in a
binding both nodes see. The checker requires exactly one constructor
call per id.

```
module Acl {
  extern "shared_acl.c";
  extern global type t;
  extern constr t create(Sys.inst_id id, uint32 n);
  extern fun t open(Sys.inst_id id);
  extern fun uint32 lookup(t acl, uint32 key);
}
module ids { Sys.inst_id ACL = Sys.fresh_inst_id(); }
node a { global Acl.t acl = Acl.create(ids.ACL, 4); .. }
node c { global Acl.t acl = Acl.open(ids.ACL); .. }
```

Every node's constructors run before any node's openers. The interpreter
guarantees this, and a deployment of compiled programs must start them
in the same two phases. JavaScript modules share through `lucid.shared`,
a table every node sees. C modules share through shared memory named by
the id, using `lucid_shm_create` and `lucid_shm_open` from the generated
`lucid_rt.h`.

The builtin arrays and tables share the same way:
`IntArray.create_shared(id, n)` in one node and `IntArray.open_shared(id,
n)` in another name one array, and `ExactTable.create_shared(id, n,
[actions], default, arg)` with `ExactTable.open_shared` (same arguments)
name one table; `TernaryTable` works likewise. The opener repeats the
creator's arguments, since each node lays the resource out from them,
and the checker requires them to match. Every node may read and write a
shared resource.

**JavaScript modules** run in the interpreter, in both lcd.js and the web
IDE (open the file as a tab; every open file is visible to the program
when it compiles). The file is a CommonJS module that exports a table of
functions, or a factory that takes the node's name and returns one, so
its closure holds that node's state:

```
module.exports = function (node) {
  let calls = 0;
  return {
    mix(x, y) { calls++; return ((x * 31) ^ y) >>> 0; },
    swap(p) { return { a: p.b, b: p.a }; },
    sum(xs) { return xs.reduce((s, x) => s + x, 0); },
  };
};
```

An integer arrives as a number (a decimal string past 2^53), a bool as a
boolean, a record as an object with its fields by name, and a tuple or
vector as an array. Results come back the same way and are checked
against the declared type. An extern constructor may return any value,
which is handed back as the handle argument. A JavaScript error is a
runtime error with its stack. In a payload function, the payload is
`{bytes, pos}`: `bytes` is a `Uint8Array` of the rest of the packet, and
`pos` is 0. A function called from a handler may change the bytes, put
another `Uint8Array` of any length in `bytes`, and set `pos` to where
the payload now starts in it: the payload is then `bytes` from `pos`. A
custom read sets `pos` to the number of bytes it consumed, or returns
`null` for a malformed packet.

**C modules** are linked into the compiled program; lcd.js and the web
IDE cannot run them. The compiler makes a header for each module
(`hashes.h`) with prototypes derived from the declarations (`uint32_t
hashes_mix(uint32_t x, uint32_t y);`, a record as `typedef struct {..}
hashes_pair;`, a vector as `lucid_arr_uint32_3` with fields `_0`, `_1`,
`_2`, and a `bool` as `uint8_t`). The module's C includes it, and a
definition that disagrees with its declaration is then a C compile
error. C that does not include it still builds, and is not checked.

- `lcd c -o dir` writes the header, copies the module's source beside
  `lucidprog.c`, and writes a makefile that compiles both.
- `lcd header prog.lcd` writes the headers alone, beside the file that
  declares each module, or in `-o dir`. It does not read the C sources,
  so a module's C can be written against its header before it exists.

**A module's C in a library.** A module may name a static library
where it would name a C source: `extern "libcodec.a";`, a path from the
file that declares the module. The application builds the library,
with its own makefile, include paths and defines. It holds the
module's functions, written against the header `lcd header` writes,
and what they call.

```
module codec {
  extern "libcodec.a";
  type msg = { uint8 kind; uint32 id; };
  extern parse msg decode(bitstring pkt);
}
```

```
codec.h: prog.lcd
	lcd header prog.lcd
libcodec.a: codec_glue.c codec.h $(DECODER_SRCS)
	cc -c -fPIC $(DECODER_FLAGS) codec_glue.c $(DECODER_SRCS)
	ar rcs $@ *.o
```

- Only a static library (`.a`) is linked. A `.so`, a `.dylib` or a `.o`
  is an error.
- The native `lcd run` links the library into the module, so its
  objects must be position-independent (`-fPIC`). With no library
  there, `lcd run` is an error.
- `lcd c -o dir` copies the library into `dir`, and the makefile links
  it from there. Where the library cannot be read, the C and the
  makefile are written all the same, and `lcd` names the file to put
  beside the makefile.
- A library is built for one kind of machine, so a directory of
  `lcd c -o` that has one builds on that kind of machine.
- `lcd` passes the library's C no include path and no defines, and
  links nothing but the library: a library that needs another library
  cannot say so.
- The header of such a module has a symbol whose name ends in a hash
  of the header's text (`lucid_built_against_codec_h_3fa9c2d1`). C that
  includes the header defines it, and the program refers to it. After
  the module's declarations change, a library not built again fails to
  link on that name, in `lcd run` and in the makefile's link.
- A module may name C sources and libraries together. The sources are
  compiled as above and linked before the libraries, so a source may
  call a library that knows nothing of the header.

An extern type is `typedef struct Acl_t_s *Acl_t;` in the header, the
module's C defines the struct, and the program constructs its globals
in `lucid_init()` before the first packet.

`lucid_rt.h` is the same for every program: `lcd runtime lucid_rt.h`
prints it, and `lcd c -o` and `lcd header` write it beside a module's
header, which includes it when the module takes a payload. It has the
payload's type and the shared-memory calls. C whose functions take and
return only integers, bools and the payload needs `lucid_rt.h` alone.

A payload is `lucid_bs {ptr, len, room}`: `len` bytes at `ptr`, in a
buffer with room for `room` bytes from `ptr`. Every function takes a
pointer to it:

```
// extern fun bool encode(bitstring pkt);
uint8_t codec_encode(lucid_bs *pkt) {
  static uint8_t tmp[2048];
  uint32_t n = encode_block(pkt->ptr, pkt->len, tmp, sizeof tmp);
  if (n == 0 || n > pkt->room) return 0;    // nothing changed
  memcpy(pkt->ptr, tmp, n);                 // the output, over the input
  pkt->len = n;
  return 1;
}
```

- Called from a handler, a function may set `len` to at most `room`,
  and move `ptr` forward within the payload, which drops the bytes
  before it. A function that changes neither has changed only bytes,
  or only read.
- A custom read advances `ptr` and shortens `len` by what it consumed,
  or calls `lucid_parse_error()`.

## Compiling to C

`lcd c prog.lcd` prints one node as a C program for Lucid's C backend,
choosing a packet driver with `--driver`: `rawsock` (raw sockets, the
default), `lpcap` (pcap files), or `dpdk`. `-o dir` writes `lucidprog.c`,
the runtime header, and a makefile. Use `--node name` for one node of a
multi-node program.

`--driver dpdk-multinode` compiles several nodes into one DPDK program:
every node that runs, or those of `--nodes a,b`. `-o dir` writes a C
file for each node (`node_<name>.c`), `lucidprog.c` for the process, a
header they share, and a makefile that builds them together. A wire
between two of the nodes is a queue inside the program. Every other
port is bound to a DPDK port when the program starts, with `--port
NODE.PORT:ID` after the EAL's arguments; `PORT` is the port's name or
number. Nothing is received on the DPDK port an `outport` is bound to
(under `dpdk` too). A node runs on the main core, or on the core `--core
NODE:LCORE` names, one of those given to the EAL with `-l`; the nodes
of a core take turns. A full queue drops what does not fit, and counts
it. An extern
module's C source is compiled once for the program, so the nodes share
what it keeps in statics.

A compiled program's external port may be bound, when the program
starts, to a ring in shared memory with another process at its other
end, in place of an interface or a DPDK port: `--ring-in PORT:PATH` for
what the program receives on the port and `--ring-out PORT:PATH` for
what it sends (under `dpdk-multinode`, `NODE.PORT:PATH`; not under
`lpcap`). A ring is a file, goes one way, and carries messages. A
message is what the program would send or receive on a wire, so an
event is its tag and then its parameters. Whichever process opens a
path first makes the ring, and the two may start in either order. The
other process uses `lucid_ring.h` (`lucid_open`, `lucid_send`,
`lucid_recv`), which `-o dir` writes beside the program and `lcd
runtime lucid_ring.h` prints. A program whose ports are all rings opens
no interface and needs no root. It drops, and counts, what it sends to
a full ring, and a message longer than its packet buffers hold (1600
bytes under `rawsock`, 2048 under the DPDK drivers, or the program's
`--frame-bytes`).

`--frame-bytes N` gives every packet buffer of the compiled program
room for N bytes of frame, from 256 to 65407, in place of the driver's
size (2048 under the DPDK drivers, 1600 under `rawsock` and `lpcap`).
It is the longest frame the program takes in, the longest message a
ring port carries, and what an extern may grow a payload within. Every
buffer has that size: under DPDK the pool is 8191 buffers for each
device port, about 270 MB a port at 32768 against 19 MB by default, and
a program that cannot get the memory says how much it needs when it
starts.

The C path does not require the Lucid subset below: per-port parsers,
drops anywhere in a handler, record and tuple event parameters, and
nested events (flattened first) all compile. Integers wider than 64 bits
have no C type and are rejected. Every event's fields must total whole
bytes, so prefer `uint8` to `bool` in data that travels in an event,
such as a table action's argument used with `tables.exact_install`.

A record's C type is `rec_` and its name (`key_t` becomes `rec_key_t`),
so a record may share a name with a C library type. A record that an
extern's signature uses, directly or through a field, keeps its written
name, since the extern's C code names it so (a module's records as
`module_name`).

To check compiled C against the interpreter, turn an input into per-port
pcaps with `lcd trace2pcap -o dir < prog.in`, run the program built with
the `lpcap` driver on them, run the interpreter on the same pcaps with
`lcd replay`, and compare the outputs with `lcd pcapcmp`.

## Compiling to Lucid

`lcd lucid prog.lcd` prints the program in Lucid, for one node of a
multi-node program with `--node name`. `--target tofino|c|switch`
(default `switch`) sets the width of a port number. The output compiles
with Lucid's interpreter, C compiler, and Tofino compiler, and the Lucid
Next interpreter is byte-compatible with Lucid's three targets. For
that, the program must stay in the *interop subset*:

- The program includes the framing library, `include <tofino_eth_base.lcd>;`,
  and sends its events through it: `fun generate =
  tofino_eth_base.generate_event;` and `fun generate_port =
  tofino_eth_base.generate_port_event;`, or calls of the library's functions.
  They put Lucid's Ethernet header (ethertype 666) in front of every
  tagged event the program generates, as Lucid does for its own
  background events. A sent value becomes a Lucid packet event and goes
  out as it is. A record header followed by an event, `(my_hdr, e)`, is
  sent as the header, `e`'s tag, and its fields, byte for byte as in the
  interpreter.
- `main` is the library's entry, with nothing before it: `parser main =
  tofino_eth_base.main;` (it dispatches events and drops everything
  else), or write `continue tofino_eth_base.start(next, pkt);` with the
  program's own parser `next(tofino_eth_base.eth_t eth, bitstring pkt)`
  for non-event packets. `next` may read and match events. The ports
  `main` reads are declared `: bitstring`.
- No `Port.set_parser`, no event-typed parameters (an event is nested
  only in a sent value `(my_hdr, e)`), no value sent to itself (a packet
  event to self is undefined in Lucid), no arithmetic in parsers, and
  `drop()` in a handler only as its last statement.

Event values in locals and function arguments, including ones built in
branches, and matches on them, compile to Lucid.

Each violation is reported with what to use instead. In the output,
every port is a `symbolic int` named after the port (`client_to_server`),
bound at deploy time. `lcd compile --manifest` lists each port's
symbolic name, its interpreter number, and its kind.
