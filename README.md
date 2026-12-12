# IPL Auction Manager

A Streamlit IPL franchise management game with player auctions, squad building, matches, trades, and multi-season careers.

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Contracts and renewals

Players signed in an auction or through the in-season free-agent market start with a one-season contract. After the playoffs, each human manager chooses which expiring players to offer renewals.

- Renewals last 1–5 years and cost a one-time fee from the team's purse.
- The suggested fee uses player ratings and their most recent season's runs or wickets.
- Player decisions also consider team results and the squad role offered. Players may counter with a higher fee or a larger role, and talks allow up to three offers.
- A player who is not retained enters the pre-season auction, where any team can bid.
- AI teams make their renewal decisions automatically.
- Trades can happen at any time. Both teams must agree, contracted players can refuse a move, and traded players keep their existing contract.

The pre-season auction includes expired players, any remaining free agents, and new youth prospects.
