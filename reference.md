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
- [Part 2: Structuring programs](#part-2-structuring-programs)
  - [Stages](#stages)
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
  generate_port(1, (eth, payload));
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
{"get": "seen"}                                               print a global
{"set": "seen", "index": 0, "value": 9}                       write an array cell
{"time": 7500}                                                advance the clock
{"config": {"latency_ns": 1000}}                              set the platform latency
```

A packet or an event arrives on a port of the program, named by its
number or its name (`"port": "inside"`): a line with no port, or with a
port the program does not declare, is an error. For an event line the
port is what `ingress_port()` returns in the handler. The library's test ports, 1 to 8, are there for a program
that includes them (below).

Packet bytes are hex in network order and may contain spaces. Event
arguments are given in order: a record as an object with its fields by
name, a comptime argument by name (`"args": ["seen", 3]`), and a nested
event as `{"event": "e", "args": [..]}`. An integer too large for a
machine integer is written as a string (`"0xffffffffffffffff"`).

Globals are named as in the lowered program (`lcd compile` shows it): an
array inside a global record or vector is `g_a` or `rows_1`.

The output is also one JSON object per line. Each `printf` prints
`{"print": "text"}` as it runs. Each packet sent with `generate_port`
prints its port, its event name, the decoded arguments, and the bytes,
or for a sent value, `{"port": 1, "value": [...], "bytes": "..."}`; a
declared port prints by name (`"port": "out"`). A `get` prints the
global's value. `lcd run -v` traces every parser, handler, read, and
generate on stderr, and says why a packet was dropped.

**Time.** Every node has a clock in nanoseconds, starting at 0, and an
event is stamped when its node dequeues it. A line may carry `"time": T`,
its arrival time: the clock advances to T, running whatever was due by
then (delayed events, recirculations), and then the line's event is
handled. If T is earlier than the clock, the event is handled at the
clock's value. A line without a time arrives after everything scheduled
so far, including self-generated events, so a program that never mentions
time needs none. A generated event leaves after the larger of its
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
| `T x = e;` | A top-level binding: a compile-time value, evaluated once when the program is checked. Usable in match patterns, as a vector length, and as a comptime argument. See [Stages](#stages). |
| `type t = { T f; ... };` | A record type, packed on the wire with no padding. Cannot contain bitstrings. A record containing functions, globals, or `comptime` fields is a comptime record. |
| `type t = T;` | A type alias. |
| `global T x = e;` | Persistent state. `T` must be a global type such as `IntArray.t`, or a record or vector containing one. The initializer runs once, at compile time, and may allocate. See [Globals and constructors](#globals-and-constructors). |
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
| `port p : T;` | What the port carries: `event{a, b}`, `event`, `bitstring`, or `(T1, .., bitstring)`. See [Nodes and wires](#nodes-and-wires). |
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
- `ExactTable.t<<K, I, M, R>>`, `TernaryTable.t<<K, I, M, R>>`: match tables. See [Tables and actions](#tables-and-actions).
- `action<<I, M, R>>`: the type of a table action.
- `fun<<T1, T2>>`, `parser<<...>>`, `handle<<...>>`: the types of function-likes, for parameters.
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
port are errors, and `Port.to_int` and `Port.of_int` convert between a
port and its `uint16` number.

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

Ports are numbered from 1, in declaration order. A port may be named by
that number where a name is not at hand: an integer literal in
`generate_port` (`generate_port(1, e)`; a literal that is no declared
port's number is an error), a comparison with
`Port.to_int(ingress_port())`, a number in an input file. A send to a
computed port (`Port.of_int(x)`) that is none of the program's sends
nothing. A vector may be built from ports already declared: `port[2]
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
`generate_port(2, e)` sends, `generate(e)` recirculates. `include
<test_byte_ports.lcd>;` gives the same ports carrying bytes, for a
program with a `parser main` or one that sends packets. An element of a
vector of ports prints as `"test_ports_0"` in the output; an input may
name it that way, as `"test_ports[0]"`, or by its number. A program that
includes neither and declares no ports has none: a send to a port, a
`generate(e)`, or an input line is then an error that says so.

**What a port carries, and entry parsers.** A port may say what is sent
on it: `external port p : bitstring;` (bytes), `: event{a, b}` or `:
event` (events), `: (T1, .., bitstring)` (values in front of bytes).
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
then either match it right away or pass it straight to a continue. An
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
member not named needs one. In a parser the `_` arm may only drop, since
an event it does not name cannot be parsed. An inner event is its
event's last field: name it (it cannot be `_`), then match it inside the
arm or pass it to a continue. A payload (a `bitstring` field) bound in
a pattern is the rest of the packet, and the parser may go on reading
from it: `| wrap(x, pl) -> { hdr_t h = read(pl); ... }`.

Passed straight to a continue, as in `continue recv_from(7, e);`, the
event is accepted whichever member of its set it is (for bare `event`,
any event this node handles). `continue dispatch_event(pkt)` is the same
as reading an event and matching it with an arm per handled event.

A packet that is too short for what the parser reads, that carries an
unknown event tag, or whose inner event is outside its parameter's set,
is dropped.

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
| `generate_port(p, e)` | handlers, functions | Serialize event `e` (its tag, then its fields) and send it out of port `p`. `e` may also be a value, sent with no tag: see below. |
| `generate(e)` | handlers, functions | Serialize event `e` (or a value) and send it to this switch's recirc port (`recirc port r;`), where it arrives after the current packet. |
| `drop()` | anywhere | Stop processing this packet. |
| `ingress_port()` | anywhere | The port the current packet arrived on. |
| `Sys.time48()`, `Sys.time32()` | handlers, functions | The current event's timestamp in nanoseconds (48 bits, or the low 32). Every read during one event sees the same value. |
| `Event.delay(e, d)` | handlers, functions | Event `e`, sent `d` nanoseconds (32 bits) after the generate that sends it. Only on an event a generate sends directly, never on one nested in another. |
| `printf("fmt", args...)` | handlers, functions | Interpreter output: `%d` an integer, `%b` a boolean, `%%` a percent sign. A string literal can only be a printf argument. |
| `Port.to_int(p)`, `Port.of_int(n)` | anywhere | A port's number as a `uint16`, and back. |
| `IntArray.create(n)` | top-level initializers | A new array of `n` zeroed cells; `n` is comptime. |
| `IntArray.get(a, i)`, `IntArray.set(a, i, v)` | handlers, functions | Read or write a cell. |
| `IntArray.setm(a, i, f, x)` | handlers, functions | `a[i] = f(a[i], x)`, for a memop `f`. |
| `IntArray.getm(a, i, f, x)` | handlers, functions | `f(a[i], x)`, leaving the cell unchanged. |
| `IntArray.update(a, i, fget, x, fset, y)` | handlers, functions | Returns `fget(a[i], x)` and sets `a[i] = fset(a[i], y)`, both on the old value. |
| `ExactTable.create(n, [actions], default, arg)` | top-level initializers | A table of `n` entries. Likewise `TernaryTable.create`. |
| `ExactTable.lookup(t, key, marg)` | handlers, functions | Run the first matching entry, or the default. Likewise `TernaryTable.lookup`. |
| `ExactTable.install(t, key, acn, iarg)` | handlers, functions | Append an entry, unless one is already there with the same key (and mask). `TernaryTable.install(t, key, mask, acn, iarg)` also takes a mask. |
| `ExactTable.update(t, key, acn, iarg)` | handlers, functions | Replace the entry's action and argument; nothing if there is no such entry. `TernaryTable.update(t, key, mask, acn, iarg)` also takes a mask. |
| `ExactTable.remove(t, key)` | handlers, functions | Take the entry out; nothing if there is no such entry. `TernaryTable.remove(t, key, mask)` also takes a mask. |
| `IntArray.create_shared(id, n)`, `IntArray.open_shared(id, n)` | top-level initializers | An array shared between nodes. Tables have the same pair. See [Externs](#externs). |

Every builtin is also available by its module name (`Sys.generate`,
`Sys.drop`, and so on). A declaration named `generate` shadows the bare
name but never `Sys.generate`.

**Sending values.** `generate_port(p, v)` with `v` not an event sends
`v`'s bytes with no tag, as a packet looks on a wire. A tuple sends its
elements in order: `generate_port(1, (eth, ip, payload))` sends two
headers and then the payload, and `(hdr, e)` sends the header and then
event `e`'s tag and fields. A value may hold integers, booleans, records,
tuples, and vectors, and may end in an event or a `bitstring`; the rest
must total whole bytes. A port cannot be sent (send `Port.to_int(p)`).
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

# Part 2: Structuring programs

## Stages

A program has two stages. *Comptime* is when it is compiled: every
top-level binding is evaluated once, in declaration order, and every
function and parser is inlined into `main` and the handlers. *Runtime*
is when packets flow.

Every binding (a parameter, local, record field, or function result)
belongs to one stage. Functions and globals have no runtime form, so a
binding of such a type is always comptime. Any other binding is runtime
unless marked `comptime`. Top-level bindings are comptime without a
marker. A parameter whose type is a type variable (`'c x`) is runtime
unless marked, so it cannot receive a function or a global, or a record
holding one: write `comptime 'c x` for that.

```
uint32 K = 4;                                   // a top-level binding: comptime
fun void f(comptime uint32 n, uint32 x) {..}    // one copy of f per value of n
comptime uint32 next = n + 1;                   // a comptime local
type cfg_t = { comptime uint32 slot; fun<<port, eth_t, bitstring>> send; };
```

A comptime binding must be given a *comptime expression*: a literal; the
name of a function, global, or top-level binding; a comptime parameter
or local; arithmetic on those; or a tuple or record built from them. A
comptime local is never assigned. A record with a function, a global, or
a `comptime` field is a comptime record, so all its fields are comptime.
Comptime values never reach the wire.

A function can return a comptime value, and a call of it is then a
comptime expression that the compiler folds to its value. The function
must return that value on comptime control flow, since a global chosen by
a packet field could not be substituted.

```
comptime fun uint32 plus(uint32 x, uint32 y) { return x + y; }
uint32 K = plus(1, 2);
fun IntArray.t pick(comptime bool second) { if (second) { return b; } else { return a; } }
IntArray.t arr = pick(false);                  // arr is the global a
```

A `comptime fun` like `plus` has no runtime part at all. The compiler
evaluates its calls during type checking, so `K` can size a vector or
bound a loop (`uint32[K] v`, `for (i < K)`). A top-level initializer may
only call such functions. A function with a runtime parameter that
returns a comptime value, like `pick`, is folded only when it is inlined,
so its result can be used as a value but not in a type. `fun comptime T
f(..)` marks only the result as comptime.

`lcd compile` shows the result of inlining: nothing comptime remains.
Handlers are the exception, since an event is generated asynchronously.
An event with a comptime parameter becomes a separate event, with its
own tag and handler copy, for each value it is used with, and an event
with an `auto` parameter does the same for each type it is given. Such
an event is a *family*. Its copies are numbered (`getResult__1`,
`getResult__2`), and `lcd compile --manifest` lists each copy under
`"instances"` with its event, tag, comptime values, and types. A family
cannot have a fixed `@tag`. An input line injects a copy by naming the
event and its comptime arguments (`"args": ["seen", 3]`), or by the
copy's own name (`"event": "getResult__2"`), which is how to inject a
copy made for a type.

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

  fun void bump(t x, uint32 i) {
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

  event process(send_t send, underlay_t under, ip_t ip, bitstring payload);

  parser start(send_t send, underlay_t under, bitstring pkt) {
    ip_t ip = read(pkt);
    continue process(send, under, ip, pkt);
  }

  handle process(send_t send, underlay_t under, ip_t ip, bitstring payload) {
    send(1, (under, ip), payload);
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

  event process(ctx_t ctx, eth_t eth, uint32 idx, bitstring pl);

  handle process(ctx_t ctx, eth_t eth, uint32 idx, bitstring pl) {
    IntArray.setm(ctx.counts, idx, memops.incr, 1);
    ctx.send(1, eth, pl);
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
| `port p : T;` | what the port carries: events, bytes, or values in front of bytes |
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
| `(T1, .., bitstring)` | values, then bytes | the port's parser `f(T1 x1, .., bitstring pkt)` |

Other facts:

- `port[n] ps;` declares a vector of ports. It takes a direction,
  `external`, and a type like any port.
- Ports are numbered from 1 in declaration order. `Port.to_int(p)`
  gives the number, and `Port.of_int(n)` is the node's port `n`.
- A port cannot be a run-time field of an event. Send its number.
- `generate(e)` sends to the node's recirc port. A node may have
  several recirc ports; `generate(e)` requires exactly one.

## Receiving

A port's type determines how the node reads what arrives on it.

- **Event port.** The handler for the arriving event runs. An event
  port takes no parser.
- **Any other port.** One parser reads it, and the parser's parameters
  are the port's type. `Port.set_parser(p, f);` sets it. For a tuple
  type, the values in front of the bytes are read before the parser
  starts and passed as its leading arguments.
- **`parser main(bitstring pkt)`** is the parser of every `bitstring`
  port that has no parser of its own.

Two errors follow from this: a `bitstring` port with no parser in a
node with no `main`, and a `main` in a node whose receiving ports all
carry events.

## Sending

`generate_port(p, v)` sends `v` on an outport or a `port`. The compiler
checks `v` against the port's type:

- on an event port, an event in the port's set;
- on a tuple port, a value of that tuple type;
- on a `bitstring` port, anything that can be serialized: an event (its
  tag and fields), or a value. A value is an integer, a boolean, a
  record, or a tuple or vector of those, and may end in a `bitstring`
  or an event.

A send to a port chosen at run time (`ingress_port()`,
`Port.of_int(n)`) is not checked. If that port is an inport, or is no
port of the node, nothing is sent.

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
| `event{..}`, `event`, or a tuple | `bitstring` | ok |
| `bitstring` | `event{..}`, `event`, or a tuple | error: the bytes may have any shape |
| a tuple | the same tuple | ok; a different tuple is an error |

Equivalently, the types are ordered, and the sender's type must be at
or below the receiver's:

```
event{a}  ⊆  event{a, b}  ⊆  event  ⊆  bitstring
(T1, .., bitstring)       ⊆  bitstring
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
- the modules of the nodes around it, including the program's;
- the ports of the nodes directly inside it.

It sees nothing else: no global, port, function or constant of a node
around it, and nothing of a sibling.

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
    event scan(IntArray.t a, uint32 i) { IntArray.set(a, i, 0); if (i < 3) { generate(scan(a, i + 1)); } }
  }
  node x {
    external inport ctl;
    recirc port r;
    global IntArray.t tbl = IntArray.create(4);
    handle lib.scan = lib.scan;
    event start() { generate(lib.scan(tbl, 0)); }
  }
  ```

- **No handler.** An event that arrives at a node with no handler for
  it is dropped. It is a compile error for a node to send itself an
  event it has no handler for, or for its parser to continue to one.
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
| scope | a name of a node around this one that is not in a module; a name inside a sibling; anything but a port of an inner node; a module referring to a global or port other than through an argument |
| direction | a send on an inport, or into an inner outport; a parser on an outport, or on an inner inport; `->` not from an outport to an inport; `<->` or forwarding between ports of different direction; a `recirc inport` or `outport` |
| connection | a port with nothing on its other side, or two things; a wire or a forward to an external or recirc port; a port forwarded twice |
| types | a send that is not of its port's type; a wire whose sender's type is not at or below its receiver's; forwarding between ports of different types |
| reading | a parser on an event port; a parser whose parameters are not its port's type; a `bitstring` port in a node with no `main` and no parser for it; a `main` beside event ports with no `bitstring` port to read; a tuple-typed port with no parser; a parser set on a forwarded port |
| handlers | two handlers for one event in a node; `handle m.e = m.e;` for an event whose module declares no handler; an event carrying another node's port or global sent to a node whose handler uses it |
| self-sends | `generate(e)` in a node with no recirc port, or with several; a node sending itself an event it has no handler for, or its parser continuing to one |
| per program | a send to a literal number that is no port of the node; a global used twice on a path, or out of declaration order |

Not checked: a send to a port chosen at run time, and what arrives on
an external port.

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
| `lcd compile --manifest` | JSON: tags; each program's ports (name, number, kind, direction, declared name) and globals; the connections; the external ports |
| `lcd compile --flows` | per wire, the events sent and what the far end accepts |
| `lcd ir --node n`, `lcd c --node n`, `lcd lucid --node n` | one program in the IR, in C, in Lucid |

## Limits

- Each node that runs is its own program. A node with nodes inside it
  is a separate program from them, and a packet passed between them
  crosses a wire.
- A node is written once and is one node; there are no node templates.
- A `port` carries the same type in both directions. For different
  types each way, use an `inport` and an `outport`.
- A port chosen at run time is a number. A send through it is not
  type-checked.
- `include` is not supported inside a node.
- A parser cannot `continue e;` for an event it has read into a
  variable; it matches the event and continues to each case.

Two nodes can attach to one array or table by an id
(`IntArray.create_shared`, `open_shared`, extern openers). Each node's
global is its own; the storage is shared at run time.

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

**Payloads.** An `extern fun` with a `bitstring` parameter is a
transform: called from a handler, it gets the rest of the packet and may
change its bytes in place, but not its length. A generate afterwards
sends the changed bytes, and a transform after a generate has already
sent the payload is an error. An `extern parse` is a custom read, for a
header the language cannot describe: `vx.hdr h = vx.read_hdr(pkt);`
hands the extern the packet at the cursor, and the extern advances the
cursor by what it consumed or reports a malformed packet, which is
dropped. Both start on a byte boundary: the event parameters before a
payload, and the reads before a custom read, must total whole bytes.

```
module vx {
  extern "vxlan.js";
  type hdr = { uint8 flags; uint32 vni; };
  extern parse hdr read_hdr(bitstring pkt);
  extern fun void xor_payload(bitstring pkt, uint8 key);
}
parser main(bitstring pkt) { eth_t eth = read(pkt); vx.hdr h = vx.read_hdr(pkt); continue tunneled(eth, h, pkt); }
handle tunneled(eth_t eth, vx.hdr h, bitstring payload) { vx.xor_payload(payload, 0x55); generate_port(2, (eth, h, payload)); }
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
a custom read sets `pos` to the number of bytes it consumed, or returns
`null` for a malformed packet.

**C modules** are linked into the compiled program; lcd.js and the web
IDE cannot run them. `lcd c -o dir` writes a header (`hashes.h`) with
prototypes derived from the declarations (`uint32_t hashes_mix(uint32_t
x, uint32_t y);`, a record as `typedef struct {..} hashes_pair;`, a
vector as `lucid_arr_uint32_3` with fields `_0`, `_1`, `_2`, and a
`bool` as `uint8_t`), copies the module's source beside `lucidprog.c`,
and writes a makefile that compiles both. A definition that disagrees
with its declaration is a C compile error. An extern type is `typedef
struct Acl_t_s *Acl_t;` in the header, the module's C defines the
struct, and the program constructs its globals in `lucid_init()` before
the first packet. A payload is `lucid_bs {ptr, len}`: by value for a
transform, and by pointer for a custom read, which advances `ptr` and
`len` or calls `lucid_parse_error()`.

## Compiling to C

`lcd c prog.lcd` prints one node as a C program for Lucid's C backend,
choosing a packet driver with `--driver`: `rawsock` (raw sockets, the
default), `lpcap` (pcap files), or `dpdk`. `-o dir` writes `lucidprog.c`,
the runtime header, and a makefile. Use `--node name` for one node of a
multi-node program.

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
