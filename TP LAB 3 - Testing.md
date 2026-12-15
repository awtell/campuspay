# TP 3: Test-Driven Development (TDD) Relay — The CampusPay Lab

**Course:** Engineering Tools — Session 3 (CM3)  
**Institution:** EPITA — School of Engineering and Computer Science  
**Instructor:** Ismail Lachheb  
**Format:** Collaborative Group Lab (Teams of 3: Student A, Student B, Student C)  
**Platform:** GuelmimCQ Terminal CLI + Local IDE (VS Code / PyCharm) with `uv`  

---

## 🎯 Pedagogical Objectives

By the end of this lab, your team must demonstrate the ability to:
1. **Drive Software Quality with TDD**: Practice the strict **Red-Green-Refactor** development loop, designing modular, loosely-coupled components by writing failing tests before any implementation logic.
2. **Master PyTest Fixtures & State Isolation**: Author deterministic fixtures with setup and teardown semantics (`yield`) in `conftest.py` to manage state with zero cross-test pollution.
3. **Write Expressive Parametrized Tests**: Leverage `@pytest.mark.parametrize` to thoroughly test business invariants and edge cases in a single, clean test function.
4. **Isolate External Dependencies with `monkeypatch`**: Mock outbound HTTP requests (`requests.post`), simulate network outages (`requests.exceptions.ConnectionError`), and inject environment variables (`monkeypatch.setenv`) without ever touching the live network.
5. **Measure Code Quality with Branch Coverage**: Audit your test suite using `pytest-cov` to achieve $\ge 85\%$ branch coverage.
6. **Collaborate via Git TDD Relay**: Distribute responsibilities across three engineers, proving your incremental TDD cycle via an auditable, multi-author Git commit history.

---

## 🧭 The 2-Phase Examination Flow

This session is orchestrated through the **GuelmimCQ** exam platform:

```
[Phase 1 : 15 min]  Individual Warmup MCQ in Terminal CLI
                    ↳ Verifies core CM3 concepts (fixtures, yield, parametrize, monkeypatch, coverage).
                           ⬇ (Automatic transition in terminal)
[Phase 2 ]  CampusPay Collaborative TDD Relay in Local IDE
                    ↳ Role selection (A, B, C) & Team Group ID entry.
                    ↳ Automatic download & extraction of starter kit: campuspay-starter.zip.
                    ↳ TDD Relay work in VS Code / PyCharm using uv and pytest.
                    ↳ Final submission by pasting your Team GitHub URL in GuelmimCQ!
```

---

## 👥 Team Roles & The TDD Ping-Pong Relay

Testing is an active design tool, not an afterthought. Your team works in a circular ping-pong relay:

```
+-----------------------------------------------------------------------------------------+
|                                THE TDD PING-PONG RELAY                                  |
|                                                                                         |
|  [Cycle 1 : Models & Parametrize]                                                       |
|    • Student A writes tests in tests/test_wallet.py (RED)                               |
|    • Student B implements logic in src/campuspay/wallet.py (GREEN)                      |
|                                                                                         |
|  [Cycle 2 : In-Memory Store & Fixtures]                                                 |
|    • Student B writes tests in tests/test_repository.py & conftest.py (RED)             |
|    • Student C implements store in src/campuspay/repository.py (GREEN)                 |
|                                                                                         |
|  [Cycle 3 : Mocking & External Services]                                                |
|    • Student C writes tests in tests/test_service.py using monkeypatch (RED)           |
|    • Student A implements service in src/campuspay/service.py (GREEN)                   |
|                                                                                         |
|  [Cycle 4 : Refactoring & Quality Gate]                                                 |
|    • All three engineers run: uv run pytest --cov=src --cov-branch                      |
|    • Target: Reach >= 85% branch coverage!                                             |
+-----------------------------------------------------------------------------------------+
```

---

## 🚀 Step 1: Launch GuelmimCQ and Pass Phase 1

1. Run the client in your terminal:
   ```bash
   guelmimcq
   ```
2. Enter the instructor server URL (provided on the classroom projector/whiteboard).
3. Enter your student name and EPITA email address.
4. Complete the **15-minute warmup quiz** (8 questions on CM3 theory).

---

## 📦 Step 2: Configure Phase 2 (Local TDD Lab)

