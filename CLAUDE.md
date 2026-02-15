# Maptoposter

Generate beautiful, minimalist map posters for any city using OpenStreetMap data.

## Commands

```bash
# Run with uv (recommended)
uv run ./create_map_poster.py --city "Paris" --country "France"

# Install dependencies
uv sync --locked

# Run with pip + venv
python -m venv .venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python create_map_poster.py --city "Paris" --country "France"

# List available themes
uv run ./create_map_poster.py --list-themes

# Run tests
cd test && bash all_variations.sh
```

## Architecture

Single-script CLI tool (`create_map_poster.py`) with one helper module (`font_management.py`).

**Pipeline:** CLI (argparse) -> Geocoding (Nominatim) -> Data Fetch (OSMnx) -> Render (matplotlib) -> PNG output

**Key files:**
- `create_map_poster.py` - Main script, all rendering logic
- `font_management.py` - Font loading + Google Fonts download
- `themes/*.json` - Theme definitions (colors for bg, roads, water, parks, text)
- `fonts/` - Default Roboto fonts + `cache/` for downloaded Google Fonts
- `posters/` - Generated output PNGs
- `cache/` - OSMnx data cache (gitignored)

## Code Style

- Python 3.11+
- Type hints used throughout
- Flake8 enforced via pre-commit hook
- Single main script pattern (not a package with multiple modules)

## Key Conventions

- Themes are JSON files in `themes/` with fixed keys: `bg`, `text`, `water`, `parks`, `road_motorway`, `road_primary`, `road_secondary`, `road_tertiary`, `road_residential`, `road_default`, `gradient_color`
- Output filenames: `{city}_{theme}_{YYYYMMDD_HHMMSS}.png` in `posters/`
- Road hierarchy: motorway (thickest) -> primary -> secondary -> tertiary -> residential (thinnest)
- Rendering layers by z-order: background(0) -> water(1) -> parks(2) -> roads(3) -> gradient(10) -> text(11)
- Latin text gets letter spacing ("P  A  R  I  S"), non-Latin does not

## Gotchas

- Large `--distance` values (>20km) cause slow downloads and high memory usage
- Nominatim geocoding has rate limits; coordinates are cached in `cache/`
- OSMnx data is cached as pickle files in `cache/` to avoid re-downloading
- `CACHE_DIR` env var overrides default cache directory
- Some cities have sparse OSM data for parks/water - this is expected, not a bug

## Contributing

- Bug fixes welcomed; no UI (web/desktop) or Docker submissions
- Test before/after with poster output for any rendering changes
- Ask in Discussions/Issues before starting large features
