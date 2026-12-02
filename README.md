# Premier League Analytics Dashboard

An interactive dashboard for exploring Premier League match, team, and player performance across multiple seasons. It brings key performance indicators and match results together to help users compare teams, review player contributions, and investigate how performance develops over a season.

This project is the analytics and visualization continuation of my [FPL Data Engineer project](https://github.com/abdotaha771/FPL-Data-Engineer-Project). The earlier project focused on the data engineering foundation; this project builds on that work to make football data easier to explore and interpret.

**[▶ Watch the dashboard walkthrough](https://youtu.be/KvEGcct3SdI)**

## Dashboard preview

![Premier League matches dashboard](images/2025_2026.png)

## Project goals

- Present match, team, and player statistics in one easy-to-explore dashboard.
- Compare actual results with performance indicators such as expected goals.
- Make it possible to explore different seasons and filter views by relevant match, team, and player selections.
- Use data analysis to investigate whether league positions reflect teams' underlying performances.

## Dashboard sections

| Section | What it explores |
| --- | --- |
| **Matches** | Match results and gameweek trends, including goals, expected goals (`xG`), and goalkeeper saves. Filters include season, gameweek, home team, and away team. |
| **Teams** | Team points, wins, attacking and defensive performance, saves, and home-versus-away comparisons. |
| **Players** | Player goals, assists, expected goals (`xG`), expected assists (`xA`), and additional contribution and performance metrics. |

The dashboard includes season and gameweek controls, with team and position selections available in the relevant views.

## Metrics at a glance

- **Expected goals (`xG`):** The quality of a team's or player's goal-scoring chances, expressed as expected goals.
- **Expected goals against (`xGA`):** The quality of the chances a team allows, expressed as expected goals against.
- **Expected goal difference (`xGD`):** Expected goals minus expected goals against; a way to compare chance creation and prevention.
- **Actual goal difference (`GD`):** Goals scored minus goals conceded.

Looking at these measures alongside points and actual goals can help identify teams that are outperforming or underperforming their chance quality.

## Featured case study

### Are Premier League standings reflecting teams' true performance?

The [Premier League Data Analytics case study](case%20study/README.md) examines whether teams' league positions and results align with their underlying performance. It asks which teams may improve or decline by the end of the first half of the season.

The analysis uses data through **Gameweek 12** and focuses on Manchester United, Nottingham Forest, Sunderland, Chelsea, and Hull City. It compares points, goals, goals conceded, `xG`, `xGA`, `GD`, and `xGD`.

| Team | Case study observation |
| --- | --- |
| **Manchester United** | Scored 14 goals against an `xG` of 20.6 and conceded 27 against an `xGA` of 24.7, indicating underperformance in finishing and defence. |
| **Nottingham Forest** | Had an `xGD` of **+4.0** despite an actual `GD` of **-5**—a notable gap between performance indicators and results. |
| **Sunderland** | Scored **8 goals** against an `xG` of **16.5**, suggesting their finishing had not matched the quality of their chances. |
| **Chelsea** | Scored 22 goals against an `xG` of 15.9, but conceded 23 against an `xGA` of 19.2. |
| **Hull City** | Had an actual `GD` of **+3** despite an `xGD` of **-4.8**, suggesting their results were stronger than their underlying indicators. |

The case study concludes with personal predictions for the end of the first half of the season. These are interpretations of the available data, not guaranteed outcomes.

## Repository structure

```text
.
├── README.md
├── backgrounds/
│   ├── Matches Background.png
│   ├── Players Background.png
│   └── Teams Background.png
├── case study/
│   └── README.md
└── images/
    ├── 2025_2026.png
    ├── 2026_2027.png
    ├── 2026_2027_1.png
    ├── Player_2024_2025.png
    ├── Player_2024_2025_1.png
    ├── Team_2025_2026.png
    ├── Team_2025_2026_1.png
    └── Team_2025_2026_2_home.png
```

- **`backgrounds/`** — visual background assets for the Matches, Players, and Teams views.
- **`case study/`** — the written analysis, supporting observations, and predictions.
- **`images/`** — dashboard screenshots; one is used as the preview above.
