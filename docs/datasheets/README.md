# Datasheets — COMSR-I Main Board

Taken from `Main board.kicad_pcb` (footprint Value / LCSC / Datasheet fields), 2026-12-18.
Passives (R, C, FB) are left out. A blank cell = not in the board file and not checked.

PDFs are not stored in this repo (vendor licences). Click the link.

## MCU & sensors
| Ref | Part | Role | LCSC | Datasheet |
|---|---|---|---|---|
| U1 | STM32U575VGTx | MCU | C5270988 | https://www.st.com/resource/en/datasheet/stm32u575vg.pdf |
| U9 | ICM-45686 | IMU | C22459454 | https://www.lcsc.com/datasheet/lcsc_datasheet_2411220643_TDK-InvenSense-ICM-45686_C22459454.pdf |
| U3 | MS5607-02BA03 | Barometer | C97627 | https://www.mouser.com/datasheet/2/418/6/ENG_DS_MS5607_02BA03_B3-1134558.pdf |

## Power
| Ref | Part | Role | LCSC | Datasheet |
|---|---|---|---|---|
| U2 | TPS62901RPJR | 5 V buck | | https://www.ti.com/lit/ds/symlink/tps62901.pdf |
| U10 | TLV75733PDBV | 3.3 V LDO | C485517 | https://www.ti.com/lit/ds/symlink/tlv757p.pdf |
| U11, U12 | MBR120VLSFT1G | Schottky | C223608 | https://www.onsemi.com/pdf/datasheet/mbr120vlsft1-d.pdf |
| D3 | SS34 | Schottky, battery input | C466502 | https://www.lcsc.com/datasheet/C466502.pdf |
| L1 | SMNR4018-1R0MT | Buck inductor | C467052 | |

> L1: the board's Datasheet field points to a different part (CKCS4018, C354578). Check which inductor is actually ordered.

## Actuation
| Ref | Part | Role | LCSC | Datasheet |
|---|---|---|---|---|
| Q1, Q2 | SI7232DN-T1-GE3 | Dual N-FET, pyro/servo | C144854 | https://www.lcsc.com/datasheet/C144854.pdf |
| CN1, CN2 | KF127S-3.5-6P | 6P screw terminal | C2974907 | https://lcsc.com/product-detail/Screw-Terminal-Blocks_Cixi-Kefa-Elec-KF127S-3-5-6P_C2974907.html |

## Clocks
| Ref | Part | Role | LCSC | Datasheet |
|---|---|---|---|---|
| X1 | 1XXD32000MBA | 32 MHz HSE | C253694 | https://www.lcsc.com/datasheet/C253694.pdf |
| Y1 | ECS-327TXO-33-TR | 32.768 kHz LSE | C2451198 | https://ecsxtal.com/store/pdf/ECS-327TXO.pdf |

## USB, storage, connectors, switches
| Ref | Part | Role | LCSC | Datasheet |
|---|---|---|---|---|
| J5 | USB Type-C 16P | USB | C2927039 | https://atta.szlcsc.com/upload/public/pdf/source/20220920/0EF8F885FCCEA71F60E9E85152155021.pdf |
| D1 | USBLC6-2SC6 | USB ESD | C7519 | https://www.st.com/resource/en/datasheet/usblc6-2.pdf |
| Card1 | TF-015 | microSD socket | C113206 | https://www.lcsc.com/datasheet/C113206.pdf |
| J3, J6 | Molex Micro-Fit 43650-0215 | 2P power connector | C293740 | https://www.lcsc.com/product-detail/C293740.html |
| SW1, SW2 | SKRKAEE020 | Tactile switch | C115357 | https://www.lcsc.com/datasheet/C115357.pdf |

## Generic (no datasheet needed)
| Ref | Part | LCSC |
|---|---|---|
| J1 | 1x04 pin header 2.54 mm | |
| J2 | 1x02 pin header 2.54 mm | C492401 |
| J7 | JST XH 2P | C158012 |
| J8 | 1x04 pin header 2.54 mm | C5116483 |
| D4–D7 | LED 0603 | |
