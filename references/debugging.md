# Debugging protocol

Use for anything that errors, crashes, gives wrong output, hangs or is slow.
Report with the template in SKILL.md; CAUSE must state the mechanism.

## Steps
1. **Get the real error.** Exact text, exit code, file:line, from logs, stderr,
   stack traces or debug output. UI messages ("Request failed") hide the real
   error. Note when it happens: always, sometimes, after a specific action.
2. **Reproduce** with the smallest command or input. No repro = no proven fix.
   In CHAT mode, in the same reply: list the 3-5 most likely causes for this
   symptom from the families below, ranked, each with one cheap command or
   check the user can run and what result confirms or rules it out. Then ask
   for that output. Never reply with questions only.
3. **Isolate layers.** Test each one directly: inputs (args, env vars, config,
   file contents); the dependency alone (curl the API, run the query, import
   the library in a REPL); what the program actually sends and receives (print
   intermediate values, log the request). If A works alone but A+B fails, the
   bug is in the interface: compare what B sends with what A expects.
4. **Root cause.** Test hypotheses with the cheapest experiment that can
   *disprove* them. When behaviour surprises you, read the source (including
   installed packages); source beats docs and memory. Continue until you can
   say: "X does Y, but Z expects W, so it fails." Otherwise it is a guess.
5. **Fix the cause.** Prefer config over patching code you don't own; prefer a
   small patch over a workaround layer. Never fix by weakening security or the
   test (SKILL.md rules 5 and 8).
6. **Prove it.** Re-run the exact repro; it must pass. Test one realistic
   neighbouring case (another input, another endpoint, a larger file).

## Redaction
When logging requests, capturing traffic or printing config/env, mask
`Authorization`, `x-api-key`, cookies, tokens and passwords before showing or
saving them (keep the last 4 characters at most).

## Root-cause families (use as a hypothesis menu)
- Input/config: wrong value, wrong file loaded, one source overriding another.
- Auth/permissions: wrong credential or header style, expired token, missing rights.
- Interface mismatch: format, field names, null vs empty, encoding, API version.
- Environment: PATH, cwd, runtime version, OS/shell differences, line endings.
- State: stale cache, old process still running with old settings, partial install.
- Timing/concurrency: races, timeouts, ordering, retries.
- Resource limits: memory, disk, quotas, rate limits, file locks.
- Data shape: empty, unicode, timezones, huge values, unexpected types.

## Worked trace (copy this shape)
```
Symptom: `curl localhost:8080/api` -> 502.
H1 app is down? Test: `curl localhost:3000/health` -> 200. REJECTED.
H2 proxy targets wrong port? Test: nginx.conf has proxy_pass 127.0.0.1:3001;
   `ss -ltnp` shows the app on 3000. CONFIRMED.
Mechanism: nginx forwards to 3001, nothing listens there -> refused -> 502.
Fix: port -> 3000; `nginx -t` ok; reload.
Proof: same curl -> 200; neighbour `/api/users` -> 200. PASS.
```
