# RadiusStack Session Simulator

RadiusStack Session Simulator is a portable Windows tool for simulating thousands of concurrent RADIUS sessions against RadiusStack. Use it to monitor how your server handles authentication and accounting load, compare results before and after tuning, and run repeatable soak tests.

## Getting started

1. Run `RadiusStackSessionSimulator.exe` on Windows x64. No installer is needed.
2. In RadiusStack, register the Windows machine's source IP as a RADIUS client (NAS) and configure a shared secret. Create the test users you want to simulate.
3. Enter your server address and credentials in the simulator. Start with a small workload, then increase the user count and watch the live counters alongside your RadiusStack server metrics.

## Settings

| Setting | What it does |
| --- | --- |
| **RADIUS host or private IP** | RadiusStack server address. Use a private IP, a hostname that resolves to a private address, or loopback. |
| **Auth port** | UDP port for authentication. Default: `1812`. |
| **Acct port** | UDP port for accounting. Default: `1813`. |
| **Timeout (s)** | How long to wait for a reply to each RADIUS request. |
| **NAS identifier** | Value sent in the `NAS-Identifier` attribute. This does not replace registering the client's source IP in RadiusStack. |
| **Shared secret** | Must match the secret configured for the RADIUS client in RadiusStack. |
| **Username (prefix if numbered)** | The test username, or the prefix to use when numbering is enabled. |
| **Password** | PAP password for the test user or numbered test users. |
| **Test mode** | **Authentication only** sends login requests. **Full sessions** also sends Accounting Start, Interim-Update, and Stop for accepted logins. |
| **Users / requests** | Number of login attempts per authentication-only job, or the target number of concurrent sessions in full-session mode. Range: `1`–`10,000`. |
| **Ramp (s)** | Spreads the initial user launches across this many seconds in each job. `0` adds no intentional spread; the simulator still limits its send rate. |
| **Total jobs** | How many times to run the same workload, one job after another. `1` runs once; `4` runs once plus three repeats. |
| **Session duration (s)** | How long each accepted session runs, measured from the start of that session. |
| **Interim (s; 0 = off)** | How often to send a session's accounting update. `0` disables interim updates. |
| **Replacement limit (s)** | How long each job runs when replacement sessions are enabled. When the limit is reached, the simulator stops opening sessions and sends Accounting Stop for those still active. |
| **Upload per user** | Simulated upload rate for each user. Enter decimal MB/min (for example, `50`) or bytes per second (for example, `1000 B/s`). |
| **Download per user** | Simulated download rate for each user, in the same units as upload. Both rates update RADIUS accounting octets and gigawords; they do not generate actual data traffic. |
| **Append 1, 2, … to username** | Turns a prefix such as `load-` into `load-1`, `load-2`, and so on. Create the matching users in RadiusStack with the configured test password. |
| **Replace ended sessions** | Starts new sessions as previous sessions end, up to the replacement limit. When off, each user gets one session attempt per job. |
| **Extra RADIUS attributes** | Use **Add attribute…** to select a supported attribute and set a fixed value or generate random letters or digits at a chosen length, where supported. Random values are generated when added and then reused. You can also enter `Name=value` manually, one per line. |

**Example:** The **5,000 / 5 h** preset sets up 5,000 numbered users, a two-minute ramp, five-hour sessions, 60-second interim updates, and 50 MB/min of simulated download per user.

## Profiles and results

- **Save local / Load local** lets you keep named profiles for different workloads. **Export / Import** moves profiles between machines as JSON. Saved and exported profiles include the password and shared secret in plaintext.
- **Activity log…** shows the latest report and opens the reports folder. Every run saves per-job settings, timings, peak sessions, authentication and accounting counts, timeouts, and errors. Reports do not include passwords or shared secrets.
- **Stop** lets the current job send its remaining Accounting Stops and cancels any queued jobs.

See [build and test instructions](windows/README.md#build-and-test) to build from source.
