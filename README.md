# RangeViewReceipt 1.0

[配布ZIPをダウンロード](./RangeViewReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語の説明（配布ZIP内: `README.ja.md`） · MIT · Offline CLI · Python standard library + optional JDK 21

Find the fewest permitted edits to a small, explicit Java TreeMap view migration. A map can show identical entries now and still disagree on whether a later write is legal or visible to its parent. Specify the schedule, what may change, and what must stay observable. The planner returns a replayable proposal, or withholds one.

## Five-minute example

In a live view covering keys 0 through 4, someone changed the upper end from exclusive to inclusive. The keys in the root are −2, 0, 1, 2, 4. The old pollLastEntry() removes 2. The migration removes 4 instead, including from the root. The sample contract locks the returned entry and surviving root entries. It offers just two choices: include 4, or exclude it.

From the extracted project directory (Python 3.10+; use an empty output directory):

    python3 range_view.py plan examples/exclusive-poll.json --output proposal.json
    python3 range_view.py check examples/exclusive-poll.json proposal.json
    python3 native_java.py examples/exclusive-poll.json proposal.json --output-dir replay

The first command emits a JSON report and a compact proposal file: repair, score [1,2]. One site changes; two snapshots change from the migration baseline. The selected result is [2,"C"]; key 4 remains in the root. The second command recomputes the optimum and compares the entire proposal. The third exercises a real Java TreeMap with the selected choices and rejects a model mismatch. It needs a full JDK 21 with its compiler module, on PATH as java. No pip, Maven, Gradle, node, API key or network is required.

Already-generated output is under walkthrough/. To replay without Python, even on a machine without this planner, take only the Java source and TSV files from walkthrough/java or replay:

    cd walkthrough/java
    java RangeProbe.java < native-input.tsv > actual.tsv
    cmp actual.tsv native-output.tsv

Commands use a POSIX shell; on Windows cmd.exe, use fc /b actual.tsv native-output.tsv for the last command. Native replay consumes the included protocol, not arbitrary Java source or JSON. Existing proposals/output directories are never intentionally overwritten by the CLI; shell redirection is your responsibility.

## Write a contract

Copy an example instead of writing from scratch. examples/index.json describes expected status, choices, scores and exhaustive assignment counts for all 36 fixtures.

- initial: unique integer-key/string-value pairs. probes: specific keys whose admissibility should be visible (including absent keys).
- ops: sequential, declared operations. Each has old (reference), current (migration baseline), allow (1–12 distinct candidate choices, including current), and must_succeed. The old choice need not be permitted. For a view creation, choose a view spec; otherwise choose a target handle. The step's kind, name, key and value are fixed, not repair candidates.
- A view names an earlier parent and is alias, reverse, sub, head or tail. Range bounds use a and include_a; sub also takes b and include_b. basis=api follows parent comparator order. basis=numeric treats a subrange as low to high, head as the numeric upper bound, tail as the numeric lower bound, even under descending order. Endpoints outside a parent's allowed range can fail. An excluded parent endpoint may be reused as an excluded endpoint, without admitting that key.
- storage=live shares the parent's backing map; copy makes a detached, unrestricted TreeMap preserving its comparator; copy-asc copies into a new natural-order TreeMap. Binding records the schedule label of the owning store. It is instrumentation metadata, not a Java object-identity introspection API.
- Read or mutate using list, get, contains, first/last, lower/floor/ceiling/higher, put/remove/clear, poll-first/poll-last. first/last use the nullable entry methods, not the throwing key methods. A failed range creation makes a missing handle; later calls to it report missing_view. The adapter maps out-of-range writes/invalid subviews to range_error.
- locks select step (0=initial), target (old or baseline), mode, and handle. result/all use the empty handle string. keys and entries preserve iteration order. domain checks only the declared probe keys; binding checks only the store label; view includes entries, admitted probes, direction and binding. all covers result plus all views. free is recorded but does not constrain. A required operation must succeed in both the reference and the selected schedule; the baseline can fail.

Try hidden-domain-change vs same-entries-domain-free to see why a lock over today's entries may miss a future error. Try root-update-propagates for a live/copy distinction; descending-head-inversion for the role of comparator order; conflicting-mixed-lock for an unsatisfiable contract.

## Results and limits

The search merges identical complete internal states at each step and keeps their best prefix. It minimizes edited sites, then the number of full snapshots changed from the baseline; final tie-breaker is canonical JSON of choices in schedule order. Equality observes only this declared schedule/snapshot model. This is a bounded decision aid, not a Java source transformation, performance benchmark, arbitrary comparator verifier or whole-program equivalence proof.

Exit 0: match (zero edits) or repair. Exit 2: hold (no admissible schedule) or hold_cap (budget exceeded; feasibility unknown). Exit 1: invalid input, failed verification or I/O error. No proposal is written for either hold. Search caps: 6,000 frontier states, 180,000 transitions, 8,000,000 estimated frontier weight, 64 operations, 16 handles including root. Up to 128 initial entries, 32 distinct probes, 1,024 locks, keys −10,000…10,000 and non-null ASCII/tab values up to 128 characters. Inputs capped at 5 MB. No arbitrary Java program execution, concurrency, custom comparison, mutating iterators, null keys/values or schema inference. No third-party tool comparison or user-demand validation is established by these tests.

## Reproduce verification

    python3 tests/release.py
    python3 tests/oracle.py

The release gate executes all 36 contracts through the real plan CLI. For each feasible one it validates the saved proposal using check, invokes Java via the native CLI, then executes the exported Java by itself and compares bytes. Negative checks cover tampering, overwrite refusal and invalid JSON. The separate finite-key-set oracle enumerates 11,333 complete assignments across 256 contracts; it checks traces and optimal choices independently. A dense boundary/descending suite contributes to 3,498 Java profiles, 18,451 snapshots (including each initial state), 47,393 per-handle observations and 370,521 domain probes. Profile counts may include repeated schedules; they are not unique code paths. A separate 60-site case (3^60 nominal assignments) visits 10,625 transitions and reaches 118 frontier states. Machine-readable results are in verification/.
