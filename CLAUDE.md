# Profile Repository Guide

This repository contains multilingual profiles for web project development teams.

## Target Audience
Web project development team members

## Directory Structure

```
/
├── ja/          # Japanese (Base language)
├── en/          # English
└── CLAUDE.md    # This file
```

## Translation Guidelines

### Base Language
- All content originates in `ja/` (Japanese)
- Japanese directory is the single source of truth

### Translation Policy
When creating content in other languages:

1. **Readability First**: Translate into natural, idiomatic expressions rather than literal word-for-word translations
2. **Preserve Intent**: Ensure the core message and intent are accurately conveyed
3. **Cultural Adaptation**: Consider cultural nuances and adjust phrasing appropriately
4. **Consistent Naming**: Keep file names identical across all language directories

## Workflow

### Adding New Content
1. Create content in `ja/` first
2. Translate and create corresponding files in other language directories

### Updating Content
1. Update `ja/` first
2. Propagate changes to other language directories

## Git Conventions

- Commit messages must be written in English
