# Testing

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

```bash
cargo test
```

## Coverage (inline)

| Module | Focus |
|--------|--------|
| `fpga_export` | Q8.8 conversion, full export flat weights, memory KB, trait surface |
| `lib` | Doctest quick start |

UART tests need hardware; bridge is feature-gated and not required for default CI.

Add tests for new public behavior; prefer edge cases (empty weights, clamp bounds).

---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `de069cd` (main)*