Upon finishing the MCQ, GuelmimCQ automatically transitions to **Part 2**:
1. **Enter your Group ID**: e.g., `Group 4`.
2. **Select your Role**:
   - `A`: Student A (Lead: Data Models, Validation & Parametrize)
   - `B`: Student B (Lead: In-Memory Repository & Fixtures)
   - `C`: Student C (Lead: Network Mocking & Services)
3. **Automatic Starter Kit Extraction**:
   GuelmimCQ downloads `campuspay-starter.zip` and extracts it into your working directory:
   ```
   campuspay-starter/
   ├── pyproject.toml              # Configured for uv, pytest, and pytest-cov
   ├── README.md                   # Instructions and commit conventions
   ├── src/
   │   └── campuspay/
   │       ├── __init__.py
   │       ├── exceptions.py       # Custom domain exceptions
   │       ├── wallet.py           # Wallet model & discount calculations
   │       ├── repository.py       # In-memory wallet storage & atomic transfers
   │       └── service.py          # Payment orchestration & mocked HTTP notifications
   └── tests/
       ├── __init__.py
       ├── conftest.py             # Fixtures with setup/teardown (empty_repo, funded_repo)
       ├── test_wallet.py          # Cycle 1 tests
       ├── test_repository.py      # Cycle 2 tests
       └── test_service.py         # Cycle 3 tests
   ```

4. **Initialize Virtual Environment**:
   ```bash
   cd campuspay-starter
   uv sync --extra dev
   ```

5. **Initialize Git Repository**:
   One team member creates a GitHub repository, invites the other two teammates as collaborators, and pushes the initial commit.

---

## 🛠️ Step 3: Execute the TDD Relay Cycles

### 🔵 Cycle 1: Wallet Validation & Parametrized Discounts
* **Student A (Lead Test Engineer — RED):**
  - Open `tests/test_wallet.py`.
  - Write `test_wallet_creation_valid()`: verify wallet initialization with balance in cents and default profile `"standard"`.
  - Write `test_wallet_creation_negative_balance_raises()`: use `pytest.raises(NegativeBalanceError)` to assert that negative starting balances are forbidden.
  - Write `test_calculate_discount_valid()` using `@pytest.mark.parametrize`:
    - `(1000, "boursier", 200)` $\to$ 20% discount on 10.00€ is 2.00€.
    - `(1555, "boursier", 311)` $\to$ Proper integer rounding.
    - `(1000, "standard", 0)` $\to$ 0 discount.
    - `(0, "boursier", 0)` and `(0, "standard", 0)` $\to$ Zero amount boundary cases.
  - Write `test_calculate_discount_invalid_profile_raises()`: verify that unknown profiles raise `InvalidProfileError`.
  - Run `uv run pytest tests/test_wallet.py` $\to$ Confirm tests are **RED (failing)**!
  - **Git Commit:**
    ```bash
    git commit -am "test(cycle1): add tests for wallet validation and parametrized discounts"
    git push
    ```

* **Student B (Lead Implementer — GREEN):**
  - Pull Student A's commit: `git pull`.
  - Open `src/campuspay/wallet.py`.
  - Implement `Wallet.__post_init__` to validate balance $\ge 0$ and valid profile.
  - Implement `calculate_discount(amount_cents, profile)`:
    - Boursier: `int(round(amount_cents * 0.20))`
    - Standard: `0`
    - Negative amount: raise `ValueError`
    - Unknown profile: raise `InvalidProfileError`
  - Run `uv run pytest tests/test_wallet.py` $\to$ Confirm all tests turn **GREEN (passing)**!
  - **Git Commit:**
    ```bash
    git commit -am "feat(cycle1): implement wallet validation and discount logic"
    git push
    ```

---

### 🟢 Cycle 2: In-Memory Repository & Atomic Transactions
* **Student B (Lead Test Engineer — RED):**
  - Open `tests/conftest.py`.
    - Define `@pytest.fixture def empty_repo()`: instantiates `WalletRepository()`, `yield`s it, and calls `repo.clear()` in teardown.
    - Define `@pytest.fixture def funded_repo(empty_repo)`: pre-populates `empty_repo` with Alice (5000 cents, boursier) and Bob (2000 cents, standard).
  - Open `tests/test_repository.py`.
    - Write `test_add_and_get_wallet(empty_repo)`: verify storing and retrieving a wallet.
    - Write `test_add_duplicate_wallet_raises(empty_repo)`: verify `DuplicateAccountError`.
    - Write `test_transfer_success(funded_repo)`: transfer 1500 cents from Alice to Bob, assert Alice has 3500 and Bob has 3500.
    - Write `test_transfer_insufficient_funds_leaves_balances_untouched(funded_repo)`:
      - Bob attempts to transfer 9999 cents to Alice.
      - Assert `InsufficientFundsError` is raised.
      - **CRITICAL ATOMICITY CHECK:** Assert Bob STILL has 2000 cents and Alice STILL has 5000 cents (no partial debit!).
    - Write `test_transfer_unknown_account_raises(funded_repo)`: verify `AccountNotFoundError`.
  - Run `uv run pytest tests/test_repository.py` $\to$ Confirm tests are **RED**!
  - **Git Commit:**
    ```bash
    git commit -am "test(cycle2): add repo fixtures and atomic transfer tests"
    git push
    ```

