# Fork Changes & Upstream Divergence (`lphilbrooks/mealie`)

This repository is a personal fork of [`mealie-recipes/mealie`](https://github.com/mealie-recipes/mealie), currently pinned to upstream release **`v3.31.0`** (`c87f20d12`, 2026-11-13).

It layers an **On Hand** pantry workflow ([PR #8952](https://github.com/mealie-recipes/mealie/pull/8952)) and a dedicated **What We Have** page onto `v3.31.0` with **no database migrations, no new tables, and no added dependencies**.

## Branch Structure

| Branch / Tag | Purpose | Base |
|---|---|---|
| `mealie-next` | Clean mirror of `mealie-recipes/mealie:mealie-next` (no custom commits) | Upstream |
| `layer/1-pr-8952` | Snapshot of community PR #8952 (`d199d692e`, 2026-11-02) rebased onto `v3.31.0` + schema-rename fixup only | `v3.31.0` (`c87f20d12`) |
| `layer/2-what-we-have` | Upstreamable bugfixes, mobile UX improvements, and the **What We Have** page (one commit per change) | `layer/1-pr-8952` (`1a9b223b3`) |
| `release/onhand-v3.31.0` | Production release branch: layers 1 + 2 + custom version string (`mealie/__init__.py`) + this `FORK_CHANGES.md` | `layer/2-what-we-have` (`6e16cf6de`) |
| `v3.31.0-onhand.1` (tag) | Built release image (`3c6258d0d`, code-identical to layers 1 + 2 except `mealie/__init__.py`) | — |

Environment-specific dev-instance branding is intentionally kept on a separate local-only layer and is never pushed to this public fork.

---

## Complete Commit Ledger vs `v3.31.0`

Code diff from `v3.31.0` to `v3.31.0-onhand.1` (`3c6258d0d`): **11 commits across 30 files** (`+2,185 / -44` lines), `0` Alembic migrations, `0` new tables, `0` new dependencies. (Plus the docs commit adding this file on `release/onhand-v3.31.0`.)

### Layer 1 — `layer/1-pr-8952` (`1a9b223b3`)

| Commit | Author | Date | Summary | Upstream Status (as of 2026-11-28) |
|---|---|---|---|---|
| `01c8b56ea` | LifeSizeDeity (`@savor160`) | 2026-11-02 | `feat: mark checked shopping list items as on hand` — adds `POST /api/households/self/foods-on-hand` and shopping-list action | Open in [PR #8952](https://github.com/mealie-recipes/mealie/pull/8952) |
| `37150f4d3` | LifeSizeDeity (`@savor160`) | 2026-11-02 | `feat: offer to remove used-up foods from on hand after "I Made This"` — adds `DELETE /api/households/self/foods-on-hand` and checklist in `RecipeLastMade.vue` | Open in PR #8952 |
| `2c14eccb0` | LifeSizeDeity (`@savor160`) | 2026-11-02 | `feat: remove items from the shopping list once marked as on hand` — removes food-linked items after marking on hand | Open in PR #8952 |
| `7f8f45872` | LifeSizeDeity (`@savor160`) | 2026-11-02 | `feat: add a recipe finder option to only show recipes with every ingredient available` — adds `require_all_foods_available` | Open in PR #8952 |
| `1a9b223b3` | Luke Philbrooks | 2026-11-14 | `fix: adapt PR #8952 to v3.31.0 schema renames` (`Recipe` → `RecipeOut`, `IngredientFood` → `IngredientFoodOut`, `CreateIngredientFood` → `IngredientFoodCreate`, `CreateIngredientFoodSubstitution` → `IngredientFoodSubstitutionCreate`) | **Superseded in PR #8952** (PR merged `mealie-next` on 2026-11-15) |

### Layer 2 — `layer/2-what-we-have` (`6e16cf6de`)

| Commit | Author | Date | Summary | Upstream Status (as of 2026-11-28) |
|---|---|---|---|---|
| `fbe851467` | Luke Philbrooks | 2026-11-14 | `fix: report a failed 'Mark Checked as On Hand' that has no server message` — shows fallback error toast when request never reaches Mealie (`suppressAlert` skips generic client notice) | **Adopted into PR #8952** as `488257644` (2026-11-15) |
| `66726a5fb` | Luke Philbrooks | 2026-11-14 | `feat: add a 'What We Have' page for household on hand foods` — `/household/what-we-have`, sidebar link, search/filter (`All` / `Have it` / `Run out`), 30s/visibility refresh, `use-what-we-have.ts`, 19 unit tests | **Net fork addition** (candidate follow-up PR; discussed in [#8951](https://github.com/mealie-recipes/mealie/discussions/8951)) |
| `45cf68e12` | Luke Philbrooks | 2026-11-14 | `feat: add a labelled 'Mark Checked as On Hand' button to shopping lists` — labelled mobile-friendly button alongside the PR's icon-only tooltip action | **Net fork addition** (acknowledged by `@savor160` in #8951) |
| `f12f51cc0` | Luke Philbrooks | 2026-11-14 | `feat: offer 'what we can make' from the Recipe Finder's empty state` — one-tap prompt in Recipe Finder empty state + link to What We Have | **Net fork addition** (acknowledged by `@savor160` in #8951) |
| `6e16cf6de` | Luke Philbrooks | 2026-11-14 | `fix: pass the request config through on DELETE requests` — fixes `api-client.ts` calling `axios.delete(url, undefined, config)`, which dropped `suppressAlert` and caused a duplicate toast | **Adopted into PR #8952** as `78997746f` (2026-11-15) |

### Release — `release/onhand-v3.31.0`

| Commit | Author | Date | Summary | Notes |
|---|---|---|---|---|
| `3c6258d0d` | Luke Philbrooks | 2026-11-14 | `release: version string v3.31.0-onhand.1` | Annotated tag `v3.31.0-onhand.1` points here (`mealie/__init__.py`) |
| *(head)* | Luke Philbrooks | 2026-11-28 | `docs: document fork structure and divergence from upstream v3.31.0` | Adds this `FORK_CHANGES.md` |

---

## Modified / Added Files Inventory (`v3.31.0..v3.31.0-onhand.1`)

30 code files modified or added (`A` = added, `M` = modified), plus `FORK_CHANGES.md` on `release/onhand-v3.31.0`:

### Backend (6 files)
- `M` `mealie/__init__.py` — version string `v3.31.0-onhand.1`
- `M` `mealie/repos/_recipe_suggestions.py` — `require_all_foods_available` filtering
- `M` `mealie/repos/repository_foods.py` — household-scoped `add_on_hand` / `remove_on_hand`
- `M` `mealie/routes/households/controller_household_self_service.py` — `POST`/`DELETE /api/households/self/foods-on-hand`
- `M` `mealie/schema/recipe/recipe_suggestion.py` — `require_all_foods_available` query field
- `M` `mealie/services/household_services/household_service.py` — household on-hand service methods

### Frontend (21 files)
- `M` `frontend/app/components/Domain/Recipe/RecipeLastMade.vue` — "I Made This" used-up foods checklist
- `M` `frontend/app/components/Layout/DefaultLayout.vue` — sidebar navigation item for What We Have
- `M` `frontend/app/composables/api/api-client.ts` — `axios.delete` config passthrough
- `M` `frontend/app/composables/recipes/index.ts` — exports `useRecipeOnHandFoods`
- `A` `frontend/app/composables/recipes/use-recipe-on-hand-foods.ts` — composable for "I Made This"
- `A` `frontend/app/composables/recipes/__tests__/use-recipe-on-hand-foods.test.ts` — unit tests
- `A` `frontend/app/composables/shopping-list-page/sub-composables/use-shopping-list-on-hand.ts` — shopping-list on-hand composable
- `A` `frontend/app/composables/shopping-list-page/sub-composables/__tests__/use-shopping-list-on-hand.test.ts` — unit tests
- `M` `frontend/app/composables/shopping-list-page/sub-composables/use-shopping-list-state.ts` — dialog state wiring
- `M` `frontend/app/composables/shopping-list-page/use-shopping-list-page.ts` — shopping-list page integration
- `M` `frontend/app/composables/shopping-list-page/__tests__/use-shopping-list-page.test.ts` — unit tests
- `M` `frontend/app/composables/use-users/preferences.ts` — persists `requireAllFoodsAvailable` preference
- `A` `frontend/app/composables/use-what-we-have.ts` — What We Have state, optimistic save/retry, polling
- `A` `frontend/app/composables/__tests__/use-what-we-have.test.ts` — 19 unit tests
- `M` `frontend/app/lang/messages/en-US.json` — `en-US` UI strings
- `M` `frontend/app/lib/api/types/recipe.ts` — `require_all_foods_available` API type
- `M` `frontend/app/lib/api/user/households.ts` — `addFoodsOnHand` / `removeFoodsOnHand` client methods
- `M` `frontend/app/lib/icons/icons.ts` — What We Have navigation icon
- `M` `frontend/app/pages/g/[groupSlug]/recipes/finder/index.vue` — finder option + empty-state prompt
- `A` `frontend/app/pages/household/what-we-have.vue` — What We Have page UI
- `M` `frontend/app/pages/shopping-lists/[id].vue` — icon + labelled button and confirmation dialog

### Backend Tests (3 files)
- `M` `tests/integration_tests/user_household_tests/test_household_self_service.py` — on-hand endpoint tests
- `M` `tests/integration_tests/user_recipe_tests/test_recipe_suggestions.py` — recipe-finder availability tests
- `M` `tests/utils/api_routes/__init__.py` — route helpers for new endpoints

---

## Upstream Comparison Snapshot (2026-11-28)

- **Latest upstream release**: `v3.31.0` (`c87f20d12`, 2026-11-13) — matches this fork's base.
- **Upstream `mealie-next`**: `9b0f9668f` (2026-11-28), **94 commits ahead of `v3.31.0`**. Most are dependency and Crowdin l10n updates, plus 14 code/doc changes including:
  - OIDC provider logout (`#8907`)
  - AI enrichment for non-AI imports (`#9168`, adds Alembic migration `08880d089634`)
  - Drag-and-drop meal ordering (`#8749`, adds Alembic migration `a136609cde0f`)
  - iOS search filter menu keyboard fix (`#9230`) and stale recipe search fix (`#8999`)
- **File overlap vs `v3.31.0..origin/mealie-next`**: only **2 of the 30 modified files** were touched upstream (`frontend/app/lang/messages/en-US.json` and `tests/utils/api_routes/__init__.py`) — additive merges with no core code conflicts.
- **Community PR #8952**: still **OPEN** (head `2e2278f93`, updated 2026-11-25, awaiting maintainer review). Since our 2026-11-14 build, `@savor160` merged `mealie-next` (resolving the `v3.31.0` schema renames) and adopted both `fbe851467` and `6e16cf6de` into PR #8952, crediting `@lphilbrooks`. Discussion [#8951](https://github.com/mealie-recipes/mealie/discussions/8951) also reflects agreement that **What We Have** belongs in a separate follow-up PR.

---

## Workflow for Rebases & Future Customisations

1. Keep `mealie-next` an exact mirror of `mealie-recipes/mealie:mealie-next` (no fork-specific commits).
2. Add upstreamable customisations as focused commits on `layer/2-what-we-have` (or a dedicated new layer on top of layer 2), keeping `layer/1-pr-8952` restricted to PR #8952 commits.
3. Replay upper branches sequentially after modifying a lower layer:
   ```bash
   git rebase --onto <updated-lower-branch> <old-tip-of-lower-branch> <upper-branch>
   ```
4. **When rebasing onto a newer upstream release or updated PR #8952**:
   - If PR #8952 has merged upstream: drop `layer/1-pr-8952` and drop commits `fbe851467` and `6e16cf6de` from `layer/2-what-we-have` (already upstream).
   - If rebasing onto PR #8952 head `2e2278f93` or newer: drop `1a9b223b3`, `fbe851467`, and `6e16cf6de` (all three are now in PR #8952).
5. Cut release builds from `release/onhand-vX.Y.Z`, update `mealie/__init__.py` and this `FORK_CHANGES.md`, and tag each tested release (`vX.Y.Z-onhand.N`).
