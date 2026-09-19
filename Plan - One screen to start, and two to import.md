# One screen to start, and two to import — implementation plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development
> (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps
> use checkbox (`- [ ]`) syntax for tracking.

**Goal:** The first-run wizard becomes one screen, the Notion connection becomes two
gestures, and the import becomes two screens — by deleting steps that only confirmed what
the server had already guessed.

**Architecture:** Almost entirely deletion and re-mounting. One API change — the
onboarding stamp moves from the preferences step to the account creation that precedes it,
because the routing guard reads that stamp and a wizard with nothing left to ask would
otherwise bounce every new account forever. On the web side, four wizard steps and one
import step are deleted; the columns and people steps survive untouched as components and
are mounted inside a folded panel instead of as steps of their own.

**Tech Stack:** Kotlin / Spring Boot / Exposed / Postgres 16 on the API side; Next, React,
TanStack Query, Vitest on the web side; Playwright for e2e; Testcontainers for the Kotlin
tests.

**Spec:** [One screen to start, and two to import](https://github.com/Tykok/Kanso/wiki/Spec---One-screen-to-start,-and-two-to-import)

## Global Constraints

- **Hand-formatted at 100 columns. Never run a formatter.** No prettier, no ktlint, no
  reformat-on-save. One formatter run is a whole-repository diff nobody can review.
- **Code, comments, commit messages and PR bodies in English.**
- **Comments explain *why*.** A comment restating the line below it is noise. Read the
  neighbours before writing one — several of the comments being deleted here carry the
  argument for the thing being deleted, and the replacement has to carry it instead.
- **No migration.** Nothing in this plan changes the schema. `onboarded_at` and
  `setup_completed_at` already exist.
- **Node 22** for anything under `apps/web`. Under Node 20.14 pnpm silently skips the
  rolldown binding and Vitest dies on a missing `@rolldown/binding-*`.
- **Testcontainers needs a Docker daemon up** for `./gradlew test`.
- **Never run the e2e suite against the default `kanso` compose project** — it shares the
  Postgres holding the real roadmap. Use `docker compose -p kanso_e2e up -d --build --wait`.
  Never `down -v` on the default project.
- Branch: the worktree `fix-notion-setup` already carries the two bug-fix commits this
  work follows from. Cut from there, or from `main` once they land.

---

## File Structure

**API — modified**

| File | Change |
|---|---|
| `auth/LocalAuthService.kt` | `claimOwner` stamps the onboarding and marks the instance set up |
| `auth/InvitationService.kt` | `accept` stamps the onboarding |
| `test/auth/LocalAuthTest.kt` | one test for the owner's stamp |
| `test/auth/InvitationTest.kt` | one test for the invited account's stamp |

**Web — deleted**

| File | Why it goes |
|---|---|
| `components/setup/notion-step.tsx` (+ `.test.tsx`) | Notion moves to settings whole |
| `components/setup/google-step.tsx` | Google was already a settings section too |
| `components/setup/preferences-step.tsx` | `settings/appearance-section.tsx` is the same screen |
| `components/setup/done-step.tsx` | a summary of steps that no longer exist |
| `components/setup/notion-import-card.tsx` (+ `.test.tsx`) | its one live part is `ImportFirstTeam`, already shared |
| `components/inbox/import-step-one.tsx` | discovery is the plan screen's loading state |

**Web — modified**

| File | Change |
|---|---|
| `app/setup/page.tsx` | one screen: the account, or a redirect |
| `components/setup/frame.tsx` | `StepRail` and `STEP_NAMES` go; `SetupPage`, `FormCard`, `MessageCard` stay (the sign-in screen uses them) |
| `components/setup/account-step.tsx` | `head` prop goes with the rail |
| `components/settings/connections-section.tsx` | saving the page creates the databases; token and its test fold away |
| `components/inbox/import-dialog.tsx` | five steps to two |
| `components/inbox/import-step-two.tsx` → `import-plan.tsx` | hosts the folded panel |
| `components/inbox/import-step-three.tsx` → `import-confirm.tsx` | rename only |
| `components/inbox/import-steps.test.tsx` → `import-counts.test.tsx` | two steps to read, not three |
| `components/inbox/import-step-two.test.tsx` → `import-plan.test.tsx` | rename, plus the panel's tests |
| `lib/api/core.ts` | `completeSetup` loses its last caller and goes |

**Web — created**

| File | Responsibility |
|---|---|
| `components/inbox/import-details.tsx` | the folded panel: its summary line, and the two components it mounts when open |
| `components/inbox/import-details-summary.ts` | the counted sentence, pure and tested on its own |
| `components/settings/connections-section.test.tsx` | the Notion card's two gestures |

---

## Task 1: The onboarding stamp moves to account creation

The routing guard sends anybody without `onboarded_at` back into the wizard. The
preferences step sets it today, so it has to be set by the account creation before that
step can be deleted — otherwise every new account loops.

`claimOwner` also marks the instance set up. `setup_completed_at` had exactly one writer,
the wizard's last step, and no reader in the web app at all; leaving it permanently null
would make the field a lie rather than a simplification.

**Files:**
- Modify: `apps/api/src/main/kotlin/dev/kanso/auth/LocalAuthService.kt`
- Modify: `apps/api/src/main/kotlin/dev/kanso/auth/InvitationService.kt`
- Test: `apps/api/src/test/kotlin/dev/kanso/auth/LocalAuthTest.kt`
- Test: `apps/api/src/test/kotlin/dev/kanso/auth/InvitationTest.kt`

**Interfaces:**
- Consumes: `PreferencesService.save(userId: UUID, patch: PreferencesPatch): Preferences`
  and `InstanceSettingsService.markSetupCompleted()`, both already present.
- Produces: nothing new. After this task, `preferences.get(user.id).onboardedAt` is
  non-null for every account either constructor creates.

- [ ] **Step 1: Write the failing tests**

In `LocalAuthTest.kt`, add the autowired service and the test:

```kotlin
	@Autowired lateinit var preferences: PreferencesService

	/**
	 * The wizard's last step used to stamp this. With the wizard down to one screen there
	 * is no later step to do it, and the routing guard reads the stamp — unstamped, every
	 * new owner is sent back to a wizard that has nothing left to ask.
	 */
	@Test
	fun `claiming the instance stamps the onboarding`() {
		val owner = localAuth.claimOwner("stamped@kanso.test", "Stamped", "a-long-enough-password")

		assertNotNull(preferences.get(owner.id).onboardedAt)
	}
```

In `InvitationTest.kt`, the same for the other way in:

```kotlin
	@Autowired lateinit var preferences: PreferencesService

	@Test
	fun `accepting an invitation stamps the onboarding`() {
		val (token, _) = invitations.create(owner().id, null, InstanceRole.MEMBER)

		val invited = invitations.accept(token, "joined@kanso.test", "Joined", "a-long-enough-password")

		assertNotNull(preferences.get(invited.id).onboardedAt)
	}
```

Add `import dev.kanso.settings.PreferencesService` and `import kotlin.test.assertNotNull`
to both files.

- [ ] **Step 2: Run them and watch them fail**

```bash
cd apps/api && ./gradlew test --tests "dev.kanso.auth.LocalAuthTest" --tests "dev.kanso.auth.InvitationTest"
```

Expected: both new tests fail on `assertNotNull` — the value is null, because nothing
writes it yet.

- [ ] **Step 3: Stamp it in `LocalAuthService.claimOwner`**

Add the two dependencies to the constructor:

```kotlin
class LocalAuthService(
	private val users: UserRepository,
	private val attempts: LoginAttemptLog,
	private val encoder: PasswordEncoder,
	private val preferences: PreferencesService,
	private val settings: InstanceSettingsService,
) {
```

and at the end of `claimOwner`, before it returns the user:

```kotlin
		/*
		 * Both stamps belong to the act of claiming, not to a later screen.
		 *
		 * `onboarded_at` is read by the routing guard, which sends an unstamped account
		 * into the wizard; the wizard is one screen now and that screen is this endpoint,
		 * so an account created here has already seen everything there is to see.
		 * `setup_completed_at` had one writer — the wizard's last step — and no reader in
		 * the web app, and a field that can now never be set is worse than one nobody
		 * reads.
		 */
		preferences.save(owner.id, PreferencesPatch(onboarded = true))
		settings.markSetupCompleted()
```

Name the local to match whatever `claimOwner` already calls the created user. Imports:
`dev.kanso.settings.InstanceSettingsService`, `dev.kanso.settings.PreferencesPatch`,
`dev.kanso.settings.PreferencesService`.

- [ ] **Step 4: Stamp it in `InvitationService.accept`**

Same dependency, same call, no `markSetupCompleted` — an invited member claims nothing:

```kotlin
		// The wizard an invited account used to be sent through asked for preferences and
		// nothing else, and settings asks for those better. See `LocalAuthService.claimOwner`.
		preferences.save(created.id, PreferencesPatch(onboarded = true))
```

- [ ] **Step 5: Run the two suites and watch them pass**

```bash
cd apps/api && ./gradlew test --tests "dev.kanso.auth.LocalAuthTest" --tests "dev.kanso.auth.InvitationTest"
```

Expected: PASS. Then the whole suite, because `LocalAuthService`'s constructor changed and
several tests build it:

```bash
cd apps/api && ./gradlew test
```

- [ ] **Step 6: Commit**

```bash
git add apps/api/src/main/kotlin/dev/kanso/auth apps/api/src/test/kotlin/dev/kanso/auth
git commit -m "feat(api): creating the account is what finishes the setup"
```

---

## Task 2: The wizard is one screen

**Files:**
- Modify: `apps/web/src/app/setup/page.tsx`
- Modify: `apps/web/src/components/setup/frame.tsx` (delete `StepRail`, `STEP_NAMES`, `StepId`)
- Modify: `apps/web/src/components/setup/account-step.tsx` (drop the `head` prop)
- Modify: `apps/web/src/lib/api/core.ts` (delete `completeSetup`)
- Delete: `notion-step.tsx`, `notion-step.test.tsx`, `google-step.tsx`,
  `preferences-step.tsx`, `done-step.tsx`, `notion-import-card.tsx`,
  `notion-import-card.test.tsx` — all under `apps/web/src/components/setup/`
- **Do not delete `components/setup/preview.tsx`.** `PreferencePreview` looks like it
  belongs to the step being deleted and does not: `settings/appearance-section.tsx` imports
  it, and that screen is the one inheriting the whole job. It stays where it is, under a
  `setup/` directory that has become a smaller thing than its name — moving it is a rename
  for its own sake and this plan does not do it.

**Interfaces:**
- Consumes: Task 1's stamp. Without it this task loops the app between `/` and `/setup`.
- Produces: `/setup` renders `AccountStep` when `needsOwner`, and redirects otherwise.

- [ ] **Step 1: Rewrite `app/setup/page.tsx`**

The whole file, replacing what is there:

```tsx
"use client";

import Link from "next/link";
import { useRouter } from "next/navigation";
import { useEffect } from "react";
import { AccountStep } from "@/components/setup/account-step";
import { useSetupState } from "@/components/setup/data";
import { messageFor } from "@/components/setup/fields";
import { MessageCard, SetupPage } from "@/components/setup/frame";
import { ApiError } from "@/lib/api";
import { useMe } from "@/lib/queries";

/**
 * Claiming the instance, and nothing else.
 *
 * This was four steps: the account, Notion, Google, preferences, and a summary of the
 * three that could be skipped. Every one of those had a settings screen of its own, and
 * the wizard's copy was the one nobody came back to. What is left is the single
 * irreversible act — creating the owner — and `onboarded_at` is stamped by the endpoint
 * that performs it, so nothing sends anybody back here afterwards.
 */
export default function SetupRoute() {
  const router = useRouter();
  const setup = useSetupState();
  const me = useMe();

  const signedIn = me.data !== undefined;
  const claimed = setup.data !== undefined && !setup.data.needsOwner;

  useEffect(() => {
    // Nothing to claim and somebody to be: the board is where they were going.
    if (claimed && signedIn) router.replace("/");
  }, [claimed, signedIn, router]);

  if (setup.error) {
    return (
      <SetupPage>
        <MessageCard title="Cannot reach the instance">
          <p className="m-0 text-12 text-urgent">{messageFor(setup.error)}</p>
          <div className="flex flex-wrap items-center gap-2">
            <button type="button" className="button" onClick={() => setup.refetch()}>
              Try again
            </button>
          </div>
        </MessageCard>
      </SetupPage>
    );
  }

  if (setup.isPending || me.isPending || !setup.data) {
    return (
      <SetupPage>
        <MessageCard title="Setup">
          <p className="m-0 text-11 text-faint">Reading the instance state…</p>
        </MessageCard>
      </SetupPage>
    );
  }

  // Said rather than redirected: a bounce between /setup and /login is the one way this
  // can loop, and an owner who is merely signed out is not an error.
  if (claimed && me.error instanceof ApiError && me.error.status === 401) {
    return (
      <SetupPage>
        <MessageCard title="This instance already has an owner">
          <p className="m-0 text-13 text-muted-foreground">
            Sign in — everything the wizard used to ask for is in settings.
          </p>
          <div className="flex flex-wrap items-center gap-2">
            <Link className="button button-primary" href="/login">
              Go to sign in
            </Link>
          </div>
        </MessageCard>
      </SetupPage>
    );
  }

  if (!setup.data.needsOwner) {
    return (
      <SetupPage>
        <MessageCard title="Setup">
          <p className="m-0 text-11 text-faint">Opening Kanso…</p>
        </MessageCard>
      </SetupPage>
    );
  }

  return (
    <SetupPage>
      <AccountStep onDone={() => router.replace("/")} />
    </SetupPage>
  );
}
```

- [ ] **Step 2: Drop the `head` prop from `AccountStep`**

In `account-step.tsx`, the signature becomes

```tsx
export function AccountStep({ onDone }: { onDone: () => void }) {
```

and the `head={head}` line goes from its `<FormCard>`. Remove the now-unused `ReactNode`
import if nothing else in the file uses it.

- [ ] **Step 3: Delete the steps and the rail**

```bash
cd apps/web && rm \
  src/components/setup/notion-step.tsx \
  src/components/setup/notion-step.test.tsx \
  src/components/setup/google-step.tsx \
  src/components/setup/preferences-step.tsx \
  src/components/setup/done-step.tsx \
  src/components/setup/notion-import-card.tsx \
  src/components/setup/notion-import-card.test.tsx
```

`preview.tsx` is not in that list on purpose — see the file structure above.

In `frame.tsx`, delete `StepId`, `STEP_NAMES` and `StepRail`, and the `head` prop from
`FormCardProps` and from `FormCard`'s signature and body. `SetupPage`, `MessageCard` and
the rest of `FormCard` stay — the sign-in screen is built out of them.

In `lib/api/core.ts`, delete `completeSetup`. The route it calls stays on the API; what
goes is a client method whose only caller was the wizard's last step.

- [ ] **Step 4: Follow the compiler**

```bash
cd apps/web && pnpm build
```

Expected: errors naming every remaining import of a deleted file. Fix each by deleting the
import and its use. `ImportDialog` is still mounted by `settings/connections-section.tsx`
and by `organise/triage-view.tsx`; neither of those is being deleted.

- [ ] **Step 5: Run the suite**

```bash
cd apps/web && pnpm test
```

Expected: PASS, with two test files fewer than before.

- [ ] **Step 6: Commit**

```bash
git add -A apps/web/src
git commit -m "feat(web): the wizard is the account screen"
```

---

## Task 3: Connections, two gestures

Saving the parent page creates the four databases. Choosing where Kanso may create them
*is* the instruction to create them, and the second button is the one this instance got
stuck on.

**Files:**
- Modify: `apps/web/src/components/settings/connections-section.tsx`
- Create: `apps/web/src/components/settings/connections-section.test.tsx`

**Interfaces:**
- Consumes: `api.saveNotion({token?, parentPageId})` → `SetupState`, and
  `api.bootstrapNotion()` → `SyncDetail` (already corrected to that type).
- Produces: nothing other tasks read.

- [ ] **Step 1: Write the failing tests**

```tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { fireEvent, render, screen, waitFor } from "@testing-library/react";
import type { ReactNode } from "react";
import { beforeEach, describe, expect, it, vi } from "vitest";
import type { SetupState } from "@/lib/api";
import { ConnectionsSection } from "./connections-section";

/**
 * The two gestures, and the one that used to be four.
 *
 * Connecting through Notion grants a token and no parent page, so an instance spends a
 * real interval in "connected, nowhere to write" — and the button offered there could
 * only come back with the API's refusal. Saving the page is now what creates the
 * databases, and this file is what says so.
 */

const saveNotion = vi.hoisted(() => vi.fn());
const bootstrapNotion = vi.hoisted(() => vi.fn());

vi.mock("@/lib/api", async (importOriginal) => {
  const actual = await importOriginal<typeof import("@/lib/api")>();
  return { ...actual, api: { ...actual.api, saveNotion, bootstrapNotion } };
});

// Everything this section draws beside the Notion card reaches for the network and has
// nothing to do with what is under test here.
vi.mock("@/lib/queries", async (importOriginal) => {
  const actual = await importOriginal<typeof import("@/lib/queries")>();
  return {
    ...actual,
    useSyncStatus: () => ({ data: undefined }),
    useSyncDetail: () => ({ data: undefined }),
    useRetryFailedPushes: () => ({ mutate: vi.fn(), isPending: false }),
  };
});

vi.mock("@/components/setup/notion-connect", () => ({ NotionConnect: () => null }));
vi.mock("@/components/setup/notion-page-field", () => ({
  NotionPageField: ({ onChange }: { onChange: (id: string) => void }) => (
    <button type="button" onClick={() => onChange("page-1")}>
      Pick a page
    </button>
  ),
}));

const state = (notion: Partial<SetupState["notion"]> = {}): SetupState => ({
  needsOwner: false,
  notion: {
    configured: true,
    managedByEnvironment: false,
    bootstrapped: false,
    appConfigured: true,
    appManagedByEnvironment: false,
    ...notion,
  },
  google: { configured: false, managedByEnvironment: false },
});

function section(notion: Partial<SetupState["notion"]> = {}) {
  const client = new QueryClient({
    defaultOptions: { queries: { retry: false }, mutations: { retry: false } },
  });
  const wrapper = ({ children }: { children: ReactNode }) => (
    <QueryClientProvider client={client}>{children}</QueryClientProvider>
  );
  return render(<ConnectionsSection state={state(notion)} canConfigure />, { wrapper });
}

describe("the Notion card in settings", () => {
  beforeEach(() => {
    saveNotion.mockReset();
    bootstrapNotion.mockReset();
  });

  it("creates the databases as part of saving the page", async () => {
    saveNotion.mockResolvedValue(state({ parentPageId: "page-1" }));
    bootstrapNotion.mockResolvedValue({ mirrorEnabled: true, bootstrapped: true, jobs: {} });
    section();

    fireEvent.click(screen.getByRole("button", { name: /pick a page/i }));
    fireEvent.click(screen.getByRole("button", { name: /^save$/i }));

    await waitFor(() => expect(saveNotion).toHaveBeenCalledWith({ parentPageId: "page-1" }));
    await waitFor(() => expect(bootstrapNotion).toHaveBeenCalledOnce());
  });

  /** Creating them twice is the force case, and force is not what Save means. */
  it("does not re-create databases that already exist", async () => {
    saveNotion.mockResolvedValue(state({ parentPageId: "page-1", bootstrapped: true }));
    section({ bootstrapped: true });

    fireEvent.click(screen.getByRole("button", { name: /pick a page/i }));
    fireEvent.click(screen.getByRole("button", { name: /^save$/i }));

    await waitFor(() => expect(saveNotion).toHaveBeenCalled());
    expect(bootstrapNotion).not.toHaveBeenCalled();
  });

  it("keeps the token field folded away until it is asked for", () => {
    section();

    expect(screen.queryByLabelText(/integration token/i)).toBeNull();
    fireEvent.click(screen.getByRole("button", { name: /paste an integration token/i }));
    expect(screen.queryByLabelText(/integration token/i)).not.toBeNull();
  });
});
```

- [ ] **Step 2: Run it and watch it fail**

```bash
cd apps/web && pnpm vitest run src/components/settings/connections-section.test.tsx
```

Expected: the first test fails — `bootstrapNotion` is never called by Save — and the third
fails on the token field being present without asking.

- [ ] **Step 3: Chain the save into the bootstrap**

Replace the two mutations in `connections-section.tsx` with one:

```tsx
  /**
   * Saving the page is what creates the databases.
   *
   * Two requests rather than one endpoint doing both: `POST /api/setup/notion` would
   * become eight Notion round trips deep, and every MCP caller would inherit a latency it
   * never asked for. Chained here, each failure lands on the card that caused it.
   *
   * Guarded on the answer rather than on the props: `save` returns the state it just
   * wrote, and that is the only reading that knows whether the page it stored is new.
   */
  const saveNotion = useMutation({
    mutationFn: async () => {
      const next = await api.saveNotion({
        token: token.trim() || undefined,
        parentPageId: parentPageId.trim(),
      });
      if (next.notion.parentPageId && !next.notion.bootstrapped) await api.bootstrapNotion();
      return next;
    },
    onSuccess: (next) => {
      setToken("");
      refresh(next);
      // The databases may have just appeared, and `next` was read before they did.
      queryClient.invalidateQueries({ queryKey: keys.setupState });
      queryClient.invalidateQueries({ queryKey: keys.sync });
      queryClient.invalidateQueries({ queryKey: keys.syncDetail });
    },
  });
```

Delete the separate `bootstrap` mutation, its button, and its error note. The Save button
keeps its `disabled={… || !parentPageId.trim()}` guard and gains the pending label:

```tsx
              <button
                className="button button-primary"
                disabled={notionLocked || saveNotion.isPending || !parentPageId.trim()}
                onClick={() => saveNotion.mutate()}
              >
                {saveNotion.isPending ? "Saving…" : "Save"}
              </button>
```

- [ ] **Step 4: Fold the token and its test away**

Wrap the token `<input>` and the `Test connection` button in a `pasting` flag, the way
`notion-step.tsx` did before it was deleted:

```tsx
  /**
   * The paste is the fallback, not the way in — and `Test connection` folds with it. It
   * was written to catch a typo in a token, and with consent as the way in there is no
   * token to mistype; beside the field it is still the right button, on the screen it is
   * one more control to read past.
   */
  const [pasting, setPasting] = useState(state.notion.managedByEnvironment);
```

with the link that opens it:

```tsx
            <button
              type="button"
              className="text-11 underline text-faint hover:text-foreground"
              onClick={() => setPasting((open) => !open)}
            >
              {pasting ? "Hide the token field" : "Paste an integration token instead"}
            </button>
```

The `<input id="notion-token">` needs a real label for `getByLabelText` to find it — the
existing `<label htmlFor="notion-token">Notion</label>` is the card's heading, so give the
input `aria-label="Integration token"`.

- [ ] **Step 5: Add the status line**

Under the buttons, replacing the note that said the databases had not been created:

```tsx
            <SettingsNote>
              {state.notion.bootstrapped
                ? "The four mirrored databases exist."
                : state.notion.configured
                  ? "Choose the page Kanso creates its four databases under, then save."
                  : "Not connected. Tickets live in Postgres only."}
            </SettingsNote>
```

- [ ] **Step 6: Run the tests**

```bash
cd apps/web && pnpm vitest run src/components/settings/connections-section.test.tsx && pnpm test
```

Expected: PASS.

- [ ] **Step 7: Commit**

```bash
git add apps/web/src/components/settings
git commit -m "feat(web): saving the parent page is what creates the databases"
```

---

## Task 4: The import shell becomes two screens

**Files:**
- Modify: `apps/web/src/components/inbox/import-dialog.tsx`
- Rename: `import-step-two.tsx` → `import-plan.tsx`, `import-step-three.tsx` → `import-confirm.tsx`
- Rename: `import-step-two.test.tsx` → `import-plan.test.tsx`, `import-steps.test.tsx` → `import-counts.test.tsx`
- Delete: `import-step-one.tsx`

**Interfaces:**
- Consumes: `StepColumns` and `StepPeople`, unchanged, mounted by Task 5's panel.
- Produces: `<ImportPlan …>` keeps every prop `StepTwo` had, plus
  `loading: boolean`, `unavailable?: string`, and `details: ReactNode` — the panel Task 5
  builds, passed in rather than mounted here, so the plan screen does not learn what a
  schema is.

- [ ] **Step 1: Move step one's states and its count into the plan screen**

`StepOne` drew four things: a loading line, the "Kanso cannot read this workspace" sentence
with its reason, the list of bases, and the sentence that totals them — *"3 databases, 4
pages in all."* The list is already the plan screen's. The other three move.

**The total is not optional.** `e2e/import.spec.ts` asserts that sentence verbatim, and
`import-counts.test.tsx` exists precisely because three sites once said "pages" where the
row beside them said "page". Copy it across with its singular and plural intact, reading
`counts.total` and `sources.length` exactly as `StepOne` does today.

Add to `import-plan.tsx`, just under its heading:

```tsx
      {loading && <span className="text-12 text-faint">Reading the databases Kanso can see…</span>}

      {/*
       * Said as a sentence rather than as an empty table. Discovery stopped being a step
       * of its own — it is one request and no decision — so its one real answer, that the
       * workspace cannot be read and why, has to survive somewhere the reader looks.
       */}
      {unavailable && (
        <div className="flex flex-col gap-1 rounded-md bg-warning/15 px-3 py-3 text-12 text-status-progress">
          <span className="font-medium">Kanso could not read this workspace</span>
          <span>{unavailable}</span>
        </div>
      )}
```

and render `{details}` between the relation hints and the button row.

- [ ] **Step 2: Rewrite the shell's step machinery**

In `import-dialog.tsx`, `step` becomes `1 | 2`, the progress bar draws two marks, and the
header says `step {step} of 2`. `hasPeople` disappears entirely — it exists only so the
way forwards and the way back agree about step 4, and there is no step 4:

```tsx
  const [step, setStep] = useState<1 | 2>(1);
```

```tsx
          {step === 1 && (
            <ImportPlan
              sources={sources}
              loading={discovered.isLoading}
              unavailable={
                discovered.isError
                  ? actionErrorMessage(discovered.error)
                  : discovered.data && !discovered.data.available
                    ? (discovered.data.reason ?? "Kanso cannot read this workspace.")
                    : undefined
              }
              mapping={mapping}
              kept={kept}
              mappings={mappings}
              counts={counts}
              planEmpty={plan.length === 0}
              teams={destinations}
              teamId={destination}
              teamRequired={teamRequired}
              onTeam={setTeamId}
              onCycle={cycle}
              onSuggest={(sourceId, target) =>
                setMapping((current) => ({ ...current, [sourceId]: target }))
              }
              onNext={toPreview}
              pending={preview.isPending}
              error={preview.isError ? actionErrorMessage(preview.error) : undefined}
              details={
                <ImportDetails
                  bases={bases}
                  kept={kept}
                  mappings={mappings}
                  fallbacks={fallbacks}
                  teams={destinations}
                  projects={projects.data ?? []}
                  plan={plan}
                  onMapping={setBaseMapping}
                  onSeed={seedMapping}
                  onFallback={setFallback}
                  onPeople={setPeople}
                />
              }
            />
          )}

          {step === 2 && (
            <ImportConfirm
              sources={sources}
              mapping={mapping}
              counts={counts}
              preview={preview.data}
              teamName={destinations.find((team) => team.id === destination)?.name}
              result={confirm.data}
              onConfirm={() => confirm.mutate()}
              onClose={onClose}
              onBack={() => setStep(1)}
              pending={confirm.isPending}
              error={confirm.isError ? actionErrorMessage(confirm.error) : undefined}
            />
          )}
```

`toPreview` becomes `preview.mutate(undefined, { onSuccess: () => setStep(2) })`. The
plan screen's button reads `Preview the import` and carries the preview's pending and
error states, which used to belong to steps 3 and 4.

Delete `import-step-one.tsx` and its import. `StepOne`'s `onNext` disappears with it.

- [ ] **Step 3: Rename the two surviving step files**

```bash
cd apps/web/src/components/inbox && \
  git mv import-step-two.tsx import-plan.tsx && \
  git mv import-step-three.tsx import-confirm.tsx && \
  git mv import-step-two.test.tsx import-plan.test.tsx && \
  git mv import-steps.test.tsx import-counts.test.tsx
```

Rename the exported components with them: `StepTwo` → `ImportPlan`, `StepThree` →
`ImportConfirm`. Update the two test files' imports and their `render(<StepTwo …>)` calls.

`import-counts.test.tsx` keeps asserting **all three** sentences. It renders two components
instead of three now, because the first sentence moved onto the plan screen in step 1 — the
defect it pins is three *sites* disagreeing about "page" and "pages", and two of those
sites are on one screen. Delete its `StepOne` render and its `one` assertion target; move
that assertion to the `two` target.

- [ ] **Step 4: Run the suite**

```bash
cd apps/web && pnpm test && pnpm build
```

Expected: PASS. `import-plan.test.tsx` needs a `details={null}` prop added to its render
helper.

- [ ] **Step 5: Commit**

```bash
git add -A apps/web/src/components/inbox
git commit -m "feat(web): the import is a plan and a confirmation"
```

---

## Task 5: The folded panel, and the numbers on its lid

Columns and people are confirmations of the server's guesses, so they fold. A fold hides a
wrong guess, so the lid carries the count that would give one away.

**Files:**
- Create: `apps/web/src/components/inbox/import-details-summary.ts`
- Create: `apps/web/src/components/inbox/import-details.tsx`
- Create: `apps/web/src/components/inbox/import-details-summary.test.ts`

**Interfaces:**
- Consumes: `BaseMapping` from `import-columns.ts`, `PersonRow` and `seenPeopleRows` from
  `import-people.ts`, both already exported.
- Produces: `detailsSummary({ mappings, people }): string` and
  `<ImportDetails bases kept mappings fallbacks teams projects plan onMapping onSeed onFallback onPeople />`.

- [ ] **Step 1: Write the failing test for the sentence**

```ts
import { describe, expect, it } from "vitest";
import { detailsSummary } from "./import-details-summary";

/**
 * The lid of the fold.
 *
 * Folding the two steps away is what makes the import two screens; the cost is that a
 * suggestion that is wrong about a base is now behind a pleat. The count is the
 * counterweight — a bad match is visible without unfolding, and unfolding is for
 * correcting it.
 */
describe("what the folded panel says about itself", () => {
  it("counts the fields it guessed and the people it matched", () => {
    const summary = detailsSummary({
      mappings: { base: { columns: { title: "Name", status: "Statut" }, values: {} } },
      people: { "notion-1": "user-1", "notion-2": null },
    });

    expect(summary).toBe("2 fields guessed · 1 person matched · 1 unmatched");
  });

  it("says nothing about people when no column names any", () => {
    const summary = detailsSummary({
      mappings: { base: { columns: { title: "Name" }, values: {} } },
      people: {},
    });

    expect(summary).toBe("1 field guessed");
  });

  /** A plan whose bases have no schema yet: the panel is still openable, and says so. */
  it("is empty-handed before anything has been guessed", () => {
    expect(detailsSummary({ mappings: {}, people: {} })).toBe("nothing mapped yet");
  });
});
```

- [ ] **Step 2: Run it and watch it fail**

```bash
cd apps/web && pnpm vitest run src/components/inbox/import-details-summary.test.ts
```

Expected: FAIL — the module does not exist.

- [ ] **Step 3: Write the sentence**

```ts
import type { BaseMapping } from "./import-columns";

/**
 * What the folded panel says about itself, so that folding it costs nothing.
 *
 * Pure and its own module for the reason `import-targets.ts` gives: this is the part that
 * can be wrong in a way nobody notices. Singular and plural are spelled out rather than
 * bolted on with an `s`, because "1 fields guessed" on a one-base workspace is exactly the
 * kind of sloppiness that makes a reader stop trusting the numbers beside it.
 */
export function detailsSummary({
  mappings,
  people,
}: {
  mappings: Record<string, BaseMapping>;
  people: Record<string, string | null>;
}): string {
  const fields = Object.values(mappings).reduce(
    (sum, mapping) => sum + Object.keys(mapping.columns).length,
    0,
  );
  const entries = Object.values(people);
  const matched = entries.filter((id) => id !== null).length;
  const unmatched = entries.length - matched;

  const parts: string[] = [];
  if (fields > 0) parts.push(`${fields} ${fields === 1 ? "field" : "fields"} guessed`);
  if (entries.length > 0) {
    parts.push(`${matched} ${matched === 1 ? "person" : "people"} matched`);
    if (unmatched > 0) parts.push(`${unmatched} unmatched`);
  }

  return parts.length > 0 ? parts.join(" · ") : "nothing mapped yet";
}
```

- [ ] **Step 4: Run it and watch it pass**

```bash
cd apps/web && pnpm vitest run src/components/inbox/import-details-summary.test.ts
```

- [ ] **Step 5: Write the panel**

```tsx
"use client";

import { useState } from "react";
import type { NotionImportPlanRow, Project, Team } from "@/lib/api";
import { type BaseMapping, type Fallback } from "./import-columns";
import { detailsSummary } from "./import-details-summary";
import type { ImportMapping, ImportPlanEntry } from "./import-map";
import { StepColumns } from "./import-step-columns";
import { StepPeople } from "./import-step-people";

/**
 * The two steps that only ever confirmed a guess, folded into one panel.
 *
 * `StepColumns` reads the server's schema suggestion and `StepPeople` reads the person
 * correspondence; both arrive filled in, and both were a screen somebody clicked Next on.
 * As steps they cost two screens out of five and a boolean — `hasPeople` — whose whole job
 * was keeping the way forwards and the way back from disagreeing about whether step 4
 * existed.
 *
 * **Mounted only when open.** `StepPeople` asks the API which people the plan names as
 * soon as it mounts, and a panel nobody unfolds must not spend that request. The state is
 * the shell's either way, so closing the panel loses nothing the reader typed.
 */
export function ImportDetails({
  bases,
  kept,
  mappings,
  fallbacks,
  teams,
  projects,
  plan,
  onMapping,
  onSeed,
  onFallback,
  onPeople,
}: {
  bases: ImportPlanEntry[];
  kept: ImportMapping;
  mappings: Record<string, BaseMapping>;
  fallbacks: Record<string, Fallback>;
  teams: Team[];
  projects: Project[];
  plan: NotionImportPlanRow[];
  onMapping: (sourceId: string, mapping: BaseMapping) => void;
  onSeed: (sourceId: string, seed: BaseMapping) => void;
  onFallback: (sourceId: string, fallback: Fallback) => void;
  onPeople: (people: Record<string, string | null>) => void;
}) {
  const [open, setOpen] = useState(false);
  const [people, setPeople] = useState<Record<string, string | null>>({});

  /** Told to the shell as well as kept here, because the request carries it. */
  const takePeople = (next: Record<string, string | null>) => {
    setPeople(next);
    onPeople(next);
  };

  return (
    <div className="flex flex-col gap-2.5 rounded-md border border-border px-3 py-2.5">
      <button
        type="button"
        className="flex items-center gap-2.5 text-left text-12"
        aria-expanded={open}
        onClick={() => setOpen((shown) => !shown)}
      >
        <span className="font-medium">Columns and people</span>
        <span className="flex-1 text-11 text-faint">{detailsSummary({ mappings, people })}</span>
        <span className="text-faint">{open ? "▴" : "▾"}</span>
      </button>

      {open && (
        <div className="flex flex-col gap-4">
          <StepColumns
            bases={bases}
            kept={kept}
            mappings={mappings}
            fallbacks={fallbacks}
            teams={teams}
            projects={projects}
            onMapping={onMapping}
            onSeed={onSeed}
            onFallback={onFallback}
          />
          <StepPeople plan={plan} onPeople={takePeople} />
        </div>
      )}
    </div>
  );
}
```

- [ ] **Step 6: Take the step chrome off the two components**

`StepColumns` and `StepPeople` each end in a row of Back / Next buttons and take
`onNext`, `onBack`, `pending`, `error` and (for columns) `hasPeople`. Inside a panel there
is nowhere to go: delete those props, their button rows, and the imports that go with
them. Everything above the button row — the sections, the selects, the seeding effect — is
untouched.

- [ ] **Step 7: Run everything**

```bash
cd apps/web && pnpm test && pnpm build
```

Expected: PASS. `import-plan.test.tsx` renders with a real `<ImportDetails>` now; keep its
`details={null}` for the tests that are about the destination team, and add one test that
the panel starts closed:

```tsx
  it("keeps columns and people folded until they are asked for", () => {
    stepTwo({ teams: [team()] });

    expect(screen.queryByText(/who these people are/i)).toBeNull();
  });
```

- [ ] **Step 8: Commit**

```bash
git add -A apps/web/src/components/inbox
git commit -m "feat(web): columns and people fold, and the lid carries the count"
```

---

## Task 6: The end-to-end suites

Three spec files drive the flows this plan reshapes. They are rewritten, not adjusted.

**Files:**
- Modify: `e2e/support.ts` — one comment, and nothing else. See step 3: the preferences
  write in `seedInstance` looks redundant after Task 1 and is not.
- Modify: `e2e/30-setup-import.spec.ts` — walks the wizard step by step.
- Modify: `e2e/import.spec.ts` — asserts five steps by name.

- [ ] **Step 1: Bring the stack up on its own project**

```bash
KANSO_AUTH_MODE=dev docker compose -p kanso_e2e up -d --build --wait
```

- [ ] **Step 2: Run the three specs and read the failures**

```bash
cd e2e && npx playwright test 30-setup-import.spec.ts import.spec.ts
```

Expected: failures naming the steps that no longer exist. Note each one before changing
anything — the assertions that survive are the ones about what is *written*, and those
must keep passing unchanged.

- [ ] **Step 3: Leave `seedInstance`'s preferences write alone, and say why**

It reads as dead code after Task 1 and deleting it breaks the whole suite. `ADMIN` is
claimed through `POST /api/setup/owner` and is stamped by that endpoint now; `MEMBER` is
never created by either constructor this plan touched — under `KANSO_AUTH_MODE=dev` the
account is provisioned by `DevAuthenticationFilter` on first sight of the header, and
nothing stamps it. Without the write, every test signed in as the member lands on
`/setup`.

Keep the loop. Replace its comment:

```ts
/**
 * Brings the instance to the minimum state in which the application agrees to show a
 * list: an owner exists, and both accounts carry the onboarding stamp the routing guard
 * reads.
 *
 * Claiming stamps the owner by itself. The loop below is for the other account: under
 * `KANSO_AUTH_MODE=dev` a member is provisioned by the auth filter on first sight of the
 * header, by no path that knows what onboarding is — so it is stamped here or not at all.
 * Idempotent: the stack is long-lived and the suite is replayed against it.
 */
```

- [ ] **Step 4: Rewrite `30-setup-import.spec.ts`**

Its subject was "the wizard's Notion step opens the import", and the wizard has no Notion
step. The subject becomes settings, and the three assertions that made it worth writing
survive unchanged — the dialog mounts, it reads the real workspace through the real
client, and its own buttons do not submit whatever form it is mounted inside.

Rename the test to `scenario 30 — settings opens the import on the real workspace`, and
replace the opening walk:

```ts
  const page = await openAs(browser, ADMIN);
  await page.goto("/settings");

  // Matching, before importing: the folded panel pre-fills itself from what is set here.
  await expect(page.getByText("Notion people")).toBeVisible();
  await expect(page.getByText(stub.workspace.person.name)).toBeVisible();

  await page.getByRole("button", { name: "Import from Notion…" }).click();

  // The real dialog, reading the real workspace through the real client.
  const dialog = page.getByRole("dialog", { name: "Import from Notion" });
  await expect(dialog.getByText("Choose what becomes what")).toBeVisible();
  for (const base of [teams, projects, tickets]) {
    await expect(dialog.getByText(base.name, { exact: true })).toBeVisible();
  }
```

Delete the `Step 1 of 3` rail assertion, the `heading: "Notion"` assertion, the
`"What is in this workspace"` assertion and the `"Choose what becomes what"` *button*
click — that button was step 1's Next and no longer exists. The paragraph of comment about
mounting the dialog outside the wizard's `<form>` goes with them: there is no form to be
outside of. Everything after the dialog is open is untouched.

- [ ] **Step 5: Rewrite `import.spec.ts`'s walk**

Four edits, in order, and nothing else in the file changes:

1. **Step 1 disappears.** Delete `await expect(dialog.getByText("What is in this
   workspace")).toBeVisible();` and the `Choose what becomes what` button click. Keep
   `await expect(dialog.getByText("3 databases, 4 pages in all.")).toBeVisible();` — it is
   drawn by the plan screen now, which is why Task 4 moved it.
2. **Step 3 becomes a fold.** Replace `await dialog.getByRole("button", { name: "Say which
   column is which" }).click();` with
   `await dialog.getByRole("button", { name: /Columns and people/ }).click();`. Every
   assertion inside the base sections is unchanged — the sections are the same components.
3. **Step 4 stops being a step.** Delete the click on `Match the people`, and the
   assertion on `"A people column is mapped, so the next step asks who those people are in
   Kanso."` — there is no next step and that sentence is deleted with `StepColumns`'
   button row in Task 5. `"Who these people are"` is now visible in the same open panel;
   keep that assertion where it is.
4. **The preview.** `await dialog.getByRole("button", { name: "Preview the import"
   }).click();` now comes from the plan screen rather than from the people step; it stays
   exactly as written, one block earlier.

The comment header listing what the file proves ("a relation the reader has not answered
yet surfacing as step 2's suggestion", "the columns step offering only the columns whose
type can carry a field") is still true of the behaviour and false about the screens. Reword
the two step numbers; do not touch the claims.

- [ ] **Step 6: Run them until they pass**

```bash
cd e2e && npx playwright test 30-setup-import.spec.ts import.spec.ts
```

- [ ] **Step 7: Run the whole suite**

```bash
cd e2e && npx playwright test
```

Expected: PASS. If the Notion scenarios fail on the mirror queue, that is the stub-stack
interaction `e2e/README.md` documents, not this change.

- [ ] **Step 8: Commit**

```bash
git add e2e
git commit -m "test(e2e): one setup screen, two import screens"
```

---

## What this plan does not do

- **It does not touch `NotionBootstrap`, the mirror, or any Notion write path.** The
  bootstrap route is called from one place instead of two; what it does is unchanged.
- **It does not remove `POST /api/setup/complete` or `POST /api/admin/notion/bootstrap`.**
  Both lose a caller and keep their meaning — force-recreate still needs the second.
- **It does not change the precedence rule.** An environment variable still wins over the
  database, everywhere, and `ResolvedSettings` is still the only place that decides it.
