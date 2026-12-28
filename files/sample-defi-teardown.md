# DeFi Protocol Teardown Sample: Aave

Goodluck Igweze, Nigeria

Independent sample work based on public research. This is not client work, not an audit, and not investment advice. Protocol parameters change by governance and by network, so live values must be checked before any decision.

## One Line Summary

Aave is a pooled lending protocol. Suppliers deposit assets into shared markets, borrowers post collateral and draw liquidity, and interest rates move with pool utilization.

The core risk is not only smart contract code. It is collateral quality, oracle accuracy, liquidation speed and governance control.

## How It Works

1. Supply

A user deposits an asset into a market and receives an aToken claim. The claim grows as borrowers pay interest. Withdrawal depends on available unborrowed liquidity in that market.

2. Borrow

A borrower first supplies collateral. The protocol checks loan to value limits and account health before releasing the borrowed asset. Debt accrues interest over time.

3. Interest

Rates are algorithmic. When utilization rises, borrowing becomes more expensive. That should attract more supply and discourage more borrowing. When utilization falls, rates ease.

4. Liquidation

Each position has a health factor. If collateral value falls or debt grows enough that health drops below the safety line, liquidators can repay part of the debt and receive collateral at a discount. The discount is the incentive to act fast.

## Why Pool Design Matters

Aave does not match one lender to one borrower. Risk is pooled by market.

That gives deep liquidity and simple user experience. It also means weak collateral in a market can affect suppliers of other assets if losses exceed buffers.

Good research therefore asks which assets share risk, what caps apply, and which assets are isolated or restricted.

## Risk Map

Collateral risk:
· Volatile or illiquid collateral can fall faster than liquidators can sell it.
· Correlated collateral can fail together in a market crash.
· Bridged or wrapped assets add issuer and bridge risk on top of market risk.

Oracle risk:
· Wrong prices can block liquidations or trigger unfair liquidations.
· Stale prices during volatility are dangerous because health checks rely on them.
· Thin market prices can be manipulated more easily than deep market prices.

Liquidity risk:
· Suppliers may not withdraw instantly if most of the pool is borrowed.
· Liquidators need buyers for seized collateral. A discount does not help if no bid exists.

Governance risk:
· Token holders and delegates can change listings, caps, loan to value limits and rate curves.
· Emergency powers can protect users, but concentrated emergency control is itself a trust assumption.
· Slow governance can leave bad parameters live during stress.

Smart contract and integration risk:
· Core contracts, price feeds, token contracts and front ends are separate failure points.
· A safe core protocol can still be hurt by a bad collateral token or compromised interface.

## Questions a Serious Reviewer Asks

· Which collateral assets create the largest borrowing power?
· What caps limit damage from one asset?
· Are risky assets isolated from the main pool?
· How fast did liquidations clear in past stress?
· Which oracle sources price each asset, and what happens if one fails?
· Who can pause, freeze or change parameters, and how quickly?
· What backstop absorbs bad debt, and is it large enough for the market size?
· Are incentives paying for real usage or only temporary deposits?

## Bull Case in Plain Words

Aave has a clear product: borrow against crypto collateral without selling it. Pool liquidity is easier to use than peer to peer lending. Algorithmic rates and public parameters make the system legible to researchers.

## Bear Case in Plain Words

The same pooling that creates liquidity also spreads losses. If collateral is overvalued, illiquid or bridged from a weak source, suppliers can discover that yield was compensation for tail risk they did not price.

High yield in a lending market should trigger a question, not celebration: who is paying, why, and what collateral stands behind the debt?

## Research Verdict

Aave is best understood as a risk management system with a lending interface. The mechanism is elegant. The safety depends on conservative collateral policy, reliable oracles, liquidation depth and governance discipline.

For a research role, the useful output is not hype or fear. It is a map of where losses can enter, who bears them first, and which public data would prove the system is getting safer or weaker.

## Public Sources Consulted

· https://coinpulsepoint.com/companies/aave/
· https://chainwatchdaily.com/companies/aave
· https://protocols.davidgarciab.com/protocols/aave/
· https://defi-explained.dev/aave/
