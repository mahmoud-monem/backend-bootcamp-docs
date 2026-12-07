# Automated Testing in NestJS & Jest — Session Plan & Complete Handbook

> **Audience:** Backend engineers (Node.js · NestJS · TypeScript · PostgreSQL · Jest · Supertest)
> **Live Session Duration:** 60 minutes (hands-on workshop)
> **Running Domain:** DOCURA — Doctor Appointment Booking Platform ([`project-2-docura/requirements.md`](./project-2-docura/requirements.md))
> **Companion Standards:** [`standards/testing-jest.md`](./standards/testing-jest.md) (`JT-###`) · [`standards/clean-code.md`](./standards/clean-code.md) · [`standards/restful-api.md`](./standards/restful-api.md)

---

## Part 0 — 1-Hour Live Session Plan (Facilitator Runbook)

This 60-minute session is designed for maximum clarity and hands-on retention: ~30% conceptual framing, ~55% live coding in NestJS + Jest + Supertest, and ~15% wrap-up and Q&A.

### 0.1 Minute-by-Minute Agenda (60 Minutes)

| Time | Block | Min | Format | Core Outcome |
| --- | --- | --- | --- | --- |
| `00–05` | **1. Hook: Why We Test & Real DOCURA Failures** | 5 | Slides + Story | Understand why manual testing misses boundary and concurrency bugs |
| `05–13` | **2. Unit vs Integration + The Testing Pyramid** | 8 | Slides + Table | Know what each layer proves, costs, and misses in NestJS |
| `13–21` | **3. Test Doubles, Mocking Rules & AAA** | 8 | Slides + Q&A | Distinguish Dummy/Stub/Spy/Mock/Fake; apply the Golden Rule of Mocking |
| `21–36` | **4. Hands-On Lab 1: Unit Testing DOCURA** | 15 | Live Coding | Write `CancellationPolicy` (`it.each` + fake timers) & `BookingService` (`Test.createTestingModule`) specs |
| `36–51` | **5. Hands-On Lab 2: Integration & Concurrency Testing** | 15 | Live Coding | Boot NestJS + Supertest + Postgres; test `ValidationPipe`, `401/403`, DB persistence, and `Promise.all` race conditions |
| `51–56` | **6. Anti-Patterns (`JT-###`) & Pre-PR Checklist** | 5 | Slides | Spot the 6 deadliest AI/junior testing mistakes before code review |
| `56–60` | **7. Wrap-Up, Take-Home Exercises & Q&A** | 4 | Discussion | Assign 3 DOCURA testing exercises and answer open questions |

### 0.2 Facilitator Notes & Demo Checkpoints

#### Block 1 (`00–05`): Hook — Why We Test
- **Goal:** Kill the myth that "I tested it in Postman/Swagger" equals production readiness.
- **Prompt to the room:** *"Suppose you open DOCURA's Cancel dialog at 24h05m before your appointment, pause to read it, and click Confirm at 23h58m. Or suppose two patients tap Confirm on the last 10:00 AM slot at the exact same millisecond. Did your Postman click-through test either of those?"*
- **Key takeaway:** Automated tests are your regression net, executable specification, and design sensor (if a service is painful to unit test, its dependencies are coupled).