* **Student C (Lead Implementer — GREEN):**
  - Pull Student B's commit: `git pull`.
  - Open `src/campuspay/repository.py`.
  - Implement `add_wallet`, `get_wallet`, and atomic `transfer(from_id, to_id, amount_cents)`.
  - Run `uv run pytest tests/test_repository.py` $\to$ Confirm all tests turn **GREEN**!
  - **Git Commit:**
    ```bash
    git commit -am "feat(cycle2): implement WalletRepository in-memory store and transfer"
    git push
    ```

---

### 🟡 Cycle 3: Network Mocking & External Isolation with `monkeypatch`
* **Student C (Lead Test Engineer — RED):**
  - Open `tests/test_service.py`.
  - Write `test_notification_missing_api_key_raises(monkeypatch, empty_repo)`:
    - Use `monkeypatch.delenv("CAMPUSPAY_API_KEY", raising=False)`.
    - Assert calling `send_payment_notification` raises `MissingApiKeyError`.
  - Write `test_notification_success_mocked(monkeypatch, empty_repo)`:
    - `monkeypatch.setenv("CAMPUSPAY_API_KEY", "test_secret_123")`.
    - Mock `requests.post` using `monkeypatch.setattr(requests, "post", fake_post)` returning HTTP 200.
    - Assert that `send_payment_notification` returns `True` without ever making real HTTP calls!
  - Write `test_notification_network_failure_handled(monkeypatch, empty_repo)`:
    - Mock `requests.post` to raise `requests.exceptions.ConnectionError("Network down")`.
    - Assert service cleanly catches this and raises `NotificationFailedError("Failed to reach notification gateway")`.
  - Write `test_pay_with_discount_success(monkeypatch, funded_repo)`:
    - Alice buys a 10.00€ item with 20% discount.
    - Assert Alice is charged 800 cents, remaining balance is 4200 cents, and notification is sent.
  - Run `uv run pytest tests/test_service.py` $\to$ Confirm tests are **RED**!
  - **Git Commit:**
    ```bash
    git commit -am "test(cycle3): add mocked notification and payment integration tests"
    git push
    ```

* **Student A (Lead Implementer — GREEN):**
  - Pull Student C's commit: `git pull`.
  - Open `src/campuspay/service.py`.
  - Implement `send_payment_notification` and `pay_with_discount`.
  - Run `uv run pytest tests/test_service.py` $\to$ Confirm all tests turn **GREEN**!
  - **Git Commit:**
    ```bash
    git commit -am "feat(cycle3): implement resilient PaymentService"
    git push
    ```

---

### 🟣 Cycle 4: Quality Gate & Coverage Audit (All Team Members)

Run the full test suite and coverage report:
```bash
uv run pytest --cov=src --cov-branch --cov-report=term-missing
```

**Passing Criteria:**
- 100% of tests must pass (zero failures, zero errors).
- **Branch Coverage must reach $\ge 85\%$ across `src/campuspay`**.
- Inspect missing lines in the terminal report and add 2–3 edge-case tests together to reach $\ge 90\%$.
- **Final Team Commit:**
  ```bash
  git commit -am "chore(cycle4): reach 90% branch coverage"
  git push
  ```

---

## 📤 Step 4: Submission in GuelmimCQ

1. Keep your initial `guelmimcq` terminal prompt active.
2. At the prompt:
   ```text
   Press [Enter] to refresh, or enter your Team GitHub Repo URL (https://github.com/...) to submit:
   ```
3. Paste your team's GitHub repository link:
   `https://github.com/<your-team>/campuspay`
4. The instructor server records your submission receipt!

