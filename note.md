# 📝 Note: Market Share Shift Analysis Across Decades

## Methodology

### 1. Era Definition
- The dataset was filtered to `Year <= 2016` to remove incomplete forward-looking artifacts.
- Years were mapped to Decades (Eras): 1980s, 1990s, 2000s, 2010s.

### 2. Market Share Calculation
- Built Pivot Tables to map Era against Genre, Platform, and Publisher.
- Instead of using raw sales volume (which naturally inflates as the industry grows), sales were converted to **percentage-based Market Share** (`div(sum)`). This normalizes the data to show true relative dominance.

---

## 💡 4 Industry Evolution Insights

1. **Action & Shooter Dominate Modern Gaming:** In the 1980s, Puzzle and Platform games were huge. By the 2010s, Action and Shooter genres completely took over, reflecting the shift toward high-fidelity 3D gaming and mature audiences.
2. **The Death of the Platformer:** Platformers generated nearly 25% of all revenue in the 80s/90s (driven by Mario/Sonic). By the 2010s, their market share plummeted to under 10% as the industry moved to open-world and FPS games.
3. **Nintendo's Enduring Monopoly:** Nintendo is the *only* publisher to appear in the Top 3 across all four decades. While Sony, EA, and Activision rotate in and out, Nintendo maintains a permanent stronghold.
4. **Console Wars Shift Hardware Lifecycles:** The 1980s belonged almost entirely to the NES. The 2000s were heavily ruled by the PS2. The 2010s show a highly fragmented market (PS4, XOne, 3DS) indicating heavier, multi-platform competition.
