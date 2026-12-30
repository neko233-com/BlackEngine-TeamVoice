# TeamVoice maintainer contract

- Use official Wang 1.0.11, CWANG=0. Exact minimum BlackEngine >=0.5.0 is declared, not a qualification of later engine versions.
- Standalone package entry src/Lib.wang, no third-party dependency. Canonical PascalCase module aliases; use compiler-proved semantic refactors rather than global text substitution.
- Keep deterministic fixed-tick session/PCM16 frame/jitter behavior. Do not bind physical microphones, speakers, network, or user content in pure tests; explicit Unsupported is required without an actual provider.
- Verify strict ownership then the 14 existing @Test cases in Source/WBC/native, no backend fallback. Direct pure harness source/native stdout must match. Scope platform claims to actual results.