#### Block 2 (`05–13`): Unit vs Integration & The Testing Pyramid
- **Goal:** Draw a sharp boundary between Unit tests (fast, deterministic, pure logic + mocked I/O) and Integration tests (real HTTP pipeline, `ValidationPipe`, Guards, Exception Filters, real PostgreSQL constraints & locks).
- **Check for understanding:** Ask the room: *"If `BookingService.spec.ts` passes with 100% coverage, can `POST /api/v1/bookings` still crash or accept `{ role: 'admin' }` in production?"* (Answer: Yes — unit tests don't execute `@Module()` wiring, `ValidationPipe`, `@UseGuards`, or SQL constraints.)

#### Block 3 (`13–21`): Test Doubles, Mocking Rules & AAA
- **Goal:** Eliminate confusion between Stubs, Mocks, Spies, and Fakes, and enforce the Golden Rule of Mocking (`JT-201`–`JT-203`).
- **Key rule:** Mock at the I/O boundary you own (repositories, mailers, payment gateways, system clock). **Never** mock pure domain calculators or the unit under test itself.

#### Block 4 (`21–36`): Hands-On Lab 1 — Unit Testing DOCURA (15 min)
- **Min 21–27:** Write `cancellation.policy.spec.ts` live:
  - Show integer piastres (`50000` = 500 EGP) and `jest.useFakeTimers().setSystemTime(...)`.
  - Use `it.each` to prove exact boundary behavior at `23h59m59s` (no refund) vs `24h00m00s` (100% refund).
- **Min 27–33:** Write `booking.service.spec.ts` live using `Test.createTestingModule`:
  - Provide typed `jest.Mocked<SlotRepository>` via `useValue`.
  - Test happy path (`appointment.booked` emitted) and error paths (`NotFoundException`, `ConflictException`).
- **Min 33–36:** Show idempotent event replay test (`booking-confirmation.listener.spec.ts`, `JT-706`) — dispatching the same event twice must send only 1 notification.

#### Block 5 (`36–51`): Hands-On Lab 2 — Integration & Concurrency Testing (15 min)
- **Min 36–41:** Show shared `configureApp(app)` helper (`ValidationPipe` + global filter) and `booking.e2e-spec.ts` bootstrap with `beforeEach` `TRUNCATE ... RESTART IDENTITY CASCADE` (`JT-604`) and `afterAll(() => app.close())` (`JT-606`).
- **Min 41–46:** Run HTTP boundary assertions with `supertest`:
  - `400` when sending extra forbidden field `{ role: 'admin' }` (`forbidNonWhitelisted: true`).
  - `401` without JWT token, `201` valid booking persisted in Postgres.
- **Min 46–51:** Live demo of the concurrency test (`Promise.all` firing 2 simultaneous booking requests on 1 slot, `JT-310`). Remove the DB lock briefly to show `[201, 201]` failure, restore the lock, and re-run to show `[201, 409]`.

#### Block 6 & 7 (`51–60`): Anti-Patterns, Checklist & Q&A
- Highlight the 6 highest-impact `JT-###` code review traps (`JT-203`, `JT-406`, `JT-501`, `JT-304`, `JT-503`, `JT-004`).
- **Pacing fallback:** If Lab 1 runs 3 minutes long, narrate the idempotent listener test from the prepared snippet instead of typing it from scratch so Lab 2 still gets its full 15 minutes (the `Promise.all` concurrency demo is the highest-impact moment of the hour).

### 0.3 Pre-Session Setup Checklist

```bash
# Required dev dependencies in a NestJS + TypeScript + Jest project
npm install -D jest ts-jest @types/jest @nestjs/testing supertest @types/supertest @testcontainers/postgresql

# Verify scripts in package.json before starting the session
npm test
npm run test:e2e
```

---

## Part 1 — Testing Fundamentals & Philosophy

### 1.1 Why We Write Automated Tests

1. **Regression Safety Net:** Every time you fix a bug or ship a sprint story, automated tests prove existing invariants still hold without re-clicking 40 endpoints manually.
2. **Executable Specification:** A test suite documents exact business rules (e.g., *"24h00m00s exactly qualifies for a 100% refund"* and *"unverified patients cannot hold slots"*).
3. **Architecture & Design Feedback:** Code that is hard to unit test almost always has hidden dependencies (`new ConcreteMailer()`, static `Date.now()`, direct ORM queries in services). Writing tests forces clean Dependency Inversion.
4. **Fearless Refactoring:** You can extract a Strategy, optimize a SQL query, or split a module knowing the test suite verifies external behavior stayed intact.

### 1.2 Two Real DOCURA Bugs Manual Testing Misses

| Failure Mode | Why Manual Testing Misses It | Automated Test That Catches It |
| --- | --- | --- |
| **24h Cancellation Boundary (`BR-20`/`BR-24`)** | Testers pick "tomorrow" or "in 2 hours", rarely testing `23h59m59s` vs `24h00m00s`, or `>` vs `>=` | **Unit test** with `jest.useFakeTimers().setSystemTime(...)` + `it.each` over exact millisecond boundaries |
| **Concurrent Double-Booking (`BR-11`/`JT-310`)** | Clicking "Book" sequentially in Postman never overlaps two DB transactions on the same millisecond | **Integration test** firing `Promise.all([book(u1), book(u2)])` against real PostgreSQL and asserting `[201, 409]` |

### 1.3 The Testing Pyramid vs Testing Trophy

```text
          /\
         /  \        E2E / System Tests (5%)
        /----\       Full deployed stack, real browser/client flows
       /      \
      /--------\     Integration Tests (25%)
     /          \    NestJS HTTP pipeline + ValidationPipe + Guards + Real Postgres
    /------------\
   /              \  Unit Tests (70%)
  /----------------\ Domain policies, services, mappers, pipes, event listeners (ms speed)
```

| Dimension | Unit Tests | Integration Tests | End-to-End (E2E) Tests |
| --- | --- | --- | --- |
| **Scope** | Single class, policy, mapper, or service | Multiple modules + HTTP boundary + real DB | Full system across external boundaries |
| **Speed** | ~1–10 ms per test | ~50–500 ms per test | Seconds per test |
| **I/O & Doubles** | All I/O mocked/faked (`SlotRepository`, `Mailer`) | Real Postgres/Redis (Testcontainers or `.env.test`); external APIs stubbed | Real or sandboxed external services |
| **NestJS Focus** | Pure TS instantiation or `Test.createTestingModule` | `app.init()` + `supertest(app.getHttpServer())` | Full `AppModule` + live network/queues |
| **What It Catches** | Business rule math, branching logic, edge cases, event payloads | DI wiring, `ValidationPipe`, Guards, `ExceptionFilter`, SQL constraints, race conditions | Cross-service journeys, deployment/config issues |
| **Failure Signal** | Pinpoints exact function and branch | Pinpoints failing endpoint or query | Broad signal; slower to diagnose |

> **Backend Rule of Thumb (Testing Trophy Mindset for APIs):** Put **complex business invariants** in fast unit tests (70%), put **HTTP contracts, persistence queries, and concurrency locks** in integration tests (25%), and keep slow full-system smoke flows minimal (5%). Never write unit tests for trivial pass-through controllers (`JT-705`)—test controllers through `supertest`.

### 1.4 The F.I.R.S.T. Principles

- **Fast:** Unit suite runs in seconds on every save (`jest --watch`); slow suites stop getting run.
- **Isolated:** Every test sets up its own inputs and mocks/DB state; running `jest -t "single test"` or `jest --randomize` always passes (`JT-601`).
- **Repeatable:** Zero dependence on system clock (`Date.now()`), `Math.random()`, network uptime, or developer laptop timezone (`JT-602`, `JT-603`).
- **Self-Validating:** Binary pass/fail via explicit `expect(...)` assertions — never `console.log` inspection (`JT-402`).
- **Timely:** Written alongside (or just before) the production code, not bolted on after the sprint ends.

---

## Part 2 — Jest Deep Dive

### 2.1 Configuration & Project Setup (`JT-001`–`JT-006`)

Keep unit tests colocated next to the module they verify (`src/modules/booking/booking.service.spec.ts`), and integration specs under `test/` (`test/booking.e2e-spec.ts`) (`JT-101`).

```ts
// jest.config.ts (Unit Tests)
import type { Config } from 'jest';

const config: Config = {
  moduleFileExtensions: ['js', 'json', 'ts'],
  rootDir: 'src',
  testRegex: '.*\\.spec\\.ts$',
  transform: {
    '^.+\\.ts$': ['ts-jest', { tsconfig: 'tsconfig.json' }],
  },
  collectCoverageFrom: ['**/*.ts', '!**/*.module.ts', '!**/main.ts', '!**/*.dto.ts'],
  coverageDirectory: '../coverage',
  testEnvironment: 'node',
  clearMocks: true,
  restoreMocks: true,
};

export default config;
```

**Critical configuration rules from `JT-0xx`:**
1. **Never set `diagnostics: false`** in `ts-jest` (`JT-003`) — muting TS errors lets broken imports resolve to `undefined` in tests.
2. **Never set `forceExit: true`** (`JT-004`) — it hides open database pools, NestJS timers, and leaked Redis sockets. Close resources properly in `afterAll`.
3. **Enable `clearMocks: true` and `restoreMocks: true`** (`JT-005`) so call counts and `jest.spyOn` implementations never leak across tests.
4. **Isolate test config (`JT-006`):** Always load `.env.test` or spin up disposable Testcontainers — never point integration tests at your development database.

### 2.2 Lifecycle Hooks & Execution Order

Jest executes `beforeAll` / `afterAll` once per `describe` block, and `beforeEach` / `afterEach` around every single `it` block (outer-to-inner for `before*`, inner-to-outer for `after*`).

```ts
describe('BookingModule', () => {
  beforeAll(() => console.log('1 - outer beforeAll'));
  beforeEach(() => console.log('2 - outer beforeEach'));
  afterEach(() => console.log('5 - outer afterEach'));
  afterAll(() => console.log('6 - outer afterAll'));

  describe('cancel()', () => {
    beforeEach(() => console.log('3 - inner beforeEach'));
    afterEach(() => console.log('4 - inner afterEach'));

    it('refunds 100% before 24h cutoff', () => {
      // Runs between step 3 and step 4
    });
  });
});
```

> **Rule (`JT-104`, `JT-105`):** Use `beforeEach` to instantiate fresh services and reset mocks (`jest.clearAllMocks()`). Avoid deeply nested `describe` blocks mutating shared `let` variables—use test-data builders inside each `it`.

### 2.3 Matchers Reference (`JT-401`–`JT-405`)

| Matcher | What It Checks | When to Use | Watch Out For |
| --- | --- | --- | --- |
| `toBe(val)` | `Object.is` reference/primitive equality | Primitives (`number`, `string`, `boolean`) | Fails on two distinct `{}` objects with identical fields (`JT-404`) |
| `toEqual(val)` | Deep value equality | Plain objects & arrays | Ignores `undefined` properties and class prototypes |
| `toStrictEqual(val)` | Deep equality + keys + `undefined` + class type | DTOs, mappers, domain value objects | Preferred over `toEqual` when exact shape matters (`JT-404`) |
| `toMatchObject(sub)` | Partial deep match on specified fields | API envelopes, entities with timestamps/IDs | Ideal when ignoring dynamic `createdAt` or `id` (`JT-405`) |
| `toContain(item)` / `toContainEqual(obj)` | Array membership (`===` vs deep equal) | Lists of strings vs lists of DTOs | Use `toContainEqual` for arrays of objects (`JT-404`) |
| `toThrow(ErrorClass)` | Sync error or `.rejects.toThrow(ErrorClass)` | Domain error assertions | Always pass the error class/message—never bare `toThrow()` (`JT-403`) |
| `expect.any(Constructor)` / `expect.objectContaining(...)` | Asymmetric structural matchers | Verifying emitted events, logger payloads, generated UUIDs | Great for `expect(emitter.emit).toHaveBeenCalledWith('...', expect.objectContaining(...))` |

### 2.4 Parameterized Tests (`it.each`)

Use `it.each` with named object cases to test boundary thresholds cleanly without loops or `if` statements inside test bodies (`JT-303`, `JT-704`):

```ts
it.each([
  { hoursBefore: 24, expectedRefundPct: 100 },
  { hoursBefore: 23.99, expectedRefundPct: 0 },
  { hoursBefore: 48, expectedRefundPct: 100 },
  { hoursBefore: 0.5, expectedRefundPct: 0 },
])(
  'applies $expectedRefundPct% refund when cancelled $hoursBefore hours before start',
  ({ hoursBefore, expectedRefundPct }) => {
    // Arrange, Act, Assert
  },
);
```

### 2.5 Async Testing Rules (`JT-501`–`JT-504`)

1. **Always `await` or `return` async assertions:**
   ```ts
   // Bad (JT-501): test finishes before promise rejects -> false green!
   it('rejects duplicate booking', () => {
     expect(service.book(dto)).rejects.toThrow(ConflictException);
   });

   // Good
   it('rejects duplicate booking', async () => {
     await expect(service.book(dto)).rejects.toThrow(ConflictException);
   });
   ```
2. **Never use `try { ... } catch (err) { expect(...) }` without `expect.assertions(1)` (`JT-304`):** If the function unexpectedly resolves, the `catch` block never executes and the test passes silently.
3. **Never mix `async` and `done` (`JT-502`):** Use `async () => {}` exclusively.
4. **Never sleep with `setTimeout` (`JT-503`):** Real wall-clock waits make suites slow and flaky on CI runners.

### 2.6 Controlling Time & Non-Determinism (`JT-602`)

Whenever business logic uses `new Date()`, `Date.now()`, or timers (OTP 3-minute TTL, 10-minute slot holds, 24-hour cancellation window):

```ts
beforeEach(() => {
  jest.useFakeTimers();
  jest.setSystemTime(new Date('2026-06-15T10:00:00.000Z'));
});

afterEach(() => {
  jest.useRealTimers();
});
```

Even better for clean domain design: inject a `Clock` interface (`now(): Date`) or pass `now: Date` into pure domain policy methods so tests don't even depend on global timer patching.

---

## Part 3 — Test Doubles & Mocking Strategy

### 3.1 The 5 Types of Test Doubles

| Double | Definition | NestJS / Jest Example |
| --- | --- | --- |
| **Dummy** | Passed to satisfy a parameter list, never actually used | `{ provide: Logger, useValue: { log: jest.fn(), error: jest.fn() } }` |
| **Stub** | Returns canned answers to calls made during the test | `slotRepo.findById.mockResolvedValue(makeSlot({ status: 'FREE' }))` |
| **Spy** | Wraps a real object/method to record calls while optionally delegating | `jest.spyOn(eventEmitter, 'emit')` |
| **Mock** | Pre-programmed with expectations about how it must be called | `expect(mailer.send).toHaveBeenCalledWith('ada@docura.eg', expect.any(Object))` |
| **Fake** | Working lightweight implementation (usually in-memory) | `InMemorySlotRepository` backed by a `Map<string, Slot>` |

### 3.2 Jest Mock APIs & Reset Semantics

```ts
// 1. Standalone typed mock function
const sendMail = jest.fn<Promise<void>, [string, string]>().mockResolvedValue(undefined);

// 2. Typed module/object wrapper (preferred over `as any` or `as jest.Mock`, JT-206)
const mockedRepo = jest.mocked(slotRepository);

// 3. Spying on an existing method (restored automatically when restoreMocks: true)
const emitSpy = jest.spyOn(emitter, 'emit');
```

| Method | Clears `mock.calls` & `mock.results`? | Removes `mockImplementation` / `mockReturnValue`? | Restores original method (on `spyOn`)? |
| --- | --- | --- | --- |
| `jest.clearAllMocks()` | Yes | No | No |
| `jest.resetAllMocks()` | Yes | Yes (returns `undefined`) | No |
| `jest.restoreAllMocks()` | Yes | Yes | Yes (only for `jest.spyOn`) |

### 3.3 The Golden Rule of Mocking (`JT-201`–`JT-208`)

> **Mock at the I/O boundary your unit owns. Never mock the unit under test, and never mock pure domain logic.**

| Mock This (Boundaries) | Do NOT Mock This (Internals / SUT) |
| --- | --- |
| Repositories (`SlotRepository`, `BookingRepository`) | Pure calculators (`CancellationPolicy`, `PricingCalculator`) (`JT-201`) |
| Payment gateways (`StripeClient`), email/SMS clients | DTO validators / domain entities / mappers (`JT-201`) |
| Event bus / message publisher (`EventEmitter2`, RabbitMQ client) | The service or controller you are currently testing (`JT-203`) |
| Clocks / UUID generators / Redis client | Deep third-party ORM chains (`model.createQueryBuilder().where().leftJoin()...`) (`JT-208`) |

> **Why avoid deep ORM chain mocks (`JT-208`)?** Hand-built `.createQueryBuilder()` mock chains verify your *guess* of TypeORM/Prisma's internals, not real SQL. Wrap persistence in your own `SlotRepository` port, mock that port in unit tests, and test the real SQL query in integration tests.

### 3.4 Test Data Builders (Eliminate Shared Mutable Fixtures)

Never declare a mutable object at the top of a `describe` block (`JT-105`). Use pure factory functions with `Partial<T>` overrides (`JT-104`):

```ts
export const makeSlot = (overrides: Partial<Slot> = {}): Slot => ({
  id: 'slot-1',
  doctorId: 'doc-1',
  clinicId: 'clinic-1',
  startsAt: new Date('2026-06-16T10:00:00.000Z'),
  feePiastres: 50_000, // 500.00 EGP (integer minor units, BR-12)
  status: 'AVAILABLE',
  ...overrides,
});

export const makeBooking = (overrides: Partial<Booking> = {}): Booking => ({
  id: 'booking-1',
  patientId: 'patient-1',
  slotId: 'slot-1',
  doctorId: 'doc-1',
  clinicId: 'clinic-1',
  startsAt: new Date('2026-06-16T10:00:00.000Z'),
  amountPaidPiastres: 50_000,
  status: 'UPCOMING',
  ...overrides,
});
```

---

## Part 4 — Unit Testing in NestJS

### 4.1 Direct Instantiation vs `Test.createTestingModule`

- **Use plain `new` (no Nest container)** for pure domain classes, policies, mappers, pipes, and value objects (`new CancellationPolicy()`). Zero DI overhead, sub-millisecond execution.
- **Use `Test.createTestingModule(...)`** for NestJS `@Injectable()` services, guards, interceptors, and event listeners where Nest resolves `@Inject(TOKEN)` tokens, repository tokens (`getRepositoryToken(Booking)`), and lifecycle hooks.

### 4.2 Typed Provider Mocking Pattern

```ts
export const SLOT_REPOSITORY = Symbol('SLOT_REPOSITORY');

// Inside booking.service.spec.ts
let service: BookingService;
let slotRepo: jest.Mocked<SlotRepository>;

beforeEach(async () => {
  const mockSlotRepo: jest.Mocked<SlotRepository> = {
    findById: jest.fn(),
    lockAndMarkBooked: jest.fn(),
    releaseSlot: jest.fn(),
  };

  const moduleRef = await Test.createTestingModule({
    providers: [
      BookingService,
      { provide: SLOT_REPOSITORY, useValue: mockSlotRepo },
    ],
  }).compile();

  service = moduleRef.get(BookingService);
  slotRepo = moduleRef.get(SLOT_REPOSITORY);
});
```

Notice there are **zero `as any` casts** (`JT-206`): if `SlotRepository` adds or renames a method, TypeScript fails compilation in the test immediately.

### 4.3 Testing Other NestJS Building Blocks

- **Guards (`RolesGuard`, `VerifiedPatientGuard`):** Build a minimal typed `ExecutionContext` stub returning `{ user }` from `switchToHttp().getRequest()`, and assert `canActivate(ctx)` returns `true` or throws `ForbiddenException`.
- **Custom Pipes:** Instantiate `new ParseCairoDatePipe()` directly and test `transform(value, metadata)` for valid ISO dates and `BadRequestException` on malformed inputs.
- **Exception Filters:** Instantiate `new GlobalExceptionFilter()` and pass a mocked `ArgumentsHost` (`status` / `json` spies) to verify the exact `{ success: false, error: { code, message } }` envelope.
- **Cache Logic:** Mock the `CacheStore` port and verify cache keys obey user/guest isolation (never storing user-specific data under public Home keys) and `del`/`invalidate` runs on domain events.
- **Event Consumers (`JT-706`):** Call `listener.handle(event)` **twice** with the same `eventId` and assert downstream side effects (email/SMS/notification insert) happened **once**.

---

## Part 5 — Hands-On Lab 1: Unit Testing DOCURA (Complete Code)

This lab implements and unit-tests three core DOCURA building blocks:
1. **`CancellationPolicy`** (pure domain logic, integer piastres, 24h00m00s boundary, `it.each` + fake timers)
2. **`BookingService`** (`Test.createTestingModule`, repository boundary mocks, domain events, error paths)
3. **`BookingConfirmationListener`** (idempotent event replay, `JT-706`)

### 5.1 Lab 1A — `cancellation.policy.ts` & `cancellation.policy.spec.ts`

```ts
// src/modules/booking/domain/cancellation.policy.ts
import { BadRequestException } from '@nestjs/common';

export interface CancellationDecision {
  eligibleForRefund: boolean;
  refundAmountPiastres: number;
  confirmationPrompt: string;
}

const TWENTY_FOUR_HOURS_MS = 24 * 60 * 60 * 1000;

export class CancellationPolicy {
  evaluate(
    appointmentStartsAt: Date,
    amountPaidPiastres: number,
    now: Date = new Date(),
  ): CancellationDecision {
    const msUntilStart = appointmentStartsAt.getTime() - now.getTime();

    if (msUntilStart <= 0) {
      throw new BadRequestException({
        code: 'APPOINTMENT_ALREADY_STARTED',
        message: 'Cannot cancel an appointment that has already started',
      });
    }

    // BR-20: exact 24h00m00s boundary counts as free cancellation
    if (msUntilStart >= TWENTY_FOUR_HOURS_MS) {
      return {
        eligibleForRefund: true,
        refundAmountPiastres: amountPaidPiastres,
        confirmationPrompt: 'No fees will be charged!',
      };
    }

    // BR-21: less than 24h -> cancelled, no refund
    return {
      eligibleForRefund: false,
      refundAmountPiastres: 0,
      confirmationPrompt: 'No refund available if you cancel now!',
    };
  }
}
```

```ts
// src/modules/booking/domain/cancellation.policy.spec.ts
import { BadRequestException } from '@nestjs/common';
import { CancellationPolicy } from './cancellation.policy';

describe('CancellationPolicy', () => {
  const policy = new CancellationPolicy();
  const appointmentStart = new Date('2026-06-16T14:00:00.000Z');
  const feePiastres = 50_000; // 500 EGP in minor units

  beforeEach(() => {
    jest.useFakeTimers();
  });

  afterEach(() => {
    jest.useRealTimers();
  });

  it.each([
    {
      label: 'exactly 24h00m00s before start',
      nowIso: '2026-06-15T14:00:00.000Z',
      expectedRefund: true,
      expectedPiastres: 50_000,
      expectedPrompt: 'No fees will be charged!',
    },
    {
      label: '48 hours before start',
      nowIso: '2026-06-14T14:00:00.000Z',
      expectedRefund: true,
      expectedPiastres: 50_000,
      expectedPrompt: 'No fees will be charged!',
    },
    {
      label: '23h59m59s before start (1 second inside penalty window)',
      nowIso: '2026-06-15T14:00:01.000Z',
      expectedRefund: false,
      expectedPiastres: 0,
      expectedPrompt: 'No refund available if you cancel now!',
    },
    {
      label: '1 minute before start',
      nowIso: '2026-06-16T13:59:00.000Z',
      expectedRefund: false,
      expectedPiastres: 0,
      expectedPrompt: 'No refund available if you cancel now!',
    },
  ])(
    'evaluates refund at $label',
    ({ nowIso, expectedRefund, expectedPiastres, expectedPrompt }) => {
      jest.setSystemTime(new Date(nowIso));

      const decision = policy.evaluate(appointmentStart, feePiastres);

      expect(decision).toStrictEqual({
        eligibleForRefund: expectedRefund,
        refundAmountPiastres: expectedPiastres,
        confirmationPrompt: expectedPrompt,
      });
    },
  );

  it('rejects cancellation at or after the appointment start time', () => {
    jest.setSystemTime(new Date('2026-06-16T14:00:00.000Z'));

    expect(() => policy.evaluate(appointmentStart, feePiastres)).toThrow(BadRequestException);
  });
});
```

### 5.2 Lab 1B — `booking.service.ts` & `booking.service.spec.ts`

```ts
// src/modules/booking/booking.service.ts
import {
  ConflictException,
  Inject,
  Injectable,
  NotFoundException,
} from '@nestjs/common';
import { EventEmitter2 } from '@nestjs/event-emitter';
import { CancellationPolicy } from './domain/cancellation.policy';

export interface Slot {
  id: string;
  doctorId: string;
  clinicId: string;
  startsAt: Date;
  feePiastres: number;
  status: 'AVAILABLE' | 'BOOKED';
}

export interface Booking {
  id: string;
  patientId: string;
  slotId: string;
  doctorId: string;
  clinicId: string;
  startsAt: Date;
  amountPaidPiastres: number;
  status: 'UPCOMING' | 'CANCELLED' | 'COMPLETED';
}

export interface SlotRepository {
  findById(slotId: string): Promise<Slot | null>;
  markBookedIfAvailable(slotId: string): Promise<boolean>;
  releaseSlot(slotId: string): Promise<void>;
}

export interface BookingRepository {
  create(input: Omit<Booking, 'id'>): Promise<Booking>;
  findByIdForPatient(bookingId: string, patientId: string): Promise<Booking | null>;
  markCancelled(bookingId: string, refundPiastres: number): Promise<Booking>;
}

export const SLOT_REPOSITORY = Symbol('SLOT_REPOSITORY');
export const BOOKING_REPOSITORY = Symbol('BOOKING_REPOSITORY');

@Injectable()
export class BookingService {
  constructor(
    @Inject(SLOT_REPOSITORY) private readonly slots: SlotRepository,
    @Inject(BOOKING_REPOSITORY) private readonly bookings: BookingRepository,
    private readonly cancellationPolicy: CancellationPolicy,
    private readonly events: EventEmitter2,
  ) {}

  async confirmBooking(patientId: string, slotId: string): Promise<Booking> {
    const slot = await this.slots.findById(slotId);
    if (!slot) {
      throw new NotFoundException({ code: 'SLOT_NOT_FOUND', message: 'Slot does not exist' });
    }

    const acquired = await this.slots.markBookedIfAvailable(slotId);
    if (!acquired) {
      throw new ConflictException({
        code: 'SLOT_ALREADY_BOOKED',
        message: 'This appointment slot is no longer available',
      });
    }

    const booking = await this.bookings.create({
      patientId,
      slotId: slot.id,
      doctorId: slot.doctorId,
      clinicId: slot.clinicId,
      startsAt: slot.startsAt,
      amountPaidPiastres: slot.feePiastres,
      status: 'UPCOMING',
    });

    this.events.emit('appointment.booked', {
      eventId: `evt-booked-${booking.id}`,
      bookingId: booking.id,
      patientId: booking.patientId,
      doctorId: booking.doctorId,
      startsAt: booking.startsAt.toISOString(),
    });

    return booking;
  }

  async cancelBooking(patientId: string, bookingId: string): Promise<Booking> {
    // DOCURA auth rule: non-owners receive 404 Not Found, never 403
    const booking = await this.bookings.findByIdForPatient(bookingId, patientId);
    if (!booking) {
      throw new NotFoundException({ code: 'BOOKING_NOT_FOUND', message: 'Booking not found' });
    }

    if (booking.status !== 'UPCOMING') {
      throw new ConflictException({
        code: 'BOOKING_NOT_CANCELLABLE',
        message: 'Only upcoming appointments can be cancelled',
      });
    }

    const decision = this.cancellationPolicy.evaluate(
      booking.startsAt,
      booking.amountPaidPiastres,
    );

    const cancelled = await this.bookings.markCancelled(
      booking.id,
      decision.refundAmountPiastres,
    );
    await this.slots.releaseSlot(booking.slotId);

    this.events.emit('appointment.cancelled', {
      eventId: `evt-cancelled-${booking.id}`,
      bookingId: booking.id,
      patientId,
      refundAmountPiastres: decision.refundAmountPiastres,
    });

    return cancelled;
  }
}
```

```ts
// src/modules/booking/booking.service.spec.ts
import { ConflictException, NotFoundException } from '@nestjs/common';
import { EventEmitter2 } from '@nestjs/event-emitter';
import { Test } from '@nestjs/testing';
import {
  BOOKING_REPOSITORY,
  Booking,
  BookingRepository,
  BookingService,
  SLOT_REPOSITORY,
  Slot,
  SlotRepository,
} from './booking.service';
import { CancellationPolicy } from './domain/cancellation.policy';

const makeSlot = (overrides: Partial<Slot> = {}): Slot => ({
  id: 'slot-1',
  doctorId: 'doc-1',
  clinicId: 'clinic-1',
  startsAt: new Date('2026-06-20T10:00:00.000Z'),
  feePiastres: 45_000,
  status: 'AVAILABLE',
  ...overrides,
});

const makeBooking = (overrides: Partial<Booking> = {}): Booking => ({
  id: 'booking-1',
  patientId: 'patient-1',
  slotId: 'slot-1',
  doctorId: 'doc-1',
  clinicId: 'clinic-1',
  startsAt: new Date('2026-06-20T10:00:00.000Z'),
  amountPaidPiastres: 45_000,
  status: 'UPCOMING',
  ...overrides,
});

describe('BookingService', () => {
  let service: BookingService;
  let slots: jest.Mocked<SlotRepository>;
  let bookings: jest.Mocked<BookingRepository>;
  let events: jest.Mocked<Pick<EventEmitter2, 'emit'>>;

  beforeEach(async () => {
    const slotRepoMock: jest.Mocked<SlotRepository> = {
      findById: jest.fn(),
      markBookedIfAvailable: jest.fn(),
      releaseSlot: jest.fn(),
    };

    const bookingRepoMock: jest.Mocked<BookingRepository> = {
      create: jest.fn(),
      findByIdForPatient: jest.fn(),
      markCancelled: jest.fn(),
    };

    const eventsMock: jest.Mocked<Pick<EventEmitter2, 'emit'>> = {
      emit: jest.fn(),
    };

    const moduleRef = await Test.createTestingModule({
      providers: [
        BookingService,
        CancellationPolicy, // Real pure policy runs unmocked (JT-201)
        { provide: SLOT_REPOSITORY, useValue: slotRepoMock },
        { provide: BOOKING_REPOSITORY, useValue: bookingRepoMock },
        { provide: EventEmitter2, useValue: eventsMock },
      ],
    }).compile();

    service = moduleRef.get(BookingService);
    slots = moduleRef.get(SLOT_REPOSITORY);
    bookings = moduleRef.get(BOOKING_REPOSITORY);
    events = moduleRef.get(EventEmitter2);
  });

  describe('confirmBooking', () => {
    it('creates an upcoming booking using server slot fee and emits appointment.booked', async () => {
      const slot = makeSlot({ feePiastres: 60_000 });
      const created = makeBooking({ amountPaidPiastres: 60_000 });
      slots.findById.mockResolvedValue(slot);
      slots.markBookedIfAvailable.mockResolvedValue(true);
      bookings.create.mockResolvedValue(created);

      const result = await service.confirmBooking('patient-1', 'slot-1');

      expect(result).toStrictEqual(created);
      expect(bookings.create).toHaveBeenCalledWith(
        expect.objectContaining({
          patientId: 'patient-1',
          slotId: 'slot-1',
          amountPaidPiastres: 60_000,
          status: 'UPCOMING',
        }),
      );
      expect(events.emit).toHaveBeenCalledWith(
        'appointment.booked',
        expect.objectContaining({
          bookingId: 'booking-1',
          patientId: 'patient-1',
        }),
      );
    });

    it('throws NotFoundException when the slot does not exist', async () => {
      slots.findById.mockResolvedValue(null);

      await expect(service.confirmBooking('patient-1', 'missing')).rejects.toThrow(
        NotFoundException,
      );
      expect(bookings.create).not.toHaveBeenCalled();
    });

    it('throws ConflictException when the slot is already booked concurrently', async () => {
      slots.findById.mockResolvedValue(makeSlot());
      slots.markBookedIfAvailable.mockResolvedValue(false);

      await expect(service.confirmBooking('patient-1', 'slot-1')).rejects.toThrow(
        ConflictException,
      );
      expect(bookings.create).not.toHaveBeenCalled();
      expect(events.emit).not.toHaveBeenCalled();
    });
  });

  describe('cancelBooking', () => {
    beforeEach(() => {
      jest.useFakeTimers().setSystemTime(new Date('2026-06-18T10:00:00.000Z'));
    });

    afterEach(() => {
      jest.useRealTimers();
    });

    it('refunds full amount, releases slot, and emits appointment.cancelled when >= 24h away', async () => {
      const upcoming = makeBooking({ amountPaidPiastres: 45_000 });
      const cancelled = makeBooking({ status: 'CANCELLED' });
      bookings.findByIdForPatient.mockResolvedValue(upcoming);
      bookings.markCancelled.mockResolvedValue(cancelled);

      const result = await service.cancelBooking('patient-1', 'booking-1');

      expect(result.status).toBe('CANCELLED');
      expect(bookings.markCancelled).toHaveBeenCalledWith('booking-1', 45_000);
      expect(slots.releaseSlot).toHaveBeenCalledWith('slot-1');
      expect(events.emit).toHaveBeenCalledWith(
        'appointment.cancelled',
        expect.objectContaining({ refundAmountPiastres: 45_000 }),
      );
    });

    it('throws NotFoundException when booking belongs to another patient', async () => {
      bookings.findByIdForPatient.mockResolvedValue(null);

      await expect(service.cancelBooking('intruder-2', 'booking-1')).rejects.toThrow(
        NotFoundException,
      );
      expect(slots.releaseSlot).not.toHaveBeenCalled();
    });
  });
});
```

### 5.3 Lab 1C — Idempotent Event Listener Test (`JT-706`)

```ts
// src/modules/notification/booking-confirmation.listener.ts
import { Inject, Injectable } from '@nestjs/common';
import { OnEvent } from '@nestjs/event-emitter';

export interface AppointmentBookedEvent {
  eventId: string;
  bookingId: string;
  patientId: string;
  doctorId: string;
  startsAt: string;
}

export interface ProcessedEventStore {
  claim(eventId: string): Promise<boolean>; // returns false if already processed
}

export interface NotificationSender {
  sendBookingConfirmation(patientId: string, bookingId: string): Promise<void>;
}

export const PROCESSED_EVENT_STORE = Symbol('PROCESSED_EVENT_STORE');
export const NOTIFICATION_SENDER = Symbol('NOTIFICATION_SENDER');

@Injectable()
export class BookingConfirmationListener {
  constructor(
    @Inject(PROCESSED_EVENT_STORE) private readonly processedEvents: ProcessedEventStore,
    @Inject(NOTIFICATION_SENDER) private readonly notifier: NotificationSender,
  ) {}

  @OnEvent('appointment.booked')
  async handle(event: AppointmentBookedEvent): Promise<void> {
    const claimed = await this.processedEvents.claim(event.eventId);
    if (!claimed) {
      return; // Idempotent skip on duplicate delivery
    }

    await this.notifier.sendBookingConfirmation(event.patientId, event.bookingId);
  }
}
```

```ts
// src/modules/notification/booking-confirmation.listener.spec.ts
import { Test } from '@nestjs/testing';
import {
  AppointmentBookedEvent,
  BookingConfirmationListener,
  NOTIFICATION_SENDER,
  NotificationSender,
  PROCESSED_EVENT_STORE,
  ProcessedEventStore,
} from './booking-confirmation.listener';

describe('BookingConfirmationListener', () => {
  let listener: BookingConfirmationListener;
  let notifier: jest.Mocked<NotificationSender>;

  beforeEach(async () => {
    const seen = new Set<string>();
    const fakeStore: ProcessedEventStore = {
      claim: async (eventId: string) => {
        if (seen.has(eventId)) return false;
        seen.add(eventId);
        return true;
      },
    };

    const notifierMock: jest.Mocked<NotificationSender> = {
      sendBookingConfirmation: jest.fn().mockResolvedValue(undefined),
    };

    const moduleRef = await Test.createTestingModule({
      providers: [
        BookingConfirmationListener,
        { provide: PROCESSED_EVENT_STORE, useValue: fakeStore },
        { provide: NOTIFICATION_SENDER, useValue: notifierMock },
      ],
    }).compile();

    listener = moduleRef.get(BookingConfirmationListener);
    notifier = moduleRef.get(NOTIFICATION_SENDER);
  });

  it('sends confirmation exactly once even if the same event is delivered twice (JT-706)', async () => {
    const event: AppointmentBookedEvent = {
      eventId: 'evt-booked-123',
      bookingId: 'booking-123',
      patientId: 'patient-1',
      doctorId: 'doc-1',
      startsAt: '2026-06-20T10:00:00.000Z',
    };

    await listener.handle(event);
    await listener.handle(event); // Broker retry / duplicate delivery

    expect(notifier.sendBookingConfirmation).toHaveBeenCalledTimes(1);
    expect(notifier.sendBookingConfirmation).toHaveBeenCalledWith('patient-1', 'booking-123');
  });
});
```

---

## Part 6 — Integration Testing in NestJS + Jest + Supertest

### 6.1 What Only Integration Tests Can Prove

Unit tests mock the boundaries, which means they **cannot** verify:
- NestJS `@Module` dependency wiring (`MissingProviderError` at boot)
- Global route prefixes (`app.setGlobalPrefix('api/v1')`)
- `ValidationPipe` rejecting unknown properties (`forbidNonWhitelisted: true`) and transforming primitives (`transform: true`)
- Authentication & Authorization Guards (`401` vs `403` vs `404`)
- Global `ExceptionFilter` formatting (`{ success: false, error: { code, message } }`)
- PostgreSQL constraints (unique indexes, foreign keys, `SELECT ... FOR UPDATE` row locks)

### 6.2 Shared `configureApp(app)` Rule

Never copy-paste `app.useGlobalPipes(...)` between `src/main.ts` and `test/*.e2e-spec.ts`. Extract a single `configureApp(app: INestApplication)` function so your integration tests exercise the exact production HTTP pipeline.

### 6.3 Selective Overrides (`.overrideProvider` / `.overrideGuard`)

In integration tests, keep Controllers, Pipes, Filters, Services, Repositories, and PostgreSQL **real**. Only override **external network boundaries** (payment provider HTTP SDKs, SMTP mailers, LLM APIs) using `.overrideProvider(PAYMENT_GATEWAY).useValue(fakeGateway)`.

### 6.4 Database Isolation & Concurrency Pitfalls (`JT-604`, `JT-310`)

| Strategy | Pros | Cons / Watch Out |
| --- | --- | --- |
| **Testcontainers (`@testcontainers/postgresql`)** | Zero setup on dev machines; matches production Postgres version; disposable | ~2–4s startup once in `beforeAll` (Docker required) |
| **Dedicated `.env.test` Postgres DB** | Fast startup; simple CI service container | Must ensure `NODE_ENV=test` and never reuse dev DB (`JT-006`) |
| **`TRUNCATE ... RESTART IDENTITY CASCADE` in `beforeEach`** | Clean state per test; works across concurrent connections | Slightly slower than transaction rollback if truncating 50+ tables |
| **Transaction rollback per test** | Ultra-fast single-connection rollback | **Breaks concurrency tests (`Promise.all`)** because other connections cannot see uncommitted fixtures! |

> **Golden Rule (`JT-606`):** Always close `await app.close()` in `afterAll` (and stop any Testcontainer if used) so NestJS closes TypeORM/Prisma pools and Jest exits with code `0` without `--forceExit`.

---

## Part 7 — Hands-On Lab 2: Integration Testing DOCURA (Complete Code)

### 7.1 `test/jest-e2e.json` & `package.json` Scripts

```json
{
  "moduleFileExtensions": ["js", "json", "ts"],
  "rootDir": ".",
  "testEnvironment": "node",
  "testRegex": ".e2e-spec.ts$",
  "transform": {
    "^.+\\.ts$": ["ts-jest", { "tsconfig": "tsconfig.json" }]
  },
  "clearMocks": true,
  "restoreMocks": true
}
```

```jsonc
// package.json scripts
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:cov": "jest --coverage",
    "test:e2e": "jest --config ./test/jest-e2e.json --runInBand"
  }
}
```

### 7.2 Shared Bootstrap Helper (`src/app.setup.ts`)

```ts
// src/app.setup.ts
import { INestApplication, ValidationPipe } from '@nestjs/common';
import { GlobalHttpExceptionFilter } from './common/filters/global-http-exception.filter';

export function configureApp(app: INestApplication): INestApplication {
  app.setGlobalPrefix('api/v1');
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      transform: true,
      forbidNonWhitelisted: true,
    }),
  );
  app.useGlobalFilters(new GlobalHttpExceptionFilter());
  return app;
}
```

### 7.3 `test/booking.e2e-spec.ts` (HTTP Contract + Real DB + Concurrency)

```ts
// test/booking.e2e-spec.ts
import { INestApplication } from '@nestjs/common';
import { Test } from '@nestjs/testing';
import request from 'supertest';
import { DataSource } from 'typeorm';
import { AppModule } from '../src/app.module';
import { configureApp } from '../src/app.setup';
import { PAYMENT_GATEWAY, PaymentGateway } from '../src/modules/payment/payment.gateway';

describe('Bookings API (Integration)', () => {
  let app: INestApplication;
  let dataSource: DataSource;
  let patient1Token: string;
  let patient2Token: string;
  let guestToken: string;
  let slotId: string;

  const fakePaymentGateway: jest.Mocked<PaymentGateway> = {
    chargeHold: jest.fn().mockResolvedValue({ providerRef: 'pay_test_123', status: 'PAID' }),
    refundCharge: jest.fn().mockResolvedValue({ refundRef: 'ref_test_123', status: 'PENDING' }),
  };

  beforeAll(async () => {
    const moduleRef = await Test.createTestingModule({
      imports: [AppModule],
    })
      .overrideProvider(PAYMENT_GATEWAY)
      .useValue(fakePaymentGateway)
      .compile();

    app = configureApp(moduleRef.createNestApplication());
    await app.init();

    dataSource = moduleRef.get(DataSource);
  });

  beforeEach(async () => {
    // Isolate every test cleanly across connections (JT-604)
    await dataSource.query(
      'TRUNCATE TABLE "bookings", "slots", "doctors", "users" RESTART IDENTITY CASCADE',
    );

    const seeded = await seedBookingScenario(dataSource);
    patient1Token = seeded.patient1Token;
    patient2Token = seeded.patient2Token;
    guestToken = seeded.guestToken;
    slotId = seeded.freeSlotId;
  });

  afterAll(async () => {
    // Clean teardown prevents open handle leaks (JT-606, JT-004)
    await app.close();
  });

  it('rejects unauthenticated requests with 401', async () => {
    const res = await request(app.getHttpServer())
      .post('/api/v1/bookings')
      .send({ slotId });

    expect(res.status).toBe(401);
  });

  it('rejects guest accounts with 403 Forbidden', async () => {
    const res = await request(app.getHttpServer())
      .post('/api/v1/bookings')
      .set('Authorization', `Bearer ${guestToken}`)
      .send({ slotId });

    expect(res.status).toBe(403);
  });

  it('rejects extra non-whitelisted DTO fields with 400 and standard error envelope (JT-707)', async () => {
    const res = await request(app.getHttpServer())
      .post('/api/v1/bookings')
      .set('Authorization', `Bearer ${patient1Token}`)
      .send({ slotId, role: 'admin', feePiastres: 1 });

    expect(res.status).toBe(400);
    expect(res.body).toMatchObject({
      success: false,
      error: {
        code: expect.any(String),
      },
    });
  });

  it('creates a confirmed booking and persists it in PostgreSQL', async () => {
    const res = await request(app.getHttpServer())
      .post('/api/v1/bookings')
      .set('Authorization', `Bearer ${patient1Token}`)
      .send({ slotId });

    expect(res.status).toBe(201);
    expect(res.body).toMatchObject({
      success: true,
      data: {
        slotId,
        status: 'UPCOMING',
      },
    });

    const rows = await dataSource.query('SELECT status FROM bookings WHERE slot_id = $1', [slotId]);
    expect(rows).toHaveLength(1);
    expect(rows[0].status).toBe('UPCOMING');
  });

  it('prevents double-booking when two patients book the same slot simultaneously (JT-310)', async () => {
    const [res1, res2] = await Promise.all([
      request(app.getHttpServer())
        .post('/api/v1/bookings')
        .set('Authorization', `Bearer ${patient1Token}`)
        .send({ slotId }),
      request(app.getHttpServer())
        .post('/api/v1/bookings')
        .set('Authorization', `Bearer ${patient2Token}`)
        .send({ slotId }),
    ]);

    const statuses = [res1.status, res2.status].sort((a, b) => a - b);
    expect(statuses).toEqual([201, 409]);

    const countResult = await dataSource.query(
      'SELECT COUNT(*)::int AS total FROM bookings WHERE slot_id = $1',
      [slotId],
    );
    expect(countResult[0].total).toBe(1);
  });
});
```

---

## Part 8 — Coverage, TDD & CI Strategy

### 8.1 Understanding Coverage Metrics (`JT-702`)

| Metric | What It Measures | Blind Spot |
| --- | --- | --- |
| **Statements** | Executable statements run | Can hit 95% with zero `expect()` assertions (`JT-402`) |
| **Branches** | `if`/`else`, `switch`, `?:` paths executed | Best proxy for missed error paths and edge cases |
| **Functions** | Functions invoked | Doesn't prove return values were checked |
| **Lines** | Source lines executed | Inflated by boilerplate / DTOs |

> **Rule:** Treat 80%+ branch coverage on domain services and policies as a **floor**, never a finish line. Ask: *"If I flip `<` to `<=` or delete a `throw`, does a test go red?"* (That is the idea behind **mutation testing** with tools like Stryker.)

### 8.2 Test-Driven Development (Red → Green → Refactor)

1. **Red:** Write one failing test for the next concrete rule (e.g., `23h59m59s` yields 0 refund).
2. **Green:** Write the simplest code that makes the test pass.
3. **Refactor:** Clean up duplication, extract helpers/policies, keep tests green.

**Best fit for TDD:** Pure domain policies (`CancellationPolicy`), calculators, state transitions, and bug fixes (write the regression test first, watch it fail, then fix).

### 8.3 CI Pipeline Execution Split

```yaml
# Recommended 2-stage CI check
unit-tests:
  run: npm run test:cov        # Runs in <10s on every commit/PR

integration-tests:
  run: npm run test:e2e        # Spins up Postgres/Redis (Docker/Testcontainers) on PRs & main
```

---

## Part 9 — Testing Anti-Patterns & Bootcamp `JT-###` Checklist

### 9.1 The Deadliest Anti-Patterns (`standards/testing-jest.md`)

| Rule ID | Anti-Pattern | Why It Breaks Teams | Fix |
| --- | --- | --- | --- |
| `JT-203` | Mocking the unit under test (`jest.mock('./booking.service')`) | Test can never fail; green CI lies | Test the real unit; mock only I/O collaborators |
| `JT-406` | NestJS CLI boilerplate (`expect(service).toBeDefined()` only) | Zero business rules verified | Replace/extend with invariant & error-path specs |
| `JT-501` | Forgetting `await` on `expect(...).rejects.toThrow(...)` | Test completes before rejection settles | Always `await expect(...).rejects...` |
| `JT-304` | `try/catch` assertion without `expect.assertions(1)` | Silently passes if SUT forgets to throw | Use `await expect(...).rejects.toThrow(Class)` |
| `JT-503` | Real `setTimeout` waits (`await new Promise(r => setTimeout(r, 1000))`) | Slow and flaky under CI load | Use `jest.useFakeTimers().setSystemTime(...)` |
| `JT-004` | Setting `forceExit: true` in Jest config | Masks open DB pools & socket leaks | Close Nest app & connections in `afterAll` (`JT-606`) |
| `JT-201` | Mocking pure helpers/calculators (`CancellationPolicy`) | Domain math goes untested | Mock I/O boundaries only; run pure logic for real |
| `JT-202` | Real DB/HTTP calls inside `*.spec.ts` unit tests | Slow, brittle, risks deleting dev data | Keep I/O mocked in unit specs; move DB tests to `test/*.e2e-spec.ts` |
| `JT-401` | Weak assertions (`expect(res).toBeDefined()`) | Passes for `{}` or wrong values | Assert exact fields with `toStrictEqual` or `toMatchObject` |
| `JT-604` | Shared DB state across integration tests | Test #1's rows break Test #4 | Truncate tables or isolate fixtures in `beforeEach` |
| `JT-706` | Untested duplicate event replay | Broker retries send duplicate emails/charges | Dispatch the same `eventId` twice and assert `Times(1)` |
| `JT-310` | Sequential-only tests on scarce slots/inventory | Double-booking race conditions ship to prod | Fire `Promise.all` concurrent requests and assert `[201, 409]` |

### 9.2 Pre-PR Self-Audit Checklist

- [ ] Every service, policy, guard, and event listener with branching logic has a colocated `*.spec.ts`.
- [ ] Unit specs have zero real DB/Redis/HTTP calls and zero `as any` mock casts.
- [ ] Every documented failure mode (`NotFoundException`, `ConflictException`, `UnauthorizedException`, boundary cutoffs) has a negative test.
- [ ] Every async `.resolves`/`.rejects` assertion is `await`ed.
- [ ] No `it.only` / `describe.only` / `.skip` left in the diff (`JT-605`).
- [ ] Integration suite uses `configureApp(app)`, resets Postgres in `beforeEach`, tests `400`/`401`/`403`/`201` + `Promise.all` concurrency, and exits cleanly without `--forceExit`.

---

## Part 10 — Hands-On Workshop & Take-Home Exercises (DOCURA)

Apply what we built today directly inside your DOCURA repository:

1. **Exercise 1 — Email Verification OTP Policy (`modules/auth`):**
   - Unit-test `OtpService` using `jest.useFakeTimers()` (`BR-05`, `BR-08`):
     - Valid 4-digit code succeeds at `2m59s` and fails at `3m01s`.
     - Submitting a `password_reset` code to `email_verification` fails.
     - 5 consecutive wrong attempts invalidate the code.
     - Resend before `60s` throws `TooManyRequestsException`.
2. **Exercise 2 — Slot Hold Expiry & Concurrent Hold (`modules/booking`):**
   - Write an integration test in `test/holds.e2e-spec.ts` that:
     - Fires two concurrent `POST /api/v1/holds` requests via `Promise.all` for the same slot and asserts `[201, 409]`.
     - Advances/expires a hold past 10 minutes and verifies another patient can now hold and book that slot (`BR-18`).
3. **Exercise 3 — Cache Invalidation Listener (`modules/catalog`):**
   - Unit-test the consumer listening to `doctor.rating_changed` and `appointment.booked`:
     - Verify the affected cache keys are invalidated.
     - Verify duplicate replay of the same event is safe and idempotent (`JT-706`), and Redis errors degrade gracefully without crashing the booking flow.
