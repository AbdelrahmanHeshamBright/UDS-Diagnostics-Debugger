# UDS Diagnostic Debugger Project Test Plan

**Source of requirements:** <mark style="background-color:#fff3bf">UDS Diagnostic Debugger Attached PDF</mark> **`(Spec PDF)`**

**Purpose:** Plan traceable verification of the *simulated ECU, UDS client, DBC support, request assistant, GUI, test sequencer, reports, and delivery criteria*. These are planned cases, not execution results.

> ## 1. Test Approach

- Unit tests cover `service handlers`, `NRC selection order`, `codecs`, `assistant parsing/fixing`, and `report generation`.
- Integration tests use two `python-can` virtual buses and the ISO-TP link at tester ID `0x7E0` and ECU ID `0x7E8`.
- GUI checks verify visible behavior and responsiveness while bus and sequencer work runs on worker threads.
- YAML cases run through both GUI and CLI. The final suite contains at least `30 cases`; the 36 cases below exceed that minimum.
- Capture raw request/response bytes, decoded result, elapsed time, trace, and requirement/test IDs. Compare byte-level protocol outcomes with the configured ECU behavior.
- Run positive and negative scenarios from a known reset state. For timing cases, use a controllable clock where practical and retain a real-time integration check.

> ## 2. Scope and Assumptions

Included: required UDS services, sessions, security, DID/DTC/routine behavior, NRC priority, pending responses and S3, fault injection, DBC loading/encoding/decoding and cyclic traffic, assistant corrections, GUI/sequencer/report, CLI exit status, and delivery acceptance checks.

- ***Excluded by the brief:*** flashing (`0x34/0x36/0x37`), `CAN FD`, `29-bit UDS diagnostic addressing`, `DoIP`, `multiple ECUs`, and `real hardware`. <font color=green>DBC messages may still use 29-bit CAN identifiers</font>.

The brief references detailed session/security algorithms, DID/DTC/routine definitions, NRC check order, exact timings, GUI layout, and a spec-defined minimum set of 20 test cases, but does not enumerate all those values in this attached file. Before implementation, obtain the supervisor-approved `ecu_config.json` values or confirmation of expected bytes for these items. Cases below assert exact values only where this PDF supplies them; remaining protocol expectations are config/spec-driven. The "20 of the spec PDF" test-case names are therefore represented by service coverage rather than fabricated names.

> ## 3. Requirement Traceability

