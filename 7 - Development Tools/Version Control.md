---
title: "Version Control"
aliases:
  - "Git"
  - "GitHub"
tags:
  - tools
  - git
  - github
  - ci-cd
created: 2026-04-14
---

## 7.2 Version Control

### **Git**: Branching Strategy for Firmware

Firmware development requires disciplined branching to manage hardware releases, bug fixes, and experimental features.

#### Git-Flow Model for Embedded Projects

```
          ┌─ feature/uart-dma ─────────────┐
          │                                  │
main ─────●─────────────────────────●────────●─── (release 1.0)
(production)                        │        │
                                    └─ bugfix/uart-timeout
                                    
develop ─────┬─ feature/spi-driver ─┬─────────┬─── (integration branch)
             │                      │         │
             └─ feature/i2c-scan ───┤         └─ hotfix/gpio-isr
                                    │
                                  release/1.0
```

**Branch purposes**:

- **main**: Production releases only. Tagged with version (v1.0.0).
- **develop**: Integration branch. Always buildable, tested across boards.
- **feature/***: Individual features (feature/uart-dma, feature/ota-update).
- **release/***: Release preparation. Bug fixes only, no new features.
- **hotfix/***: Critical production fixes. Branch from main, merge to main + develop.

#### Semantic Versioning for Firmware

```
Version Format: MAJOR.MINOR.PATCH-PRERELEASE+BUILD

Examples:
  v1.0.0         → Initial release
  v1.1.0         → New features (MINOR bump)
  v1.1.1         → Bug fix (PATCH bump)
  v2.0.0         → Breaking hardware changes (MAJOR bump)
  v1.2.0-beta.1  → Pre-release
  v1.2.0+20240413.abc123  → Build metadata (commit hash)

Firmware-specific meanings:
  MAJOR: Hardware compatibility breaking change
    - Pinout change
    - New MCU variant with different flash layout
    - Protocol-breaking API change
    
  MINOR: New feature, backward compatible
    - New peripheral support (new sensor driver)
    - OTA update mechanism addition
    - Performance improvement
    
  PATCH: Bug fix, backward compatible
    - Register write race condition fix
    - Timer precision improvement
    - Memory leak fix
```

#### Binary Files & .gitignore Strategy

Compiled artifacts should NOT be committed (too large, merge conflicts):

```gitignore

---

## See Also

- [[IDEs and Frameworks]]

