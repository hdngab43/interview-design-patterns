# Design Patterns for Interviews: The 6 Patterns That Actually Get Tested, How to Spot Each One in the Prompt, and What You Can Skip from the Gang of Four (Plus a Practice Plan)

Short answer: for coding and low-level design (LLD) interviews, you need about six design patterns, not twenty-three. **Strategy, Observer, Factory, Singleton, Decorator, and Command** cover the vast majority of what actually comes up. The Gang of Four catalog, written in 1994 for C++ and Smalltalk, defined 23 patterns that became required reading for a generation of engineers, but most of those patterns don't matter anymore. Modern languages turned iterators into built-in primitives, and the shift toward composition and functional style retired much of the rest. One LLD-focused interview prep site puts the number at "maybe five patterns total, not twenty-three."

Below you'll get the six patterns, the trigger phrases in interview prompts that signal each one, the trade-offs that make an answer sound senior, where the same patterns resurface in system design rounds, and a practice plan at the end.

> **Quick pick:** if you want a structured way to drill all of this, AlgoMonster's Pro plans include a dedicated Low-Level Design course alongside its algorithm content, roughly 48 reusable code templates, and a pattern-matching Flowchart. There's a free tier to try, a Pro yearly plan, and a Pro Lifetime. 👉 [See AlgoMonster's current plans and pricing](https://algo.monster/subscribe?fpr=li69)

## The 6 design patterns that cover most interview questions

Patterns show up in two ways: the interviewer asks you to implement one, or you're expected to recognize that one applies and mention it naturally. Either way, these six are what to know cold.

| Pattern | Trigger phrase in the prompt | The move |
| --- | --- | --- |
| Strategy | A pile of if/else or switch on type; "support multiple payment methods" or ranking algorithms | One interface, one class per algorithm, swappable at runtime |
| Observer | "notify" or "update multiple components" | Subject keeps a subscriber list and pushes events out |
| Factory | "support different notification types" | `notificationFactory.create(type)`; new types change one file |
| Singleton | config manager, logger, cache manager, thread pool | Private constructor plus static `getInstance()`; often the right answer is "don't" |
| Decorator | "optional features", "stack behaviors", "combine multiple enhancements" | Wrap the object and layer behavior on top |
| Command | undo/redo, operations that must be queued or replayed | Wrap each request in an object with `execute()` and `undo()` |

A few of these deserve the detail, because interviewers probe them.

**Strategy** is the single most common pattern in LLD interviews. It directly tests whether you understand polymorphism and composition over inheritance. A checkout flow branching between payment processors is the classic shape: a `PaymentStrategy` interface with `StripeStrategy` and `PayPalStrategy` implementations. If you learn one pattern from this article, make it this one.

**Observer** shows up whenever multiple components care about the same state change. A stock price changes and several displays need to update. A user places an order and inventory, notifications, and analytics all need to know. There's a sub-question worth knowing too: in push mode the subject sends the new value to observers; in pull mode it sends only a notification and observers fetch what they need, which helps when different observers care about different subsets of the data.

**Factory** appears when requirements say "support different notification types" or "handle multiple payment methods." Instead of `new EmailNotification()` scattered through the code, you call `notificationFactory.create(type)`. Adding SMS notifications means updating the factory, and nothing else changes.

**Singleton** comes with a trap. Interviewers often ask whether a component *should* be a Singleton, and the honest answer is usually no, unless the system genuinely needs exactly one shared instance.

**Decorator** is for stacking optional behavior. Instead of subclasses for every combination (`LoggedEmailNotification`, `EncryptedEmailNotification`, `LoggedEncryptedEmailNotification`), you wrap the base object. Java's `InputStream` / `BufferedInputStream` / `GZIPInputStream` chain is the textbook example, and middleware stacks in web frameworks are a direct application.

**Command** turns requests into objects. A text editor's undo/redo uses an `InsertTextCommand` with `execute()` and `undo()`. In a collaborative editor like Google Docs, every keystroke becomes a Command object that can be applied, reversed, or transmitted to other clients.

One honorable mention: **State**. An order moving through new, paid, shipped, and delivered maps neatly onto state objects that each control their own legal transitions, which scales better than an if/else pile inside the Order class once someone asks for canceled and returned states. And **Builder** only earns its place when the prompt describes many optional fields, like a UserProfile with required name and email but optional age, location, bio, and notification preferences. Most interview domain objects have two to four required fields, where a normal constructor works fine.

## Trade-offs worth saying out loud

**The Singleton objection.** Singletons introduce hidden global state that makes unit testing hard, because you can't inject a mock. For most cases, create one instance at application startup and pass it around via dependency injection instead. Mentioning this trade-off unprompted signals maturity, and you don't need to hand-write a thread-safe version in an interview either.

**The Factory eye-roll.** Factories are polarizing. Some engineers see them as textbook overengineering, so if you implement one, watch your interviewer for a grimace. The safer play is to state why you're introducing indirection: adding a new notification type should touch one file, not ten call sites.

**Decorator vs subclass.** If the behavior depends on runtime conditions, choose Decorator (wrapping a service with logging only in debug mode, caching only certain requests). If it's a predefined type difference fixed at design time, a normal subclass is simpler. One naming hazard: Python's `@decorator` syntax is a language feature, and the GoF Decorator is an object-composition pattern. Two different things sharing a name.

**The biggest mistake of all** is forcing a pattern where it doesn't belong. Patterns arise from good design decisions rather than driving them, and shoehorning one in reads as an over-engineering signal. Use a pattern only when the problem naturally calls for it.

## Will you be asked to name patterns, or just design well?

It depends where you interview. In the US, most LLD interviews don't explicitly test whether you can name patterns; you're evaluated on the quality of your design. In other regions, particularly India, interviewers are more likely to ask about patterns directly. Prepare for both realities.

There's also a terminology nuance most candidates miss. What people actually build in interviews, a single factory class with a `create(type)` method, is technically **Simple Factory**, not the GoF **Factory Method** pattern. The GoF version uses abstract factory classes with subclasses that override a factory method; it's more complex and rarely shows up in real code or interviews. **Abstract Factory** does surface as a concept question: it creates families of related objects, like a `UIFactory` producing `Button`, `Checkbox`, and `Dialog`, with `DarkThemeFactory` and `LightThemeFactory` as concrete implementations. Use it when the products must be consistent with each other.

**Facade** is the pattern almost nobody names while using it. The `Game` class in a Tic-Tac-Toe design is a facade over the board, players, and rules; when you design a clean orchestrator from scratch, you're building the same structure instinctively. The name mainly earns its keep when you're wrapping an existing messy subsystem with awkward APIs.

## Where these patterns show up in system design rounds

Same names, one level up:

- **Strategy**: "abstract the routing logic behind a Strategy interface so we can swap algorithms without touching the core service," useful in dispatch systems, ranking, and payment flows.
- **Observer**: "downstream services subscribe to order events via Kafka; this is the Observer pattern at the infrastructure level." Kafka topics, webhook callbacks, and UI reactivity are all event-driven versions of it.
- **Command**: "every mutation is a Command object persisted to an event log, which gives us replay and rollback for free," relevant to audit logs and collaborative editors.

Keep the layers straight, though. Design patterns solve class/object-level problems in low-level design. Architectural patterns like MVC, microservices, or layered architecture define system-level structure. System design rounds have their own recurring patterns (real-time updates, long-running tasks, contention control, scaling reads and writes) that are a completely different list.

## How to practice, and where AlgoMonster fits

A short plan that matches how interviews actually test this:

1. Learn the six patterns with their trigger words. A weekend covers it.
2. Read practice prompts and name the signal before writing any code. If you can't spot "notify" or a switch pile in the prompt, more reps help more than more reading.
3. Drill full LLD problems (parking lot, elevator, order system), and for coding rounds, practice algorithm patterns the same way.

This is where AlgoMonster fits. The platform is built on the premise that interview questions repeat a small set of shapes, so Pro content pairs a Foundation course, a Templates library of roughly 48 patterns, a Flowchart that maps any new problem to the pattern it needs, Speedrun drills for fast recall, and a curated set of 300 problems rather than thousands of random ones. For this article's topic specifically, the **Low-Level Design course** covers object-oriented design for the non-algorithm rounds, and AI Coding Interview practice covers the newer interview formats. The plans also include an AI Teaching Assistant and a Discord community.

| Plan | What you get | Billing | Price | Link |
| --- | --- | --- | --- | --- |
| Free | Flowchart is free; templates, company question banks, and most lessons are locked | None | $0 | [Try the free tier](https://algo.monster?fpr=li69) |
| Pro Yearly | Full Pro: Core Patterns, Company Question Banks, AI Coding Interviews, Low-Level Design, Foundation, LLM Fundamentals, and Agentic Workflows, plus free updates | Annual | Listed at $297/yr in mid-2024, with community-reported sales as low as $89; current price shows at checkout | [See yearly pricing](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | The same Pro content, including the curated problem set and AI toolkit, with updates | One-time | Shown on the special-offer page | [Check lifetime pricing](https://algo.monster/special-offer?fpr=li69) |

Specialized courses developed with external partners, such as Quant SWE Interview Prep, are sold separately from Pro.

Two caveats before you buy. First, AlgoMonster runs sales often enough that paying full list price is avoidable, so check the offer page before checkout. 👉 [Check AlgoMonster's current special offer](https://algo.monster/special-offer?fpr=li69) Second, screenshot the billing terms. A 2026 Trustpilot review describes being charged $129 a year after buying what the customer understood as lifetime access, plus difficulty locating the cancellation option. Older reviews are largely positive about the content being structured and concise, which reads as a billing-clarity issue rather than a product one, but confirm what your plan actually renews before paying.

Who each plan suits:

- Interview within two or three weeks, mostly algorithm rounds: Pro Yearly at a sale price is the sensible pick.
- LLD or OOD rounds on the calendar: the same Yearly plan covers them; there's no LLD-only plan.
- You interview regularly or want the material to keep updating: Lifetime makes sense only if the renewal terms check out.
- Just exploring: the free tier plus the free Flowchart is a genuine trial.

👉 [Open AlgoMonster's Low-Level Design course and template library](https://algo.monster/subscribe?fpr=li69)

## FAQ

**Do I need to learn Abstract Factory for interviews?**
Rarely as a build-it exercise. Know it well enough to name-drop: reach for it when products must come in consistent families, like a dark theme's Button, Checkbox, and Dialog all matching.

**Do I have to hand-write a thread-safe Singleton?**
No. Interviewers don't require it. If it comes up in theory, Java's enum is one of the simplest safe implementations; the double-checked locking version with a lock and two checks is the classic alternative.

**Is Builder worth learning?**
Only if the prompt actually describes an object with lots of optional fields. Most interview problems involve simple domain objects where a normal constructor works fine.

**Should I memorize all 23 GoF names?**
If you're interviewing in the US, knowing the six cold matters more than reciting 23. Where interviewers ask about patterns directly, add Iterator, State, Template Method, and Chain of Responsibility to your recognition list.

The final filter is restraint. When a prompt hands you an if/else pile, a notify requirement, or an undo feature, name the pattern and use it. When nothing triggers, design cleanly without one and skip the vocabulary; almost nobody announces Facade, and everybody appreciates a clean orchestrator. Before you click buy on anything, confirm the current price at checkout and read the renewal terms once. If you want the structured version of this plan with drills attached, 👉 [start with AlgoMonster's current plans](https://algo.monster/subscribe?fpr=li69).
