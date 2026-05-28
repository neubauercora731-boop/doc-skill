# Remote Runner Boundary

Web hosting environments such as Vercel are not ideal for arbitrary Python code
execution. A lab report workflow should separate the website from the execution
sandbox.

## Why Not Run Arbitrary Python In The Web Host

Typical web hosts have limits that conflict with real code execution:

- short request timeouts,
- limited CPU and memory,
- no stable writable workspace,
- missing system packages,
- limited browser or office-document support,
- security risk when running user-provided code near application credentials.

## Recommended Runner Model

Use an isolated runner service for real execution:

- containerized execution,
- no external network by default,
- CPU, memory, process, and time limits,
- small workspace populated only with task files,
- stdout, stderr, exit code, runtime, command, and warnings returned as data,
- document conversion handled in an isolated container when needed.

## Failure Handling

If the remote runner is unavailable:

1. return an environment failure,
2. do not invent run results,
3. keep generated code available,
4. explain that real execution evidence is missing,
5. prevent reports from claiming success until a real run exists.

## Credential Safety

Runner credentials must stay in server-only runtime configuration. They must not
be printed, embedded in examples, or copied into public skill packages.
