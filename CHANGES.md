3.8.0-prerelease
 * Jitter RNG core: add jent_selftest to the API, running the SHA3-256 and XDRBG-256 known answer tests of the conditioning component on their own. jent_entropy_init* has always run them at startup; a long-running consumer such as the ESDM has to repeat them periodically, which so far meant re-running the whole startup including its statistical tests. The call is reentrant - stack-local state only, no allocation, no blocking - so it can run in parallel with entropy collection. The verdict can be bound to an entropy collector instance: on failure that instance stops producing output until a later bound run passes, jent_read_entropy* returning the new JENT_ERR_SELFTEST error code in every mode of operation, not only under FIPS
 * Jitter RNG core: add the read-only accessors jent_entropy_collector_osr, _flags, _memsize, _health_failure, _reinitializations, _read_invocations, _bytes_output and _hashloops, the numbers jent_status reports without its JSON; the instance UUID getter is jent_entropy_collector_uuid
 * Jitter RNG core: add JENT_ERR_* definitions for all error codes returned by jent_read_entropy and jent_read_entropy_safe - the numeric values are unchanged
 * Jitter RNG core: drop the enhanced backtracking operation at the end of jent_read_entropy, which ran on insecure memory only. Since the XDRBG-256 conversion in 3.7.0 every generated output block consumes the state one-way - the retained successor state cannot reproduce data already returned - so the extra empty generate defended nothing the construction does not already guarantee, and secure and insecure memory now behave identically
 * Jitter RNG core: fix the monotonicity check of jent_entropy_init*, which could not detect a timer running backwards. It compared the reading a measurement ended on against prev_time - delta, a reconstruction from an unsigned delta that jent_measure_jitter has already divided by the common timer divisor - so the comparison reduced to "delta > 0", which the coarseness check had already established. It now compares the readings the two measurements actually ended on, and ENOMONOTONIC is reachable
 * Jitter RNG core: fix reporting of a permanent RCT failure during jent_entropy_init* - it was reported as EHEALTH instead of ERCT
 * Jitter RNG core: publish the process-wide state - the self test verdict, the common timer GCD, the forced internal timer, the configuration switch blocks and the memoized cache geometry - through atomic load and store (new arch/jitterentropy-arch-atomic.{c,h}) instead of plain access. The registered FIPS failure callback goes through them as well: it is not a latch, and two threads registering at once - or one registering while another generates from a collector that would call it - raced on a function pointer the reader then called. Every one of them is a latch or a memo whose racing writers agree on the value, so the effect was benign, but they were data races by the memory model and a thread sanitizer reported each of them. jent_entropy_init and jent_entropy_init_ex may now be called from several threads at once; the configuration calls (notime CPU, notime implementation, FIPS failure callback) still have to precede any concurrent use
 * Jitter RNG core: establish the common timer divisor per clock rather than per process. The platform clock and the counting thread of the internal timer have unrelated granularities, so whichever startup ran first imposed its divisor on the other - truncating the jitter out of the counting thread's deltas, or leaving the platform clock's un-normalized
 * Jitter RNG core: a startup asking for the internal timer on a single CPU or without a thread backend returns ENOTIME rather than EMEM and no longer forces the internal timer for the process, which left it unable to allocate any collector afterwards (issue #232)
 * Jitter RNG core: refuse a collector whose clock no startup has measured, rather than substituting a divisor of one for it. Only the instances that do the measuring - the startup's own collector and the raw noise recording - run without one
 * Health tests: the reallocation on a health test failure no longer carries the APT base and the lag history when it changed the clock - those are delta values of a noise source the replacement is not reading. The RCT priming is a cutoff rather than anything the old clock produced and is carried as before
 * Health tests: a FIPS or NTG.1 instance keeps its clock across that reallocation. The recovery could otherwise fall back to the internal timer, continuing as a different noise source and taking every instance allocated afterwards with it
 * Jitter RNG core: select every arch/ backend for a freestanding build. -ffreestanding is what says so, both GCC and Clang reporting it by setting __STDC_HOSTED__ to zero, from which jitterentropy.h now defines JENT_BAREMETAL for every backend rather than only the thread one - without which an EFI application compiled on Linux would reach for mmap(), mlock(), sysconf(), sched_getaffinity() and getrandom() on a machine that has none of them. Such a build expects six functions from its integrator: memcpy(), memset(), malloc(), free(), strlen() and snprintf()
 * Jitter RNG core: report the memory of a baremetal build as secure. There is no swap device to page it out to, no second process to read it and no core dump for it to land in, which is the ground the Linux kernel backend already claims it on, and jent_zfree() wipes it on release as everywhere else. JENT_FORCE_SECURE_MEM is therefore satisfied rather than ignored there, and the compliance modes that imply it get memory that answers for it
 * Tests: two additions to the fuzzing. tests/fuzz/fuzz-health.c drives the SP800-90B health tests over time stamps the fuzzer chooses - nothing there measures the machine, so it runs about a thousand times faster than the API harness and reaches the counters, windows and cutoff tables the search could not get to before. tests/fuzz/fuzz-api.c now clamps the hash loop field of the flags it hands the allocation: it multiplies the conditioning of every time delta, and left unclamped the coverage-guided search collapsed onto inputs that time out, measuring under one execution per second
 * Tests: tests/unit/unit-concurrency.c releases its threads from a starting gate rather than where pthread_create() put them, covers both jent_read_entropy* entry points and jent_selftest(), and adds a second test racing the process-wide FIPS failure callback registration against the compliance-mode collectors that close it - which is what found the unsynchronized store to that callback. A new -DENABLE_THREAD_SANITIZER=ON build runs the suite under the thread sanitizer
 * Tests: unit-concurrency runs the two clocks against each other, unit-gcd checks that a divisor established for one clock is not handed to the other, and unit-error that a compliance-mode instance is not moved to the other clock
 * Tests: the library now builds and runs with no operating system under it. tests/efi is an EFI application for x86_64 and aarch64 - firmware, one processor, no scheduler, no libc, no CSPRNG - which puts the default configuration, JENT_FORCE_FIPS and JENT_NTG1 through the same sequence of allocation, 32 bytes of generation and jent_status(), the two compliance modes being allowed to be refused by their health test cutoffs, and which checks that JENT_FORCE_INTERNAL_TIMER is rejected where no thread can run a counter; `nix build .#checks.x86_64-linux.efi-vm` and its efi-vm-aarch64 companion boot both under EDK2 and check what they say. Note for anyone porting to aarch64 without an operating system: GCC 10 and later default to -moutline-atomics there, which turns the one read-modify-write in arch/jitterentropy-arch-atomic.c into a call to a libgcc helper that a -nostdlib link does not have, so such a build needs -mno-outline-atomics as the kernel does
 * Health tests: extend the APT cutoff tables from osr 15 to JENT_MAX_OSR, which every other cutoff table already covered. Above osr 15 the APT used to reuse the osr 15 entry; under NTG.1, where that entry is not yet the 512 cap, this made the test tighter than the oversampling rate calls for. A build assertion now fails the compilation of any table that does not cover the full osr range
 * Health tests: implement the permanent failure of the lag predictor test, which was defined as JENT_LAG_FAILURE_PERMANENT but never raised. The cutoffs use alpha=2^-44, the square of the intermittent alpha, following the convention of the RCT and APT
 * Health tests: add jent_health_insert_timestamp to run the health tests over externally obtained time stamps, so a raw entropy recording can be judged by the very tests that judge the noise source at runtime. Internal rather than part of the API
 * Health tests: the health tests can now be tested themselves with tests/health/health.c - the induced failure testing SP800-90B validations require, driving every health test to both its intermittent and its permanent cutoff, and replaying a file of time stamps through them with --replay (issue #167)
 * Jitter RNG core: the JENT_FORCE_SECURE_MEM flag replaces the compile-time option JENT_CONF_RELAX_MLOCK: by default a collector is created even where its state cannot be locked; with the flag - implied in FIPS and NTG.1 mode, the system's FIPS mode included - the allocation fails. Secure memory is memory wiped on release, which every build provides; locking and core dump exclusion are extras of some backends, and jent_status names the backend in use (secureMemoryBackend). The memory access region holds no collector state and is no longer locked, which exceeded common lock quotas
 * Jitter RNG core: the JENT_HASHLOOP_* flags are renumbered - an ABI change, callers need a rebuild: JENT_HASHLOOP_1 had the same bits as no flag, so a build with another JENT_HASH_LOOP_DEFAULT ignored it. The field is now bits 23-26; value n selects 2^(n - 1) loops, 0 the default, and a field above the maximum is clamped
 * Jitter RNG core: refuse invalid arguments up front instead of failing somewhere in the startup: jent_entropy_init_ex returns EPROGERR for an osr above JENT_MAX_OSR, for memory access disabled in FIPS / NTG.1 mode and for JENT_DISABLE_INTERNAL_TIMER together with JENT_FORCE_INTERNAL_TIMER, and the allocation returns NULL for the contradicting flags, JENT_NTG1 with JENT_FORCE_INTERNAL_TIMER included. JENT_MIN_OSR and JENT_MAX_OSR are in jitterentropy.h so that a caller can check an osr beforehand. A zero-length read on a collector whose self test or health tests failed reports that failure
 * Jitter RNG core: jent_entropy_init*, jent_entropy_collector_alloc and jent_read_entropy wipe the stack they used in hosted builds, and a failed read wipes what earlier blocks had already copied into the caller's buffer. The SHA-3 state is part of the collector and the XDRBG-256 block is scratch in it rather than on the stack. Where the compiler takes -fzero-call-used-regs=used, every function clears the call-clobbered registers it used before returning
 * Jitter RNG core: without a CSPRNG, or before the kernel RNG is seeded, the instance UUID is a version 8 UUID derived with SHA3-256 from a process-wide counter and the time; jent_entropy_switch_notime_impl copies the handler at registration
 * Jitter RNG core: fixes to the startup, which fed readings that went backwards into the GCD analysis, counted the minimum variation in clock ticks rather than units of the divisor, stored the divisor before the startup passed, and left the self tests marked as run when the GCD self test failed; to the internal timer, whose 64-bit counter could be read torn on 32-bit targets and whose failed initialization was handed to its finalization; to a reinitialization of jent_read_entropy_safe during another one's startup, which lost counters; and to jent_status, which refused a buffer the document fit exactly. Without the internal timer, jent_entropy_set_notime_cpu and jent_entropy_switch_notime_impl return -EOPNOTSUPP
 * Jitter RNG core: every timed source refuses an optimized build, not only jitterentropy-base.c, and JENT_PRIVATE_COMPILE makes every internal function static, so that a private copy exports nothing
 * Health tests: the APT and the lag predictor restart at each stage of the FIPS / NTG.1 startup, which samples the memory access and the SHA-3 noise source in turn, and the stuck test primes its reference from the new source; the measurement that primes ->prev_time ahead of the startup and of each block no longer passes through the health tests
 * Health tests: the global cutoffs of the lag predictor are one above the binomial quantile, so the test fires at its alpha rather than slightly more often, and every cutoff table holds exactly JENT_MAX_OSR entries, an osr outside them being refused
 * Platforms: the FreeBSD kernel; lock-free 32-bit atomics are required; FIPS mode detection on Windows (the system policy) and with libgcrypt before it is started; the aarch64 counter on Apple platforms, the CPU count following the thread affinity on Windows, and the cache detection on Arm, for an L4 and under musl, the cache sizes being 64-bit. arch/android is removed
 * Linux kernel: the jitter_rng module - out of tree, through DKMS or built into the kernel - with /dev/jitterentropy, /dev/hwrng, crypto API, /proc/jitterentropy, debugfs raw sample and ioctl interfaces and a periodic self test; see linux_kernel/README.md and jitter_rng(4). Its debugfs interface records through jent_record_alloc, jent_record_prime, jent_record_sample and jent_record_free of libjitterentropy-record, its ioctls read the jent_entropy_collector_* accessors, and the raw collector of its recordings runs the conditioning self tests first
 * Linux kernel: libjitterentropy-kernel and the jitter_rng tool, user space access to the module's interfaces; CMake builds and installs them with ENABLE_KERNEL_LIB
 * Daemon: jitterentropy-rngd, which feeds the Jitter RNG into the Linux /dev/random, is part of this tree (taken from https://github.com/smuellerDD/jitterentropy-rngd at 1.3.3-prerelease) and links the library; CMake builds and installs it and its systemd unit with ENABLE_RNGD, make with ENABLE_RNGD=1, which installs its man page as well. New are --oneshot, --fips, --ntg1, --force-internal-timer and --disable-internal-timer, and --phase1 and --phase2 for its reseed schedule; a failed injection or reinitialization no longer ends the daemon, an empty entropy pool is topped up, and the unit no longer kills the daemon when the internal timer pins its thread
 * Daemon: a permanent health test failure of the Jitter RNG ends jitterentropy-rngd with exit status 2, with or without --exit-on-error, instead of re-initializing the Jitter RNG and injecting from a new instance whose health tests started afresh. The daemon's exit statuses are its own now rather than errnos, which differ per system and reach into the 128+n of signals: with --exit-on-error 3 for EIO, 4 for EINVAL, 5 for EPERM or EACCES, 1 for any other errno, so that a monitor can tell the permanent failure from those
 * Daemon: a failure of the injections that outlasts the retries is logged at any verbosity, once, as is their recovery. A daemon without --exit-on-error stayed up seeding nothing and said so only with -v
 * Daemon: an injection the kernel refuses no longer stays in memory until the next one, and the wipes before free and before an exit on a refused write hold under optimization
 * Daemon: --unprivileged on Linux writes to /dev/urandom in place of RNDADDENTROPY and RNDRESEEDCRNG and so needs no root, at startup and then periodically alone, every 10 minutes or as --interval says. No entropy is credited and no reseed requested
 * Daemon: a PID file the daemon may no longer remove is reported and emptied rather than left as it was; a first seed failing on a kernel that is not ready is retried every 5 seconds rather than on every wakeup; with --exit-on-error a write refused after the switch to --user exits with 5; the FreeBSD rc.d script starts after syslogd, as capability mode cannot connect to it later, and the Docker files grant IPC_LOCK for the memory lock of FIPS and NTG.1 mode
 * Daemon: on Linux, jitterentropy-rngd is not dumpable from its start, so that it leaves no core dump and takes no debugger short of CAP_SYS_PTRACE, sets no_new_privs and refuses memory turning executable. After the first seed, and with --oneshot before it, it drops every capability but CAP_SYS_ADMIN and CAP_IPC_LOCK; --generate keeps only the latter once its file is open. It builds against kernel headers without RNDRESEEDCRNG
 * Daemon: jitterentropy-rngd logs at any verbosity its schedule, the first seed, on Linux the kernel it met with the outcome of its first RNDRESEEDCRNG, the PID it detached as, a clean shutdown and the end of a successful --oneshot
 * Daemon: a failed first seed is retried every 5 seconds rather than at the next forced reseed, on the LRNG as well, a failed RNDRESEEDCRNG no longer undoes an injection the kernel took, and a detaching daemon returns only once nothing that can fail its start is left, with the exit status of a daemon that ended before
 * Daemon: on Linux, jitterentropy-rngd waits in ppoll(2) rather than pselect(2): with a raised RLIMIT_NOFILE and over 1020 descriptors left open by its parent, its own lay past FD_SETSIZE and overflowed the fd_sets on its stack
 * Daemon: an injection the kernel refuses no longer re-initializes the Jitter RNG, which keeps what its health tests raised; --status needs no root; a relative --pid or --device means the directory the daemon started in rather than /; a log whose reader went away no longer ends the daemon; and a capability drop or hardening the kernel refuses is logged at any verbosity
 * Daemon: --generate writes the given number of bytes of the Jitter RNG to stdout, or to the file of --output, raw or with --hex as hex digits, and exits without seeding the kernel, so that it needs neither root nor /dev/random
 * Daemon: standard input, output and error that are closed at startup are opened on /dev/null. /dev/random took the number of a closed stdout before, and the detaching daemon reopening stdout on /dev/null made it seed /dev/null from then on
 * Daemon: --interval on Linux as well, a seed every that many seconds as on the other systems: the alarm goes off that often in either phase and injects each time, regardless of the kernel's entropy estimate; it does not go with --phase1 and --phase2, and on a kernel with the LRNG, which reseeds by itself, it and they end the daemon at its start
 * Daemon: on Linux the alarm is a timerfd the daemon waits on along with /dev/random, instead of alarm(2) and SIGALRM: no signal handler, and the periods that pass while the daemon is busy count toward the forced reseed rather than getting lost
 * Daemon: --status prints the status document as jent_status() writes it, without the empty line that followed it
 * Daemon: with -vv the status document of the Jitter RNG is logged, a line per line, after its initialization at the start, after every re-initialization by the daemon and after every one the Jitter RNG makes itself to recover from an intermittent health test failure
 * Daemon: on Linux SIGUSR1 logs the status document of the Jitter RNG at any verbosity, read from a signalfd; the log on stdout is flushed after each message, so that it reaches the journal under systemd when it is written rather than when the buffer is full
 * Daemon: on Linux SIGUSR2 reseeds the kernel now - an injection and RNDRESEEDCRNG, with the LRNG, which reseeds by itself, the injection alone - read from the signalfd of SIGUSR1, its outcome logged at any verbosity
 * Daemon: SIGUSR1 and SIGUSR2 on FreeBSD, NetBSD, OpenBSD and macOS as well - the status, and a seed written to /dev/random now - blocked but while the daemon waits for the next seed, which they do not put off
 * Daemon: the PID file of --pid must be a regular file of the daemon's user with no other link, as the file of --output must be: a hard link planted in its place, which the daemon running as root truncated and overwrote with its PID, or a FIFO ends the start with 1 and stays untouched
 * Build: CMake 3.22 is the minimum version. The shared library exports the API of jitterentropy.h and nothing else (version.lds), so the undeclared jent_gcd_* exports of 3.7.0 are gone, and jitterentropy-base-user.h is no longer installed: callers of its helpers such as jent_get_nstime must provide their own
 * Build: new CMake options ENABLE_TOOLS, BUILD_TESTING, ENABLE_RECORDING, ENABLE_RNGD, MOCK_TIMER and the sanitizer, coverage and fuzzing options; the Makefile takes ENABLE_RECORDING=1 and ENABLE_RNGD=1
 * Build: the pkg-config file names -ljitterentropy in Libs for a static build as well, where only "pkg-config --static" printed it; the tools of a CMake install find the shared library through an rpath relative to themselves, and the macOS dylib names itself by its installed path
 * Build: MSVC Release, RelWithDebInfo and MinSizeRel builds no longer inline helpers into the timed noise loop - /O1, /O2 and /Ox become /Od and /Ob1-/Ob3 become /Ob0 - and /GL, /LTCG and CMAKE_INTERPROCEDURAL_OPTIMIZATION are refused
 * Build: jitterentropy-rngd alone - the CMake install component rngd is the daemon and its service file (cmake --install <dir> --component rngd), and make install-rngd builds and installs the daemon, its unit and its man page without ENABLE_RNGD=1. The default package of the nix flake has the daemon, and .#jitterentropy-rngd is the daemon alone, the library linked in
 * Tests: libjitterentropy-record, the raw noise recording as a library for recording where no tool can run - jent_record_raw into a file, jent_record_run as jitterentropy-hashtime's command line describes it, and jent_record_alloc and its siblings one delta at a time. It carries a private copy of the library, exports nothing else and links beside libjitterentropy; built with ENABLE_RECORDING, not for production
 * Tests: add the tools jitterentropy-cpuinfo and jitterentropy-flags, which encodes and decodes the flags word from the JENT_* macros; jitterentropy-hashtime, jitterentropy-osr and jitterentropy-rng share their option parsing, a repeated --max-mem or --hloopcnt replacing the field instead of or-ing into it
 * Tests: improved test support - unit tests for src/ and arch/ (make check without CMake), induced failure tests of the health tests, fuzzing, NixOS VM tests of the kernel module, and CI on more platforms, including an EFI application without an operating system
 * Tests: FORCE_NOTIME_NOISE_SOURCE of the user space recording scripts forces the internal timer, as its comment says; it passed --disable-internal-timer, so its recordings held the deltas of the hardware timer
 * Tests: NixOS VM tests of jitterentropy-rngd under its systemd unit and in the foreground, on the default kernel (the rngd check) and on Linux 6.18 with the LRNG v60 patch set of https://github.com/smuellerDD/lrng in place of random.c (rngd-lrng, its kernel .#lrng-kernel), where the daemon leaves the reseeding to the LRNG
 * Jitter RNG core: apply LLM code review -> add sanity checks
 * Jitter RNG core: add UUID generation and update status printing
 * Jitter RNG core: try to pin the timer thread to one CPU
 * Jitter RNG core: add Linux kernel support header files and conditionally compile support code that is already offered by the Linux kernel
 * ACVP testing: add test mode for XDRBG to allow successful testing of the XDRBG without adding a runtime security-critical interface

3.7.0
 * Add secure memory implementation for Linux and {Net,Open,Free}BSD, MacOS and Windows
 * Update supported CMake version to 3.10
 * doc: use Doxygen-style comments
 * NTG.1 compliance: Modify startup such that the memory access and SHA-3 loop are treated as independent noise sources which are sampled to collect at least 240 bits each before the first block of random numbers is released
 * Remove all code when JENT_CONF_DISABLE_LOOP_SHUFFLE is unset. This code is already discouraged for a long time. Now it is taken out for good.
 * If cache size cannot be detected from base system (e.g. virtualization), use the requested memory size.
 * Change the stuck test to always calculate the absolute values of the 2nd and 3rd discrete derivation of time.
 * Replace SHA3-256 output generation with XDRBG-256
 * Prune the jitterentropy.h header file of internal definitions and declarations which are moved to src/jitterentropy-internal.h. With that, jitterentropy.h only contains the API. This modification does not alter the Jitter RNG behavior at all.
 * Update secure storage memory implementation for libgcrypt and OpenSSL
 * Add API jent_status

3.6.3
 * Correct time stamp processing on AIX
 * Use high-resolution time stamp on Apple Silicon
 * GCD power-up test: consider OSR

3.6.2
 * Fix RCT re-initialization in jent_read_entropy_safe (thanks to Joshua Hill for pointing this out)
 * simplify test code
 * improve keyword portability

3.6.1
 * Add more test code
 * Add support for SunPRO compiler
 * Fix compilation on OpenBSD by replacing sed with tr
 * internal timer: Add support for Apple
 * Various small fixes to compilation to improve portability

3.6.0
 * Remove bi-modal behavior of conditioning function
 * Make jent_read_entropy_safe safer by retrying the health test
 * Move the version information to make them available at compile time

3.5.0
 * add distinction between intermittent and permanent health failure

 * add compile time option to allow configuring a mask to reduce the size of
   the time stamp used for the APT

3.4.1
 * add FIPS 140 hints to man page
 * simplify the test tool to search for optimal configurations
 * fix: jent_loop_shuffle: re-add setting the time that was lost with 3.4.0
 * enhancement: add ARM64 assembler code to read high-res timer

3.4.0
 * enhancement: add API call jent_set_fips_failure_callback as requested by Daniel Ojalvo
 * fix: Change the SHA-3 integration: The entropy pool is now a SHA-3 state.
It is filled with the time delta containing entropy and auxiliary data that does not contain entropy using a SHA update operation. The auxiliary data is calculated by a SHA-3 hashing of some varying state data. The time delta that contains entropy is measured about the SHA-3 hashing of the auxiliary data. This satisfies FIPS 140-3 IG D.K resolutions 4, 6, and 8.
 * enhancement: add CMake support by Andrew Hopkins

3.3.1
 * fix: bug fix in initialization logic by Vladis Dronov <vdronov@redhat.com>
 * fix: use __asm__ instead of asm to suit the C11 standard

3.3.0
 * add jent_get_cachesize if _SC_LEVEL1_DCACHE_SIZE is not defined
 * limit the memory buffer size allocated and allow caller to provide
   the means to provide a limit, too
 * fix: update man page
 * update README explaining how to handle entropy shortfall to make it consistent with the current code base

3.2.0
 * fix: add API call jent_read_entropy_safe to header file
 * enhancement: add jent_entropy_init_ex API call
 * enhancement: call jent_entropy_init_ex automatically when jent_entropy_collector_alloc_internal detects that no self test has yet been performed
 * test: provide jitterentropy-rng test tool allowing all options exported by the library to be invoked
 * fix: re-add check of time_backwards in power-on test
 * fix: silence static code analysis tool
 * test: add test for GCD
 * enhancement: add GCD selftest
 * fix: simplify memory management for SHA-3
 * enhancement: add random memory access (JENT_RANDOM_MEMACCESS)

3.1.0
 * Add link call to pthreads library as suggested by Mikhail Novosyolov
 * Add ENTROPY_SAFETY_FACTOR to apply consideration of asymptotically reaching
   full entropy following SP800-90C suggested by Joshua Hill
 * Add test for finding more entropy by changing the memory buffer size
   used for the memory access loop
 * Increase the memory buffer size to 512 kBytes per default based on
   measurements on systems with low entropy.
 * Add jent_ncpu() detecting the number of existing CPUs. Only when more than
   one CPU is in the system, the internal timer thread is started.
 * add GCD testing and analysis suggested by Joshua Hill
 * add fixes to APT suggested by Joshua Hill
 * add lag predictor health test suggested by Joshua Hill
 * add jent_read_entropy_safe API call
 * break up jitterentropy-base.c into various smaller code files

3.0.2
 * Small fixes suggested by Joshua Hill
 * Update the invocation of SHA-3: each loop iteration defined by the loop shuffle is a self-contained SHA-3 operation. Therefore, the conditioning information is always *one* SHA-3 operation with different time duration.
 * add JENT_CONF_DISABLE_LOOP_SHUFFLE config option allowing disabling of the shuffle operation
 * Use -O0

3.0.1
 * on older GCC versions use -fstack-protector as suggested by Warszawski,
   Diego
 * prevent creating the internal timer thread if a high-res hardware timer is
   found as reported by Lonnie Abelbeck

3.0.0
 * use RDTSC on x86 directly instead of clock_gettime
 * use SHA-3 instead of LFSR
 * add internal high-resolution timer support

2.2.0
 * SP800-90B compliance: Add RCT runtime health test
 * SP800-90B compliance: Add Chi-Squared runtime health test as a replacement
   for the adaptive proportion test
 * SP800-90B compliance: Increase initial entropy test to 1024 rounds
 * SP800-90B compliance: Invoke runtime health tests during initialization
 * remove FIPS 140-2 continuous self test (RCT covers the requirement as per
   FIPS 140-2 IG 9.8)
 * SP800-90B compliance: Do not mix stuck time deltas into entropy pool

2.1.2:
 * Add static library compilation thanks to Neil Horman
 * Initialize variable ec to satisfy valgrind as suggested by Steve Grubb
 * Add cross-compilation support suggested by Lonnie Abelbeck

2.1.1:
 * Fix implementation of mathematical properties.

2.1.0:
 * Convert all __[u|s][32|64] into [uint|int][32|64]_t
 * Remove all code protected by #if defined(__KERNEL__) && !defined(MODULE)
 * Add JENT_PRIVATE_COMPILE: Enable flag during compile when
   compiling a private copy of the Jitter RNG
 * Remove unused statistical test code
 * Add FIPS 140-2 continuous self test code
 * threshold for init-time stuck test configurable with JENT_STUCK_INIT_THRES
   during compile time

2.0.1:
 * Invocation of stuck test during initialization

2.0.0:
 * Replace the XOR folding of a time delta with an LFSR -- the use of an
   LFSR is mathematically more sound for the argument to maintain entropy

1.2.0:
 * Use constant time operation of jent_stir_pool to prevent leaking
   timing information about RNG.
 * Make it compile on 32 bit architectures

1.1.0:
 * start new numbering schema
 * update processing of bit that is deemed holding no entropy by heuristic:
   XOR it into pool without LFSR and bit rotation (reported and suggested
   by Kevin Fowler <kevpfowler@gmail.com>)

