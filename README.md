# I designed a global basic income funded by shadow elections and opinion polls. Putin killed it.

**Pnyx** is a specification for a global polling platform and universal basic income with no owner, no shareholders, and no administrator. It starts from five convictions:

* Democracy is a human right that belongs to everyone, in every country.
* Democracy is corrupted wherever wealth can buy influence over outcomes.
* A public vote can be trusted only if every vote is cast in secret, beyond the reach of coercion, retaliation, and bribery.
* Online voting in which every participant is provably a real, unique human can be as trustworthy as voting in person.
* Every human being holds something of value simply by being one: their opinion, and their standing as a member of humanity.

Today, people's opinions are collected and monetized by for-profit platforms that keep the proceeds. Pnyx replaces that model with a single mechanism built on three pillars — and if you remove any one of them, the whole design stops working:

1. **Proof of personhood:** Every verified human gets one anonymous entry in a public registry. Without it, fake accounts could multiply both the universal basic income and the votes.
2. **A universal basic income (UBI):** Every verified human can claim one newly minted Pnyx token per day, for life. That is the only way tokens are ever created — no pre-mine, no founder's allocation, and no other issuance. Without it, Pnyx would be just another polling system with no reason to exist.
3. **A paid ballot auction:** Anyone who wants to put a question to the world (or to a specific country) has to win a sealed-bid auction paid exclusively in Pnyx tokens, and every token collected is burned. This mechanism is what gives the tokens real monetary value.

Money can buy a question onto the ballot, but it can never buy an answer. Voting is free, secret, receipt-free, and strictly one person, one vote.

## What Pnyx set out to make possible

For the UBI to have any real value, Pnyx has to offer something that no other polling system can:

* **Credible opinion measurement:** No poll today can prove that each of its responses came from a different, real human being.
* **Collective wisdom:** A crowd is wise when its members are diverse, judge independently, and are properly aggregated (James Surowiecki, *The Wisdom of Crowds*). Pnyx meets all three by construction: a global population, secret votes, and voting methods beyond plurality.
* **Shadow elections:** Where elections are not free, a parallel vote that resists both fake voters and coercion could show what a free election would have said.
* **Better voting methods:** Pnyx supports approval, ranked, proportional, and quadratic formats, not only the flawed plurality voting that most elections still use.
* **Moderation without censorship:** Every poll is labelled by the people answering it, but nothing is censored: every question can be asked, and every answer is counted.

## How proof of personhood works

Everything in Pnyx starts with proving that a participant is a real, unique human being — without collecting names, exact ages, or biometrics, and without trusting any company or a committee to check IDs.

The only credential widely deployed across the world today that can do this cryptographically is the electronic passport (ICAO Doc 9303). More than 140 countries issue them, with over one billion e-passports already in circulation worldwide. That still leaves out most of humanity — and roughly 800 million people have no official identity document at all, mostly in low-income countries — but it is still the largest existing international cryptographic root of identity on Earth.

To enroll, a user scans the chip in their passport locally on their own phone and generates a zero-knowledge proof. The proof establishes four facts without exposing the underlying document:

* **Authenticity:** The passport's data is genuinely signed by the issuing state's cryptographic key.
* **Validity:** The document is currently unexpired.
* **Uniqueness:** A deterministic, anonymous uniqueness tag derived from the passport has never been registered before — so no passport can create two accounts. (Someone who actually holds two valid passports can still open two accounts, and nothing in the design can detect that.)
* **Scope and bounds:** Which country issued the passport (which determines national poll eligibility), while keeping the holder's date of birth and exact expiry date hidden inside a cryptographic commitment.

The public registry stores only five things per entry: that anonymous commitment, the issuing country, the enrollment day, the expiry year (not the exact date), and the last day the holder proved liveness. It also stores the uniqueness tags themselves, so that no passport can enroll twice. It never stores names, photos, passport numbers, or exact ages. Any open-source app can generate the proof, and the core contract verifies it on-chain — so no single identity provider controls access, and no single company's failure can lock users out.

With that registry in place, every entry is guaranteed to correspond to a distinct, valid electronic passport. That gives the economic loop a population to pay — and a population to poll.

## Why the economics work

Because tokens are only born as someone's basic income, and tokens spent on the ballot auction are destroyed forever, anyone who wants to ask humanity a question has to either save enough tokens or buy more tokens that began as someone else's UBI.

Burning all tokens spent on the ballot auction closes the loop: because the mint adds one new token per person every day, permanently removing spent tokens from circulation is the only way recurring demand for polls balances the daily supply and pulls the token's price toward real demand. And unlike in ordinary cryptocurrencies, burning Pnyx tokens does not enrich early adopters because nobody has to buy in: every human receives tokens with real value every day. The main beneficiary of a burn is the ongoing basic income of everyone alive — and everyone yet to enroll.

