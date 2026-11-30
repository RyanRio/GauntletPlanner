# Workspace Guide

## Project Map
- `GauntletPlanner/` is the working repo for Pokemon Masters planning tools.
- `gauntlet-planner/` is a static Legendary Gauntlet planner that consumes SyncPairsTracker exports plus generated XLSX extracts.
- `SyncPairsTracker/` is a git submodule and should be treated as an upstream dependency unless a task explicitly requires submodule edits.
- `../GVGPlanner/` is the next project and is intended to become a collaborative Pasio Gym Battle planner.
- `../RyanRio.github.io/` is the portfolio/project index site. It should link to tools, not absorb app-specific backend logic.

## Working Rules
- Check `poma.code-workspace` before assuming the active project lives only in this repo.
- Prefer reusing SyncPairsTracker data structures and exported roster formats instead of inventing new pair identifiers.
- Keep app code and deploy logic in the project repo that owns the tool.
- Treat `RyanRio.github.io` as a presentation layer for discovery and links unless a task is specifically about the portfolio site itself.

## GVGPlanner Guidance
- The first useful slice is a shared roster planner: upload or paste member rosters, normalize pair ownership, and surface overlap plus unique high-value pairs.
- A GitHub Pages frontend is fine for browsing and static assets, but collaborative roster submission requires a backend or hosted database.
- Default architecture for `GVGPlanner`: static frontend plus managed backend/auth/data service.
- When planning features, optimize for gym coordination constraints: limited tickets, carryover damage, shared battle ownership, and unique-pair allocation.

## Deployment Notes
- `gauntlet-planner` already uses GitHub Pages-style deployment.
- `GVGPlanner` can also use a static frontend deploy, but only if writable shared state lives elsewhere.
- `RyanRio.github.io` should usually add a project card that points at the live GVG planner rather than hosting the planner's full data layer.
