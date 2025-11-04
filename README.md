### 1. 🎯 Project Overview

The goal of this project is to build a high-performance system that simulates a stream of raw financial data (ticks) for multiple stocks and efficiently processes that stream into aggregated, one-minute "bars" (also known as OHLCV candles).

This architecture is a classic **Producer-Consumer** pattern. One part of the application, the **Producer**, will create fake data. The other part, the **Consumer**, will process that data. This setup is ideal because it decouples the data *generation* from the data *processing*, allowing each part to work as fast as it can without blocking the other.



---

### 2. 🏛️ The Core Components

Your project will be built from four main components:

1.  **The `MarketSimulator` (Producer):** A class that runs on its own thread to create a realistic, high-speed stream of fake tick data.
2.  **The `TickPipeline` (Communication Channel):** A thread-safe queue that acts as the "conveyor belt" to safely pass data from the `MarketSimulator` to the `AggregationEngine`.
3.  **The `AggregationEngine` (Consumer):** The "brains" of the project. It pulls ticks from the pipeline and uses data structures to perform the aggregation.
4.  **The `Program` (Host):** The main console application that initializes, starts, and coordinates all the other components.

---

### 3. ⚙️ Component Deep Dive

Here is what each component does, how it works, and how it communicates.

#### Component 1: The `MarketSimulator` (The Producer)

* **What It Does:** Its sole purpose is to generate a continuous, realistic stream of `Tick` objects. It simulates a busy stock market.
* **Internal Logic:**
    * It will run on its own dedicated background thread or `Task`.
    * It maintains an internal list of symbols to simulate (e.g., "AAPL", "MSFT", "GOOG") and their *last known price*.
    * It runs in a continuous loop. In each loop, it:
        1.  Picks a random symbol from its list.
        2.  Generates a small, random price change (a "random walk") based on the symbol's *last price*. This makes the data look more realistic than just pure random numbers.
        3.  Generates a random volume (e.g., 100 to 500 shares).
        4.  Creates a new `Tick` object with the symbol, new price, volume, and the current `DateTime.UtcNow`.
        5.  **Communicates** by pushing this new `Tick` object into the `TickPipeline`.
        6.  Pauses for a very short, random time (e.g., 1-10 milliseconds) to simulate the variable timing of a real market feed.
* **Communication:**
    * **Output:** It *writes* `Tick` objects to the `TickPipeline`.
* **Output Format (The `Tick` Object):**
    * `Symbol` (string)
    * `Price` (decimal)
    * `Volume` (long)
    * `Timestamp` (DateTime)

---

#### Component 2: The `TickPipeline` (The Channel)

* **What It Does:** This is the thread-safe "buffer" that connects the Producer and the Consumer. It's a simple First-In, First-Out (FIFO) queue.
* **Internal Logic:**
    * This is a passive data structure (like C#'s `BlockingCollection`). It doesn't have its own logic loop.
    * It handles all the complex thread synchronization. If the `MarketSimulator` (Producer) tries to add a `Tick` while the pipeline is full, it will automatically wait.
    * If the `AggregationEngine` (Consumer) tries to take a `Tick` while the pipeline is empty, it will automatically wait.
* **Communication:**
    * **Input:** Receives `Tick` objects from the `MarketSimulator`'s `Add()` call.
    * **Output:** Provides `Tick` objects to the `AggregationEngine`'s `Take()` call.
* **Output Format:** A `Tick` object (the same one that came in).

---

#### Component 3: The `AggregationEngine` (The Consumer)

* **What It Does:** This is the core of your project. It consumes the raw `Tick` stream and transforms it into structured, one-minute `Bar` data.
* **Internal Logic:**
    * It runs on its own dedicated background thread or `Task`.
    * It runs in a continuous loop, constantly asking the `TickPipeline` for the next `Tick`. This call will "block" (wait) patiently until a `Tick` is available.
    * **The Clever Part:** It uses a `ConcurrentDictionary` as its primary data structure.
        * **Key:** The stock `Symbol` (string, e.g., "AAPL").
        * **Value:** A *helper object* (let's call it a `BarAggregator`) that holds the *state* of the single, in-progress bar for that specific symbol.
    * When a `Tick` arrives (e.g., for "AAPL"):
        1.  It looks up the "AAPL" `BarAggregator` in the `ConcurrentDictionary`. (If one doesn't exist, it creates and adds it atomically).
        2.  It passes the `Tick` to this `BarAggregator`'s `AddTick` method.
        3.  The `BarAggregator` will process the tick and *return* a completed `Bar` object **only if** this new tick *finishes* the one-minute window.
        4.  If it receives a completed `Bar`, it **communicates** this new bar to the `Program` (Host) by firing an event.
* **Communication:**
    * **Input:** *Pulls* `Tick` objects from the `TickPipeline`.
    * **Output:** *Publishes* completed `Bar` objects via a C# **event** (e.g., `OnBarCompleted`).
* **Output Format (The `Bar` Object):**
    * `Symbol` (string)
    * `StartTime` (DateTime) - The exact start of the minute (e.g., 10:45:00).
    * `Open` (decimal) - The price of the *first* tick in that minute.
    * `High` (decimal) - The *maximum* price seen in that minute.
    * `Low` (decimal) - The *minimum* price seen in that minute.
    * `Close` (decimal) - The price of the *last* tick in that minute.
    * `Volume` (long) - The *sum* of all volume in that minute.

---

#### Component 4: The `Program` (The Host / Coordinator)

* **What It Does:** This is the main application (e.g., your `Program.cs`) that sets up, starts, and shuts down the entire system.
* **Internal Logic:**
    1.  **Setup:**
        * Creates the single instance of the `TickPipeline`.
        * Creates the `MarketSimulator` instance, giving it the pipeline.
        * Creates the `AggregationEngine` instance, giving it the *same* pipeline.
    2.  **Subscribe:** It subscribes to the `AggregationEngine.OnBarCompleted` event. The code it subscribes with is a simple function that takes the `Bar` object and prints its details to the console.
    3.  **Start:** It starts the `MarketSimulator` and `AggregationEngine` tasks, which begin running in the background.
    4.  **Run:** It waits for the user to press a key (e.g., `Console.ReadLine()`).
    5.  **Shutdown:** When the user presses a key, it tells the `TickPipeline` to "complete adding," which gracefully signals both the producer and consumer tasks to stop their loops and shut down.
* **Communication:**
    * **Input:** Receives `Bar` objects from the `AggregationEngine`'s event.
    * **Output:** Writes formatted strings to the `Console`.

This design gives you a powerful, multi-threaded application where each component has a single responsibility, and they all communicate through clean, thread-safe data channels.