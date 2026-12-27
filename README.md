# Ninja Filter market snapshot pilot
Normalized public market estimates supplied by [poe.ninja](https://poe.ninja/)
through its [documented economy API](https://poe.ninja/docs/api).
This experimental feed contains only item estimates and league identifiers,
not trade listings, accounts, game automation, or application source.
One centralized worker uses conditional requests and an hourly refresh gate.
No guarantee of price accuracy, availability, complete item coverage, or uptime.
The client rejects stale or invalid snapshots. The app remains a private test build.
