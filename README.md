# Seoul Bike-Sharing (Ttareungi) Usage Analysis

> Analysed station-level usage and supply-demand imbalance to prioritise bike rebalancing.

- Period: Aug – Sep 2026
- Format: Team project (Codeit Sprint, beginner), my role: spatial (district/station) usage and supply-demand imbalance analysis
- Tools: Python (pandas, plotly), IQR-based outlier checks

## 1. Problem

Seoul's public bike-sharing system, Ttareungi, has stations where bikes pile up and stations where none are available, making it hard to rent and return where users want. The goal was to distinguish over-demand from over-supply stations with data.

## 2. Data

- Source: Monthly rentals/returns by station, station metadata (coordinates, dock count)
- Scale & period: 33,192 records over one year (Jul 2025 – Jun 2026)
- Key variables: Rentals, returns, district, dock count
- Preprocessing: Joined with station metadata; IQR-based outlier checks

## 3. Hypothesis & Approach

1. Hypothesis: Even busy stations can have severe imbalance if turnover is fast relative to dock capacity
2. Method: Mapped district-level usage and net demand (rentals − returns); designed a daily turnover-per-dock metric
3. Validation: Selected over-demand and over-supply stations by turnover and scale as the basis for a rebalancing plan

## 4. Key Results

- Usage concentrates in Gangseo, Songpa, and Yeongdeungpo districts; districts with business/industrial complexes show excess demand
- Average daily turnover per dock: 6.41
- Identified 743 small, high-turnover over-demand stations and 743 large, low-turnover over-supply stations
- (Team-wide conclusion) Ttareungi was the only Seoul transport mode with declining usage

## 5. Decision & Proposal

- Proposal: Rebalancing priorities moving bikes from over-supply to over-demand stations
- Team proposals also included shorter rental time units and a winter-pausable long-term pass

## 6. Lessons & Limitations

- Lesson: Designing a fit-for-purpose metric when no standard one exists
- Limitation: Monthly aggregates cannot capture hour-of-day demand patterns
