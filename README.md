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

# grid-wizard
A pragmatic, source-available RLUSD⇄XRP grid engine with a lightweight UI, hot-reloadable `.env`, strict caps + pending queues, optional distance auto-cancel, and a tiny AI “breathing layer” (Dynamic Grid Optimizer + **DipsCount** dip-buyback). Built for reliability under XRPL node lag.
