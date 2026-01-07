# Subscription-Amnesia-Accountability-System

The **Subscription-Amnesia-Accountability-System** is a Clarity-based smart contract suite designed to keep you honest about all the "free trials" you forgot to cancel.

It focuses on two painful realities:

1. You are still paying for streaming services you have not used in months.
2. Cancelling those services usually means fighting through a maze of dark patterns.

This project uses two separate smart contracts to model both problems:

- **`card-statement-dread-aggregator`** – tracks subscription reports and aggregates how many services are quietly draining funds after months of inactivity.
- **`cancellation-friction-simulator`** – captures crowd-sourced reports of how painful it is to cancel each service and turns them into a simple friction index.

## High-level design

The system is intentionally simple and self-contained:

- Each contract is responsible for its own domain logic.
- There are **no cross-contract calls** and **no trait usage**, to keep deployment and reasoning straightforward.
- All state lives on-chain in Clarity data structures (maps and data variables).
- Users interact with the contracts directly from their own principals.

### card-statement-dread-aggregator

This contract models the subscriptions that quietly live on your card statement.

Core ideas:

- Each user (principal) can register one or more streaming services they pay for.
- For every service, the user reports:
  - The **monthly cost** (e.g. `u1299` for $12.99).
  - How many **full months the service has gone unused**.
  - Whether the subscription is **still active** or has finally been cancelled.
- The contract automatically classifies a subscription as **neglected** when it is both active and unused for at least six months.
- Global counters keep track of:
  - The total number of tracked services.
  - How many are currently neglected.
  - The total monthly burn from neglected services.

This lets you query, in constant time, how many zombie subscriptions you have and how much they cost you every month.

### cancellation-friction-simulator

This contract focuses on the *experience* of cancelling.

Core ideas:

- Any user can submit a **friction report** for a given service, including:
  - Number of steps required to cancel.
  - Number of confirmation dialogs and guilt-trip screens.
  - An approximate count of rage-clicks.
  - Whether the process includes hard stops such as phone calls, live chat mazes, or mandatory surveys.
- The contract aggregates all reports per service, tracking:
  - How many reports exist.
  - Total steps, confirmations, and rage-clicks.
  - How many reports include severe friction markers.
- From this data, callers can request a **friction index** per service, giving a single integer that roughly encodes how dark the dark patterns are.

This provides an on-chain, community-driven "how painful is cancelling" score.

## Project layout

After running `clarinet new`, the project structure is:

- `Clarinet.toml` – Clarinet configuration for contracts and environments.
- `contracts/` – Clarity contracts for this project.
- `settings/` – Network-specific configuration files.
- `tests/` – Skeleton tests and TypeScript configuration.
- `package.json`, `tsconfig.json`, `vitest.config.js` – JavaScript tooling and test harness configuration.

## Development workflow

1. **Initialize the project** with `clarinet new Subscription-Amnesia-Accountability-System`.
2. **Create contracts** on the development branch with:
   - `clarinet contract new card-statement-dread-aggregator`
   - `clarinet contract new cancellation-friction-simulator`
3. **Implement logic** inside each `.clar` file using only the necessary Clarity primitives.
4. **Validate the contracts** locally with:
   - `clarinet check`
5. **Iterate** on the design as needed while keeping contracts independent and free of trait usage.

## Contracts in this project

Subscription-Amnesia-Accountability-System

- card-statement-dread-aggregator
- cancellation-friction-simulator
