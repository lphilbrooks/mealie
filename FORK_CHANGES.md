# Fork Changes & Upstream Divergence (`lphilbrooks/mealie`)

This repository is a personal fork of [`mealie-recipes/mealie`](https://github.com/mealie-recipes/mealie), currently pinned to upstream release **`v3.31.0`** (`c87f20d12`, 2026-11-13).

It layers an **On Hand** pantry workflow ([PR #8952](https://github.com/mealie-recipes/mealie/pull/8952)) and a dedicated **What We Have** page onto `v3.31.0` with **no database migrations, no new tables, and no added dependencies**.

## Branch Structure

| Branch / Tag | Purpose | Base |
|---|---|---|
| `mealie-next` | Clean mirror of `mealie-recipes/mealie:mealie-next` (no custom commits) | Upstream |
| `layer/1-pr-8952` | Snapshot of community PR #8952 (`d199d692e`, 2026-11-02) rebased onto `v3.31.0` + schema-rename fixup only | `v3.31.0` (`c87f20d12`) |
| `layer/2-what-we-have` | Upstreamable bugfixes, mobile UX improvements, inline Add Food, auto-suggest Recipe Finder, and food merge fixes (one commit per change) | `layer/1-pr-8952` (`1a9b223b3`) |
| `release/onhand-v3.31.0` | Production release branch: layers 1 + 2 + custom version string (`mealie/__init__.py`) + this `FORK_CHANGES.md` | `layer/2-what-we-have` (`389a3381a`) |
| `v3.31.0-onhand.2` (tag) | Current release image (`v3.31.0` + layers 1 + 2 @ `389a3381a`, custom version `mealie/__init__.py`) | — |
| `v3.31.0-onhand.1` (tag) | Initial release image (`3c6258d0d`, layers 1 + 2 @ `6e16cf6de`) | — |

Environment-specific dev-instance branding is intentionally kept on a separate local-only layer and is never pushed to this public fork.

---

## Complete Commit Ledger vs `v3.31.0`

Code diff from `v3.31.0` to `layer/2-what-we-have` (`389a3381a`): **15 commits across 31 code/test files** (`+3,000 / -83` lines), `0` Alembic migrations, `0` new tables, `0` new dependencies. (Plus release metadata and this `FORK_CHANGES.md` on `release/onhand-v3.31.0`.)

*(The earlier `v3.31.0-onhand.1` release at `3c6258d0d` covered the first 11 commits across 30 code/test files, `+2,185 / -44` lines.)*

### Layer 1 — `layer/1-pr-8952` (`1a9b223b3`)

| Commit | Author | Date | Summary | Upstream Status (as of 2026-11-28) |
|---|---|---|---|---|
| `01c8b56ea` | LifeSizeDeity (`@savor160`) | 2026-11-02 | `feat: mark checked shopping list items as on hand` — adds `POST /api/households/self/foods-on-hand` and shopping-list action | Open in [PR #8952](https://github.com/mealie-recipes/mealie/pull/8952) |
| `37150f4d3` | LifeSizeDeity (`@savor160`) | 2026-11-02 | `feat: offer to remove used-up foods from on hand after "I Made This"` — adds `DELETE /api/households/self/foods-on-hand` and checklist in `RecipeLastMade.vue` | Open in PR #8952 |
| `2c14eccb0` | LifeSizeDeity (`@savor160`) | 2026-11-02 | `feat: remove items from the shopping list once marked as on hand` — removes food-linked items after marking on hand | Open in PR #8952 |
| `7f8f45872` | LifeSizeDeity (`@savor160`) | 2026-11-02 | `feat: add a recipe finder option to only show recipes with every ingredient available` — adds `require_all_foods_available` | Open in PR #8952 |
| `1a9b223b3` | Luke Philbrooks | 2026-11-14 | `fix: adapt PR #8952 to v3.31.0 schema renames` (`Recipe` → `RecipeOut`, `IngredientFood` → `IngredientFoodOut`, `CreateIngredientFood` → `IngredientFoodCreate`, `CreateIngredientFoodSubstitution` → `IngredientFoodSubstitutionCreate`) | **Superseded in PR #8952** (PR merged `mealie-next` on 2026-11-15) |

### Layer 2 — `layer/2-what-we-have` (`389a3381a`)

| Commit | Author | Date | Summary | Upstream Status (as of 2026-11-28) |
|---|---|---|---|---|
| `fbe851467` | Luke Philbrooks | 2026-11-14 | `fix: report a failed 'Mark Checked as On Hand' that has no server message` — shows fallback error toast when request never reaches Mealie (`suppressAlert` skips generic client notice) | **Adopted into PR #8952** as `488257644` (2026-11-15) |
| `66726a5fb` | Luke Philbrooks | 2026-11-14 | `feat: add a 'What We Have' page for household on hand foods` — `/household/what-we-have`, sidebar link, search/filter (`All` / `Have it` / `Run out`), 30s/visibility refresh, `use-what-we-have.ts`, 19 unit tests | **Net fork addition** (candidate follow-up PR; discussed in [#8951](https://github.com/mealie-recipes/mealie/discussions/8951)) |
| `45cf68e12` | Luke Philbrooks | 2026-11-14 | `feat: add a labelled 'Mark Checked as On Hand' button to shopping lists` — labelled mobile-friendly button alongside the PR's icon-only tooltip action | **Net fork addition** (acknowledged by `@savor160` in #8951) |
| `f12f51cc0` | Luke Philbrooks | 2026-11-14 | `feat: offer 'what we can make' from the Recipe Finder's empty state` — one-tap prompt in Recipe Finder empty state + link to What We Have | **Net fork addition** (acknowledged by `@savor160` in #8951) |
| `6e16cf6de` | Luke Philbrooks | 2026-11-14 | `fix: pass the request config through on DELETE requests` — fixes `api-client.ts` calling `axios.delete(url, undefined, config)`, which dropped `suppressAlert` and caused a duplicate toast | **Adopted into PR #8952** as `78997746f` (2026-11-15) |
| `911f72f26` | Luke Philbrooks | 2026-11-28 | `fix: preserve aliases and household on-hand flags when merging foods` — updates `RepositoryFood.merge` (`_merge_aliases`, `_merge_households_on_hand`) so merged source names/plural names/aliases and on-hand flags survive; adds 2 unit tests | **Net fork addition** |
| `d8405a87f` | Luke Philbrooks | 2026-11-28 | `feat: auto-suggest recipes from What We Have in Recipe Finder` — adds `suggest_from_on_hand`, default `maxMissingFoods = 5`, `foodStore` refresh/reactivity fix, What We Have bar + `Ready to make only` chip; adds 5 integration tests | **Net fork addition** |
| `558b46b2f` | Luke Philbrooks | 2026-11-28 | `feat: add new foods directly from the What We Have page` — adds `+ Add food` dialog (`canOrganize`-gated) with live alias/plural duplicate detection and hidden-database-match reveal banner; adds 4 composable tests (23 total) | **Net fork addition** |
| `389a3381a` | Luke Philbrooks | 2026-11-28 | `fix: render recipe finder suggestions immediately on mobile` — removes `<v-lazy>` wrapper around suggestion cards, collapses empty Selected Ingredients section on mobile auto-suggest, compacts bar padding and mobile tap target | **Net fork addition** |

### Release — `release/onhand-v3.31.0`

| Commit | Author | Date | Summary | Notes |
|---|---|---|---|---|
| `3c6258d0d` | Luke Philbrooks | 2026-11-14 | `release: version string v3.31.0-onhand.1` | Annotated tag `v3.31.0-onhand.1` points here (`mealie/__init__.py`) |
| `a97199396` | Luke Philbrooks | 2026-11-28 | `docs: document fork structure and divergence from upstream v3.31.0` | Initial `FORK_CHANGES.md` |
| *(head)* | Luke Philbrooks | 2026-11-28 | `release: v3.31.0-onhand.2` | Merges `layer/2-what-we-have` (`389a3381a`), bumps version to `v3.31.0-onhand.2`, updates `FORK_CHANGES.md`; tagged `v3.31.0-onhand.2` |

---

## Modified / Added Files Inventory (`v3.31.0..v3.31.0-onhand.2`)

31 code/test files modified or added (`A` = added, `M` = modified), plus `FORK_CHANGES.md` on `release/onhand-v3.31.0` (32 files total):

### Backend (6 files)
- `M` `mealie/__init__.py` — version string `v3.31.0-onhand.2`
- `M` `mealie/repos/_recipe_suggestions.py` — `require_all_foods_available` filtering and `suggest_from_on_hand` ordering
- `M` `mealie/repos/repository_foods.py` — household-scoped `add_on_hand` / `remove_on_hand` and alias/on-hand preservation in `merge()`
- `M` `mealie/routes/households/controller_household_self_service.py` — `POST`/`DELETE /api/households/self/foods-on-hand`
- `M` `mealie/schema/recipe/recipe_suggestion.py` — `require_all_foods_available` and `suggest_from_on_hand` query fields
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
- `M` `frontend/app/composables/use-users/preferences.ts` — persists `requireAllFoodsAvailable` and default `maxMissingFoods = 5`
- `A` `frontend/app/composables/use-what-we-have.ts` — What We Have state, optimistic save/retry, inline food creation + duplicate check, polling
- `A` `frontend/app/composables/__tests__/use-what-we-have.test.ts` — 23 unit tests
- `M` `frontend/app/lang/messages/en-US.json` — `en-US` UI strings
- `M` `frontend/app/lib/api/types/recipe.ts` — `require_all_foods_available` and `suggest_from_on_hand` API types
- `M` `frontend/app/lib/api/user/households.ts` — `addFoodsOnHand` / `removeFoodsOnHand` client methods
- `M` `frontend/app/lib/icons/icons.ts` — What We Have navigation icon
- `M` `frontend/app/pages/g/[groupSlug]/recipes/finder/index.vue` — What We Have bar, auto-suggestions, `SearchFilter` reactivity fix, mobile card rendering
- `A` `frontend/app/pages/household/what-we-have.vue` — What We Have page UI + Create Food dialog
- `M` `frontend/app/pages/shopping-lists/[id].vue` — icon + labelled button and confirmation dialog

### Backend Tests (4 files — 1 unit, 2 integration, 1 helper)
- `M` `tests/unit_tests/repository_tests/test_food_repository.py` — merge alias and on-hand preservation tests
- `M` `tests/integration_tests/user_household_tests/test_household_self_service.py` — on-hand endpoint tests
- `M` `tests/integration_tests/user_recipe_tests/test_recipe_suggestions.py` — recipe-finder availability and `suggest_from_on_hand` tests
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
