# COMSR-I
Flightcom essencials hardware+ .ioc. For CANSR-I

STM32U575 flight computer main board. 50 × 75 mm, 4-layer, JLCPCB. KiCad 9.

## Folders
| Path | Content |
|---|---|
| `Main board.kicad_pro` | KiCad project. Sheets: `Main board.kicad_sch`, `untitled.kicad_sch` (Sensors) |
| `Mainboard.ioc` | STM32CubeMX config |
| `Mainboard_local.*` | Local symbol / footprint / 3D library |
| `bom/` | BOM cost + interactive BOM (`ibom.html`) |
| `Manufacturing/` | Gerbers, drill, CPL |
| `docs/datasheets/` | Datasheet index for every part on the board |
| `docs/design-notes/` | Design review, pin map, layout notes |
| `docs/references/` | PCB design tutorial |

Open `Main board.kicad_pro` in KiCad. Library paths use `${KIPRJMOD}`, no setup needed.
