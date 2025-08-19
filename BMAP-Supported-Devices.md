# BMAP Supported Devices

Complete list of Bose devices that support the BMAP protocol, extracted from the Bose Connect app.

## QuietComfort Series

| Product Name | Code Name | Product ID | BLE Value | Notes |
|--------------|-----------|------------|-----------|-------|
| Bose QuietComfort 35 | WOLFCASTLE | 16396 | 1 | Original QC35 |
| Bose QuietComfort 35 Series 2 | BAYWOLF | 16416 | 9 | **Target device** |
| Bose QuietComfort 45 | DURAN | 16441 | 55 | Newer model |
| Bose QuietComfort Earbuds | LANDO | 16431 | 28 | True wireless |
| Bose QuietControl 30 | POWDER | 16404 | 4 | Neckband style |

## SoundSport Series

| Product Name | Code Name | Product ID | BLE Value | Notes |
|--------------|-----------|------------|-----------|-------|
| Bose SoundSport | ICE | 16402 | 2 | Wired earbuds |
| Bose SoundSport Pulse | FLURRY | 16403 | 3 | With heart rate |
| Bose SoundSport Free | LEVI | 16408 | 10 | Master earbud |
| Bose SoundSport Free | LEVI_SLAVE | 16409 | 11 | Slave earbud |
| Bose Sport Earbuds | REVEL | 16429 | 25 | Newer model |

## SoundLink Series

| Product Name | Code Name | Product ID | BLE Value | Notes |
|--------------|-----------|------------|-----------|-------|
| Bose AE2 SoundLink | ISAAC | 16394 | 0 | Over-ear headphones |
| Bose SoundLink Color II | FOREMAN | 16397 | 5 | Portable speaker |
| Bose Revolve SoundLink | FOLGERS | 16400 | 6 | 360° speaker |
| Bose Revolve+ SoundLink | HARVEY | 16401 | 7 | Larger 360° speaker |
| Bose SoundLink Micro | MINNOW | 16418 | 12 | Ultra-portable |
| Bose SoundLink Flex | PHELPS | 48217 | 54 | Rugged portable |
| Bose SoundLink Flex | PHELPS_II | 48224 | 67 | Updated version |

## Premium Series

| Product Name | Code Name | Product ID | BLE Value | Notes |
|--------------|-----------|------------|-----------|-------|
| Bose Noise Cancelling Headphones 700 | GOODYEAR | 16420 | 15 | Premium over-ear |
| Bose Ultra Open Earbuds | SERENA | 16488 | 102 | Open-ear design |
| Bose QC Ultra Earbuds | SCOTTY | 16498 | 104 | Latest premium earbuds |
| Bose QC Ultra Headphones | LONESTARR | 16486 | 103 | Latest premium over-ear |
| Bose QuietComfort Headphones | PRINCE | 16501 | 71 | Mid-tier over-ear |

## Specialty Products

| Product Name | Code Name | Product ID | BLE Value | Notes |
|--------------|-----------|------------|-----------|-------|
| Bose SoundWear | KLEOS | 16407 | 8 | Wearable speaker |
| Bose ProFlight | ATLAS | 16417 | 13 | Aviation headset |
| Bose Frames | CELINE | 16428 | 22 | Audio sunglasses |
| Bose Frames | CELINE_II | 16460 | 32 | Updated version |
| Bose Frames Tempo | OLIVIA | 16480 | 44 | Sports model |
| Bose Frames | VEDDER | 16481 | 45 | Updated model |
| Bose Sport Open Earbuds | GWEN | 16442 | 33 | Open-ear sports |
| Bose Hearphones | STETSON | 16405 | -1 | Hearing assistance |
| Bose Hearphones II | BEANIE | 16427 | -1 | Updated hearing aid |
| Bose S1 Pro | CHIBI | 41489 | 21 | Professional speaker |

## Development/Internal Devices

| Product Name | Code Name | Product ID | BLE Value | Notes |
|--------------|-----------|------------|-----------|-------|
| BOSEbuild:1 | BB1 | 6249 | -1 | Development only |
| BOSEbuild:2 | BB2 | 6258 | 14 | Development only |
| SoundLink | MOONRAKER | 16392 | -1 | Development only |
| SoundLink Color | CHAMP | 16390 | -1 | Development only |
| SoundLink Mini II | KCUP | 16393 | -1 | Development only |
| Bose Budlite | BUDLITE | 16436 | -1 | Internal testing |
| Levi Case | LEVI_CASE | 16410 | -1 | Charging case |

## Special Cases

| Product Name | Code Name | Product ID | BLE Value | Notes |
|--------------|-----------|------------|-----------|-------|
| Bose QC Earbuds II | SMALLS | 16484 | 101 | Latest generation |
| Bose QC Earbuds II Case | SMALLS_CASE | 16485 | -1 | Charging case |
| Bose QC Ultra Earbuds Case | SCOTTY_CHARGING_CASE | 16499 | -1 | Charging case |
| Bose Ultra Open Earbuds Case | SERENA_CASE | 16487 | -1 | Charging case |
| Unknown Device (120 format) | UNKNOWN_120 | 0 | 100 | Format variant |
| Unknown Device (0241 format) | UNKNOWN_0241 | 0 | 200 | Format variant |
| Bose QuietComfort Earbuds | BRUSSELS | 35 | 223 | Alternative version |
| Unknown Device | UNKNOWN | 0 | -1 | Fallback |

## Notes

- **BLE Value -1**: Device does not support BLE advertising or is internal/development only
- **Product ID 0**: Unknown or variable product identification
- **Multiple Variants**: Some products have multiple hardware revisions with different IDs
- **Case Products**: Charging cases typically have separate product IDs but may not support full BMAP
- **Development Products**: Internal Bose development devices, not publicly available

## BMAP Feature Support

Not all devices support all BMAP function blocks. Common support patterns:

**Basic Support** (All devices):
- Function Block 0 (Product Info)
- Function Block 1 (Settings) - partial
- Function Block 2 (Status)

**Advanced Support** (Premium devices):
- Function Block 4 (Device Management)
- Function Block 5 (Audio Management)
- Function Block 9 (Notification)

**Specialized Support**:
- Function Block 12 (Hearing Assistance) - Hearphones only
- Function Block 14 (Heart Rate) - SoundSport Pulse, Frames Tempo
- Function Block 21 (Augmented Reality) - Frames series

Refer to individual device documentation or query Function Block 0, Function 2 (ALL_FUNCTION_BLOCKS) to determine specific device capabilities.