| Requirement ID | Requirement from Attached PDF | Planned Cases | Document Source |
|:---:|---|:---:|:---:|
| SPEC-SES-01 | Supported sessions return positive responses | TC-01 | P.2, Scope and required features; P.4-P.5, M2 Simulated ECU |
| SPEC-SES-02 | Invalid session subfunction returns configured NRC | TC-02 | P.2, Scope and required features; P.4-P.5, M2 Simulated ECU |
| SPEC-SES-03 | Session prerequisites and transitions follow configuration | TC-03, TC-04 | P.2, Scope and required features; P.4-P.5, M2 Simulated ECU |
| SPEC-SES-04 | S3 expiry returns ECU to configured session | TC-13 | P.2, Scope and required features; P.4-P.5, M2 Simulated ECU |
| SPEC-SEC-01 | Security seed request works in permitted session | TC-05 | P.2-P.5, Scope and required features / M2 Simulated ECU / M5 Request assistant |
| SPEC-SEC-02 | Correct key unlocks security | TC-06 | P.2-P.5, Scope and required features / M2 Simulated ECU / M5 Request assistant |
| SPEC-SEC-03 | Key without seed returns NRC `0x24` | TC-07 | P.2-P.5, Scope and required features / M2 Simulated ECU / M5 Request assistant |
| SPEC-SEC-04 | Wrong key returns NRC `0x35` | TC-08 | P.2-P.5, Scope and required features / M2 Simulated ECU / M5 Request assistant |
| SPEC-SEC-05 | Attempt counter and 10-second lockout work | TC-09 | P.2-P.5, Scope and required features / M2 Simulated ECU / M5 Request assistant |
| SPEC-UDS-01 | TesterPresent and suppression behavior work | TC-10 | P.2, Scope and required features; P.4-P.5, M2 and M4 |
| SPEC-UDS-02 | UDS uses ISO-TP IDs `0x7E0` / `0x7E8` | TC-11 | P.2, Scope and required features; P.4-P.5, M2 and M4 |
| SPEC-UDS-03 | 20-byte echo transports correctly | TC-12 | P.2, Scope and required features; P.4-P.5, M2 and M4 |
| SPEC-DID-01 | Configured spec DIDs read and decode | TC-14 | P.2, Scope and required features; P.4-P.5, M2 and M4 |
| SPEC-DID-02 | Valid writable DID supports readback | TC-15 | P.2, Scope and required features; P.4-P.5, M2 and M4 |
| SPEC-DID-03 | Invalid DID write returns configured NRC | TC-16 | P.2, Scope and required features; P.4-P.5, M2 and M4 |
| SPEC-DTC-01 | DTCs and status bits decode correctly | TC-17 | P.2, Scope and required features; P.5, M2 and M4 |
| SPEC-DTC-02 | Clear DTC removes stored DTC state | TC-18 | P.2, Scope and required features; P.5, M2 and M4 |
| SPEC-RST-01 | Reset subfunctions produce configured state | TC-19 | P.2, Scope and required features; P.5, M2 Simulated ECU |
| SPEC-ROUT-01 | Configured routines complete successfully | TC-20 | P.2, Scope and required features; P.5, M2 Simulated ECU |
| SPEC-ROUT-02 | Invalid or unauthorized routine returns configured NRC | TC-21 | P.2, Scope and required features; P.5, M2 Simulated ECU |
| SPEC-NRC-01 | Dispatcher follows approved NRC check order | TC-22 | P.2, Scope and required features; P.4, M2 Simulated ECU |
| SPEC-NRC-02 | Every configured NRC is triggerable and logged | TC-23 | P.2, Scope and required features; P.4, M2 Simulated ECU |
| SPEC-TIME-01 | Client handles NRC `0x78` through P2* | TC-24 | P.2, Scope and required features; P.5, M4 UDS client |
| SPEC-TIME-02 | Client times out at configured deadline | TC-25 | P.2, Scope and required features; P.5, M4 UDS client |
| SPEC-LOG-01 | Request log records timing, bytes, and outcome | TC-26 | P.2, Scope and required features; P.4, M2 Simulated ECU |
| SPEC-FAULT-01 | Fault injection produces controlled failures | TC-27 | P.2, Scope and required features; P.5, M2 Simulated ECU |
| SPEC-DBC-01 | DBC loads messages and signal metadata | TC-28 | P.2-P.3, Scope and required features; P.5, M3 DBC support |
| SPEC-DBC-02 | Signals map to DIDs; length is ceil(bits/8) | TC-29 | P.2-P.3, Scope and required features; P.5, M3 DBC support |
| SPEC-DBC-03 | DBC DID raw values decode with scaling and labels | TC-30, TC-31 | P.2-P.3, Scope and required features; P.5, M3 DBC support |
| SPEC-DBC-04 | DBC writes enforce physical range; out-of-range returns `0x31` | TC-32 | P.2-P.3, Scope and required features; P.5, M3 DBC support |
| SPEC-DBC-05 | DBC messages send cyclically at configured/default interval | TC-33 | P.2-P.3, Scope and required features; P.5, M3 DBC support |
| SPEC-DBC-06 | Loader supports Intel, Motorola, signed, tables, comments, and multiplexing | TC-34 | P.2-P.3, Scope and required features; P.5, M3 DBC support |
| SPEC-DBC-07 | J1939 sample exposes both documented signals | TC-35 | P.2-P.3, Scope and required features; P.5, M3 DBC support |
| SPEC-DBC-08 | Monitor decodes DBC and labels ISO-TP frames | TC-36 | P.2, Scope and required features; P.6, M6 Debugger GUI |
| SPEC-AST-01 | Assistant parses loose input and blocks malformed requests | TC-37 | P.3, Mistake typed / ECU answer table; P.5, M5 Request assistant |
| SPEC-AST-02 | Assistant explains NRCs and predicts positive responses | TC-38 | P.3, Mistake typed / ECU answer table; P.5, M5 Request assistant |
| SPEC-AST-03 | Assistant proposes fixes and prerequisite steps | TC-39 | P.3, Mistake typed / ECU answer table; P.5, M5 Request assistant |
| SPEC-AST-04 | Assistant handles every listed mistake | TC-40 | P.3, Mistake typed / ECU answer table; P.5, M5 Request assistant |
| SPEC-CLI-01 | Client exposes service methods, results, decoders, and trace | TC-41 | P.2, Scope and required features; P.5, M4 UDS client |
| SPEC-CLI-02 | Console workflow completes diagnostic sequence | TC-42 | P.2, Scope and required features; P.5, M4 UDS client |
| SPEC-GUI-01 | Designer UI provides required panels and tabs | TC-43 | P.2, Scope and required features; P.6, M6 Debugger GUI |
| SPEC-GUI-02 | Worker-thread bus I/O keeps GUI responsive | TC-44 | P.2, Scope and required features; P.6, M6 Debugger GUI |
| SPEC-GUI-03 | GUI supports DBC, refresh, trace, settings, help, and errors | TC-45 | P.2, Scope and required features; P.6, M6 Debugger GUI |
| SPEC-SEQ-01 | YAML runner supports run, stop, progress, and results | TC-46 | P.2, Scope and required features; P.6, M7 Test sequencer and report |
| SPEC-SEQ-02 | HTML report includes summary, traceability, and failure traces | TC-47 | P.2, Scope and required features; P.6, M7 Test sequencer and report |
| SPEC-SEQ-03 | CLI exits zero only on all-pass; suite has 30+ cases | TC-48 | P.2, Scope and required features; P.6, M7 Test sequencer and report |
| SPEC-ACC-01 | Fresh install and startup work on Windows and Linux | TC-49 | P.13, Acceptance criteria; P.7, M8 Bug hunt |
| SPEC-ACC-02 | Suite and quality thresholds pass | TC-50 | P.13, Acceptance criteria; P.7, M8 Bug hunt |
| SPEC-ACC-03 | Injected defects are reported; missed defects gain tests | TC-51 | P.13, Acceptance criteria; P.7, M8 Bug hunt |

