> ## ⚠️ ARCHIVED — DO NOT RUN WITH LIVE FUNDS
>
> This project is unmaintained and has been archived. An independent code review on 2026-12-29 found bugs that can lose money, including:
>
> - Earlier sample settings shipped a global stop-loss of $2.30 while XRP trades well below that — copying the sample could trigger an immediate sell of everything above the reserve. The sample is now set to 0 (off).
> - The manual "buy XRP" path miscalculates order size and its price cap.
> - The distance/age order-cancel modes cancel the opposite orders from what their names say.
> - Orders can be logged as "placed" when the ledger never accepted them.
>
> The code stays visible for reference and for existing license holders. It is not recommended for use with live funds.

# The Grid Wizard v2 (XRP/RLUSD)

Source-available grid trader for XRP/RLUSD with **strict caps + pending queue**, **side throttles**, **toggleable auto-cancel**, and optional **reserve relief**.

> License: Business Source License 1.1 (BUSL-1.1). Non-commercial/research permitted;  (e.g., Grid Wizard Pro NFT). See LICENSE and NFT-LICENSE.md.

## Quickstart
1. `python -m venv .venv && . .venv/bin/activate` (or Windows equivalent)
2. `pip install -r requirements.txt`
3. Copy `examples/.env.example` → `.env` and fill values.
4. `python wizard_orchestrator_v2.py --ui`

## Transparency
- Active settings are printed every cycle.
- Orders/cancels include sequence IDs, size, and price.
- NFT license logic is visible in code and checks only issuer/traits.

## Docs
See the GitBook: 

