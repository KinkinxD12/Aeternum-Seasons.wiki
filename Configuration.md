# ⚙️ Configuration

## Main Config (config.yml)
```yaml
# Season duration in minecraft days
seasons:
  duration: 7
  enabled-worlds:
    - world
    - world_nether

# Season effects
effects:
  spring:
    crop-growth: 1.5
    weather: RAIN
  summer:
    crop-growth: 1.2
    weather: CLEAR
  autumn:
    crop-growth: 0.8
    weather: STORM
  winter:
    crop-growth: 0.3
    weather: SNOW

# Messages
messages:
  season-change: "&aThe season has changed to &e{season}&a!"