> ## 4. Planned Test Cases

| Test&nbsp;ID | Type / Priority | Setup and Action | Expected Result | Requirement | Document&nbsp;Source |
|:---:|:---:|---|---|:---:|:---:|
| TC-01 | ECU / P1 | Request each supported non-default session. | Positive `0x50` response includes configured timing. | SPEC-SES-01 | P.2, Scope and required features; P.4-P.5, M2 Simulated ECU |
| TC-02 | ECU negative / P1 | Send invalid subfunction `10 05`. | Receive `7F 10 12`. | SPEC-SES-02, SPEC-AST-04 | P.2, Scope and required features; P.4-P.5, M2 Simulated ECU; P.3, Mistake typed / ECU answer table; P.5, M5 Request assistant |
| TC-03 | ECU / P1 | Enter configured session; try a dependent service. | Transition and service access match configuration. | SPEC-SES-03 | P.2, Scope and required features; P.4-P.5, M2 Simulated ECU |
| TC-04 | ECU negative / P1 | Try session-dependent service in disallowed session. | Configured session NRC wins. | SPEC-SES-03, SPEC-NRC-01 | P.2, Scope and required features; P.4-P.5, M2 Simulated ECU; P.4, M2 Simulated ECU |
| TC-05 | ECU / P1 | In allowed session, request seed `27 01`. | Positive seed response is returned. | SPEC-SEC-01 | P.2-P.5, Scope and required features / M2 Simulated ECU / M5 Request assistant |
| TC-06 | ECU / P1 | Request seed, calculate key, send `27 02`. | Unlock succeeds; protected write is allowed. | SPEC-SEC-02 | P.2-P.5, Scope and required features / M2 Simulated ECU / M5 Request assistant |
| TC-07 | ECU negative / P1 | Send key `27 02` without seed. | Receive NRC `0x24`. | SPEC-SEC-03 | P.2-P.5, Scope and required features / M2 Simulated ECU / M5 Request assistant |
| TC-08 | ECU negative / P1 | Request seed, then send wrong key. | Receive NRC `0x35`; counter advances. | SPEC-SEC-04, SPEC-SEC-05 | P.2-P.5, Scope and required features / M2 Simulated ECU / M5 Request assistant |
| TC-09 | ECU timing / P1 | Reach failed-key threshold; retry before/after 10 s. | Locked during interval; available after 10 s. | SPEC-SEC-05 | P.2-P.5, Scope and required features / M2 Simulated ECU / M5 Request assistant |
| TC-10 | ECU / P2 | Send TesterPresent with/without suppress bit; run keepalive. | Suppression works; `3E 80` sent every 2 s. | SPEC-UDS-01 | P.2, Scope and required features; P.4-P.5, M2 and M4 |
| TC-11 | Integration / P1 | Send request over virtual CAN/ISO-TP. | IDs are `0x7E0`/`0x7E8`; payload reassembles. | SPEC-UDS-02 | P.2, Scope and required features; P.4-P.5, M2 and M4 |
| TC-12 | Integration / P1 | Exchange 20-byte echo payload. | Payload returns intact. | SPEC-UDS-03 | P.2, Scope and required features; P.4-P.5, M2 and M4 |
| TC-13 | Timing / P1 | Enter non-default session; stop keepalive past S3. | ECU returns to Default. | SPEC-SES-04 | P.2, Scope and required features; P.4-P.5, M2 Simulated ECU |
| TC-14 | ECU/client / P1 | Read and decode every configured spec DID. | Responses and decoded values match config. | SPEC-DID-01 | P.2, Scope and required features; P.4-P.5, M2 and M4 |
| TC-15 | ECU / P1 | Write valid value to writable DID; read it back. | Positive response; value persists. | SPEC-DID-02 | P.2, Scope and required features; P.4-P.5, M2 and M4 |
| TC-16 | ECU negative / P1 | Write invalid value to configured DID. | Configured NRC; state unchanged. | SPEC-DID-03 | P.2, Scope and required features; P.4-P.5, M2 and M4 |
| TC-17 | ECU/client / P1 | Seed DTCs with distinct status bits; read using `19`. | DTC bytes and decoded bits match config. | SPEC-DTC-01 | P.2, Scope and required features; P.5, M2 and M4 |
| TC-18 | ECU / P1 | Set DTC, clear using `14`, then read. | DTC is cleared as configured. | SPEC-DTC-02 | P.2, Scope and required features; P.5, M2 and M4 |
| TC-19 | ECU / P1 | Run each configured `11` reset subfunction. | Response and reset state match config. | SPEC-RST-01 | P.2, Scope and required features; P.5, M2 Simulated ECU |
| TC-20 | ECU / P1 | Run configured `31` routine with valid prerequisites. | Positive response and expected effect. | SPEC-ROUT-01 | P.2, Scope and required features; P.5, M2 Simulated ECU |
| TC-21 | ECU negative / P1 | Try invalid routine/subfunction and missing prerequisites. | Configured NRC is selected. | SPEC-ROUT-02, SPEC-NRC-01 | P.2, Scope and required features; P.5, M2 Simulated ECU; P.4, M2 Simulated ECU |
| TC-22 | ECU negative / P1 | Parameterize requests violating multiple dispatcher checks. | First applicable NRC follows approved order. | SPEC-NRC-01 | P.2, Scope and required features; P.4, M2 Simulated ECU |
| TC-23 | ECU/client / P1 | Trigger each configured NRC. | Exact NRC byte and name are logged. | SPEC-NRC-02 | P.2, Scope and required features; P.4, M2 Simulated ECU |
| TC-24 | Client / P1 | Run routine that returns pending `0x78`. | Client waits through P2* for final result. | SPEC-TIME-01 | P.2, Scope and required features; P.5, M4 UDS client |
| TC-25 | Client negative / P1 | Withhold final response past P2/P2*. | Client returns timeout with trace; no hang. | SPEC-TIME-02 | P.2, Scope and required features; P.5, M4 UDS client |
| TC-26 | Client / P2 | Run positive, negative, and timed-out requests. | Log includes duration, bytes, response, outcome. | SPEC-LOG-01 | P.2, Scope and required features; P.4, M2 Simulated ECU |
| TC-27 | ECU integration / P2 | Enable fault injection and issue targeted request. | Only intended response changes; normal behavior resumes. | SPEC-FAULT-01 | P.2, Scope and required features; P.5, M2 Simulated ECU |
| TC-28 | DBC / P1 | Load sample and another valid DBC. | Signal and message metadata loads. | SPEC-DBC-01 | P.2-P.3, Scope and required features; P.5, M3 DBC support |
| TC-29 | DBC/ECU / P1 | Map signals with and without `UDS_DID`. | Base/override DIDs and byte lengths are correct. | SPEC-DBC-02 | P.2-P.3, Scope and required features; P.5, M3 DBC support |
| TC-30 | DBC/ECU/client / P1 | Read DBC DID and decode factor, offset, and unit. | Raw ECU value becomes correct physical value. | SPEC-DBC-03 | P.2-P.3, Scope and required features; P.5, M3 DBC support |
| TC-31 | DBC/client / P2 | Decode signals with `VAL_` and `CM_`. | Labels/comments appear; numeric values remain correct. | SPEC-DBC-03, SPEC-DBC-06 | P.2-P.3, Scope and required features; P.5, M3 DBC support |
| TC-32 | DBC negative / P1 | Write min, max, and values just outside range. | Bounds pass; outside values return `0x31`. | SPEC-DBC-04 | P.2-P.3, Scope and required features; P.5, M3 DBC support |
| TC-33 | DBC/bus / P1 | Observe cyclic messages, including one without cycle setting. | Declared interval or 100 ms default; values change. | SPEC-DBC-05 | P.2-P.3, Scope and required features; P.5, M3 DBC support |
| TC-34 | DBC / P1 | Round-trip Intel, Motorola, signed, and multiplexed test signals. | Encoded values and mux branches decode correctly. | SPEC-DBC-06 | P.2-P.3, Scope and required features; P.5, M3 DBC support |
| TC-35 | DBC integration / P1 | Load sample; read EngineSpeed and decode sample signals. | Both signals match DBC scaling and values. | SPEC-DBC-07 | P.2-P.3, Scope and required features; P.5, M3 DBC support |
| TC-36 | GUI/DBC / P2 | Monitor 29-bit DBC and ISO-TP traffic. | DBC signals decode; ISO-TP frame types are labeled. | SPEC-DBC-08 | P.2, Scope and required features; P.6, M6 Debugger GUI |
| TC-37 | Assistant / P1 | Submit loose valid forms and malformed examples. | Valid input normalizes; typos are blocked before send. | SPEC-AST-01 | P.3, Mistake typed / ECU answer table; P.5, M5 Request assistant |
| TC-38 | Assistant / P1 | Request explanation and prediction for representative NRCs. | Explanation and expected positive response are correct. | SPEC-AST-02 | P.3, Mistake typed / ECU answer table; P.5, M5 Request assistant |
| TC-39 | Assistant integration / P1 | Invoke Fix & send with known session/security state. | Assistant runs prerequisites and corrected request successfully. | SPEC-AST-03 | P.3, Mistake typed / ECU answer table; P.5, M5 Request assistant |
| TC-40 | Assistant / P1 | Exercise each mistake-table row. | Every specified correction and explanation matches. | SPEC-AST-04 | P.3, Mistake typed / ECU answer table; P.5, M5 Request assistant |
| TC-41 | Client / P1 | Invoke service methods, `send_raw`, decoders, and callback. | API and result fields contain required data. | SPEC-CLI-01 | P.2, Scope and required features; P.5, M4 UDS client |
| TC-42 | End-to-end / P1 | Run documented console flow with virtual ECU and DBC. | Session, unlock, write/read, DTC, DBC read, reset succeed. | SPEC-CLI-02 | P.2, Scope and required features; P.5, M4 UDS client |
| TC-43 | GUI / P1 | Inspect app panels, tabs, and `.ui` sources. | Required Designer-based UI is present. | SPEC-GUI-01 | P.2, Scope and required features; P.6, M6 Debugger GUI |
| TC-44 | GUI/performance / P1 | Run suite and DBC traffic while using GUI. | GUI stays responsive; worker does not update widgets. | SPEC-GUI-02 | P.2, Scope and required features; P.6, M6 Debugger GUI |
| TC-45 | GUI / P2 | Check DBC load, refresh, trace, CSV, settings, F1, and error. | All listed GUI functions work; refresh is 500 ms. | SPEC-GUI-03 | P.2, Scope and required features; P.6, M6 Debugger GUI |
| TC-46 | Sequencer / P1 | Load YAML; run and stop a long case. | Progress/results update; stop works safely. | SPEC-SEQ-01 | P.2, Scope and required features; P.6, M7 Test sequencer and report |
| TC-47 | Reporting / P1 | Generate report containing pass, fail, and trace. | Summary, requirement links, and failure trace appear. | SPEC-SEQ-02 | P.2, Scope and required features; P.6, M7 Test sequencer and report |
| TC-48 | CLI/report / P1 | Run all-pass and failing suites; inspect case count/report. | 30+ cases; zero only on all-pass; report generated. | SPEC-SEQ-03 | P.2, Scope and required features; P.6, M7 Test sequencer and report |
| TC-49 | Install/platform / P1 | Install fresh clone and launch on Windows and Linux. | Documented install and startup succeed. | SPEC-ACC-01 | P.13, Acceptance criteria; P.7, M8 Bug hunt |
| TC-50 | Quality / P1 | Run suite, Ruff, Black check, and coverage. | All pass; coverage is at least 70% for ECU/client/DBC. | SPEC-ACC-02 | P.13, Acceptance criteria; P.7, M8 Bug hunt |
| TC-51 | Bug hunt / P1 | Run suite against injected defects and record findings. | At least two defects reported; missed defect gets regression test. | SPEC-ACC-03 | P.13, Acceptance criteria; P.7, M8 Bug hunt |

> ## 5. Entry and Exit Criteria

**Entry:** Supervisor-approved ECU configuration and protocol values are available; dependencies install; virtual CAN/ISO-TP link works; sample DBC is available; tests start from a known ECU state.

**Exit:** All planned P1 cases pass; the suite has at least `30 YAML cases` and passes through GUI and CLI; report has traceability and failure evidence; acceptance quality checks meet the stated thresholds; discovered defects are reported and regression-covered where required. Any unresolved failure is recorded with test ID and defect reference rather than marked as pass.