As a rough scale reference, the global market research industry turned over roughly $150 billion (USD) in 2024. That figure grounds the discussion in a real market, though it is neither a floor nor a ceiling on what the token could be worth. Dividing this amount between one billion e-passport holders would equal $150/year (~$0.41/day) per person, not yet at the level of helping people out of extreme poverty, but because the Pnyx token is an ordinary, permissionless currency delivered every day to up to a billion people — including the unbanked and people whose national currencies are failing — if it ever caught on as real money for remittances, trade, or savings, there would be no fixed upper limit on the value of the basic income.

## The key design decisions

A system meant to run without an administrator cannot rely on committees, moderators, or arbitrary tuning knobs. Every major decision in Pnyx follows directly from that constraint:

* **Strict privacy and receipt-free voting:** Votes cannot be proven to anyone, even by revealing your own keys, and can be replaced until the poll closes — making bribery and coercion unenforceable. UBI claims are unlinkable to registry entries, and only a passport's expiry *year* (not its exact date) is stored publicly. (One limit remains: the state that issued a passport may be able to see if the passport has been enrolled to Pnyx or not, but even the state cannot see how the passport holder votes or which UBI claims are theirs.)
* **Sealed-bid, dynamic-slot uniform-price auctions:** Rather than fixing the number of polls per ballot in advance, the auction sells the number of slots that maximizes total tokens burned (the number of winning polls multiplied by the backing of the highest losing proposal), and every winner pays that same clearing price. Bids are sealed using `drand`'s public timelock beacon (`tlock`), so nobody can react to other bids before close, pledges open simultaneously with zero action required from bidders, and forgetful bidders never lose their deposits.
* **No minimum or maximum voting age — only age bands:** Any voting age limit is arbitrary, and one set too high silences the people who will live longest with the outcome of the vote. To keep parents from casting extra adult votes with their young children's passports, every vote proves the voter's age band (for example, under 16, 16–64, and 65+, as decided by the ballot organizer) in zero knowledge, and results are published per band. Children still receive the full daily UBI, because equality of opportunity matters most in childhood.
* **Moderation without censorship:** There is no veto and no central authority deciding which questions are allowed. Every vote carries three optional flags — *integrity* (misleading wording), *content* (offensive or potentially illegal), and *duplicate*. Flags inform, and front-ends can use them to filter, but nothing is ever removed from the protocol.
* **Immutable core, permissionless layers above:** The core contract holds only the registry and the minting rule, with no upgrade switch and no admin key. Ballot series, auctions, and voting live above it.

Alongside global polling, the other great promise was **shadow elections**: a Sybil-resistant, secret, verifiable vote where citizens living under a dictatorship could show what a free election would actually say, and expose the gap against the official result.

That is where the design hits a wall it cannot clear.

## A passport only proves what the state says

To make Pnyx work without relying on a company, a committee, or invasive biometrics, identity is anchored in electronic passports. And that's the fatal flaw: a passport proves only what the state that signed it says. A hostile government controls its own document-signing keys. It doesn't need to hack Pnyx or break zero-knowledge cryptography. It can enroll its citizens' passports itself before handing them over, issue valid passports for people who don't exist, or force citizens to hand over their accounts.

Take Putin's Russia as an example of such a regime:

* **Fake the shadow elections:** If enough Russian citizens signed up for Pnyx for shadow elections to matter, Putin would not hesitate to steal his citizens' identities or create fake passports to manufacture results aligned with official propaganda. Real citizens enrolled by their own government don't even distort the public data — enrollment and turnout can look completely normal.

* **Steal from the global UBI pool:** If the basic income ever became meaningful enough to matter, Putin would use the same approach, printing fake passports or screwing over his own citizens to capture the UBI tokens and use the money to fund his illegal war in Ukraine. Because every Pnyx token shares one global market, that money is siphoned directly from users everywhere in the world.

While a compromised shadow election inside one country is ugly, you could arguably live with it by publishing that country's results separately with a warning. Stealing from the global UBI pool to fund a war is not acceptable.

Once you can't trust a government issuing the passports, you don't have proof of personhood — and without proof of personhood, you don't have a trustworthy vote or a basic income that can't be stolen, and the design fails at the root.

As a big believer in universal basic income, one of the simplest and fairest forms of welfare that could one day end extreme poverty worldwide, I designed Pnyx as an attempt to show how market forces can be harnessed for good, and how capitalism, under the right rules, can fund a UBI for every human being.

If the design cannot achieve that on a global scale, Pnyx is dead.

---

The latest [unfinished draft of the Pnyx specification](SPEC.md) is included in this repo for reference. Everything here is released under [CC0 1.0](LICENSE), so anyone can use it freely.
