usage: lcd <cmd> [-v] <file>
  cmds: parse   parse (expanding includes) and pretty-print
        check   report the program's errors: parse, resolve, type check, and every stage of
                compile below (not a target's own: c, lucid); --elab prints the program with
                inferred types; --types prints every expression with its type
        compile check, then lower: inline into the entry points (comptime values substituted,
                loops unrolled, one handler per comptime event argument), assign event tags,
                place handlers on nodes, check global access order; print the result
                --node <name>  print one leaf's program instead of the whole system
                --manifest     print the manifest (tags, ports, links) as JSON instead
                --flows        print, per link, the events sent over it and what the far end accepts
        ir      compile, then print one leaf's program in the lowered IR (--node <name> picks the leaf;
                --flatten after flattening nested events into first-order variants, as the C backend sees it)
        lucid   compile, then print one leaf's program in Lucid, for Lucid's own compilers
                (reference.md, "Compiling to Lucid"): --node <name> picks the leaf of a multi-node
                program; --target tofino|c|switch (default switch) sets the port width
        c       compile, then print one leaf's program in C (through Lucid's C backend):
                --node <name> picks the leaf; --driver rawsock|lpcap|dpdk (default rawsock);
                --driver dpdk-multinode puts several nodes in one DPDK program, a C file each:
                every node that runs, or those of --nodes a,b;
                -o <dir> writes the C file and its makefile there instead of printing
                (and, but for lpcap, lucid_ring.h, for a process at the other end of a ring port:
                the compiled program takes --ring-in PORT:PATH and --ring-out PORT:PATH)
        header  compile, then write the C header of each extern module that names a C source or a library
                (MODULE.h: its records and prototypes, as c -o writes it) and lucid_rt.h, beside the
                file that declares the module, or in -o <dir>; the C sources are not read, so a
                module's C can be written against its header before it exists
        trace2pcap  turn the JSON input on stdin into one pcap per port in -o <dir> (in_PORT.pcap)
                and ports.txt, the ports to bind; a compiled program and `replay` take them
        replay  interpret pcaps: --interface PORT:IN.pcap:OUT.pcap per port, as a compiled
                program with the pcap driver is run; --latency-ns N (default 600); prints to stdout;
                --auto-bind IN:OUT (patterns with %d) binds any other port the program sends to
        pcapcmp [--bytes|--count] a b  compare two pcaps (bytes and times; bytes only; record counts only); exit 1 at a difference
        stdlib  list the built-in library files (a program includes one as `include <f.lcd>;`);
                stdlib <f.lcd> prints one; stdlib -o <dir> writes them all there
        runtime list the C headers that are the same for every program (lucid_ring.h: the other end
                of a ring port; lucid_rt.h: the C of an extern module); runtime <f.h> prints one;
                runtime -o <dir> writes them all there
        run     compile, then interpret: JSON packets on stdin, JSON packets on stdout; a line is
                answered when it is read, so another process can drive the program through pipes
                --flatten runs the flattened program (nested events as variants; the output must not change)
                input lines: {"port": 1, "bytes": "0a0b0c"}            a packet
                             {"port": 1, "event": "ping", "args": [..]}  an event
                             {"port": 1, "value": {..}}                 a value, on a port typed with one
                             any line with "id": X is followed by {"idle": X} once it is handled
                             {"get": "hit_count"}                       print a global
                             {"set": "hit_count", "index": 0, "value": 3}  write a cell
                a multi-node program's lines name their node ("node": "a"; the program itself is "main") and may name a port
  -v    trace execution on stderr (run only)
  --elab  with check: print the elaborated program instead of a summary
  -I dir  also search dir for `include "f";` files (after the including file's directory)
  --frame-bytes N  with c: every packet buffer of the compiled program holds N bytes of frame (the
                default: 2048 under the DPDK drivers, 1600 under rawsock and lpcap; to 65407); it is the
                longest message a ring port takes, and what an extern may grow a payload within.
                with run and replay: an extern may leave a payload of at most N bytes, as it could there
  --js-externs  with run and replay: run an extern module's JavaScript sources even where its C
                ones could be loaded (the native lcd loads C sources by default; lcd.js cannot)
  --strict  with any command that compiles: checks that are not errors otherwise. One today: every
                node that takes packets from outside has a handler of Parse.failure (without one, a
                packet it cannot parse is dropped and counted: `run` and a compiled program print
                the count on stderr when they stop)
  as lcd.js (the JavaScript build from the playground page): node lcd.js <cmd> ..., the same in one file;
        node lcd.js mcp  serve the compiler to an agent client over MCP (JSON-RPC on stdin/stdout):
                tools lucid_check, lucid_run, lucid_compile, lucid_topology, lucid_examples; the docs
                and examples as resources; for Claude Code: claude mcp add lucid -- node /path/to/lcd.js mcp
