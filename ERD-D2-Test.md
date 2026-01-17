# D2 ERD Renderer Test

Testing D2 language for ERD generation with different themes.

---

## Default Theme (Theme 0: Neutral Default)

![jaffle_shop ERD - Default](images/jaffle-shop-default.svg)

---

## Terrastruct Theme (Theme 3: Flagship Terrastruct)

![jaffle_shop ERD - Terrastruct](images/jaffle-shop-terrastruct.svg)

---

## Earth Tones Theme (Theme 103)

![jaffle_shop ERD - Earth Tones](images/jaffle-shop-earth.svg)

---

## Comparison with Current Renderer

For comparison, here's the current `@softwaretechnik/dbml-renderer` output:

![jaffle_shop ERD - DBML Renderer](images/jaffle-shop-erd.svg)

---

## Observations

**D2 Advantages:**
- Multiple professional themes available (100+ options)
- Clean, modern styling
- Good visual hierarchy
- Customizable colors and layouts

**Current DBML Renderer:**
- Single default style
- No theme options
- Functional but basic

---

**Next Steps:** If D2 looks better, we can:
1. Create a DBML → D2 converter script
2. Update GitHub Actions workflow to use D2 instead
3. Choose a preferred theme for consistency
