


* A **Block** is a logical grouping of actions and decisions that operate on the process state toward a specific intermediate goal.

* **Initialization** – Establishing the working context for the current transaction item, including resetting variables and preparing per‑transaction state.
* **Ingestion** – Retrieving and assembling all necessary input data for the current transaction item from its source and related systems.
* **Validation** – Ensuring the ingested data for the current transaction item meets required completeness, accuracy, and consistency criteria.
* **Transformation** – Converting or enriching the validated transaction data into the exact form required for subsequent decision or automation phases.
* **Decision** – Applying business rules and conditions to determine the required actions for the current transaction item.
* **Automation** – Performing the defined irreversible actions on external systems to fulfill the transaction’s intended outcome.
* **Completion** – Finalizing transaction‑specific deliverables, confirmations, or result packaging.
* **Finalization** – Cleaning up transaction‑level resources and restoring the bot’s working state for the next transaction item.

Alternatively: Initializing, Ingesting, Validating, Transforming, Deciding, Automating, Completing, Finalizing