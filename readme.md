Lucid Next playground
=====================

This web page (jsonch.github.io/lucid) hosts a javascript-based 
compiler, interpreter and IDE for Lucid Next, an experimental 
network programming language. Lucid Next grew out of Lucid (github.com/princetonuniversity/lucid) and compiles to it, but also has new 
syntax and language/compiler features that may  eventually roll 
into Lucid.

This site has a compiler to C or Lucid and interpreter all 
translated into javascript, so everything can run in the browser 
or be downloaded and run locally with minimal dependencies. 


The page
--------

There are 2 editor panes at the top, with tabs for files. Tabs 
can be dragged back and forth, closed with the x, and renamed. 
There are examples you can open in File > examples. 
You can also open local files with File -> open file or by dragging 
a lucid program into a pane. 

- `.lcd` files are Lucid source
- `.in` files are interpreter inputs
- `.js` and `.c` files are extern module source code

The selectors to the right of `Run` pick the program and input trace 
to use as input to the compiler or interpreter. 

- Run runs the interpreter on the input. Cmd/Ctrl+Enter is a hotkey for this
- Analyze and compile do static analysis and compilation to various targets


Analysis results go to the output pane's "output" tab. 

The output of Compile > c (raw socket) and c (dpdk) create one tab 
per generated C file, you can save them to your computer 
with File > save output. The tabs leave out the build files and 
`lucid_ring.h` (it is the same for every program).

Compile > download c (raw socket) .zip, download c (dpdk) .zip and 
download c (dpdk multi-node) .zip save everything `lcd c -o dir` 
writes as one archive: the C, the makefile (and `run.sh` for dpdk), 
`lucid_ring.h`, and the sources and generated headers of extern 
modules. Unzip it and run `make`. A multi-node program gets a folder 
per node; dpdk multi-node is one program of all the nodes.

The examples menu has various classes of examples to try. 
Libraries used in programs can be built in to the compiler, or 
point to other Lucid source files. Built-in libraries use the syntax 
`include <memops.lcd>;`, while relative libraries use a quoted include.

Not all programs compile to Lucid, there are a few restrictions. There are 
two examples to look at that compile to Lucid: source_counter and counter. 
These examples have a few commented-out lines that show how to get them 
to compile to Lucid. It's not too difficult. Put the commented lines 
in place of the `include <test_ports.lcd>;` line and then 
Compile > lucid (tofino) should work.

Interpreter input
-----------------

The input is one JSON object per line (`#` starts a comment):

    {"port": 1, "event": "count", "args": [1]}      an event on a port
    {"port": 5, "bytes": "0001 00 00000002 0000002a"} a raw packet
    {"get": "hits"}                                  read a global
    {"set": "hits", "index": 0, "value": 9}          write a global's cell
    {"time": 7500}                                   advance the clock
    {"node": "a", "port": "ctl", ...}                a line for one node of a multi-node program

Time in the interpreter is virtual: an event's timestamp is the clock 
at its node when it was dequeued for processing. Times are in 
nanoseconds. 

Downloading
-----------

File > download lcd.js lets you download the interpreter / compiler 
to your local host, to use with node, e.g., `node lcd.js --help`.

There is also an MCP server that you can start with `node lcd.js mcp` 
(tools lucid_check, lucid_run, lucid_compile, lucid_topology,
lucid_examples; the docs and these examples as resources).

Agents: start with llms.txt, which tells you how to get and
run the compiler, and write programs for it.
