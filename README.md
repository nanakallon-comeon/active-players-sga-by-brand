# active-players-sga-by-brand
DBAC-2508 – Active players under SGA

Goal: Count active players under the SGA licence (Swedish Gambling Authority), by brand and franchise.

Approach:

Linked each player to their licence through their franchise: player.franchise_id → franchise.license_id → license. Only players on franchises with license.code = 'SGA' are kept.
Counted a player as active if their current status is OPEN (player.player_status_id → player_status.code). Test players and removed accounts are excluded.
Took the brand from the franchise's site (franchise.site_id → site.name) and grouped by brand and franchise.

Result: 130,695 active SGA players.

Brand	Franchise ID	Franchise	Active players
Casinostugan	25	SWEDEN (casinostugan)	7,576
ComeOn!	2	SWEDEN	55,293
ComeOn!	47	SWEDEN (ComeOn guest)	13
Hajper	48	SWEDEN (hajper)	8,450
lyllo	35	SWEDEN (lyllo)	8,463
Reviant	98	SWEDEN (Reviant)	453
Snabbare	44	SWEDEN (Snabbare)	50,447

Database: Run on the retention MySQL database (read-only access), 2026-12-10.
