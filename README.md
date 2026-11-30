# ⚽ Fantasy Premier League — Power BI Dashboard

An interactive, multi-page **Power BI** dashboard that turns Fantasy Premier League (FPL) data into clear, fast-to-read insights — who is scoring, who is assisting, which players return the most points, and which clubs deliver the most fantasy value.

The report goes beyond default visuals. Every page is a **custom HTML/CSS/JS interface rendered from a DAX measure** (via the *HTML Content* visual), with a dark purple · pink · cyan theme, animated numbers and bars, hover tooltips, player photos and club badges.

---

## 📑 Report pages

| Page | What it shows |
|------|---------------|
| **Home** | Animated landing page with looping video background, page navigation and a **"Go to the insights"** button |
| **Overview** | Season KPIs (Total Players, Goals, Assists, Clean Sheets, Yellow Cards, Red Cards) plus **Top Scorers**, **Top Assisters**, **Top Player Points** and **Top Points by Team** |
| **Player Stats** | Player-level breakdown of goals, assists and total points |
| **Team Stats** | Club-level performance and total fantasy points by team |
| **TOTW** | Team of the Week |

Navigation between pages is handled with action buttons styled to match the theme.

---

## 🧱 Data model

A star-schema style model built around a gameweek-level fact table.

| Table | Role | Key columns |
|-------|------|-------------|
| `gw1` | Fact table — gameweek-level player stats | `player_id`, `team_id`, `name`, `goals_scored`, `assists`, `clean_sheets`, `yellow_cards`, `red_cards`, `total_points` |
| `DimPlayer` | Player dimension | `player_id`, `web_name`, Total Goals, Total Assists, Total Points |
| `DimTeam` | Team dimension | `Team ID`, `Team`, `Short`, Total Points |
| `Overview` | Measures table for KPIs and the Overview/Home pages | Total Players, Total_goals, Total_assists, Total_Clean_Sheet, Yellow Cards, Red Cards |
| `TOTW` | Team of the Week table and measure | — |

---

## 🧮 DAX approach

- **KPI measures** — simple aggregations over the fact table (goals, assists, clean sheets, cards, distinct player count).
- **HTML measures** — one measure per page that builds the full page markup as a string and returns it to the HTML Content visual:
  - `Landing Page` (Home)
  - `Overview_HTML_DAX` (Overview)
  - `PlayerStats_HTML_DAX` (Player Stats)
  - `TeamStats_HTML_DAX` (Team Stats)
  - `TOTW_HTML_DAX` (TOTW)
- Rankings (Top Scorers, Top Assisters, etc.) are computed in DAX with `TOPN` / `RANKX` and injected into the markup, so the UI stays in sync with report filters.

> Add your measure code to the [`dax/`](dax) folder so reviewers can read it without opening Power BI.

---

## 🛠️ Tech stack

- **Power BI Desktop** — data model, DAX, report pages
- **DAX** — measures and rankings
- **HTML / CSS / JavaScript** (vanilla, no libraries) — custom UI inside the *HTML Content* visual
- **Power BI custom visuals** — HTML Content, Enhanced Video Viewer

---

## 🚀 How to use

1. Install the latest [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Clone the repo:
   ```bash
   git clone https://github.com/MahmoudHazemShahtout/fpl-powerbi-dashboard.git
   ```
3. Open `FPL.pbix`.
4. If prompted, allow the custom visuals and refresh the data.
5. Start on the **Home** page and use the navigation buttons to explore.

> **Note:** the landing page video and player/club images load from hosted URLs, so an internet connection is needed to see them.

---

## 📂 Repository structure

```
fpl-powerbi-dashboard/
├── FPL.pbix              # Power BI report
├── README.md
```


## 💡 Key takeaways

- Good dashboard design is about putting the right numbers in front of people and making them readable in seconds.
- DAX-driven HTML gives full control over layout, animation and branding beyond native Power BI visuals.
- A clean star schema keeps measures simple and the report fast.

---

## 👤 Author

**Mahmoud Hazem Shahtout**
Data analysis · Power BI

🔗 [LinkedIn](https://www.linkedin.com/) · 💻 [GitHub](https://github.com/MahmoudHazemShahtout)

---

## 📄 License

Released under the [MIT License](LICENSE). Player names, club names and badges belong to their respective owners; this project is for educational and portfolio purposes only and is not affiliated with the Premier League.
