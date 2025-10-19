---
name: mountain-recommender
description: Personalized mountain hiking recommendations with weather analysis, accessibility checks, and detailed transportation planning
version: 1.0.0
author: Custom
tags:
  - hiking
  - travel
  - outdoors
  - planning
  - japan
---

# Mountain Recommender Skill

## Overview
This skill helps users find the perfect mountain hiking destination based on their location, schedule, and experience. It handles weather checking, accessibility analysis, and creates detailed hiking plans with transportation logistics.

## When to Use This Skill
Use this skill when users want to:
- Find mountain hiking destinations
- Plan a hiking trip with weather and transportation considerations
- Get personalized mountain recommendations based on their location and experience
- Create detailed hiking itineraries

## Core Workflow

### 1. User Interview Phase
Collect the following information from the user:

**Required Information:**
- Nearest station (最寄り駅)
- Preferred hiking date (登山したい日)
- Trip duration: Day trip or overnight stay (日帰り or 宿泊)

**Optional Information:**
- Mountains previously climbed (これまで登ったことのある山)

### 2. Weather Analysis
- Use `web_search` to check nationwide weather forecast for the desired hiking date
- Search query example: "日本 天気予報 [YYYY年MM月DD日]"
- If rain is forecasted nationwide:
  - Search for the next sunny weekday within the next 2 weeks
  - Present alternative dates to the user
  - Get user confirmation before proceeding

### 3. Mountain Selection Criteria
Once the date is confirmed, select mountains based on:

**Accessibility Requirements:**
- Trailhead must be reachable within 12 hours from the user's nearest station
- Use `web_search` to find travel times: "[最寄り駅] から [登山口] アクセス 時間"

**Experience Filter (if optional info provided):**
- Exclude mountains the user has already climbed
- Focus on new experiences

**Selection Goals:**
- Identify 5 candidate mountains
- Ensure variety in difficulty and characteristics
- Match trip duration (day trip vs overnight)

### 4. Detailed Planning
For each of the 5 selected mountains, create:

**Hiking Plan:**
- Recommended route
- Estimated hiking time
- Difficulty level
- Notable features or highlights
- Appropriate for day trip or overnight stay

**Transportation Plan:**
- Detailed public transportation route from nearest station to trailhead
- Departure times and transfers
- Total travel time
- Return transportation options

### 5. Output Format

Create a comprehensive document with the following structure:

```
# 登山候補提案

## 選定条件サマリー
- 最寄り駅: [駅名]
- 登山日: [日付] ([天気情報])
- 行程: [日帰り/○泊]
- 除外した山: [該当する場合のみ]

---

## 候補1: [山名] ([標高]m)

### 山の特徴
- 難易度: [初級/中級/上級]
- 登山時間: [往復時間]
- 見どころ: [主要な特徴]
- [日帰り可能 / 山小屋泊推奨]

### 登山計画
- 登山口: [登山口名]
- 推奨ルート: [ルート概要]
- 行程詳細:
  - 登り: [時間]
  - 下り: [時間]
  - 休憩含む合計: [時間]

### アクセス (公共交通機関)
#### 往路
1. [最寄り駅] → [経由地] ([交通手段], [所要時間])
2. [経由地] → [登山口] ([交通手段], [所要時間])
- 総所要時間: [合計時間]
- 始発利用の場合の到着時刻: [時刻]

#### 復路
1. [登山口] → [経由地] ([交通手段], [最終時刻目安])
2. [経由地] → [最寄り駅] ([交通手段])

---

[候補2-5も同様の形式で記載]

---

## 比較表

| 山名 | 難易度 | 登山時間 | アクセス時間 | 日帰り可否 |
|------|--------|----------|--------------|------------|
| [候補1] | [難易度] | [時間] | [時間] | [○/△/×] |
| [候補2] | [難易度] | [時間] | [時間] | [○/△/×] |
| [候補3] | [難易度] | [時間] | [時間] | [○/△/×] |
| [候補4] | [難易度] | [時間] | [時間] | [○/△/×] |
| [候補5] | [難易度] | [時間] | [時間] | [○/△/×] |

## おすすめポイント
- [各候補の簡潔なレコメンド]
```

## Implementation Guidelines

### Search Strategy
1. **Weather Information:**
   - Search: "天気予報 [地域名] [日付]"
   - Use multiple sources for reliability
   - Check both general and mountain-specific forecasts

2. **Mountain Information:**
   - Search: "[山名] 登山 難易度 時間"
   - Search: "[山名] 登山口 アクセス"
   - Search: "[山名] 日帰り 可能"

3. **Transportation:**
   - Search: "[最寄り駅] [登山口最寄り駅] 乗り換え"
   - Search: "[登山口最寄り駅] [登山口] バス 時刻表"
   - Verify weekend/weekday schedule differences

### Quality Checks
- Ensure all 5 mountains are diverse (different regions, difficulty levels)
- Verify accessibility within 12-hour constraint
- Confirm trip duration compatibility (day trip vs overnight)
- Double-check transportation availability on the selected date

### Error Handling
- If fewer than 5 suitable mountains found, explain constraints and show available options
- If weather is unsuitable for all dates in next 2 weeks, inform user and ask for flexibility
- If 12-hour accessibility constraint eliminates all options, suggest relaxing the constraint

## Tool Usage Pattern

```python
# Example workflow
1. Collect user requirements (conversational interview)
2. web_search: Weather forecast check
3. If weather unsuitable: web_search for alternative dates
4. web_search: Mountain candidates research (multiple searches)
5. web_search: Accessibility verification for each candidate
6. web_search: Detailed transportation routes
7. create_file: Generate comprehensive recommendation document
```

## Best Practices

1. **Be conversational during interview:** Don't just ask for all information at once
2. **Proactive weather checking:** Always verify weather before finalizing dates
3. **Realistic planning:** Factor in hiking pace, daylight hours, last bus times
4. **Safety first:** Recommend appropriate difficulty levels, warn about risks
5. **Flexibility:** Offer alternatives when constraints can't be fully met
6. **Cultural sensitivity:** Use appropriate Japanese terminology for mountain hiking

## Example User Interactions

**Good Flow:**
```
User: 来月登山に行きたいんだけど
Assistant: いいですね!いくつか質問させてください。
- 最寄り駅はどちらですか?
- 何月何日頃を考えていますか?

User: 新宿駅です。11月15日あたりで。
Assistant: 承知しました。日帰りですか?それとも宿泊も考えていますか?

User: 日帰りで考えています
Assistant: わかりました!これまで登ったことのある山があれば教えてください(初めての方やスキップしたい場合はそのまま「なし」とお伝えください)

[Proceeds with search and recommendation]
```

## Notes
- This skill requires multiple web searches (typically 10-20 searches per complete recommendation)
- Transportation schedules may change seasonally - always note this in output
- Mountain conditions vary by season - factor this into recommendations
- Consider suggesting mountain hiking gear/preparation tips if user seems inexperienced

## Output File
Always save the final recommendation as a markdown file in `/mnt/user-data/outputs/` with a descriptive filename like `mountain-recommendations-[date].md`
