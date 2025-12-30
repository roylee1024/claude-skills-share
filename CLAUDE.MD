# Claude Skills Share

This repository contains custom Claude skills for specialized tasks.

## Repository Structure

```
claude-skills-share/
├── .claude/
│   └── skills/
│       └── product-category-matcher/    # Invoice category matching skill
│           ├── SKILL.md                 # Skill definition and instructions
│           └── references/
│               ├── categories.json      # Full category tree
│               └── categories/          # Segmented category data
│                   ├── _index.md        # Index for category segments
│                   ├── _manifest.json   # Segment manifest
│                   └── *.json           # Individual category segments
├── categories.json                       # Top-level category data
└── CLAUDE.MD                            # This file
```

## Skills Overview

### 1. Product Category Matcher (product-category-matcher)

**Purpose**: Matches user natural language input to Chinese invoice tax categories (发票分类树).

**Triggers**:
- "查找分类" (find category)
- "匹配分类" (match category)
- "什么分类" (what category)
- "属于哪类" (belongs to which category)
- "推荐分类" (recommend category)

**Use Cases**:
1. User describes products they want to purchase
2. User mentions product types requiring categorization

**Key Features**:
- Hierarchical category tree: pian(篇) > lei(类) > zhang(章) > jie(节)
- Segmented data structure for efficient loading
- Returns top 3 matching categories with confidence levels
- Provides reasoning for each match

**Data Structure**:
- Categories are split by second-level (lei) classifications
- Each segment is stored separately to reduce memory load
- Index files help locate relevant segments quickly

**Matching Strategy** (by priority):
1. Exact match - category name exactly matches user input
2. Contains match - category name contains keywords or vice versa
3. Semantic match - similarity based on meaning (e.g., "电脑" matches "计算机")
4. Context inference - industry/scenario-based matching

**Output Format**:
```json
{
  "query": "user original input",
  "keywords": ["extracted", "keywords"],
  "recommendations": [
    {
      "rank": 1,
      "code": "1020304",
      "name": "Category Name",
      "path": "Goods > Category > Subcategory > Item",
      "confidence": "high|medium|low",
      "reason": "Explanation of match"
    }
  ]
}
```

## Technical Details

### Category Hierarchy Levels

- **pian (篇)**: Top-level divisions (e.g., 货物-Goods, 服务-Services)
- **lei (类)**: Major categories (e.g., 农产品-Agricultural Products)
- **zhang (章)**: Sub-categories (e.g., 农业产品-Agricultural Products)
- **jie (节)**: Specific items (e.g., 谷物-Grains)

### Major Top-Level Categories

1. **1000000 - 货物 (Goods)**: Physical products including agriculture, minerals, food, textiles, wood, paper, chemicals, metals, machinery, utilities
2. **2000000 - 劳务 (Labor Services)**: Service-based labor
3. **3000000 - 销售服务 (Sales Services)**: Transportation, postal, telecom, modern services, construction, finance, life services
4. **4000000 - 无形资产 (Intangible Assets)**: IP, technology transfers, etc.
5. **5000000 - 不动产 (Real Estate)**: Buildings and land
6. **6000000 - 不征税项目 (Non-taxable Items)**: Special non-taxable transactions

## Usage Guidelines

### For the Product Category Matcher Skill

1. **Read the index first**: Always start by reading `references/categories/_index.md`
2. **Load relevant segments only**: Don't load all category files at once
3. **Match progressively**: Start with exact matches, then broaden
4. **Prefer granularity**: Recommend the most specific (jie level) classification when confident
5. **Provide alternatives**: Include parent categories as backup options
6. **Explain confidence**: Always indicate confidence level and reasoning

### Performance Optimization

- The segmented structure prevents loading the entire 69KB categories.json unnecessarily
- Index-first approach enables targeted data loading
- Typically only 1-3 segment files need to be loaded per query

## Development Notes

- This is a managed skill repository for Claude Code
- Skills can be invoked using the Skill tool in conversations
- Each skill has its own isolated context and reference data
- The product-category-matcher skill is designed for Chinese VAT invoice categorization

## Repository Metadata

- **Owner**: roylee1024
- **Repository**: claude-skills-share
- **Current Branch**: claude/update-claude-md-7qwvh
- **Main Purpose**: Share and manage custom Claude skills for specialized domain tasks
