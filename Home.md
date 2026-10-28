## Summary
This PR adds a complete wiki documentation structure for the 3D Anatomy Model project, providing users with comprehensive guides for navigating and understanding the interactive anatomical visualization tool.

## Key Changes
- **Home page** (`Home.md`): Overview of the project with a summary table of all 13 anatomical systems and their part counts (971 total parts)
- **Interface guide** (`Interface.md`): Documentation of sidebar sections, preset views, and cross-section panel controls
- **Body layers documentation** (`Body-Layers.md`): Detailed breakdown of the 14 anatomical layers from skin to bone with layer assignment methodology
- **Explode mode guide** (`Explode-Mode.md`): Instructions for assembly/explode views and selection tab functionality
- **System pages** (13 files): Comprehensive anatomical part listings for each system:
  - Skeletal (115 parts)
  - Muscular (156 parts)
  - Circulatory (186 parts)
  - Respiratory (64 parts)
  - Digestive (121 parts)
  - Urinary (29 parts)
  - Reproductive - male (67 parts)
  - Reproductive - female and breast (35 parts)
  - Eye and ear (22 parts)
  - Endocrine (7 parts)
  - Nervous (160 parts)
  - Skin (8 parts)
  - Subcutaneous fat (1 part)
- **Supporting pages**: Anatomy Review Additions, Modelling Notes
- **Navigation structure**: Sidebar (`_Sidebar.md`) and footer (`_Footer.md`) for wiki navigation

## Notable Implementation Details
- Each system page includes a parts count and cross-references to related systems
- Documentation includes notes on model approximations and limitations
- Anatomical structures are organized by region/function within each system
- Navigation links connect related pages for easy browsing
- Parts counts account for left/right copies as single entries

https://claude.ai/code/session_015EyfLy3EDvTJwEB1JuQm4D