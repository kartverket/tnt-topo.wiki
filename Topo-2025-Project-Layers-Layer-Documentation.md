# Topo_2025 - Layer Documentation

📊 **Project Summary**: 2009 layers • 58 groups • Generated on June 18, 2025

## 🧭 Quick Navigation

| Section | Description |
|---------|-------------|
| [📖 Scale Guide](#-scale-interpretation-guide) | Understanding layer visibility settings |
| [🗂️ Layer Groups](#%EF%B8%8F-layer-groups-overview) | Project structure overview |
| [📋 Layer Details](#-detailed-layer-information) | Complete layer information |
| [📈 Statistics](#-project-statistics) | Summary and provider breakdown |

## 📖 Scale Interpretation Guide

> 💡 **Understanding Scale Values**: How QGIS determines when layers are visible based on map zoom level.

| Scale Type | Description | Example |
|------------|-------------|----------|
| **Min Scale (Zoomed Out)** | Layer visible when map scale ≥ this value | `1:50000` = visible at 1:50000, 1:100000, etc. |
| **Max Scale (Zoomed In)** | Layer visible when map scale < this value | `1:1000` = visible at 1:500, 1:250, etc. |
| **Always Visible** | No scale-based visibility configured | Layer shows at all zoom levels |
| **No Min/Max** | One limit not set | `No Min` = visible zoomed out, `No Max` = visible zoomed in |

## 🗂️ Layer Groups Overview

> 📁 **Project Structure**: Hierarchical organization of layers within the QGIS project.

- 📂 **Unnamed Group** (0 layers)
  - 📂 **Topo** (0 layers)
    - 📂 **Jan_Mayen** (0 layers)
      - 📁 **j_stedsnavn** (113 layers)
      - 📁 **j_hoydepunkt** (7 layers)
      - 📁 **j_bygnanlegg** (11 layers)
      - 📁 **j_vann** (10 layers)
      - 📁 **j_relieff** (1 layers)
      - 📁 **j_hoydekurve** (8 layers)
      - 📁 **j_arealdekke** (7 layers)
    - 📂 **Svalbard** (0 layers)
      - 📁 **s_stedsnavn** (154 layers)
      - 📁 **s_hoydepunkt** (5 layers)
      - 📁 **s_bygnanlegg** (42 layers)
      - 📁 **s_arealdekke_L2** (3 layers)
      - 📁 **s_vann** (20 layers)
      - 📁 **s_relieff** (1 layers)
      - 📁 **s_hoydekurve** (6 layers)
      - 📁 **s_arealdekke_L1** (18 layers)
    - 📁 **n5_stedsnavn_og_hoydetall** (56 layers)
    - 📁 **gatenavn** (5 layers)
    - 📁 **adresse** (3 layers)
    - 📁 **n50_stedsnavn_matview** (228 layers)
    - 📁 **n50_hoydetall_matview_geometri** (12 layers)
    - 📁 **n100_stedsnavn_matview** (75 layers)
    - 📁 **n100_hoydetall_matview_geometri** (12 layers)
    - 📁 **n250_stedsnavn_matview** (117 layers)
    - 📁 **n250_hoydetall_matview_geometri** (12 layers)
    - 📁 **n500_stedsnavn_matview** (72 layers)
    - 📁 **n500_hoydetall_matview_geometri** (12 layers)
    - 📁 **n1000_stedsnavn_matview** (102 layers)
    - 📁 **n2000_stedsnavn_matview** (21 layers)
    - 📁 **n5000_stedsnavn_matview** (12 layers)
    - 📁 **vegnummer** (16 layers)
    - 📁 **adm_grensepunkt** (6 layers)
    - 📁 **hoydepunkt** (9 layers)
    - 📁 **kraftlinje_taubane** (20 layers)
    - 📁 **flyplass** (12 layers)
    - 📁 **bygning_bygningslinje** (25 layers)
    - 📁 **heliport** (4 layers)
    - 📁 **samferdsel_bru** (52 layers)
    - 📁 **bygning_anlegg_veg_arealdekke** (195 layers)
    - 📁 **bygnanlegg** (59 layers)
    - 📁 **samferdsel_terreng** (123 layers)
    - 📁 **samferdsel_batrute** (18 layers)
    - 📁 **samferdsel_tunnel_anlegg** (54 layers)
    - 📁 **bygnanlegg_vegflate** (13 layers)
    - 📁 **vannkontur** (55 layers)
    - 📁 **adm_grense** (33 layers)
    - 📁 **naturvern** (14 layers)
    - 📁 **vannflate** (19 layers)
    - 📁 **relieff** (1 layers)
    - 📁 **hoydekurve_og_n50bre** (13 layers)
    - 📁 **arealdekke** (79 layers)
    - 📁 **hoydelag** (21 layers)
    - 📁 **dybdelag** (15 layers)
    - 📁 **hav** (7 layers)
    - 📁 **GEBCO** (1 layers)

## 📋 Detailed Layer Information

> 🔍 **Layer Details**: Complete information for each layer including data sources and visibility settings.

<details>
<summary>📂 <strong>j_stedsnavn</strong> (113 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| j0_tl_100_bre_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tp_500_fjell_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tl_100_bakke_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tl_100_strand_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tl_50_bre_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tl_100_dal_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tl_100_bre_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tl_100_morene_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tl_100_dal_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tl_50_dal_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tl_100_pass_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tl_50_stup_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tl_250_bakke_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tl_100_fjell_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tl_100_slette_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tl_100_stup_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tl_500_slette_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tl_50_strand_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tl_100_strand_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tl_100_sund_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tl_100_bakke_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tl_250_bakke_250k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:250001 | 1:100001 |
| j0_tl_250_bakke_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tl_500_slette_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tl_500_slette_250k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:250001 | 1:100001 |
| j0_tl_500_slette_500k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:500001 | 1:250001 |
| j0_tl_50_bre_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tl_50_elv_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tl_50_dal_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tl_100_sund_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tl_50_elv_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tl_50_strand_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_l.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_500_grunne_500k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:500001 | No Max (Visible Zoomed In) |
| j0_tp_1000_omrade_500k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:500001 | 1:250001 |
| j0_tp_1000_omrade_250k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:250001 | 1:100001 |
| j0_tp_100_bre_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_50_bre_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_500_vann_500k-100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:500001 | 1:100001 |
| j0_tp_100sund_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tp_100_bukt_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_50_bukt_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_100_stup_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tp_500_bukt_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tp_50_dal_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_100_hoyde_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_50_fjell_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_50_varde_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_50_holme_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_100_klippe_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tp_50_hus_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_50_klippe_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_50_stup_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_50_krater_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_50_grotte_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_100_dal_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tp_500_punkt_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tp_100_holme_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tp_100_slette_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tp_50_punkt_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_50_slette_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_100_halvoy_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tp_100_slette_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_50_historisk_bebyggelse_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_1000_grunne_1000k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:1000001 | No Max (Visible Zoomed In) |
| j0_tp_50_vann_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_100_vann_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_500_bre_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tp_50_hoyde_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_100_krater_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tp_100sund_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_2000_territorie_2000k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:2000001 | 1:1000001 |
| j0_tp_2000_territorie_1000k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:1000001 | 1:500001 |
| j0_tp_2000_territorie_250k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:250001 | 1:100001 |
| j0_tp_250_bakke_250k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:250001 | 1:100001 |
| j0_tp_250_bukt_250k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:250001 | 1:100001 |
| j0_tp_100_bukt_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tp_500_dyp_500k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:500001 | No Max (Visible Zoomed In) |
| j0_tp_100_fjell_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_250_fjell_250k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:250001 | 1:100001 |
| j0_tp_100_oy_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tp_250_bakke_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tp_250_marbakke_250k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:250001 | No Max (Visible Zoomed In) |
| j0_tp_250_dyp_250k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:250001 | No Max (Visible Zoomed In) |
| j0_tp_500_rev_500k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:500001 | No Max (Visible Zoomed In) |
| j0_tp_100_rev_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tp_500_bre_250k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:250001 | 1:100001 |
| j0_tp_500_bre_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_100_bre_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tp_500_bukt_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_500_bukt_250k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:250001 | 1:100001 |
| j0_tp_250_bukt_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tp_500_bukt_500k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:500001 | 1:250001 |
| j0_tp_2000_territorie_500k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:500001 | 1:250001 |
| j0_tp_250_fjell_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tp_500_fjell_250k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:250001 | 1:100001 |
| j0_tp_500_fjell_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_500_fjell_500k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:500001 | 1:250001 |
| j0_tp_250_grunne_250k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:250001 | No Max (Visible Zoomed In) |
| j0_tp_100_punkt_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tp_500_punkt_250k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:250001 | 1:100001 |
| j0_tp_500_punkt_500k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:500001 | 1:250001 |
| j0_tp_250_rev_250k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:250001 | No Max (Visible Zoomed In) |
| j0_tp_50_stasjon_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tp_1000_omrade_1000k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:1000001 | 1:500001 |
| j0_tp_100_vann_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tp_500_vann_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_500_vann_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | 1:50001 |
| j0_tp_50_strand_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_500_stasjon_500k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:500001 | No Max (Visible Zoomed In) |
| j0_tp_100_hus_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tp_100_bakke_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |
| j0_tp_50_foss_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:50001 | No Max (Visible Zoomed In) |
| j0_tp_100_varde_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j0_Stedsnavn/j0_Stedsnavn/J0_Stedsnavn/J0_Stedsnavn_p.fgb\|layer... | 1:100001 | No Max (Visible Zoomed In) |

</details>

<details>
<summary>📂 <strong>j_hoydepunkt</strong> (7 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| j1000_p_hoydepunkt_terreng | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j1000_Kartdata/J1000_SHP_J1000_Høydepunkt_p.fgb\|layername=J1000... | 1:2500000 | 1:100001 |
| j50_p_hoydepunkt_terreng_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Hoydepunkt_p.fgb\|layername=J50_Hoydepu... | 1:50001 | No Max (Visible Zoomed In) |
| j1000_p_hoydepunkt_bre | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j1000_Kartdata/J1000_SHP_J1000_Høydepunkt_p.fgb\|layername=J1000... | 1:2500000 | 1:100001 |
| j50_p_hoydepunkt_bre_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Hoydepunkt_p.fgb\|layername=J50_Hoydepu... | 1:100001 | 1:50001 |
| j50_p_terrengpunkt_terreng | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Hoydepunkt_p.fgb\|layername=J50_Hoydepu... | 1:50001 | No Max (Visible Zoomed In) |
| j50_p_hoydepunkt_terreng_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Hoydepunkt_p.fgb\|layername=J50_Hoydepu... | 1:100001 | 1:50001 |
| j50_p_hoydepunkt_bre_50k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Hoydepunkt_p.fgb\|layername=J50_Hoydepu... | 1:50001 | No Max (Visible Zoomed In) |

</details>

<details>
<summary>📂 <strong>j_bygnanlegg</strong> (11 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| j1000_l_veg_L1 | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j1000_Kartdata/J1000_SHP_J1000_TekniskSituasjon_l.fgb\|layername... | 1:2500000 | 1:250001 |
| j1000_p_tettbebyggelse | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j1000_Kartdata/J1000_SHP_J1000_TekniskSituasjon_p.fgb\|layername... | 1:2500000 | 1:100001 |
| j1000_p_lufthavn | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j1000_Kartdata/J1000_SHP_J1000_TekniskSituasjon_p.fgb\|layername... | 1:2500000 | No Max (Visible Zoomed In) |
| j50_f_rullebane | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_TekniskSituasjon_f.fgb\|layername=J50_T... | 1:250001 | No Max (Visible Zoomed In) |
| j50_l_rullebanegrense | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_TekniskSituasjon_l.fgb\|layername=J50_T... | 1:250001 | No Max (Visible Zoomed In) |
| j50_l_veg_L1 | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_TekniskSituasjon_l.fgb\|layername=J50_T... | 1:250001 | No Max (Visible Zoomed In) |
| j50_p_tank | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_TekniskSituasjon_p.fgb\|layername=J50_T... | 1:100001 | No Max (Visible Zoomed In) |
| j50_p_mast | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_TekniskSituasjon_p.fgb\|layername=J50_T... | 1:50001 | No Max (Visible Zoomed In) |
| j1000_l_veg_L2 | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j1000_Kartdata/J1000_SHP_J1000_TekniskSituasjon_l.fgb\|layername... | 1:2500000 | 1:250001 |
| j50_l_veg_L2 | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_TekniskSituasjon_l.fgb\|layername=J50_T... | 1:250001 | No Max (Visible Zoomed In) |
| j50_p_annen_bygning | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_TekniskSituasjon_p.fgb\|layername=J50_T... | 1:100001 | No Max (Visible Zoomed In) |

</details>

<details>
<summary>📂 <strong>j_vann</strong> (10 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| j1000_f_torr_innsjo | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j1000_Kartdata/J1000_SHP_J1000_Vann_f.fgb\|layername=J1000_Vann_... | 1:100000000 | 1:1000001 |
| j1000_f_innsjo | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j1000_Kartdata/J1000_SHP_J1000_Vann_f.fgb\|layername=J1000_Vann_... | 1:100000000 | 1:1000001 |
| j50_l_kystkontur | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Land_l.fgb\|layername=J50_Land_l\|subse... | Always Visible | Always Visible |
| j50_f_innsjo | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Vann_f.fgb\|layername=J50_Vann_f\|subse... | 1:1000001 | No Max (Visible Zoomed In) |
| j50_l_vannkontur | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Vann_l.fgb\|layername=J50_Vann_l\|subse... | 1:1000001 | No Max (Visible Zoomed In) |
| j50_l_bekk | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Vann_l.fgb\|layername=J50_Vann_l\|subse... | 1:1000001 | No Max (Visible Zoomed In) |
| j50_f_torr_innsjo | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Vann_f.fgb\|layername=J50_Vann_f\|subse... | 1:1000001 | No Max (Visible Zoomed In) |
| j50_l_liten_elv | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Vann_l.fgb\|layername=J50_Vann_l\|subse... | 1:1000001 | No Max (Visible Zoomed In) |
| j50_l_elv | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Vann_l.fgb\|layername=J50_Vann_l\|subse... | 1:1000001 | No Max (Visible Zoomed In) |
| j50_l_vannkontur_torr_innsjo | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Vann_l.fgb\|layername=J50_Vann_l\|subse... | 1:1000001 | No Max (Visible Zoomed In) |

</details>

<details>
<summary>📂 <strong>j_relieff</strong> (1 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| J0_Terrengmodell_J0_DTM5_2016 | /vsicurl/https://s3-rin.statkart.no/geo-data/npolar/jan%20mayen/j0_Terrengmodell/rasters/J0_Terrengmodell_J0_DTM5_201... | Always Visible | Always Visible |

</details>

<details>
<summary>📂 <strong>j_hoydekurve</strong> (8 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| j50_l_hoydekurve_terreng_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Koter_l.fgb\|layername=J50_Koter_l\|sub... | 1:100001 | No Max (Visible Zoomed In) |
| j50_l_hoydekurve_bre_tellekurve_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Koter_l.fgb\|layername=J50_Koter_l\|sub... | 1:100001 | No Max (Visible Zoomed In) |
| j50_l_hoydekurve_bre_1000k-100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Koter_l.fgb\|layername=J50_Koter_l\|sub... | 1:1000001 | 1:100001 |
| j50_l_hoydekurve_bre_tellekurve_1000k-100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Koter_l.fgb\|layername=J50_Koter_l\|sub... | 1:1000001 | 1:100001 |
| j50_l_hoydekurve_terreng_tellekurve_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Koter_l.fgb\|layername=J50_Koter_l\|sub... | 1:100001 | No Max (Visible Zoomed In) |
| j50_l_hoydekurve_bre_100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Koter_l.fgb\|layername=J50_Koter_l\|sub... | 1:100001 | No Max (Visible Zoomed In) |
| j50_l_hoydekurve_terreng_1000k-100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Koter_l.fgb\|layername=J50_Koter_l\|sub... | 1:1000001 | 1:100001 |
| j50_l_hoydekurve_terreng_tellekurve_1000k-100k | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Koter_l.fgb\|layername=J50_Koter_l\|sub... | 1:1000001 | 1:100001 |

</details>

<details>
<summary>📂 <strong>j_arealdekke</strong> (7 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| j1000_f_bre | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j1000_Kartdata/J1000_SHP_J1000_Isbreer_f.fgb\|layername=J1000_Is... | 1:100000000 | 1:1000001 |
| j1000_f_land | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j1000_Kartdata/J1000_SHP_J1000_Land_f.fgb\|layername=J1000_Land_... | 1:100000000 | 1:1000001 |
| j50_f_bre | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Isbreer_f.fgb\|layername=J50_Isbreer_f\... | 1:1000001 | No Max (Visible Zoomed In) |
| j50_l_brekontur | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Isbreer_l.fgb\|layername=J50_Isbreer_l\... | 1:1000001 | No Max (Visible Zoomed In) |
| j50_f_land | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Land_f.fgb\|layername=J50_Land_f\|subse... | 1:1000001 | No Max (Visible Zoomed In) |
| j50_f_morene | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Morener_f.fgb\|layername=J50_Morener_f\... | 1:1000001 | No Max (Visible Zoomed In) |
| j50_l_morenekontur | https://s3-rin.statkart.no/geo-data/npolar/jan mayen/j50_Kartdata/J50_SHP_J50_Morener_l.fgb\|layername=J50_Morener_l\... | Always Visible | Always Visible |

</details>

<details>
<summary>📂 <strong>s_stedsnavn</strong> (154 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| s100_tl_kode111_2000_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode111_2000_naturomrade_Spitsbergen_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode119_2000_territorie_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tp_kode111_2000_naturomrade_Spitsbergen_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tp_kode111_2000_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode121_2000_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode131_1000_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode121_250_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode131_100_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode131_2000_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode121_1000_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode131_250_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode121_100_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode138_2000_bebyggelse_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode139_100_bebyggelse_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode138_250_bebyggelse_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode139_250_bebyggelse_verneomr_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode138_100_bebyggelse_50k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:50001 | No Max (Visible Zoomed In) |
| s100_tl_kode111_2000_naturomrade_2000k-1000k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:2000001 | 1:1000001 |
| s100_tl_kode111_2000_naturomrade_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tl_kode111_2000_naturomrade_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tl_kode121_2000_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode111_2000_naturomrade_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tl_kode121_1000_naturomrade_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tl_kode121_250_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode121_1000_naturomrade_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tl_kode121_1000_naturomrade_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tl_kode121_2000_naturomrade_2000k-1000k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:2000001 | 1:1000001 |
| s100_tl_kode121_1000_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode121_2000_naturomrade_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tl_kode121_2000_naturomrade_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tl_kode121_100_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode121_250_naturomrade_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tl_kode121_2000_naturomrade_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tl_kode131_2000_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode131_250_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode131_1000_naturomrade_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tl_kode131_1000_naturomrade_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tl_kode131_1000_naturomrade_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tl_kode131_50_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:50001 | No Max (Visible Zoomed In) |
| s100_tl_kode131_2000_naturomrade_2000k-1000k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:2000001 | 1:1000001 |
| s100_tl_kode131_1000_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode131_2000_naturomrade_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tl_kode131_2000_naturomrade_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tl_kode131_2000_naturomrade_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tl_kode131_250_naturomrade_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tl_kode131_100_naturomrade_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode211_2000_fjord_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode211_250_fjord_elv_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode211_1000_fjord_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tl_kode211_1000_fjord_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tl_kode211_1000_fjord_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tl_kode221_2000_bukt_sund_bre_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode211_2000_fjord_2000k-1000k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:2000001 | 1:1000001 |
| s100_tl_kode211_1000_fjord_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode211_2000_fjord_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tl_kode211_2000_fjord_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tl_kode211_2000_fjord_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tl_kode211_100_fjord_elv_bre_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode211_250_fjord_elv_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tl_kode221_1000_bukt_sund_bre_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tl_kode221_250_bukt_sund_bre_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode221_1000_bukt_sund_bre_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tl_kode221_1000_bukt_sund_bre_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tl_kode231_100_innsjo_elv_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode221_50_bukt_sund_bre_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:50001 | No Max (Visible Zoomed In) |
| s100_tl_kode221_2000_bukt_sund_bre_2000k-1000k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:2000001 | 1:1000001 |
| s100_tl_kode231_2000_innsjo_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode221_2000_bukt_sund_bre_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tl_kode221_1000_bukt_sund_bre_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode221_2000_bukt_sund_bre_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tl_kode221_2000_bukt_sund_bre_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tl_kode231_250_innsjo_elv_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode221_250_bukt_sund_bre_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tl_kode221_100_bukt_sund_bre_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tl_kode231_50_elv_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:50001 | No Max (Visible Zoomed In) |
| s100_tl_kode231_2000_innsjo_2000k-1000k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:2000001 | 1:1000001 |
| s100_tl_kode231_2000_innsjo_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tl_kode231_2000_innsjo_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tl_kode231_2000_innsjo_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tl_kode231_250_innsjo_elv_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_l.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode111_2000_naturomrade_2000k-1000k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:2000001 | 1:1000001 |
| s100_tp_kode111_2000_naturomrade_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode111_2000_naturomrade_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tp_kode111_2000_naturomrade_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tp_kode111_2000_naturomrade_Spitsbergen_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tp_kode119_2000_territorie_3000k-2000k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:3000001 | 1:2000001 |
| s100_tp_kode119_2000_territorie_2000k-1000k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:2000001 | 1:1000001 |
| s100_tp_kode121_1000_naturomrade_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode211_2000_fjord_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode121_2000_naturomrade_2000k-1000k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:2000001 | 1:1000001 |
| s100_tp_kode121_2000_naturomrade_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode121_2000_naturomrade_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tp_kode121_2000_naturomrade_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tp_kode121_250_naturomrade_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode131_1000_naturomrade_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode131_1000_naturomrade_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tp_kode131_1000_naturomrade_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tp_kode131_2000_naturomrade_2000k-1000k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:2000001 | 1:1000001 |
| s100_tp_kode131_2000_naturomrade_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode131_2000_naturomrade_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tp_kode131_2000_naturomrade_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tp_kode131_250_naturomrade_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode138_2000_bebyggelse_2000k-1000k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:2000001 | 1:1000001 |
| s100_tp_kode138_2000_bebyggelse_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode138_2000_bebyggelse_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tp_kode138_2000_bebyggelse_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tp_kode138_250_bebyggelse_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode139_250_bebyggelse_verneomr_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode211_1000_bre_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode221_1000_vann_bre_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode211_250_fjord_bre_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode211_1000_bre_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tp_kode211_1000_bre_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tp_kode211_2000_fjord_2000k-1000k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:2000001 | 1:1000001 |
| s100_tp_kode219_1000_hav_3000k-1000k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:3000001 | 1:1000001 |
| s100_tp_kode221_2000_vann_bre_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode211_1000_bre_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode211_2000_fjord_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode211_2000_fjord_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tp_kode211_2000_fjord_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tp_kode211_100_vann_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode211_250_fjord_bre_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode219_1000_hav_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tp_kode219_100_hav_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode219_1000_hav_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode219_1000_hav_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tp_kode219_1000_hav_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode219_100_hav_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tp_kode219_100_hav_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tp_kode219_100_hav_2000k-1000k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:2000001 | 1:1000001 |
| s100_tp_kode219_100_hav_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode221_250_vann_bre_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode231_1000_vann_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode221_1000_vann_bre_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode221_1000_vann_bre_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tp_kode221_1000_vann_bre_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tp_kode231_100_vann_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:50001 | No Max (Visible Zoomed In) |
| s100_tp_kode231_100_vann_50k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:50001 | No Max (Visible Zoomed In) |
| s100_tp_kode231_2000_vann_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode221_2000_vann_bre_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode221_2000_vann_bre_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tp_kode221_2000_vann_bre_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tp_kode231_250_vann_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode221_250_vann_bre_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode221_100_vann_bre_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode231_1000_vann_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode231_1000_vann_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tp_kode231_1000_vann_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tp_kode238_100_vann_100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:100001 | No Max (Visible Zoomed In) |
| s100_tp_kode231_2000_vann_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |
| s100_tp_kode231_2000_vann_500k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:500001 | 1:250001 |
| s100_tp_kode231_2000_vann_1000k-500k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:1000001 | 1:500001 |
| s100_tp_kode231_250_vann_250k-100k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Stedsnavn/S0_Stedsnavn/Stedsnavn/S100_Stedsnavn_p.fgb\|layerna... | 1:250001 | 1:100001 |

</details>

<details>
<summary>📂 <strong>s_hoydepunkt</strong> (5 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| s100_p_hoydepunkt_terreng | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_H¢ydepunkt_p.fgb\|layername=S100_H... | 1:100001 | No Max (Visible Zoomed In) |
| s250_p_hoydepunkt_bre | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_Hoydepunkt_p.fgb\|layername=S250_Hoyd... | 1:250001 | 1:100001 |
| s250_p_hoydepunkt_terreng | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_Hoydepunkt_p.fgb\|layername=S250_Hoyd... | 1:250001 | 1:100001 |
| s100_p_terrengpunkt_terreng | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_H¢ydepunkt_p.fgb\|layername=S100_H... | 1:100001 | No Max (Visible Zoomed In) |
| s100_p_hoydepunkt_bre | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_H¢ydepunkt_p.fgb\|layername=S100_H... | 1:100001 | No Max (Visible Zoomed In) |

</details>

<details>
<summary>📂 <strong>s_bygnanlegg</strong> (42 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| s1000_p_tettbebyggelse_2000k-250k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S1000_Kartdata/NP_S1000_SHP_S1000_TekniskSituasjon_p.fgb\|layerna... | 1:2000001 | 1:250001 |
| s1000_p_lufthavn | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S1000_Kartdata/NP_S1000_SHP_S1000_TekniskSituasjon_p.fgb\|layerna... | 1:2000001 | 1:250001 |
| s100_l_veg_L1 | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_l.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_rorgate | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_l.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_kulturminne | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_l.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_sti | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_l.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_kraftlinje | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_l.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_beskrivende_hjelpelinje_anlegg | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_l.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_kjorespor_L1 | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_l.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_gondolbane | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_l.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_kai_brygge | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_l.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_rullebanegrense | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_l.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_taubane | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_l.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_p_mast | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_p.fgb\|layername=... | 1:50001 | No Max (Visible Zoomed In) |
| s100_p_tank | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_p.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_p_skole | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_p.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_p_kulturminne | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_p.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_p_sykehus | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_p.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_p_heliport | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_p.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_p_gruve | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_p.fgb\|layername=... | 1:50001 | No Max (Visible Zoomed In) |
| s100_p_samfunnshus | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_p.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s250_l_beskrivende_hjelpelinje_anlegg | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_TekniskSituasjon_l.fgb\|layername=S25... | 1:250001 | 1:100001 |
| s250_l_gondolbane | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_TekniskSituasjon_l.fgb\|layername=S25... | 1:250001 | 1:100001 |
| s250_l_taubane | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_TekniskSituasjon_l.fgb\|layername=S25... | 1:250001 | 1:100001 |
| s250_l_kulturminne | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_TekniskSituasjon_l.fgb\|layername=S25... | 1:250001 | 1:100001 |
| s250_l_veg_L1 | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_TekniskSituasjon_l.fgb\|layername=S25... | 1:250001 | 1:100001 |
| s250_l_kraftlinje | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_TekniskSituasjon_l.fgb\|layername=S25... | 1:250001 | 1:100001 |
| s250_l_rullebanegrense | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_TekniskSituasjon_l.fgb\|layername=S25... | 1:250001 | 1:100001 |
| s250_p_samfunnshus | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_TekniskSituasjon_p.fgb\|layername=S25... | 1:250001 | 1:100001 |
| s250_p_mast | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_TekniskSituasjon_p.fgb\|layername=S25... | 1:250001 | 1:50001 |
| s250_p_gruve | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_TekniskSituasjon_p.fgb\|layername=S25... | 1:250001 | 1:50001 |
| s250_p_kulturminne | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_TekniskSituasjon_p.fgb\|layername=S25... | 1:250001 | 1:100001 |
| s250_p_annen_bygning | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_TekniskSituasjon_p.fgb\|layername=S25... | 1:250001 | 1:100001 |
| s250_p_sykehus | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_TekniskSituasjon_p.fgb\|layername=S25... | 1:250001 | 1:100001 |
| s250_p_lufthavn | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_TekniskSituasjon_p.fgb\|layername=S25... | 1:250001 | No Max (Visible Zoomed In) |
| s250_p_skole | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_TekniskSituasjon_p.fgb\|layername=S25... | 1:250001 | 1:100001 |
| s1000_p_tettbebyggelse_10000k-2000k | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S1000_Kartdata/NP_S1000_SHP_S1000_TekniskSituasjon_p.fgb\|layerna... | 1:10000000 | 1:2000001 |
| s100_l_kjorespor_L2 | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_l.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_veg_L2 | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_l.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_p_flyterminal | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_p.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_p_annen_bygning | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_p.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s250_l_veg_L2 | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_TekniskSituasjon_l.fgb\|layername=S25... | 1:250001 | 1:100001 |

</details>

<details>
<summary>📂 <strong>s_arealdekke_L2</strong> (3 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| s100_l_bruddlinje | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Bruddlinjer_l.fgb\|layername=S100_... | 1:100001 | No Max (Visible Zoomed In) |
| s100_p_pingo | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Pingoer_p.fgb\|layername=S100_Ping... | 1:100001 | No Max (Visible Zoomed In) |
| s250_p_pingo | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_Pingoer_p.fgb\|layername=S250_Pingoer... | 1:250001 | 1:100001 |

</details>

<details>
<summary>📂 <strong>s_vann</strong> (20 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| s1000_f_vann | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S1000_Kartdata/NP_S1000_SHP_S1000_Vann_f.fgb\|layername=S1000_Van... | 1:100000000 | 1:250001 |
| s1000_l_vannkontur | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S1000_Kartdata/NP_S1000_SHP_S1000_Vann_l.fgb\|layername=S1000_Van... | 1:100000000 | 1:250001 |
| s1000_l_elv_bekk | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S1000_Kartdata/NP_S1000_SHP_S1000_Vann_l.fgb\|layername=S1000_Van... | 1:100000000 | 1:250001 |
| s100_p_foss | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Fosser_p.fgb\|layername=S100_Fosser_p | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_kystkontur | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Land_l.fgb\|layername=S100_Land_l\... | 1:100001 | No Max (Visible Zoomed In) |
| s100_f_innsjo | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Vann_f.fgb\|layername=S100_Vann_f\... | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_vannkontur | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Vann_l.fgb\|layername=S100_Vann_l\... | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_liten_bekk | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Vann_l.fgb\|layername=S100_Vann_l\... | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_elv | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Vann_l.fgb\|layername=S100_Vann_l\... | 1:100001 | No Max (Visible Zoomed In) |
| s250_f_vann | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_Vann_f.fgb\|layername=S250_Vann_f\|su... | 1:250001 | 1:100001 |
| s250_l_vannkontur | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_Vann_l.fgb\|layername=S250_Vann_l\|su... | 1:250001 | 1:100001 |
| s100_f_elv_bekk | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Vann_f.fgb\|layername=S100_Vann_f\... | 1:100001 | No Max (Visible Zoomed In) |
| s100_f_torr_innsjo | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Vann_f.fgb\|layername=S100_Vann_f\... | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_liten_elv | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Vann_l.fgb\|layername=S100_Vann_l\... | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_bekk | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Vann_l.fgb\|layername=S100_Vann_l\... | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_vannkontur_torr_innsjo | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Vann_l.fgb\|layername=S100_Vann_l\... | 1:100001 | No Max (Visible Zoomed In) |
| s250_l_bekk | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_Vann_l.fgb\|layername=S250_Vann_l\|su... | 1:250001 | 1:100001 |
| s250_l_liten_elv | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_Vann_l.fgb\|layername=S250_Vann_l\|su... | 1:250001 | 1:100001 |
| s250_l_middels_elv | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_Vann_l.fgb\|layername=S250_Vann_l\|su... | 1:250001 | 1:100001 |
| s250_l_liten_bekk | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_Vann_l.fgb\|layername=S250_Vann_l\|su... | 1:250001 | 1:100001 |

</details>

<details>
<summary>📂 <strong>s_relieff</strong> (1 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| NP_S0_DTM50_S0_DTM50 | /vsicurl/https://s3-rin.statkart.no/geo-data/npolar/svalbard/S0_Terrengmodell/rasters/NP_S0_DTM50_S0_DTM50.tif | 1:2000000 | No Max (Visible Zoomed In) |

</details>

<details>
<summary>📂 <strong>s_hoydekurve</strong> (6 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| s1000_l_hoydekurve_terreng | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S1000_Kartdata/NP_S1000_SHP_S1000_Koter_l.fgb\|layername=S1000_Ko... | 1:2000001 | 1:250001 |
| s100_l_hoydekurve_terreng | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Koter_l.fgb\|layername=S100_Koter_... | 1:100001 | No Max (Visible Zoomed In) |
| s250_l_hoydekurve_terreng | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_Koter_l.fgb\|layername=S250_Koter_l\|... | 1:250001 | 1:100001 |
| s1000_l_hoydekurve_bre | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S1000_Kartdata/NP_S1000_SHP_S1000_Koter_l.fgb\|layername=S1000_Ko... | 1:2000001 | 1:250001 |
| s100_l_hoydekurve_bre | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Koter_l.fgb\|layername=S100_Koter_... | 1:100001 | No Max (Visible Zoomed In) |
| s250_l_hoydekurve_bre | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_Koter_l.fgb\|layername=S250_Koter_l\|... | 1:250001 | 1:100001 |

</details>

<details>
<summary>📂 <strong>s_arealdekke_L1</strong> (18 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| s1000_f_bre | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S1000_Kartdata/NP_S1000_SHP_S1000_Isbreer_f.fgb\|layername=S1000_... | 1:100000000 | 1:250001 |
| s1000_f_land | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S1000_Kartdata/NP_S1000_SHP_S1000_Land_f.fgb\|layername=S1000_Lan... | 1:100000000 | 1:250001 |
| s100_f_elveslette | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Elvesletter_f.fgb\|layername=S100_... | 1:100001 | No Max (Visible Zoomed In) |
| s100_f_bre | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Isbreer_f.fgb\|layername=S100_Isbr... | 1:100001 | No Max (Visible Zoomed In) |
| s100_l_bre | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Isbreer_l.fgb\|layername=S100_Isbr... | 1:100001 | No Max (Visible Zoomed In) |
| s100_f_land | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Land_f.fgb\|layername=S100_Land_f\... | 1:100001 | No Max (Visible Zoomed In) |
| s100_f_morene | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_Morener_f.fgb\|layername=S100_More... | 1:100001 | No Max (Visible Zoomed In) |
| s100_f_kai_brygge | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_f.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_f_tettbebyggelse | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_f.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_f_park | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_f.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_f_rullebane | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_f.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s100_f_sport_idrett_plass | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S100_Kartdata/NP_S100_SHP_S100_TekniskSituasjon_f.fgb\|layername=... | 1:100001 | No Max (Visible Zoomed In) |
| s250_f_elveslette | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_Elvesletter_f.fgb\|layername=S250_Elv... | 1:250001 | 1:100001 |
| s250_f_bre | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_Isbreer_f.fgb\|layername=S250_Isbreer... | 1:250001 | 1:100001 |
| s250_f_land | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_Land_f.fgb\|layername=S250_Land_f\|su... | 1:250001 | 1:100001 |
| s250_f_morene | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_Morener_f.fgb\|layername=S250_Morener... | 1:250001 | 1:100001 |
| s250_f_rullebane | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_TekniskSituasjon_f.fgb\|layername=S25... | 1:250001 | 1:100001 |
| s250_f_tettbebyggelse | https://s3-rin.statkart.no/geo-data/npolar/svalbard/S250_Kartdata/S250_SHP_S250_TekniskSituasjon_f.fgb\|layername=S25... | 1:250001 | 1:100001 |

</details>

<details>
<summary>📂 <strong>n5_stedsnavn_og_hoydetall</strong> (56 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n5_tl_kultur | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tl_markslag_blaa | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tl_ferskvann_sort | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tl_bydel | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tl_allmenning | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tl_sjo_blaa | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tl_infrastruktur | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tl_sjo_sort | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tl_ferskvann_blaa | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tl_kurvetall | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tl_terreng_sort_L1 | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tl_skytebane | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tl_markslag_sort_L2 | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tl_markslag_sort_L1 | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tl_grensemerke | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tl_terreng_sort_L2 | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tph_bebyggelse_12k-5k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | 1:5001 |
| n5_tph_infrastruktur | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tp_hoydepunkttall | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tp_skytefelt | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tp_terreng_sort_L1 | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tp_grensemerke | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tp_bebyggelse_5k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:5001 | No Max (Visible Zoomed In) |
| n5_tp_allmenning | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tp_ferskvann_sort | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tps_ferskvann_blaa | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tph_ferskvann_blaa | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tpv_ferskvann_sort | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tp_sjo_blaa | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tps_ferskvann_sort | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tph_ferskvann_sort | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tp_skytebane | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tp_vannhoydetall | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tp_markslag_blaa | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tp_markslag_sort_L1 | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tp_markslag_sort_L2 | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tp_bydel | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tp_markslag_sort_L3 | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tp_sjo_sort | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tpv_ferskvann_blaa | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tp_terreng_sort_L2 | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tpv_terreng_sort | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tps_terreng_sort | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tph_terreng_sort | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tpv_infrastruktur | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tph_bebyggelse_5k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:5001 | No Max (Visible Zoomed In) |
| n5_tps_bebyggelse_5k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:5001 | No Max (Visible Zoomed In) |
| n5_tpv_bebyggelse_12k-5k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | 1:5001 |
| n5_tp_infrastruktur | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tps_infrastruktur | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tps_bebyggelse_12k-5k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | 1:5001 |
| n5_tpv_bebyggelse_5k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:5001 | No Max (Visible Zoomed In) |
| n5_tp_ferskvann_blaa | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tp_kultur | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tl_bebyggelse | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n5_tp_bebyggelse_12k-5k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | 1:5001 |

</details>

<details>
<summary>📂 <strong>gatenavn</strong> (5 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| elveg_t_gatenavn_12k-7k | dbname='forenklet_elveg' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='obji... | 1:12001 | 1:7001 |
| elveg_t_gatenavn_7k-3k | dbname='forenklet_elveg' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='obji... | 1:7000 | 1:3001 |
| elveg_t_gatenavn_2k | dbname='forenklet_elveg' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='obji... | 1:2000 | No Max (Visible Zoomed In) |
| elveg_t_gatenavn_3k-2k | dbname='forenklet_elveg' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='obji... | 1:3000 | 1:2001 |
| elveg_t_gatenavn_22k-12k | dbname='forenklet_elveg' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='obji... | 1:22000 | 1:12001 |

</details>

<details>
<summary>📂 <strong>adresse</strong> (3 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| matrikkel_t_wfs_vegadresse_3k-2k_nummer_og_bokstav | dbname='matrikkelenadresse' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='o... | 1:3000 | 1:2001 |
| matrikkel_t_wfs_vegadresse_3k-2k_nummer | dbname='matrikkelenadresse' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='o... | 1:3000 | 1:2001 |
| matrikkel_t_wfs_vegadresse_2k | dbname='matrikkelenadresse' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='o... | 1:2000 | No Max (Visible Zoomed In) |

</details>

<details>
<summary>📂 <strong>n50_stedsnavn_matview</strong> (228 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n50_t_kode101h_by | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode101s_by | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode101v_by | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode102h_by_tettsted | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode501h_by_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode501s_by_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode102s_by_tettsted | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode102v_by_tettsted | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode501v_by_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode502h_by_tettsted_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode103h_by_tettsted | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode502s_by_tettsted_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode103s_by_tettsted | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode502v_by_tettsted_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode103v_by_tettsted | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode503h_by_tettsted_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode104h_tettsted | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode104s_tettsted | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode503s_by_tettsted_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode503v_by_tettsted_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode104v_tettsted | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode504h_tettsted_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode105h_tettbebyggelse | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode504s_tettsted_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode105s_tettbebyggelse | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode504v_tettsted_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode105v_tettbebyggelse | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode111h_bygd | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode505h_tettbebyggelse_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode111s_bygd | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode505s_tettbebyggelse_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode111v_bygd | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode505v_tettbebyggelse_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode112h_bygd | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode112s_bygd | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode112v_bygd | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode512h_bygd_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode113h_bygd | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode113s_bygd | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode512s_bygd_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode113v_bygd | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode512v_bygd_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode513h_bygd_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode121h_grend | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode121s_grend | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode513s_bygd_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode513v_bygd_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode121v_grend | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode122h_grend_plass | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode521h_grend_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode521s_grend_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode122s_grend_plass | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode122v_grend_plass | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode521v_grend_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode522h_grend_plass_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode131h_industri_bygg | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode522s_grend_plass_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode131s_industri_bygg | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode522v_grend_plass_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode131v_industri_bygg | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode132h_industri_bygg | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode132s_industri_bygg | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode132v_industri_bygg | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode133h_industri_bygg | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode133s_industri_bygg | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode133v_industri_bygg | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode134h_industri_bygg | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode533h_industri_bygg_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode533s_industri_bygg_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode134s_industri_bygg | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode134v_industri_bygg | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode533v_industri_bygg_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode142h_verneomrade_statsallmenning | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode534h_industri_bygg_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode142s_verneomrade_statsallmenning | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode534s_industri_bygg_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode142v_verneomrade_statsallmenning | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode534v_industri_bygg_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode201h_fjell | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode201s_fjell | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode201v_fjell | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode223h_kyst_innsjo_elv | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode601h_fjell_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode202h_fjell | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode211h_naturomrade | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode221h_havomrade | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode601s_fjell_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode223s_kyst_innsjo_elv | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode202s_fjell | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode211s_naturomrade | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode221s_havomrade | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode601v_fjell_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode223v_kyst_innsjo_elv | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode211v_naturomrade | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode202v_fjell | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode221v_havomrade | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode212h_naturomrade | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode203h_fjell | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode602h_fjell_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode224h_kyst_innsjo_elv | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode222h_kyst_innsjo_elv | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode224s_kyst_innsjo_elv | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode203s_fjell | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode212s_naturomrade | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode602s_fjell_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode222s_kyst_innsjo_elv | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode203v_fjell | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode212v_naturomrade | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode602v_fjell_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode224v_kyst_innsjo_elv | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode222v_kyst_innsjo_elv | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode603h_fjell_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode225h_kyst_innsjo_elv | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode213h_naturomrade | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode204h_fjell | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode603s_fjell_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode204s_fjell | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode225s_kyst_innsjo_elv | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode213s_naturomrade | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode213v_naturomrade | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode225v_kyst_innsjo_elv | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode603v_fjell_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode204v_fjell | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode214h_naturomrade | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode205h_fjell | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode604h_fjell_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode226h_kyst_innsjo_elv | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode604s_fjell_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode205s_fjell | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode214s_naturomrade | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode226s_kyst_innsjo_elv | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode205v_fjell | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode214v_naturomrade | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode604v_fjell_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode226v_kyst_innsjo_elv | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode605h_fjell_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode227h_kyst_innsjo_elv | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode215h_naturomrade | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode605s_fjell_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode227s_kyst_innsjo_elv | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode215s_naturomrade | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode215v_naturomrade | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode227v_kyst_innsjo_elv | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode605v_fjell_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode611h_naturomrade_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode231h_sjogrunne | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode611s_naturomrade_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode231s_sjogrunne | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode231v_sjogrunne | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode611v_naturomrade_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode232h_sjogrunne | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode612h_naturomrade_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode232s_sjogrunne | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode612s_naturomrade_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode612v_naturomrade_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode232v_sjogrunne | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode233h_sjogrunne | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode613h_naturomrade_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode613s_naturomrade_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode233s_sjogrunne | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode233v_sjogrunne | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode613v_naturomrade_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode614h_naturomrade_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode234h_sjogrunne | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode614s_naturomrade_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode234s_sjogrunne | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode234v_sjogrunne | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode614v_naturomrade_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode615h_naturomrade_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode615s_naturomrade_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode615v_naturomrade_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode241h_bre | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode241s_bre | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode241v_bre | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode242h_bre | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode622h_kyst_innsjo_elv_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode622s_kyst_innsjo_elv_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode242s_bre | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode622v_kyst_innsjo_elv_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode242v_bre | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode623h_kyst_innsjo_elv_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode243h_bre | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode243s_bre | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode623s_kyst_innsjo_elv_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode243v_bre | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode623v_kyst_innsjo_elv_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode624h_kyst_innsjo_elv_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode244h_bre | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode244s_bre | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode624s_kyst_innsjo_elv_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode244v_bre | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode624v_kyst_innsjo_elv_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode245h_bre | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode625h_kyst_innsjo_elv_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode625s_kyst_innsjo_elv_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode245s_bre | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode245v_bre | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode625v_kyst_innsjo_elv_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode626h_kyst_innsjo_elv_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode626s_kyst_innsjo_elv_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode626v_kyst_innsjo_elv_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode627h_kyst_innsjo_elv_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode627s_kyst_innsjo_elv_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode627v_kyst_innsjo_elv_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode633h_sjogrunne_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode633s_sjogrunne_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode633v_sjogrunne_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode634h_sjogrunne_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode307h_grensemerke | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode307s_grensemerke | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode634s_sjogrunne_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode307v_grensemerke | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode634v_sjogrunne_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode641h_bre_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode641s_bre_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode641v_bre_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode642h_bre_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode642s_bre_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode642v_bre_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode643h_bre_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode643s_bre_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode643v_bre_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode644h_bre_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode644s_bre_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode644v_bre_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode645h_bre_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode645s_bre_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_kode645v_bre_alternativt_navn | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |

</details>

<details>
<summary>📂 <strong>n50_hoydetall_matview_geometri</strong> (12 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n50_t_h_brehoyde | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_h_fastmerkehoyde | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_h_terrenghoyde | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_h_vannhoyde | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_s_brehoyde | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_s_fastmerkehoyde | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_s_terrenghoyde | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_s_vannhoyde | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_v_brehoyde | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_v_fastmerkehoyde | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_v_terrenghoyde | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |
| n50_t_v_vannhoyde | dbname='n50kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid'... | 1:50001 | 1:12001 |

</details>

<details>
<summary>📂 <strong>n100_stedsnavn_matview</strong> (75 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n100_t_kode701h_by | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode701s_by | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode701v_by | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode702h_by | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode702s_by | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode702v_by | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode703h_by | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode703s_by | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode703v_by | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode704h_by_tettsted | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode704s_by_tettsted | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode704v_by_tettsted | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode705h_tettsted | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode705s_tettsted | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode705v_tettsted | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode706h_bygd | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode706s_bygd | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode706v_bygd | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode707h_bygd | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode707s_bygd | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode707v_bygd | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode708h_anlegg | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode708s_anlegg | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode708v_anlegg | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode709h_omrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode709s_omrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode709v_omrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode710h_omrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode710s_omrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode710v_omrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode711h_omrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode711s_omrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode711v_omrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode712h_omrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode712s_omrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode712v_omrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode713h_omrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode713s_omrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode713v_omrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode714h_omrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode714s_omrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode714v_omrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode715h_havomrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode715s_havomrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode715v_havomrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode716h_kyst_innsjo_elv | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode716s_kyst_innsjo_elv | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode716v_kyst_innsjo_elv | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode717h_kyst_innsjo_elv | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode717s_kyst_innsjo_elv | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode717v_kyst_innsjo_elv | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode718h_kyst_innsjo_elv | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode718s_kyst_innsjo_elv | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode718v_kyst_innsjo_elv | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode719h_kyst_innsjo_elv | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode719s_kyst_innsjo_elv | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode719v_kyst_innsjo_elv | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode720h_kyst_innsjo_elv | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode720s_kyst_innsjo_elv | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode720v_kyst_innsjo_elv | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode721h_bre | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode721s_bre | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode721v_bre | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode722h_bre | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode722s_bre | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode722v_bre | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode726h_kommunenavn | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode726s_kommunenavn | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode726v_kommunenavn | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode728h_verneomrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode728s_verneomrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode728v_verneomrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode729h_verneomrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode729s_verneomrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_kode729v_verneomrade | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |

</details>

<details>
<summary>📂 <strong>n100_hoydetall_matview_geometri</strong> (12 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n100_t_h_brehoyde | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_h_fastmerkehoyde | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_h_terrenghoyde | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_h_vannhoyde | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_s_brehoyde | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_s_fastmerkehoyde | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_s_terrenghoyde | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_s_vannhoyde | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_v_brehoyde | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_v_fastmerkehoyde | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_v_terrenghoyde | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |
| n100_t_v_vannhoyde | dbname='n100kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:100001 | 1:50001 |

</details>

<details>
<summary>📂 <strong>n250_stedsnavn_matview</strong> (117 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n250_t_kode701s_by | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode701h_by | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode703v_by_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode702v_by | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode702h_by | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode702s_by | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode703h_by_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode704h_by_tettsted_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode704s_by_tettsted_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode703s_by_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode703s_by_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode703v_by_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode704v_by_tettsted_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode703h_by_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode705h_tettsted_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode704h_by_tettsted_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode705s_tettsted_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode704s_by_tettsted_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode705v_tettsted_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode704v_by_tettsted_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode706h_bygd_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode705h_tettsted_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode706s_bygd_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode705s_tettsted_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode706v_bygd_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode705v_tettsted_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode707h_bygd_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode706h_bygd_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode707s_bygd_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode706s_bygd_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode707v_bygd_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode706v_bygd_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode708h_anlegg_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode707h_bygd_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode708s_anlegg_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode707s_bygd_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode708v_anlegg_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode707v_bygd_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode709h_omrade | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode709s_omrade | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode709v_omrade | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode710h_omrade_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode710s_omrade_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode710v_omrade_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode711h_omrade | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode710h_omrade_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode710s_omrade_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode711s_omrade | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode710v_omrade_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode711v_omrade | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode712h_omrade_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode712s_omrade_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode712v_omrade_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode713h_omrade_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode712h_omrade_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode712s_omrade_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode713s_omrade_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode712v_omrade_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode713v_omrade_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode713h_omrade_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode714h_omrade_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode714s_omrade_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode713s_omrade_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode714v_omrade_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode713v_omrade_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode714h_omrade_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode715h_havomrade | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode714s_omrade_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode715s_havomrade | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode714v_omrade_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode715v_havomrade | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode716h_kyst_innsjo_elv | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode716s_kyst_innsjo_elv | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode716v_kyst_innsjo_elv | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode717h_kyst_innsjo_elv | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode717s_kyst_innsjo_elv | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode717v_kyst_innsjo_elv | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode718h_kyst_innsjo_elv_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode718s_kyst_innsjo_elv_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode718v_kyst_innsjo_elv_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode718h_kyst_innsjo_elv_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode719h_kyst_innsjo_elv_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode719s_kyst_innsjo_elv_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode718s_kyst_innsjo_elv_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode718v_kyst_innsjo_elv_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode719v_kyst_innsjo_elv_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode719h_kyst_innsjo_elv_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode720h_kyst_innsjo_elv_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode719s_kyst_innsjo_elv_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode720s_kyst_innsjo_elv_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode719v_kyst_innsjo_elv_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode720v_kyst_innsjo_elv_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode720h_kyst_innsjo_elv_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode721h_bre | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode720s_kyst_innsjo_elv_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode721s_bre | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode720v_kyst_innsjo_elv_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode721v_bre | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode722h_bre | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode722s_bre | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode722v_bre | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode726h_kommunenavn | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode726s_kommunenavn | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode726v_kommunenavn | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_kode728h_verneomrade_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode728s_verneomrade_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode728v_verneomrade_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode729h_verneomrade_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode728h_verneomrade_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode729s_verneomrade_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode728s_verneomrade_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode728v_verneomrade_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode729v_verneomrade_200k-100k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:200001 | 1:100001 |
| n250_t_kode729h_verneomrade_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode729s_verneomrade_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode729v_verneomrade_250k-200k | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:200001 |
| n250_t_kode701v_by | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |

</details>

<details>
<summary>📂 <strong>n250_hoydetall_matview_geometri</strong> (12 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n250_t_h_brehoyde | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_h_fastmerkehoyde | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_h_terrenghoyde | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_h_vannhoyde | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_s_brehoyde | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_s_fastmerkehoyde | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_s_terrenghoyde | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_s_vannhoyde | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_v_brehoyde | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_v_fastmerkehoyde | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_v_terrenghoyde | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |
| n250_t_v_vannhoyde | dbname='n250kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:250001 | 1:100001 |

</details>

<details>
<summary>📂 <strong>n500_stedsnavn_matview</strong> (72 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n500_t_kode751h_by | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode751s_by | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode751v_by | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode752h_by | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode752s_by | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode752v_by | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode753h_by | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode753s_by | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode753v_by | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode754h_by_tettsted | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode754s_by_tettsted | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode754v_by_tettsted | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode755h_tettsted | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode755s_tettsted | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode755v_tettsted | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode756h_bygd | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode756s_bygd | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode756v_bygd | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode757h_anlegg | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode757s_anlegg | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode757v_anlegg | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode758h_omrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode758s_omrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode758v_omrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode759h_omrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode759s_omrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode759v_omrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode760h_omrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode760s_omrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode760v_omrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode761h_omrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode761s_omrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode761v_omrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode762h_omrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode762s_omrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode762v_omrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode763h_havomrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode763s_havomrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode763v_havomrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode764h_kyst_innsjo_elv | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode764s_kyst_innsjo_elv | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode764v_kyst_innsjo_elv | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode765h_kyst_innsjo_elv | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode765s_kyst_innsjo_elv | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode765v_kyst_innsjo_elv | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode766h_kyst_innsjo_elv | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode766s_kyst_innsjo_elv | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode766v_kyst_innsjo_elv | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode767h_kyst_innsjo_elv | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode767s_kyst_innsjo_elv | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode767v_kyst_innsjo_elv | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode768h_kyst_innsjo_elv | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode768s_kyst_innsjo_elv | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode768v_kyst_innsjo_elv | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode769h_bre | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode769s_bre | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode769v_bre | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode770h_bre | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode771h_fylkesnavn | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode770s_bre | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode771s_fylkesnavn | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode771v_fylkesnavn | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode770v_bre | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode772h_kommunenavn | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode772s_kommunenavn | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode772v_kommunenavn | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode774h_verneomrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode774s_verneomrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode774v_verneomrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode775h_verneomrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode775s_verneomrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_kode775v_verneomrade | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |

</details>

<details>
<summary>📂 <strong>n500_hoydetall_matview_geometri</strong> (12 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n500_t_h_vannhoyde | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_h_terrenghoyde | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_h_brehoyde | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_h_fastmerkehoyde | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_s_fastmerkehoyde | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_v_fastmerkehoyde | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_s_vannhoyde | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_s_terrenghoyde | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_s_brehoyde | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_v_vannhoyde | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_v_terrenghoyde | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |
| n500_t_v_brehoyde | dbname='n500kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid... | 1:500001 | 1:250001 |

</details>

<details>
<summary>📂 <strong>n1000_stedsnavn_matview</strong> (102 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n1000_t_kode801h_by_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode801s_by_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode801v_by_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode803h_by_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode802h_by_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode802s_by_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode803s_by_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode803v_by_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode802v_by_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode803h_by_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode804h_by_tettsted_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode804h_by_tettsted_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode803s_by_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode804s_by_tettsted_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode804s_by_tettsted_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode804v_by_tettsted_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode803v_by_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode804v_by_tettsted_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode805h_bygd_tettsted_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode805s_bygd_tettsted_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode805v_bygd_tettsted_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode806h_omrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode806s_omrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode806v_omrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode807h_omrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode806h_omrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode807h_omrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode806s_omrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode807s_omrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode807s_omrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode807v_omrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode806v_omrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode807v_omrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode808h_omrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode808h_omrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode808s_omrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode808s_omrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode808v_omrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode808v_omrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode809h_omrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode809h_omrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode809s_omrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode809s_omrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode809v_omrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode809v_omrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode810h_omrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode810h_omrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode810s_omrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode810s_omrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode810v_omrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode810v_omrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode811h_havomrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode811h_havomrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode811s_havomrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode811s_havomrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode811v_havomrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode811v_havomrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode812h_hav_fjord_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode812h_hav_fjord_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode812s_hav_fjord_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode812s_hav_fjord_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode812v_hav_fjord_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode812v_hav_fjord_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode813h_kyst_innsjo_elv_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode813h_kyst_innsjo_elv_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode813s_kyst_innsjo_elv_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode813s_kyst_innsjo_elv_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode813v_kyst_innsjo_elv_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode813v_kyst_innsjo_elv_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode815h_bre_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode814h_kyst_innsjo_elv_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode815h_bre_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode814s_kyst_innsjo_elv_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode815s_bre_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode815s_bre_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode814v_kyst_innsjo_elv_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode815v_bre_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode815v_bre_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode816h_bre_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode816h_bre_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode816s_bre_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode816s_bre_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode816v_bre_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode816v_bre_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode817h_fylke_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode817h_fylke_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode817s_fylke_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode817s_fylke_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode817v_fylke_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode817v_fylke_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode819h_verneomrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode819h_verneomrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode819s_verneomrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode819s_verneomrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode819v_verneomrade_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode819v_verneomrade_1300k-800k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:1300000 | 1:800001 |
| n1000_t_kode801h_by_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode801s_by_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode801v_by_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode802h_by_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode802s_by_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |
| n1000_t_kode802v_by_800k-500k | dbname='n1000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:800001 | 1:500001 |

</details>

<details>
<summary>📂 <strong>n2000_stedsnavn_matview</strong> (21 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n2000_t_kode851h_by_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode851s_by_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode851v_by_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode852h_by_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode852s_by_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode852v_by_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode853h_by_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode853s_by_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode853v_by_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode857h_omrade_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode867h_fylke_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode867s_fylke_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode857s_omrade_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode867v_fylke_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode857v_omrade_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode858h_omrade_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode865h_bre_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode858s_omrade_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode865s_bre_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode865v_bre_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |
| n2000_t_kode858v_omrade_3000k-1300k | dbname='n2000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fi... | 1:3000000 | 1:1300001 |

</details>

<details>
<summary>📂 <strong>n5000_stedsnavn_matview</strong> (12 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n5000_t_kode869h_by_6000k-3000k | dbname='n5000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] key='ogc_fid' srid=4258 typ... | 1:6000000 | 1:3000001 |
| n5000_t_kode869s_by_6000k-3000k | dbname='n5000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] key='ogc_fid' srid=4258 typ... | 1:6000000 | 1:3000001 |
| n5000_t_kode869v_by_6000k-3000k | dbname='n5000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] key='ogc_fid' srid=4258 typ... | 1:6000000 | 1:3000001 |
| n5000_t_kode870h_by_6000k-3000k | dbname='n5000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] key='ogc_fid' srid=4258 typ... | 1:6000000 | 1:3000001 |
| n5000_t_kode874h_fylke_6000k-3000k | dbname='n5000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] key='ogc_fid' srid=4258 typ... | 1:6000000 | 1:3000001 |
| n5000_t_kode874s_fylke_6000k-3000k | dbname='n5000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] key='ogc_fid' srid=4258 typ... | 1:6000000 | 1:3000001 |
| n5000_t_kode870s_by_6000k-3000k | dbname='n5000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] key='ogc_fid' srid=4258 typ... | 1:6000000 | 1:3000001 |
| n5000_t_kode874v_fylke_6000k-3000k | dbname='n5000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] key='ogc_fid' srid=4258 typ... | 1:6000000 | 1:3000001 |
| n5000_t_kode870v_by_6000k-3000k | dbname='n5000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] key='ogc_fid' srid=4258 typ... | 1:6000000 | 1:3000001 |
| n5000_t_kode874h_fylke_12000k-6000k | dbname='n5000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] key='ogc_fid' srid=4258 typ... | 1:12000000 | 1:6000001 |
| n5000_t_kode874s_fylke_12000k-6000k | dbname='n5000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] key='ogc_fid' srid=4258 typ... | 1:12000000 | 1:6000001 |
| n5000_t_kode874v_fylke_12000k-6000k | dbname='n5000kartdata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] key='ogc_fid' srid=4258 typ... | 1:12000000 | 1:6000001 |

</details>

<details>
<summary>📂 <strong>vegnummer</strong> (16 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n250_t_europavegnummer_250k-100k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n50_t_europavegnummer_50k-12k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_t_fylkesvegnummer_50k-12k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_t_riksvegnummer_50k-12k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n100_t_europavegnummer_100k-50k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n250_t_riksvegnummer_250k-100k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_t_europavegnummer_500k-250k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:500001 | 1:250001 |
| n250_t_europavegnummer_1000k-500k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:1000001 | 1:500001 |
| n100_t_fylkesvegnummer_100k-50k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n250_t_fylkesvegnummer_500k-250k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:500001 | 1:250001 |
| n250_t_fylkesvegnummer_1000k-500k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:1000001 | 1:500001 |
| n100_t_riksvegnummer_100k-50k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n250_t_riksvegnummer_500k-250k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:500001 | 1:250001 |
| n250_t_fylkesvegnummer_250k-100k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_t_riksvegnummer_1000k-500k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:1000001 | 1:500001 |
| elveg_t_europavegnummer_12k-2k | dbname='forenklet_elveg' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='obji... | 1:12001 | 1:2001 |

</details>

<details>
<summary>📂 <strong>adm_grensepunkt</strong> (6 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n250_p_riksroys | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_AdministrativeOmr%C3%A5der_posisjon.fgb\|layerna... | 1:250001 | 1:100001 |
| n250_p_grunnlinjepunkt | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_AdministrativeOmr%C3%A5der_posisjon.fgb\|layerna... | 1:250001 | 1:100001 |
| n50_p_grunnlinjepunkt | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_AdministrativeOmr%C3%A5der_posisjon.fgb\|layername... | 1:50001 | 1:12001 |
| n50_p_riksroys | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_AdministrativeOmr%C3%A5der_posisjon.fgb\|layername... | 1:50001 | 1:12001 |
| n100_p_grunnlinjepunkt | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_AdministrativeOmr%C3%A5der_posisjon.fgb\|layerna... | 1:100001 | 1:50001 |
| n100_p_riksroys | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_AdministrativeOmr%C3%A5der_posisjon.fgb\|layerna... | 1:100001 | 1:50001 |

</details>

<details>
<summary>📂 <strong>hoydepunkt</strong> (9 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n100_p_terrenghoydepunkt | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_H%C3%B8yde_posisjon.fgb\|layername=N100_Høyde_po... | 1:100001 | 1:50001 |
| n100_p_brehoydepunkt | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_H%C3%B8yde_posisjon.fgb\|layername=N100_Høyde_po... | 1:100001 | 1:50001 |
| n250_p_terrenghoydepunkt | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_H%C3%B8yde_posisjon.fgb\|layername=N250_Høyde_po... | 1:250001 | 1:100001 |
| n500_p_terrenghoydepunkt | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_H%C3%B8yde_posisjon.fgb\|layername=N500_Høyde_po... | 1:500001 | 1:250001 |
| n50_p_brehoydepunkt | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_H%C3%B8yde_posisjon.fgb\|layername=N50_Høyde_posis... | 1:50001 | 1:12001 |
| n50_p_terrenghoydepunkt | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_H%C3%B8yde_posisjon.fgb\|layername=N50_Høyde_posis... | 1:50001 | 1:12001 |
| n250_p_brehoydepunkt | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_H%C3%B8yde_posisjon.fgb\|layername=N250_Høyde_po... | 1:250001 | 1:100001 |
| n500_p_brehoydepunkt | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_H%C3%B8yde_posisjon.fgb\|layername=N500_Høyde_po... | 1:500001 | 1:250001 |
| n5_p_hoydepunkt | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |

</details>

<details>
<summary>📂 <strong>kraftlinje_taubane</strong> (20 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n1000_l_kraftledning | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_BygningerOgAnlegg_senterlinje.fgb\|layername=N... | 1:1000001 | 1:500001 |
| n250_l_kraftledning | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_senterlinje.fgb\|layername=N25... | 1:250001 | 1:100001 |
| n500_l_kraftledning | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_BygningerOgAnlegg_senterlinje.fgb\|layername=N50... | 1:500001 | 1:250001 |
| fkb_l_ak | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_bardun | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_p_mast_2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:2000 | No Max (Visible Zoomed In) |
| fkb_p_flymarkor | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3000 | No Max (Visible Zoomed In) |
| fkb_l_luftledning | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_p_mast_3k-2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3000 | 1:2001 |
| fkb_l_masteomriss | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| n50_l_kraftledning_enkel_linje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_senterlinje.fgb\|layername=N50_B... | 1:50001 | 1:12001 |
| n100_l_kraftledning | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_senterlinje.fgb\|layername=N10... | 1:100001 | 1:50001 |
| n50_l_ledning | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_senterlinje.fgb\|layername=N50_B... | 1:50001 | 1:12001 |
| n50_l_taubane | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_senterlinje.fgb\|layername=N50_B... | 1:50001 | 1:12001 |
| n50_l_kraftledning_flere_linjer | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_senterlinje.fgb\|layername=N50_B... | 1:50001 | 1:12001 |
| n50_l_skitrekk | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_senterlinje.fgb\|layername=N50_B... | 1:50001 | 1:12001 |
| fkb_l_nettverkstasjonomriss | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_taubane | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_p_taubanemast | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_trase | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |

</details>

<details>
<summary>📂 <strong>flyplass</strong> (12 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n100_p_lufthavn_internasjonal_250k-50k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_posisjon.fgb\|layername=N100_Arealdek... | 1:250001 | 1:50001 |
| n100_p_lufthavn_internasjonal_2000k-1000k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_posisjon.fgb\|layername=N100_Arealdek... | 1:2000001 | 1:1000001 |
| n50_p_lufthavn_internasjonal | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_posisjon.fgb\|layername=N50_Arealdekke_... | 1:50001 | 1:12001 |
| n100_p_lufthavn_internasjonal_500k-250k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_posisjon.fgb\|layername=N100_Arealdek... | 1:500001 | 1:250001 |
| n100_p_lufthavn_internasjonal_1000k-500k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_posisjon.fgb\|layername=N100_Arealdek... | 1:1000001 | 1:500001 |
| n50_p_lufthavn_nasjonal | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_posisjon.fgb\|layername=N50_Arealdekke_... | 1:50001 | 1:12001 |
| n100_p_lufthavn_nasjonal_500k-250k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_posisjon.fgb\|layername=N100_Arealdek... | 1:500001 | 1:250001 |
| n100_p_lufthavn_nasjonal_1000k-500k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_posisjon.fgb\|layername=N100_Arealdek... | 1:1000001 | 1:500001 |
| n50_p_smaflyplass | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_posisjon.fgb\|layername=N50_Arealdekke_... | 1:50001 | 1:12001 |
| n100_p_smaflyplass_500k-250k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_posisjon.fgb\|layername=N100_Arealdek... | 1:500001 | 1:250001 |
| n100_p_lufthavn_nasjonal_250k-50k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_posisjon.fgb\|layername=N100_Arealdek... | 1:250001 | 1:50001 |
| n100_p_smaflyplass_250k-50k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_posisjon.fgb\|layername=N100_Arealdek... | 1:250001 | 1:50001 |

</details>

<details>
<summary>📂 <strong>bygning_bygningslinje</strong> (25 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| fkb_f_sykehus_m_akuttmottak | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_l_arkade | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:2000 | No Max (Visible Zoomed In) |
| fkb_l_bygningbru | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:3000 | No Max (Visible Zoomed In) |
| fkb_l_bygningsdelelinje | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:6000 | No Max (Visible Zoomed In) |
| fkb_l_bygningslinje_2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:2000 | No Max (Visible Zoomed In) |
| fkb_l_bygningslinje_3k-2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:3000 | 1:2001 |
| fkb_l_bygningslinje_6k-3k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:6000 | 1:3001 |
| fkb_l_fasadeliv | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:2000 | No Max (Visible Zoomed In) |
| fkb_l_lavebru | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:3000 | No Max (Visible Zoomed In) |
| fkb_l_monelinje_2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:2000 | No Max (Visible Zoomed In) |
| fkb_l_monelinje_6k-2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:6000 | 1:2001 |
| fkb_l_takkant_2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:2000 | No Max (Visible Zoomed In) |
| fkb_l_takkant_6k-2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:6000 | 1:2001 |
| fkb_l_takmur | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:6000 | No Max (Visible Zoomed In) |
| fkb_l_takoverbyggkant | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:3000 | No Max (Visible Zoomed In) |
| fkb_l_takplata | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:6000 | No Max (Visible Zoomed In) |
| fkb_l_takplatatopp | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:6000 | No Max (Visible Zoomed In) |
| fkb_l_taksprang_2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:2000 | No Max (Visible Zoomed In) |
| fkb_l_taksprang_3k-2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:3000 | 1:2001 |
| fkb_l_trappbygg | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:3000 | No Max (Visible Zoomed In) |
| fkb_l_veranda | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:2000 | No Max (Visible Zoomed In) |
| n100_p_sykehus_akuttmottak | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n250_p_sykehus_m_akuttmottak_250k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:250001 | 1:100001 |
| n250_p_sykehus_m_akuttmottak_500k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:500001 | 1:250001 |
| n50_p_sykehus_m_akuttmottak | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:3001 |

</details>

<details>
<summary>📂 <strong>heliport</strong> (4 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n50_p_heliport_liten | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_posisjon.fgb\|layername=N50_Arealdekke_... | 1:50001 | 1:12001 |
| n50_p_heliport_nasjonal | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_posisjon.fgb\|layername=N50_Arealdekke_... | 1:50001 | 1:12001 |
| n100_p_heliport_liten_250k-50k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_posisjon.fgb\|layername=N100_Arealdek... | 1:250001 | 1:50001 |
| n100_p_heliport_nasjonal_250k-50k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_posisjon.fgb\|layername=N100_Arealdek... | 1:250001 | 1:50001 |

</details>

<details>
<summary>📂 <strong>samferdsel_bru</strong> (52 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n250_l_kommunalveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_fylkesveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_jernbanebru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_privatveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_europa_og_riksveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_motorveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n500_l_kommunalveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_motorveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_fylkesveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_privatveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_europa_og_riksveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| fkb_f_bygnanlegg_bru | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_brudetalj | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3000 | No Max (Visible Zoomed In) |
| fkb_bane_l_trikk_bru_10k-3k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | 1:3001 |
| fkb_bane_l_jernbane_bru_2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:2000 | No Max (Visible Zoomed In) |
| fkb_bane_l_jernbane_bru_3k-2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3000 | 1:2001 |
| fkb_bane_l_jernbane_bru_12k-3k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | 1:3001 |
| fkb_bane_l_trikk_bru_3k-625 | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3000 | No Max (Visible Zoomed In) |
| fkb_l_jernbaneplattformkant_bru_12k-3k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | 1:3001 |
| fkb_l_jernbaneplattformkant_bru_3k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3000 | No Max (Visible Zoomed In) |
| fkb_l_vegdekkekant_bru_3k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3000 | No Max (Visible Zoomed In) |
| fkb_l_vegdekkekant_bru_12k-3k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | 1:3001 |
| n2000_l_europa_og_riksveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_fylkesveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_jernbanebru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_kommunalveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_motorveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_privatveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n50_l_europa_og_riksveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_fylkesveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_jernbanebru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_kommunalveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_motorveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_privatveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n5000_l_europa_og_riksveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Samferdsel_senterlinje.fgb\|layername=N5000_Sa... | 1:6000000 | 1:3000001 |
| n5000_l_jernbanebru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Samferdsel_senterlinje.fgb\|layername=N5000_Sa... | 1:6000000 | 1:3000001 |
| n5000_l_motorveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Samferdsel_senterlinje.fgb\|layername=N5000_Sa... | 1:6000000 | 1:3000001 |
| n100_l_europa_og_riksveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_fylkesveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_jernbanebru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_kommunalveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_motorveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_privatveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n1000_l_europa_og_riksveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n1000_l_fylkesveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n500_l_jernbanebru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n1000_l_jernbanebru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n1000_l_kommunalveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n1000_l_motorveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n1000_l_privatveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n50_l_gang_og_sykkelveg_bru | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| fkb_f_veg_bru | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |

</details>

<details>
<summary>📂 <strong>bygning_anlegg_veg_arealdekke</strong> (195 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| elveg_p_vegbom_3k | dbname='forenklet_elveg' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='obji... | 1:3001 | No Max (Visible Zoomed In) |
| fkb_f_andre_sykehus_og_helseinstitusjoner | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_annen_beredskap | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_annen_naering | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_annenbygning | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_bolig | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_brann_ambulanse | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_fengsel | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_fiskeri_og_landbruk | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_fritidsbolig | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_garasje_og_uthus | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_idrettsbygg | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_industribygg | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_kirke | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_kulturbygg | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_mindre_naeringsbygg | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_overnattingssted | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_politi | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_religion_annet | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_samferdselbygg | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_serveringssted | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_skole_barnehage | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_takoverbygg | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_f_tilfluktsrom | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_toalett | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_f_vaningshus | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='lokalid' srid=5... | 1:22000 | No Max (Visible Zoomed In) |
| fkb_l_beskrivendehjelpelinjeanlegg_2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:2000 | No Max (Visible Zoomed In) |
| fkb_l_beskrivendehjelpelinjeanlegg_3k-2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3000 | 1:2001 |
| fkb_l_beskrivendehjelpelinjeanlegg_6k-3k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:6000 | 1:3001 |
| fkb_l_skiltportal_2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:2000 | No Max (Visible Zoomed In) |
| fkb_l_vegbom_3k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3001 | No Max (Visible Zoomed In) |
| fkb_l_vindturbinomriss | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_p_flaggstang | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:2000 | No Max (Visible Zoomed In) |
| fkb_p_vindturbin | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| n1000_p_fyr | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_BygningerOgAnlegg_posisjon.fgb\|layername=N100... | 1:1000001 | 1:500001 |
| n1000_p_gruve | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_BygningerOgAnlegg_posisjon.fgb\|layername=N100... | 1:1000001 | 1:500001 |
| n1000_p_industri | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Arealdekke_posisjon.fgb\|layername=N1000_Areal... | 1:1000001 | 1:500001 |
| n1000_p_jernbanestasjon | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_posisjon.fgb\|layername=N1000_Samfe... | 1:1000001 | 1:500001 |
| n1000_p_tettsted | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Arealdekke_posisjon.fgb\|layername=N1000_Areal... | 1:1000001 | 1:500001 |
| n100_f_annen_beredskap | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_omrade.fgb\|layername=N100_Byg... | 1:100001 | 1:50001 |
| n100_f_annen_naering | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_omrade.fgb\|layername=N100_Byg... | 1:100001 | 1:50001 |
| n100_f_bolig | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:100001 | 1:50001 |
| n100_f_brann_ambulanse | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_omrade.fgb\|layername=N100_Byg... | 1:100001 | 1:50001 |
| n100_f_fengsel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_omrade.fgb\|layername=N100_Byg... | 1:100001 | 1:50001 |
| n100_f_fiskeri_og_landbruk | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:100001 | 1:50001 |
| n100_f_fritidsbolig | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:100001 | 1:50001 |
| n100_f_garasje_og_uthus | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:100001 | 1:50001 |
| n100_f_idrettsbygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_omrade.fgb\|layername=N100_Byg... | 1:100001 | 1:50001 |
| n100_f_industribygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_omrade.fgb\|layername=N100_Byg... | 1:100001 | 1:50001 |
| n100_f_kulturbygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_omrade.fgb\|layername=N100_Byg... | 1:100001 | 1:50001 |
| n100_f_mindre_naeringsbygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:100001 | 1:50001 |
| n100_f_overnattingssted | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_omrade.fgb\|layername=N100_Byg... | 1:100001 | 1:50001 |
| n100_f_politi | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_omrade.fgb\|layername=N100_Byg... | 1:100001 | 1:50001 |
| n100_f_religion_annet | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_omrade.fgb\|layername=N100_Byg... | 1:100001 | 1:50001 |
| n100_f_samferdselbygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_omrade.fgb\|layername=N100_Byg... | 1:100001 | 1:50001 |
| n100_f_serveringssted | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_omrade.fgb\|layername=N100_Byg... | 1:100001 | 1:50001 |
| n100_f_skole_barnehage | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_omrade.fgb\|layername=N100_Byg... | 1:100001 | 1:50001 |
| n100_f_tilfluktsrom | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_omrade.fgb\|layername=N100_Byg... | 1:100001 | 1:50001 |
| n100_f_toalett | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_omrade.fgb\|layername=N100_Byg... | 1:100001 | 1:50001 |
| n100_f_vaningshus | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:100001 | 1:50001 |
| n100_p_alpinbakke | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_posisjon.fgb\|layername=N100_Arealdek... | 1:100001 | 1:50001 |
| n100_p_andre_sykehus_og_helseinstitusjoner | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_annen_beredskap | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_annen_naering | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_bolig | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_brann_ambulanse | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_fengsel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_fiskeri_og_landbruk | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_fritidsbolig | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_fyr | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_gapahuk | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_garasje_og_uthus | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_golfbane | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_posisjon.fgb\|layername=N100_Arealdek... | 1:100001 | 1:50001 |
| n100_p_gruve | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_idrettsbygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_industribygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_jernbanestasjon | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_posisjon.fgb\|layername=N100_Samferds... | 1:100001 | 1:50001 |
| n100_p_kirke | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_kulturbygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_mindre_naeringsbygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_overnattingssted | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_politi | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_rastebu | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_religion_annet | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_samferdselbygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_serveringssted | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_skole_barnehage | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_tilfluktsrom | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_toalett | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_turisthytte_betjent_ulast | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_turisthytte_selvbetjent_last | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_turisthytte_selvbetjent_ulast | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_turisthytte_serveringshytte_ulast | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_turisthytte_ubetjent_last | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_turisthytte_ubetjent_ulast | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_vaningshus | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n100_p_vindkraftverk | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_posisjon.fgb\|layername=N100_B... | 1:100001 | 1:50001 |
| n2000_p_fyr | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_BygningerOgAnlegg_posisjon.fgb\|layername=N200... | 1:3000000 | 1:1000001 |
| n2000_p_industri | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Arealdekke_posisjon.fgb\|layername=N2000_Areal... | 1:3000000 | 1:1000001 |
| n2000_p_jernbanestasjon | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_posisjon.fgb\|layername=N2000_Samfe... | 1:3000000 | 1:1000001 |
| n2000_p_tettsted | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Arealdekke_posisjon.fgb\|layername=N2000_Areal... | 1:3000000 | 1:1000001 |
| n250_p_alpinbakke | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_posisjon.fgb\|layername=N250_Arealdek... | 1:250001 | 1:100001 |
| n250_p_andre_sykehus_og_helseinstitusjoner | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:250001 | 1:100001 |
| n250_p_bolig_200k-100k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:200001 | 1:100001 |
| n250_p_bolig_250k-200k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:250001 | 1:200001 |
| n250_p_fritidsbolig_200k-100k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:200001 | 1:100001 |
| n250_p_fritidsbolig_250k-200k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:250001 | 1:200001 |
| n250_p_fyr | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:250001 | 1:100001 |
| n250_p_gardsbruk_200k-100k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:200001 | 1:100001 |
| n250_p_gardsbruk_250k-200k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:250001 | 1:200001 |
| n250_p_golfbane | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_posisjon.fgb\|layername=N250_Arealdek... | 1:250001 | 1:100001 |
| n250_p_gruve | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:250001 | 1:100001 |
| n250_p_industri | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_posisjon.fgb\|layername=N250_Arealdek... | 1:250001 | 1:100001 |
| n250_p_jernbanestasjon | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_posisjon.fgb\|layername=N250_Samferds... | 1:250001 | 1:100001 |
| n250_p_kirke | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:250001 | 1:100001 |
| n250_p_overnattingssted | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:250001 | 1:100001 |
| n250_p_tettsted | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_posisjon.fgb\|layername=N250_Arealdek... | 1:500001 | 1:100001 |
| n250_p_turisthytte_betjent_ulast | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:250001 | 1:100001 |
| n250_p_turisthytte_selvbetjent_last | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:250001 | 1:100001 |
| n250_p_turisthytte_selvbetjent_ulast | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:250001 | 1:100001 |
| n250_p_turisthytte_serveringshytte_ulast | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:250001 | 1:100001 |
| n250_p_turisthytte_ubetjent_last | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:250001 | 1:100001 |
| n250_p_turisthytte_ubetjent_ulast | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:250001 | 1:100001 |
| n250_p_vindkraftverk | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_posisjon.fgb\|layername=N250_B... | 1:250001 | 1:100001 |
| n5000_p_tettsted | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Arealdekke_posisjon.fgb\|layername=N5000_Areal... | 1:6000000 | 1:3000001 |
| n500_p_fyr | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_BygningerOgAnlegg_posisjon.fgb\|layername=N500_B... | 1:500001 | 1:250001 |
| n500_p_golfbane | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Arealdekke_posisjon.fgb\|layername=N500_Arealdek... | 1:500001 | 1:250001 |
| n500_p_gruve | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_BygningerOgAnlegg_posisjon.fgb\|layername=N500_B... | 1:500001 | 1:250001 |
| n500_p_industri | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Arealdekke_posisjon.fgb\|layername=N500_Arealdek... | 1:500001 | 1:250001 |
| n500_p_jernbanestasjon | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_posisjon.fgb\|layername=N500_Samferds... | 1:500001 | 1:250001 |
| n500_p_kirke | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_BygningerOgAnlegg_posisjon.fgb\|layername=N500_B... | 1:500001 | 1:250001 |
| n500_p_overnattingssted | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_BygningerOgAnlegg_posisjon.fgb\|layername=N500_B... | 1:500001 | 1:250001 |
| n500_p_turisthytte_betjent_ulast | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_BygningerOgAnlegg_posisjon.fgb\|layername=N500_B... | 1:500001 | 1:250001 |
| n500_p_turisthytte_selvbetjent_ulast | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_BygningerOgAnlegg_posisjon.fgb\|layername=N500_B... | 1:500001 | 1:250001 |
| n500_p_turisthytte_ubetjent_ulast | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_BygningerOgAnlegg_posisjon.fgb\|layername=N500_B... | 1:500001 | 1:250001 |
| n500_p_vindkraftverk | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_BygningerOgAnlegg_posisjon.fgb\|layername=N500_B... | 1:500001 | 1:250001 |
| n50_f_annen_beredskap | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:50001 | 1:22001 |
| n50_f_annen_naering | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:50001 | 1:22001 |
| n50_f_brann_ambulanse | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:50001 | 1:22001 |
| n50_f_fengsel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:50001 | 1:22001 |
| n50_f_fiskeri_og_landbruk | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:50001 | 1:22001 |
| n50_f_garasje_og_uthus | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:50001 | 1:12001 |
| n50_f_idrettsbygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:50001 | 1:22001 |
| n50_f_industribygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:50001 | 1:22001 |
| n50_f_kulturbygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:50001 | 1:22001 |
| n50_f_mindre_naeringsbygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:50001 | 1:22001 |
| n50_f_overnattingssted | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:50001 | 1:22001 |
| n50_f_politi | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:50001 | 1:22001 |
| n50_f_religion_annet | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:50001 | 1:22001 |
| n50_f_samferdselbygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:50001 | 1:22001 |
| n50_f_serveringssted | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:50001 | 1:22001 |
| n50_f_skole_barnehage | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:50001 | 1:22001 |
| n50_f_tilfluktsrom | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:50001 | 1:22001 |
| n50_f_toalett | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_omrade.fgb\|layername=N50_Bygnin... | 1:50001 | 1:22001 |
| n50_p_andre_sykehus_og_helseinstitusjoner | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:6001 |
| n50_p_annen_beredskap | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_annen_naering | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_bolig | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_brann_ambulanse | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_camping | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_fengsel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_fiskeri_og_landbruk | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_fritidsbolig | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_fyr | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | No Max (Visible Zoomed In) |
| n50_p_gapahuk | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_garasje_og_uthus | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_gruve | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_idrettsbygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_industribygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_jernbanestasjon | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_posisjon.fgb\|layername=N50_Samferdsel_... | 1:50001 | 1:12001 |
| n50_p_kirke | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_kulturbygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_mast | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_mindre_naeringsbygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_overnattingssted | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_parkering | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_politi | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_rastebu | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_religion_annet | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_samferdselbygg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_serveringssted | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_skole_barnehage | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_tarn | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_tilfluktsrom | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_toalett | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_turisthytte_betjent_ulast | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_turisthytte_selvbetjent_last | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_turisthytte_selvbetjent_ulast | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_turisthytte_serveringshytte_ulast | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_turisthytte_ubetjent_last | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_turisthytte_ubetjent_ulast | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_vaningshus | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_vegsperring_50k-12k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_posisjon.fgb\|layername=N50_Samferdsel_... | 1:50001 | 1:12001 |
| n50_p_vindkraftverk | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| elveg_p_vegbom_12k-3k | dbname='forenklet_elveg' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='obji... | 1:12001 | 1:3001 |

</details>

<details>
<summary>📂 <strong>bygnanlegg</strong> (59 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n1000_l_dam | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_BygningerOgAnlegg_senterlinje.fgb\|layername=N... | 1:1000001 | 1:500001 |
| n250_l_kai_brygge | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_senterlinje.fgb\|layername=N25... | 1:250001 | 1:100001 |
| n250_l_dam | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_senterlinje.fgb\|layername=N25... | 1:250001 | 1:100001 |
| n250_l_molo | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_BygningerOgAnlegg_senterlinje.fgb\|layername=N25... | 1:250001 | 1:100001 |
| n500_l_kai_brygge | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_BygningerOgAnlegg_senterlinje.fgb\|layername=N50... | 1:500001 | 1:250001 |
| n500_l_dam | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_BygningerOgAnlegg_senterlinje.fgb\|layername=N50... | 1:500001 | 1:250001 |
| n500_l_molo | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_BygningerOgAnlegg_senterlinje.fgb\|layername=N50... | 1:500001 | 1:250001 |
| n50_l_skytebane | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_senterlinje.fgb\|layername=N50_B... | 1:50001 | 1:12001 |
| n50_l_spesiell_detalj | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_senterlinje.fgb\|layername=N50_B... | 1:50001 | 1:12001 |
| fkb_f_avfallsbeholder | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:1000 | No Max (Visible Zoomed In) |
| fkb_f_bronn | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:1000 | No Max (Visible Zoomed In) |
| fkb_f_elveforbygning | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_f_elveterskel | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_f_fiskehjell | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3000 | No Max (Visible Zoomed In) |
| fkb_l_fiskehjellmone | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3000 | No Max (Visible Zoomed In) |
| fkb_l_fisketrapp | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:7000 | No Max (Visible Zoomed In) |
| fkb_f_flytebrygge_7k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:7000 | No Max (Visible Zoomed In) |
| fkb_f_flytebrygge_12k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | 1:7001 |
| fkb_l_flytebryggelandgang | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_flytebryggeutligger | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:7000 | No Max (Visible Zoomed In) |
| fkb_l_gjerde | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:7000 | No Max (Visible Zoomed In) |
| fkb_l_hoppbakke | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_idrettsanlegg | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_f_kaibrygge | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_kaibryggekant | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_kulvert | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3000 | No Max (Visible Zoomed In) |
| fkb_l_kum | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:2000 | No Max (Visible Zoomed In) |
| fkb_p_kumlokk | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:2000 | No Max (Visible Zoomed In) |
| fkb_f_molo | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_murfrittstaende | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:7000 | No Max (Visible Zoomed In) |
| fkb_l_murloddrett | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3000 | No Max (Visible Zoomed In) |
| n50_l_dam | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_senterlinje.fgb\|layername=N50_B... | 1:50001 | 1:12001 |
| n50_l_kai_brygge | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_senterlinje.fgb\|layername=N50_B... | 1:50001 | 1:12001 |
| n50_l_molo | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_senterlinje.fgb\|layername=N50_B... | 1:50001 | 1:12001 |
| n100_l_dam | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_senterlinje.fgb\|layername=N10... | 1:100001 | 1:50001 |
| n100_l_kai_brygge | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_senterlinje.fgb\|layername=N10... | 1:100001 | 1:50001 |
| n100_l_molo | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_senterlinje.fgb\|layername=N10... | 1:100001 | 1:50001 |
| n50_l_rorgate | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_senterlinje.fgb\|layername=N50_B... | 1:50001 | 1:12001 |
| n50_l_pir | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_senterlinje.fgb\|layername=N50_B... | 1:50001 | 1:12001 |
| n50_l_flytebrygge | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_senterlinje.fgb\|layername=N50_B... | 1:50001 | 1:12001 |
| n50_l_reingjerde | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_senterlinje.fgb\|layername=N50_B... | 1:50001 | 1:12001 |
| n100_l_spesiell_detalj | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_BygningerOgAnlegg_senterlinje.fgb\|layername=N10... | 1:100001 | 1:50001 |
| n50_p_hoppbakke_liten | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_hoppbakke_normal | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_hoppbakke_skiflyging | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| n50_p_hoppbakke_stor | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_BygningerOgAnlegg_posisjon.fgb\|layername=N50_Bygn... | 1:50001 | 1:12001 |
| fkb_l_oppdrettskar | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_f_oppdrettslokalitet | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_p_pelebunt | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:1000 | No Max (Visible Zoomed In) |
| fkb_p_portstolpe | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:2000 | No Max (Visible Zoomed In) |
| fkb_l_rorgate | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_ruin | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:7000 | No Max (Visible Zoomed In) |
| n100_l_rullebane | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_senterlinje.fgb\|layername=N100_Areal... | 1:100001 | 1:50001 |
| n250_l_rullebane | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_senterlinje.fgb\|layername=N250_Areal... | 1:250001 | 1:100001 |
| fkb_l_skjerm | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:7000 | No Max (Visible Zoomed In) |
| fkb_l_skytebaneinnretning | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_slipp | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_sluse | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_stikkrenne | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:1000 | No Max (Visible Zoomed In) |

</details>

<details>
<summary>📂 <strong>samferdsel_terreng</strong> (123 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n1000_l_merket_sti | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n250_l_privatveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_jernbane_terreng | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_europa_og_riksveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_motorveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_kommunalveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_fylkesveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_sti | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_traktorveg_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_merket_sti | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_barmarksloype_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_traktorveg_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_barmarksloype_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n500_l_traktorveg_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_europa_og_riksveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_kommunalveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_barmarksloype_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_jernbane_terreng | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_privatveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_motorveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_fylkesveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_sti | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_merket_sti | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n50_l_gang_og_sykkelveg_terreng | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| fkb_l_annetvegarealavgrensning_7k-3k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:7001 | 1:3001 |
| fkb_l_fartsdemperavgrensning_2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:2001 | No Max (Visible Zoomed In) |
| fkb_l_feristavgrensning_2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:2001 | No Max (Visible Zoomed In) |
| fkb_bane_l_jernbane_terreng_3k-2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3001 | 1:2001 |
| fkb_bane_l_jernbane_terreng_2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:2001 | No Max (Visible Zoomed In) |
| fkb_bane_l_trikk_terreng_10k-3k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | 1:3001 |
| fkb_bane_l_trikk_terreng_3k-625 | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3001 | No Max (Visible Zoomed In) |
| fkb_l_annetvegarealavgrensning_3k-1k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3001 | 1:1001 |
| fkb_l_annetvegarealavgrensning_1k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:1001 | No Max (Visible Zoomed In) |
| fkb_l_sti_umerket | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_sti_merket | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_traktorveg_L2 | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_vegdekkekant_terreng_2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:2001 | No Max (Visible Zoomed In) |
| fkb_l_vegdekkekant_terreng_3k-2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3001 | 1:2001 |
| fkb_l_gangfeltavgrensning_2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:2001 | No Max (Visible Zoomed In) |
| fkb_l_jernbaneplattformkant_terreng | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_kjorebanekant_2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:2001 | No Max (Visible Zoomed In) |
| n2000_l_europa_og_riksveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_europa_og_riksveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_fylkesveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_fylkesveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_jernbane_terreng | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_kommunalveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_kommunalveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_motorveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_motorveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_privatveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_privatveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n50_l_barmarksloype_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_barmarksloype_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_europa_og_riksveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_europa_og_riksveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_fylkesveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_fylkesveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_jernbane_terreng | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n100_l_jernbane_terreng_nedlagt | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n50_l_kommunalveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_kommunalveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_merket_sti | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_motorveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_motorveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_privatveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_privatveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_sti | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_traktorveg_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_traktorveg_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n5000_l_europa_og_riksveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Samferdsel_senterlinje.fgb\|layername=N5000_Sa... | 1:6000000 | 1:3000001 |
| n5000_l_europa_og_riksveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Samferdsel_senterlinje.fgb\|layername=N5000_Sa... | 1:6000000 | 1:3000001 |
| n5000_l_jernbane_terreng | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Samferdsel_senterlinje.fgb\|layername=N5000_Sa... | 1:6000000 | 1:3000001 |
| n5000_l_motorveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Samferdsel_senterlinje.fgb\|layername=N5000_Sa... | 1:6000000 | 1:3000001 |
| n5000_l_motorveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Samferdsel_senterlinje.fgb\|layername=N5000_Sa... | 1:6000000 | 1:3000001 |
| n100_l_barmarksloype_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_barmarksloype_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_europa_og_riksveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n250_l_europa_og_riksveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n100_l_europa_og_riksveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n250_l_fylkesveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n100_l_fylkesveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_fylkesveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_jernbane_terreng | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n250_l_jernbane_terreng_nedlagt | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_kommunalveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n100_l_kommunalveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_kommunalveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_merket_sti | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n250_l_motorveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n100_l_motorveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_motorveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n250_l_privatveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n100_l_privatveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_privatveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_sti | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_traktorveg_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_traktorveg_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n1000_l_barmarksloype_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n1000_l_barmarksloype_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n1000_l_europa_og_riksveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n500_l_europa_og_riksveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n1000_l_europa_og_riksveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n500_l_fylkesveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n1000_l_fylkesveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n1000_l_fylkesveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n1000_l_jernbane_terreng | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n500_l_kommunalveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n1000_l_kommunalveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n1000_l_kommunalveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n500_l_motorveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n1000_l_motorveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n1000_l_motorveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n500_l_privatveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n1000_l_privatveg_terreng_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n1000_l_privatveg_terreng_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n500_l_traktorveg_L2 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_barmarksloype_L1 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n50_l_jernbane_terreng_nedlagt | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| fkb_bane_l_jernbane_terreng_12k-3k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | 1:3001 |
| fkb_l_taksebanegrense | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_vegdekkekant_terreng_12k-3k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | 1:3001 |
| fkb_l_traktorveg_L1 | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |

</details>

<details>
<summary>📂 <strong>samferdsel_batrute</strong> (18 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n250_l_passasjerferje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_annen_batrute | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_bilferje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n500_l_passasjerferje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_bilferje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_annen_batrute | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n2000_l_annen_batrute | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_bilferje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_passasjerferje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n50_l_annen_batrute | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_bilferje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_passasjerferje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n100_l_annen_batrute | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_bilferje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_passasjerferje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n1000_l_annen_batrute | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n1000_l_bilferje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n1000_l_passasjerferje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |

</details>

<details>
<summary>📂 <strong>samferdsel_tunnel_anlegg</strong> (54 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n1000_l_jernbane_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n250_l_veg_under_anlegg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_jernbane_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_europa_og_riksveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_motorveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_fylkesveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_kommunalveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n250_l_privatveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Samferdsel_senterlinje.fgb\|layername=N250_Samfe... | 1:250001 | 1:100001 |
| n500_l_jernbane_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_motorveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_kommunalveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_fylkesveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_europa_og_riksveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| n500_l_privatveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Samferdsel_senterlinje.fgb\|layername=N500_Samfe... | 1:500001 | 1:250001 |
| elveg_l_tunnel_7k-3k | dbname='forenklet_elveg' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='obji... | 1:7001 | 1:3001 |
| elveg_l_tunnel_3k-2k | dbname='forenklet_elveg' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='obji... | 1:3001 | 1:2001 |
| elveg_l_tunnel_1k | dbname='forenklet_elveg' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='obji... | 1:1001 | No Max (Visible Zoomed In) |
| elveg_l_tunnel_2k-1k | dbname='forenklet_elveg' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='obji... | 1:2001 | 1:1001 |
| fkb_bane_l_jernbane_tunnel_12k-7k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | 1:7001 |
| fkb_bane_l_jernbane_tunnel_7k-3k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:7001 | 1:3001 |
| fkb_bane_l_jernbane_tunnel_3k-1k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3001 | No Max (Visible Zoomed In) |
| fkb_l_jernbaneplattformkant_tunnel | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| elveg_l_tunnel_12k-7k | dbname='forenklet_elveg' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='obji... | 1:12001 | 1:7001 |
| n2000_l_europa_og_riksveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_fylkesveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_jernbane_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_kommunalveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_motorveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n2000_l_privatveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Samferdsel_senterlinje.fgb\|layername=N2000_Sa... | 1:3000000 | 1:1000001 |
| n50_l_europa_og_riksveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_fylkesveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n100_l_jernbane_tunnel_nedlagt | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n50_l_jernbane_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_kommunalveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_motorveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_privatveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n50_l_veg_under_anlegg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| n5000_l_europa_og_riksveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Samferdsel_senterlinje.fgb\|layername=N5000_Sa... | 1:6000000 | 1:3000001 |
| n5000_l_jernbane_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Samferdsel_senterlinje.fgb\|layername=N5000_Sa... | 1:6000000 | 1:3000001 |
| n5000_l_motorveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Samferdsel_senterlinje.fgb\|layername=N5000_Sa... | 1:6000000 | 1:3000001 |
| n100_l_europa_og_riksveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_fylkesveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_jernbane_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_kommunalveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_motorveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_privatveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n100_l_veg_under_anlegg | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Samferdsel_senterlinje.fgb\|layername=N100_Samfe... | 1:100001 | 1:50001 |
| n1000_l_europa_og_riksveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n1000_l_fylkesveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n1000_l_kommunalveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n1000_l_motorveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n1000_l_privatveg_tunnel | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Samferdsel_senterlinje.fgb\|layername=N1000_Sa... | 1:1000001 | 1:500001 |
| n50_l_jernbane_tunnel_nedlagt | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Samferdsel_senterlinje.fgb\|layername=N50_Samferds... | 1:50001 | 1:12001 |
| fkb_l_tunnelportal | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |

</details>

<details>
<summary>📂 <strong>bygnanlegg_vegflate</strong> (13 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| fkb_f_demning | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_f_veg_terreng | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_f_fundament | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:7000 | No Max (Visible Zoomed In) |
| fkb_f_parkdetalj | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:7000 | No Max (Visible Zoomed In) |
| fkb_f_parkeringsomrade | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_f_pipe | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:7000 | No Max (Visible Zoomed In) |
| fkb_f_skraforstotningsmur | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3000 | No Max (Visible Zoomed In) |
| fkb_f_svommebasseng | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:7000 | No Max (Visible Zoomed In) |
| fkb_f_tank | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_f_tarn | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_f_trafikkoy | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_f_trapp | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:3000 | No Max (Visible Zoomed In) |
| fkb_f_tribune | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:7000 | No Max (Visible Zoomed In) |

</details>

<details>
<summary>📂 <strong>vannkontur</strong> (55 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n250_p_foss | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_posisjon.fgb\|layername=N250_Arealdek... | 1:250001 | 1:100001 |
| n500_l_elvbekk_liten | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Arealdekke_senterlinje.fgb\|layername=N500_Areal... | 1:500001 | 1:250001 |
| n100_l_elv | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_senterlinje.fgb\|layername=N100_Areal... | 1:100001 | 1:50001 |
| n50_l_bekk | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_senterlinje.fgb\|layername=N50_Arealdek... | 1:50001 | 1:12001 |
| n2000_l_elvbekk_liten | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Arealdekke_senterlinje.fgb\|layername=N2000_Ar... | 1:2000001 | 1:1000001 |
| n5000_l_elvbekk | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Arealdekke_senterlinje.fgb\|layername=N5000_Ar... | 1:100000001 | 1:2000001 |
| fkb_l_bekk_liten | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| n1000_l_elvbekk_liten | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Arealdekke_senterlinje.fgb\|layername=N1000_Ar... | 1:1000001 | 1:500001 |
| n250_l_elvbekk_liten | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_senterlinje.fgb\|layername=N250_Areal... | 1:250001 | 1:100001 |
| n100_l_elvekant | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_grense.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| n2000_l_elvekant | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Arealdekke_grense.fgb\|layername=N2000_Arealde... | 1:2000001 | 1:1000001 |
| fkb_l_elvekant_terreng | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| n250_l_elvekant | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_grense.fgb\|layername=N250_Arealdekke... | 1:250001 | 1:100001 |
| n1000_l_elvekant | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Arealdekke_grense.fgb\|layername=N1000_Arealde... | 1:1000001 | 1:500001 |
| n500_l_elvekant | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Arealdekke_grense.fgb\|layername=N500_Arealdekke... | 1:500001 | 1:250001 |
| n50_l_elvekant | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_grense.fgb\|layername=N50_Arealdekke_gr... | 1:50001 | 1:12001 |
| fkb_l_bekk_middels | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_bekk_stor | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_elv_liten | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_elv_middels | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_elvekant_tunnel | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_kanalkant_tunnel | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| n50_l_flomlopkant | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_grense.fgb\|layername=N50_Arealdekke_gr... | 1:50001 | 1:12001 |
| n250_l_innsjokant | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_grense.fgb\|layername=N250_Arealdekke... | 1:250001 | 1:100001 |
| fkb_l_innsjokant | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| n500_l_innsjokant | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Arealdekke_grense.fgb\|layername=N500_Arealdekke... | 1:500001 | 1:250001 |
| n50_l_innsjokant | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_grense.fgb\|layername=N50_Arealdekke_gr... | 1:50001 | 1:12001 |
| n100_l_innsjokant | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_grense.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| n1000_l_innsjokant | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Arealdekke_grense.fgb\|layername=N1000_Arealde... | 1:1000001 | 1:500001 |
| n2000_l_innsjokant | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Arealdekke_grense.fgb\|layername=N2000_Arealde... | 1:2000001 | 1:1000001 |
| n5000_l_innsjokant | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Arealdekke_grense.fgb\|layername=N5000_Arealde... | 1:100000001 | 1:2000001 |
| n50_l_innsjokantregulert | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_grense.fgb\|layername=N50_Arealdekke_gr... | 1:50001 | 1:12001 |
| n250_l_innsjokantregulert | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_grense.fgb\|layername=N250_Arealdekke... | 1:250001 | 1:100001 |
| n100_l_innsjokantregulert | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_grense.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| fkb_l_kanalgroft | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_kanalkant_terreng | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| n2000_l_kystkontur | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Arealdekke_grense.fgb\|layername=N2000_Arealde... | 1:2000001 | 1:1000001 |
| n1000_l_kystkontur | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Arealdekke_grense.fgb\|layername=N1000_Arealde... | 1:1000001 | 1:500001 |
| n100_l_kystkontur | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_grense.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| n5000_l_kystkontur | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Arealdekke_grense.fgb\|layername=N5000_Arealde... | 1:100000001 | 1:2000001 |
| n500_l_kystkontur | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Arealdekke_grense.fgb\|layername=N500_Arealdekke... | 1:500001 | 1:250001 |
| fkb_l_kystkontur | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| n50_l_kystkontur | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_grense.fgb\|layername=N50_Arealdekke_gr... | 1:50001 | 1:12001 |
| n250_l_kystkontur | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_grense.fgb\|layername=N250_Arealdekke... | 1:250001 | 1:100001 |
| fkb_l_kystkonturtekniskeanlegg | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| n1000_l_elvbekk_middels | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Arealdekke_senterlinje.fgb\|layername=N1000_Ar... | 1:1000001 | 1:500001 |
| n1000_l_elvbekk_stor | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Arealdekke_senterlinje.fgb\|layername=N1000_Ar... | 1:1000001 | 1:500001 |
| n100_l_bekk | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_senterlinje.fgb\|layername=N100_Areal... | 1:100001 | 1:50001 |
| n50_p_foss | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_posisjon.fgb\|layername=N50_Arealdekke_... | 1:50001 | 1:12001 |
| n2000_l_elvbekk_stor | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Arealdekke_senterlinje.fgb\|layername=N2000_Ar... | 1:2000001 | 1:1000001 |
| n250_l_elvbekk_middels | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_senterlinje.fgb\|layername=N250_Areal... | 1:250001 | 1:100001 |
| n100_p_foss | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_posisjon.fgb\|layername=N100_Arealdek... | 1:100001 | 1:50001 |
| n500_l_elvbekk_middels | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Arealdekke_senterlinje.fgb\|layername=N500_Areal... | 1:500001 | 1:250001 |
| n500_l_elvbekk_stor | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Arealdekke_senterlinje.fgb\|layername=N500_Areal... | 1:500001 | 1:250001 |
| n50_l_elv | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_senterlinje.fgb\|layername=N50_Arealdek... | 1:50001 | 1:12001 |

</details>

<details>
<summary>📂 <strong>adm_grense</strong> (33 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n1000_l_kommunegrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_AdministrativeOmr%C3%A5der_grense.fgb\|layerna... | 1:1000001 | 1:500001 |
| n250_l_grunnlinje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_AdministrativeOmr%C3%A5der_grense.fgb\|layername... | 1:250001 | 1:100001 |
| n250_l_territorialgrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_AdministrativeOmr%C3%A5der_grense.fgb\|layername... | 1:250001 | 1:100001 |
| n250_l_kommunegrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_AdministrativeOmr%C3%A5der_grense.fgb\|layername... | 1:250001 | 1:100001 |
| n500_l_kommunegrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_AdministrativeOmr%C3%A5der_grense.fgb\|layername... | 1:500001 | 1:250001 |
| n500_l_territorialgrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_AdministrativeOmr%C3%A5der_grense.fgb\|layername... | 1:500001 | 1:250001 |
| n500_l_grunnlinje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_AdministrativeOmr%C3%A5der_grense.fgb\|layername... | 1:500001 | 1:250001 |
| n50_f_statsallmenning | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Restriksjonsomr%C3%A5der_omrade.fgb\|layername=N50... | 1:250001 | 1:12001 |
| n50_l_statsallmenninggrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Restriksjonsomr%C3%A5der_grense.fgb\|layername=N50... | 1:250001 | 1:12001 |
| n100_l_avtaltavgrensningslinje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_AdministrativeOmr%C3%A5der_grense.fgb\|layername... | 1:100001 | 1:50001 |
| n2000_l_fylkesgrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_AdministrativeOmr%C3%A5der_grense.fgb\|layerna... | 1:3000000 | 1:1000001 |
| n250_l_fylkesgrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_AdministrativeOmr%C3%A5der_grense.fgb\|layername... | 1:250001 | 1:100001 |
| n50_l_fylkesgrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_AdministrativeOmr%C3%A5der_grense.fgb\|layername=N... | 1:50001 | 1:12001 |
| n1000_l_fylkesgrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_AdministrativeOmr%C3%A5der_grense.fgb\|layerna... | 1:1000001 | 1:500001 |
| n100_l_fylkesgrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_AdministrativeOmr%C3%A5der_grense.fgb\|layername... | 1:100001 | 1:50001 |
| n500_l_fylkesgrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_AdministrativeOmr%C3%A5der_grense.fgb\|layername... | 1:500001 | 1:250001 |
| n50_l_kommunegrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_AdministrativeOmr%C3%A5der_grense.fgb\|layername=N... | 1:50001 | 1:12001 |
| n50_l_territorialgrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_AdministrativeOmr%C3%A5der_grense.fgb\|layername=N... | 1:50001 | 1:12001 |
| n5000_l_fylkesgrense_12000k-6000k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_AdministrativeOmr%C3%A5der_grense.fgb\|layerna... | 1:12000000 | 1:6000001 |
| n50_l_grunnlinje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_AdministrativeOmr%C3%A5der_grense.fgb\|layername=N... | 1:50001 | 1:12001 |
| n100_l_kommunegrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_AdministrativeOmr%C3%A5der_grense.fgb\|layername... | 1:100001 | 1:50001 |
| n100_l_territorialgrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_AdministrativeOmr%C3%A5der_grense.fgb\|layername... | 1:100001 | 1:50001 |
| n5000_l_fylkesgrense_6000k-3000k | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_AdministrativeOmr%C3%A5der_grense.fgb\|layerna... | 1:6000000 | 1:3000001 |
| n1000_l_grunnlinje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_AdministrativeOmr%C3%A5der_grense.fgb\|layerna... | 1:1000001 | 1:500001 |
| n1000_l_territorialgrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_AdministrativeOmr%C3%A5der_grense.fgb\|layerna... | 1:1000001 | 1:500001 |
| n100_l_grunnlinje | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_AdministrativeOmr%C3%A5der_grense.fgb\|layername... | 1:100001 | 1:50001 |
| n5000_l_riksgrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_AdministrativeOmr%C3%A5der_grense.fgb\|layerna... | 1:100000001 | 1:2000001 |
| n1000_l_riksgrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_AdministrativeOmr%C3%A5der_grense.fgb\|layerna... | 1:1000001 | 1:500001 |
| n500_l_riksgrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_AdministrativeOmr%C3%A5der_grense.fgb\|layername... | 1:500001 | 1:250001 |
| n250_l_riksgrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_AdministrativeOmr%C3%A5der_grense.fgb\|layername... | 1:250001 | 1:100001 |
| n100_l_riksgrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_AdministrativeOmr%C3%A5der_grense.fgb\|layername... | 1:100001 | 1:50001 |
| n50_l_riksgrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_AdministrativeOmr%C3%A5der_grense.fgb\|layername=N... | 1:50001 | 1:12001 |
| n2000_l_riksgrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_AdministrativeOmr%C3%A5der_grense.fgb\|layerna... | 1:2000001 | 1:1000001 |

</details>

<details>
<summary>📂 <strong>naturvern</strong> (14 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n1000_l_naturverngrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Restriksjonsomr%C3%A5der_grense.fgb\|layername... | 1:1000001 | 1:500001 |
| n100_l_naturverngrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Restriksjonsomr%C3%A5der_grense.fgb\|layername=N... | 1:100001 | 1:50001 |
| n2000_l_naturverngrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Restriksjonsomr%C3%A5der_grense.fgb\|layername... | 1:2000001 | 1:1000001 |
| n500_l_naturverngrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Restriksjonsomr%C3%A5der_grense.fgb\|layername=N... | 1:500001 | 1:250001 |
| n50_l_naturverngrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Restriksjonsomr%C3%A5der_grense.fgb\|layername=N50... | 1:50001 | No Max (Visible Zoomed In) |
| n5000_l_naturverngrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Restriksjonsomr%C3%A5der_grense.fgb\|layername... | 1:7000001 | 1:2000001 |
| n250_l_naturverngrense | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Restriksjonsomr%C3%A5der_grense.fgb\|layername=N... | 1:250001 | 1:100001 |
| n250_f_naturvernomrade | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Restriksjonsomr%C3%A5der_omrade.fgb\|layername=N... | 1:250001 | 1:100001 |
| n100_f_naturvernomrade | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Restriksjonsomr%C3%A5der_omrade.fgb\|layername=N... | 1:100001 | 1:50001 |
| n5000_f_naturvernomrade | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Restriksjonsomr%C3%A5der_omrade.fgb\|layername... | 1:7000001 | 1:2000001 |
| n50_f_naturvernomrade | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Restriksjonsomr%C3%A5der_omrade.fgb\|layername=N50... | 1:50001 | No Max (Visible Zoomed In) |
| n1000_f_naturvernomrade | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Restriksjonsomr%C3%A5der_omrade.fgb\|layername... | 1:1000001 | 1:500001 |
| n500_f_naturvernomrade | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Restriksjonsomr%C3%A5der_omrade.fgb\|layername=N... | 1:500001 | 1:250001 |
| n2000_f_naturvernomrade | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Restriksjonsomr%C3%A5der_omrade.fgb\|layername... | 1:2000001 | 1:1000001 |

</details>

<details>
<summary>📂 <strong>vannflate</strong> (19 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n500_f_elv | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Arealdekke_omrade.fgb\|layername=N500_Arealdekke... | 1:500001 | 1:250001 |
| n1000_f_elv | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Arealdekke_omrade.fgb\|layername=N1000_Arealde... | 1:1000001 | 1:500001 |
| n50_f_elv | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| n2000_f_elv | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Arealdekke_omrade.fgb\|layername=N2000_Arealde... | 1:2000001 | 1:1000001 |
| n100_f_elv | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_omrade.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| n250_f_elv | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_omrade.fgb\|layername=N250_Arealdekke... | 1:250001 | 1:100001 |
| fkb_f_elv | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| n250_f_innsjo | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_omrade.fgb\|layername=N250_Arealdekke... | 1:250001 | 1:100001 |
| n500_f_innsjo | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Arealdekke_omrade.fgb\|layername=N500_Arealdekke... | 1:500001 | 1:250001 |
| n100_f_innsjo | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_omrade.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| n1000_f_innsjo | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Arealdekke_omrade.fgb\|layername=N1000_Arealde... | 1:1000001 | 1:500001 |
| n5000_f_innsjo | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Arealdekke_omrade.fgb\|layername=N5000_Arealde... | 1:100000001 | 1:2000001 |
| n2000_f_innsjo | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Arealdekke_omrade.fgb\|layername=N2000_Arealde... | 1:2000001 | 1:1000001 |
| n50_f_innsjo | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| fkb_f_innsjo | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| n250_f_innsjoregulert | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_omrade.fgb\|layername=N250_Arealdekke... | 1:250001 | 1:100001 |
| n50_f_innsjoregulert | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| n100_f_innsjoregulert | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_omrade.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| fkb_f_kanal | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |

</details>

<details>
<summary>📂 <strong>relieff</strong> (1 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| hillshade_25833 | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/toporaster/hillshade_25833.tif | 1:10000000 | No Max (Visible Zoomed In) |

</details>

<details>
<summary>📂 <strong>hoydekurve_og_n50bre</strong> (13 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n250_l_forsenkningskurve_terreng | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_H%C3%B8yde_senterlinje.fgb\|layername=N250_Høyde... | 1:250001 | 1:100001 |
| n50_l_forsenkningskurve_terreng | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_H%C3%B8yde_senterlinje.fgb\|layername=N50_Høyde_se... | 1:50001 | 1:12001 |
| n250_l_hjelpekurve_terreng | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_H%C3%B8yde_senterlinje.fgb\|layername=N250_Høyde... | 1:250001 | 1:100001 |
| n250_l_hjelpekurve_bre | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_H%C3%B8yde_senterlinje.fgb\|layername=N250_Høyde... | 1:250001 | 1:100001 |
| n50_l_hoydekurve_terreng | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_H%C3%B8yde_senterlinje.fgb\|layername=N50_Høyde_se... | 1:50001 | 1:12001 |
| n100_l_hoydekurve_terreng | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_H%C3%B8yde_senterlinje.fgb\|layername=N100_Høyde... | 1:100001 | 1:50001 |
| n250_l_hoydekurve_terreng | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_H%C3%B8yde_senterlinje.fgb\|layername=N250_Høyde... | 1:250001 | 1:100001 |
| n100_l_hoydekurve_bre | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_H%C3%B8yde_senterlinje.fgb\|layername=N100_Høyde... | 1:100001 | 1:50001 |
| n250_l_hoydekurve_bre | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_H%C3%B8yde_senterlinje.fgb\|layername=N250_Høyde... | 1:250001 | 1:100001 |
| n50_l_tellekurve_terreng | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_H%C3%B8yde_senterlinje.fgb\|layername=N50_Høyde_se... | 1:50001 | 1:12001 |
| n50_l_hoydekurve_bre | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_H%C3%B8yde_senterlinje.fgb\|layername=N50_Høyde_se... | 1:50001 | 1:12001 |
| n50_l_tellekurve_bre | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_H%C3%B8yde_senterlinje.fgb\|layername=N50_Høyde_se... | 1:50001 | 1:12001 |
| n50_f_bre | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_H%C3%B8yde_senterlinje.fgb\|layername=N50_Høyde_se... | 1:50001 | 1:12001 |

</details>

<details>
<summary>📂 <strong>arealdekke</strong> (79 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n50_f_alpinbakke | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| fkb_f_alpinbakke | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_f_anleggsomrade | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:12001 | No Max (Visible Zoomed In) |
| n100_f_apentomrade | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_omrade.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| n50_f_apentomrade | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| n5000_f_skog | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Arealdekke_omrade.fgb\|layername=N5000_Arealde... | 1:100000000 | 1:2000001 |
| n2000_f_bre | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Arealdekke_omrade.fgb\|layername=N2000_Arealde... | 1:2000001 | 1:1000001 |
| fkb_ar5_f_skog | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n100_f_bymessigbebyggelse | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_omrade.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| n250_f_bymessigbebyggelse | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_omrade.fgb\|layername=N250_Arealdekke... | 1:250001 | 1:100001 |
| n50_f_bymessigbebyggelse | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| fkb_f_campingplass | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:12001 | No Max (Visible Zoomed In) |
| n250_f_dyrketmark | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_omrade.fgb\|layername=N250_Arealdekke... | 1:250001 | 1:100001 |
| n100_f_dyrketmark | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_omrade.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| n50_f_dyrketmark | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| fkb_ar5_f_apent_omrade | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_ar5_f_dyrketmark | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_ar5_f_samferdsel | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_voll_1k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:1000 | No Max (Visible Zoomed In) |
| fkb_l_voll_2k-1k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:2000 | 1:1001 |
| fkb_l_voll_12k-7k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:12001 | 1:7000 |
| fkb_l_voll_3k-2k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:3000 | 1:2001 |
| fkb_ar5_f_tettbebyggelse | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| n50_f_golfbane | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| fkb_f_golfbane | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_f_gravplass | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:12001 | No Max (Visible Zoomed In) |
| n50_f_gravplass | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| fkb_f_helikopterlandingsplass | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_f_industriomrade | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:12001 | No Max (Visible Zoomed In) |
| n100_f_industri | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_omrade.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| n50_f_industri | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| n500_f_industri | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Arealdekke_omrade.fgb\|layername=N500_Arealdekke... | 1:500001 | 1:250001 |
| n250_f_industri | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_omrade.fgb\|layername=N250_Arealdekke... | 1:250001 | 1:100001 |
| fkb_f_lekeplass | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:12001 | No Max (Visible Zoomed In) |
| n250_f_lufthavn | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_omrade.fgb\|layername=N250_Arealdekke... | 1:250001 | 1:100001 |
| n50_f_lufthavn | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| n100_f_lufthavn | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_omrade.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| n500_f_myr | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Arealdekke_omrade.fgb\|layername=N500_Arealdekke... | 1:500001 | 1:250001 |
| n1000_f_myr | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Arealdekke_omrade.fgb\|layername=N1000_Arealde... | 1:1000001 | 1:500001 |
| n2000_f_myr | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Arealdekke_omrade.fgb\|layername=N2000_Arealde... | 1:2000001 | 1:1000001 |
| n50_f_myr | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| n100_f_myr | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_omrade.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| n250_f_myr | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_omrade.fgb\|layername=N250_Arealdekke... | 1:250001 | 1:100001 |
| n5000_f_tettbebyggelse | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Arealdekke_omrade.fgb\|layername=N5000_Arealde... | 1:100000001 | 1:2000001 |
| n5000_f_bre | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Arealdekke_omrade.fgb\|layername=N5000_Arealde... | 1:100000000 | 1:2000001 |
| fkb_ar5_f_myr | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=2... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_f_grustak | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_f_park | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:12001 | No Max (Visible Zoomed In) |
| n50_f_park | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| n50_f_rullebane | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| fkb_f_rullebane | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |
| n250_f_skog | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_omrade.fgb\|layername=N250_Arealdekke... | 1:250001 | 1:100001 |
| n2000_f_skog | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Arealdekke_omrade.fgb\|layername=N2000_Arealde... | 1:2000001 | 1:1000001 |
| n100_f_skog | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_omrade.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| n500_f_skog | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Arealdekke_omrade.fgb\|layername=N500_Arealdekke... | 1:500001 | 1:250001 |
| n1000_f_skog | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Arealdekke_omrade.fgb\|layername=N1000_Arealde... | 1:1000001 | 1:500001 |
| n50_f_skog | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| fkb_f_skytebane | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:12001 | No Max (Visible Zoomed In) |
| n100_f_bre | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_omrade.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| n500_f_bre | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Arealdekke_omrade.fgb\|layername=N500_Arealdekke... | 1:500001 | 1:250001 |
| n1000_f_bre | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Arealdekke_omrade.fgb\|layername=N1000_Arealde... | 1:1000001 | 1:500001 |
| n250_f_bre | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_omrade.fgb\|layername=N250_Arealdekke... | 1:250001 | 1:100001 |
| fkb_f_sportidrettplass | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:12001 | No Max (Visible Zoomed In) |
| n50_f_idrettsplass | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| n100_f_steinbrudd | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_omrade.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| n50_f_steinbrudd | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| n250_f_steinbrudd | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_omrade.fgb\|layername=N250_Arealdekke... | 1:250001 | 1:100001 |
| fkb_f_steintipp | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:12001 | No Max (Visible Zoomed In) |
| n50_f_steintipp | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| n100_f_steintipp | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_omrade.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| n250_f_steintipp | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_omrade.fgb\|layername=N250_Arealdekke... | 1:250001 | 1:100001 |
| n50_f_tettbebyggelse | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| n250_f_tettbebyggelse | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_omrade.fgb\|layername=N250_Arealdekke... | 1:250001 | 1:100001 |
| n100_f_tettbebyggelse | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_omrade.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| n500_f_tettbebyggelse | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Arealdekke_omrade.fgb\|layername=N500_Arealdekke... | 1:500001 | 1:250001 |
| n2000_f_tettbebyggelse | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Arealdekke_omrade.fgb\|layername=N2000_Arealde... | 1:2000001 | 1:1000001 |
| n1000_f_tettbebyggelse | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Arealdekke_omrade.fgb\|layername=N1000_Arealde... | 1:1000001 | 1:500001 |
| fkb_f_transformatorstasjon | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:12001 | No Max (Visible Zoomed In) |
| fkb_l_voll_7k-3k | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='ogc_fid' srid=5... | 1:7000 | 1:3001 |

</details>

<details>
<summary>📂 <strong>hoydelag</strong> (21 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n5000_f_apentomrade | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n5000kartdata/N5000_Arealdekke_omrade.fgb\|layername=N5000_Arealde... | 1:100000001 | 1:2000001 |
| n250_f_hoyde_0-500moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_H%C3%B8yde_omrade.fgb\|layername=N250_Høyde_omra... | 1:250001 | 1:100001 |
| n1000_f_hoyde_0-600moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_H%C3%B8yde_omrade.fgb\|layername=N1000_Høyde_o... | 1:1000001 | 1:500001 |
| n500_f_hoyde_0-500moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_H%C3%B8yde_omrade.fgb\|layername=N500_Høyde_omra... | 1:500001 | 1:250001 |
| n2000_f_hoyde_0-600moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_H%C3%B8yde_omrade.fgb\|layername=N2000_Høyde_o... | 1:2000001 | 1:1000001 |
| n1000_f_hoyde_600-1200moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_H%C3%B8yde_omrade.fgb\|layername=N1000_Høyde_o... | 1:1000001 | 1:500001 |
| n1000_f_hoyde_1800-2400moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_H%C3%B8yde_omrade.fgb\|layername=N1000_Høyde_o... | 1:1000001 | 1:500001 |
| n1000_f_hoyde_2400-3000moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_H%C3%B8yde_omrade.fgb\|layername=N1000_Høyde_o... | 1:1000001 | 1:500001 |
| n1000_f_hoyde_1200-1800moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_H%C3%B8yde_omrade.fgb\|layername=N1000_Høyde_o... | 1:1000001 | 1:500001 |
| n2000_f_hoyde_600-1200moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_H%C3%B8yde_omrade.fgb\|layername=N2000_Høyde_o... | 1:100000000 | 1:1000001 |
| n2000_f_hoyde_1800-2400moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_H%C3%B8yde_omrade.fgb\|layername=N2000_Høyde_o... | 1:100000000 | 1:1000001 |
| n2000_f_hoyde_2400-3000moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_H%C3%B8yde_omrade.fgb\|layername=N2000_Høyde_o... | 1:100000000 | 1:1000001 |
| n2000_f_hoyde_1200-1800moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_H%C3%B8yde_omrade.fgb\|layername=N2000_Høyde_o... | 1:100000000 | 1:1000001 |
| n250_f_hoyde_500-1000moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_H%C3%B8yde_omrade.fgb\|layername=N250_Høyde_omra... | 1:250001 | 1:100001 |
| n250_f_hoyde_1500-2000moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_H%C3%B8yde_omrade.fgb\|layername=N250_Høyde_omra... | 1:250001 | 1:100001 |
| n250_f_hoyde_2000-2500moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_H%C3%B8yde_omrade.fgb\|layername=N250_Høyde_omra... | 1:250001 | 1:100001 |
| n250_f_hoyde_1000-1500moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_H%C3%B8yde_omrade.fgb\|layername=N250_Høyde_omra... | 1:250001 | 1:100001 |
| n500_f_hoyde_500-1000moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_H%C3%B8yde_omrade.fgb\|layername=N500_Høyde_omra... | 1:500001 | 1:250001 |
| n500_f_hoyde_1500-2000moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_H%C3%B8yde_omrade.fgb\|layername=N500_Høyde_omra... | 1:500001 | 1:250001 |
| n500_f_hoyde_2000-2500moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_H%C3%B8yde_omrade.fgb\|layername=N500_Høyde_omra... | 1:500001 | 1:250001 |
| n500_f_hoyde_1000-1500moh | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_H%C3%B8yde_omrade.fgb\|layername=N500_Høyde_omra... | 1:500001 | 1:250001 |

</details>

<details>
<summary>📂 <strong>dybdelag</strong> (15 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| sjo_t_dybdetall_3k | dbname='dybdedata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='tid' srid=... | 1:3001 | No Max (Visible Zoomed In) |
| sjo_t_grunne_3k | dbname='dybdedata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='tid' srid=... | 1:3001 | No Max (Visible Zoomed In) |
| sjo_f_dybde | dbname='dybdedata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='tid' srid=... | 1:2000001 | No Max (Visible Zoomed In) |
| sjo_f_torrfall | dbname='dybdedata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='tid' srid=... | 1:1000001 | No Max (Visible Zoomed In) |
| sjo_t_dybdekurvetall_3k | dbname='dybdedata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='tid' srid=... | 1:3000 | No Max (Visible Zoomed In) |
| sjo_l_dybdekurve | dbname='dybdedata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='tid' srid=... | 1:50001 | No Max (Visible Zoomed In) |
| sjo_t_dybdekurvetall_12k-3k | dbname='dybdedata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='tid' srid=... | 1:12001 | 1:3001 |
| sjo_t_dybdekurvetall_50k-12k | dbname='dybdedata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='tid' srid=... | 1:50001 | 1:12001 |
| sjo_t_dybdetall_12k-7k | dbname='dybdedata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='tid' srid=... | 1:12001 | 1:7001 |
| sjo_t_dybdetall_50k-12k | dbname='dybdedata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='tid' srid=... | 1:50001 | 1:12001 |
| sjo_t_dybdetall_7k-3k | dbname='dybdedata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='tid' srid=... | 1:7000 | 1:3001 |
| sjo_t_grunne_50k-12k | dbname='dybdedata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='tid' srid=... | 1:50001 | 1:12001 |
| sjo_t_grunne_7k-3k | dbname='dybdedata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='tid' srid=... | 1:7001 | 1:3000 |
| sjo_t_grunne_12k-7k | dbname='dybdedata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='tid' srid=... | 1:12001 | 1:7000 |
| sjo_p_skjer_7k | dbname='dybdedata' host=10.40.2.18 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='tid' srid=... | 1:7001 | No Max (Visible Zoomed In) |

</details>

<details>
<summary>📂 <strong>hav</strong> (7 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| n1000_f_hav | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n1000kartdata/N1000_Arealdekke_omrade.fgb\|layername=N1000_Arealde... | 1:1000001 | 1:500001 |
| n500_f_hav | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n500kartdata/N500_Arealdekke_omrade.fgb\|layername=N500_Arealdekke... | 1:500001 | 1:250001 |
| n50_f_hav | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n50kartdata/N50_Arealdekke_omrade.fgb\|layername=N50_Arealdekke_om... | 1:50001 | 1:12001 |
| n100_f_hav | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n100kartdata/N100_Arealdekke_omrade.fgb\|layername=N100_Arealdekke... | 1:100001 | 1:50001 |
| n250_f_hav | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n250kartdata/N250_Arealdekke_omrade.fgb\|layername=N250_Arealdekke... | 1:250001 | 1:100001 |
| n2000_f_hav | /vsicurl/https://s3-rin.statkart.no/topo-nkart-fgb/n2000kartdata/N2000_Arealdekke_omrade.fgb\|layername=N2000_Arealde... | 1:2000001 | 1:1000000 |
| fkb_f_hav | dbname='fkb5' host=10.40.2.19 port=5432 user='dbles' password=[PASSWORD_REMOVED] sslmode=disable key='objid' srid=597... | 1:12001 | No Max (Visible Zoomed In) |

</details>

<details>
<summary>📂 <strong>GEBCO</strong> (1 layers)</summary>

| Layer Name | Datasource | Min Scale | Max Scale |
|------------|------------|-----------|----------|
| GEBCO Grid shaded relief | crs=EPSG:4326&dpiMode=7&featureCount=10&format=image/png&layers=GEBCO_LATEST&styles&tilePixelRatio=0&url=https://wms.... | 1:100000000 | 1:300001 |

</details>

## 📈 Project Statistics

> 📊 **Overview**: Summary of layers, groups, and data providers in this QGIS project.

### 📋 Summary

| Metric | Count |
|--------|-------|
| 🗂️ **Total Layers** | 2009 |
| 📁 **Layer Groups** | 58 |
| 📄 **Ungrouped Layers** | 0 |

### 🔌 Data Providers

| Provider | Layer Count | Description |
|----------|-------------|-------------|
| `other` | 1054 | Other or unspecified providers |
| `postgres` | 955 | PostgreSQL database layers |

---

🤖 *Generated automatically on June 18, 2025 using the QGIS Project Toolkit*

💡 **Need help?** Check the [project documentation](../README.md) for more information about these tools.
