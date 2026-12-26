<div align="center">

# 🪐 AstroVR Studio — Planetarium & IOAA 360° VR Simulator

**Planetário interativo 360° em Web/Cardboard VR & pipeline Blender para olimpíadas de astronomia (IOAA / OBA)**  
*Interactive 360° Web/Cardboard VR planetarium & Blender pipeline for astronomy olympiad simulations (IOAA / OBA)*

[![Live Demo](https://img.shields.io/badge/Live_Demo-Launch_AstroVR_Studio-38BDF8?style=for-the-badge&logo=googlechrome&logoColor=0B1020&labelColor=0B1020)](https://zaczusantos-ops.github.io/planetariumsimullation/)
[![Three.js](https://img.shields.io/badge/Three.js-r128-818CF8?style=for-the-badge&logo=threedotjs&logoColor=white&labelColor=0B1020)](https://threejs.org/)
[![Python](https://img.shields.io/badge/Python-Blender_VR-F59E0B?style=for-the-badge&logo=python&logoColor=white&labelColor=0B1020)](https://www.blender.org/)
[![Catalogs](https://img.shields.io/badge/Data-HYG_3.8_%7C_Stellarium-38BDF8?style=for-the-badge&labelColor=0B1020)](#português)

[🇧🇷 Português](#português) · [🇺🇸 English](#english) · [🔭 Live Studio](https://zaczusantos-ops.github.io/planetariumsimullation/) · [👓 360° VR Player](https://zaczusantos-ops.github.io/planetariumsimullation/player.html)

</div>

---

## Português

O **AstroVR Studio** é uma plataforma aberta desenvolvida para o treinamento e resolução visual de provas de **Planetário** em olimpíadas científicas de astronomia — como a **IOAA** (*International Olympiad on Astronomy and Astrophysics*) e a **OBA**.

O projeto combina **dois ambientes integrados**:
1. **Estúdio Web Interativo & Planetário 360° VR** (disponível diretamente no navegador e em óculos *Google Cardboard* via GitHub Pages), construído com **Three.js** e catálogos astronômicos reais.
2. **Pipeline Python + Blender Headless** para renderização de vídeos equiretangulares 360° e estereoscópicos 3D VR com injeção de metadados espaciais.

### ✨ Principais Recursos

- **Catálogo Astronômico Autêntico:** Baseado no catálogo aberto **HYG 3.8** (5.071 estrelas brilhantes com magnitude e índice de cor reais), catálogo de céu do **Stellarium**, linhas oficiais de constelações da **IAU** e objetos **Messier**.
- **Simulações Oficiais da IOAA 2019:**
  - *Problema 1 — Céu de Keszthely (Hungria):* Esfera celeste em latitude $+46{,}8^\circ$ e Tempo Sideral Local $\text{LST} = 01\text{h}\,00\text{m}$ com identificação de constelações e meridiano.
  - *Problema 2 — Desafio da Latitude:* Observação de céu para dedução da latitude do observador no hemisfério sul.
  - *Problema 3 — Eclipse Lunar visto da Lua:* Simulação espacial do eclipse solar visto da superfície lunar.
  - *Simulação Extra — "Quando o Segundo Sol Chegar":* Cena astronômica autoral em 360° e VR estereoscópico.
- **Simulation Maker Studio:** Construtor interativo com pré-visualização 3D em tempo real permitindo configurar **latitude do observador**, **Tempo Sideral Local (LST)**, **escala de poluição luminosa (Bortle)** e alvos celestes, com salvamento em `localStorage` e teste instantâneo em VR.
- **Modo Cardboard VR & Calibração Óptica:** Visualização em tela dividida estereoscópica com sensores de giroscópio/orientação do smartphone e ajuste fino de convergência óptica (IPD).

### 📁 Estrutura do Repositório

```text
planetariumsimullation/
├── index.html                  # AstroVR Studio (Catálogo IOAA, Maker 3D e Config. VR)
├── player.html                 # Player interativo 360° / Cardboard VR (Three.js + Stellarium)
├── web_vr/index.html           # Player VR 360° dedicado para vídeos equiretangulares MP4
├── data/                       # Catálogos HYG 3.8, Stellarium, constelações IAU e Messier
├── scripts/                    # Engine astronômica Python, scripts Blender e injeção VR
├── input_provas/               # Enunciados e gabaritos de referência (IOAA)
└── output_videos/              # Texturas e vídeos VR 360° / Estéreo 3D renderizados
```

### 🚀 Como Executar

- **Online (Recomendado):** Acesse o [AstroVR Studio no GitHub Pages](https://zaczusantos-ops.github.io/planetariumsimullation/).
- **Localmente:**
  ```bash
  git clone https://github.com/zaczusantos-ops/planetariumsimullation.git
  cd planetariumsimullation
  python3 -m http.server 8000
  # Abra http://localhost:8000 no navegador (ou use scripts/serve_cardboard.py para testes móveis)
  ```

---

## English

**AstroVR Studio** is an open educational platform built for training and visually solving **Planetarium Round** problems from astronomy olympiads — including the **IOAA** (*International Olympiad on Astronomy and Astrophysics*) and **OBA**.

It brings together **two integrated environments**:
1. **Interactive Web Studio & 360° Cardboard VR Planetarium** (live in the browser via GitHub Pages), powered by **Three.js** and real star catalogs.
2. **Headless Python + Blender Pipeline** for rendering equirectangular 360° and stereoscopic 3D VR astronomy videos with spatial-media metadata injection.

### ✨ Key Features

- **Authentic Astronomical Catalogs:** Powered by the open **HYG 3.8** catalog (5,071 bright stars with real magnitudes and spectral colors), **Stellarium** sky catalogs, official **IAU** constellation lines, and **Messier** deep-sky objects.
- **Built-in IOAA 2019 Planetarium Problems:**
  - *Problem 1 — Sky of Keszthely (Hungary):* Celestial dome at latitude $+46.8^\circ$, Local Sidereal Time $\text{LST} = 01\text{h}\,00\text{m}$, with meridian and constellation markers.
  - *Problem 2 — Find the Observer's Latitude:* Southern-hemisphere sky challenge for latitude determination.
  - *Problem 3 — Lunar Eclipse from the Moon:* Orbital geometry simulation of an eclipse viewed from the lunar surface.
  - *Original Simulation — "Quando o Segundo Sol Chegar":* Custom 360° and stereoscopic 3D astronomical scene.
- **Simulation Maker Studio:** Live 3D Three.js celestial preview where users customize **observer latitude**, **Local Sidereal Time (LST)**, **Bortle light-pollution scale**, and target objects, save custom setups locally, and launch directly into Cardboard VR.
- **Cardboard VR & Optical Convergence:** Split-screen VR rendering with mobile gyroscope orientation tracking and adjustable IPD lens alignment controls.

### 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Web / 3D Planetarium** | HTML5, CSS3, Vanilla JS, Three.js (`r128`), DeviceOrientation API, LocalStorage |
| **Astronomical Data** | HYG 3.8 (`hyg.csv`, `bright_stars.json`), Stellarium Sky Catalog, IAU Constellations, Messier Catalog |
| **Offline VR Rendering** | Python 3, Blender (headless 360° & stereo rendering), Spatial Media Metadata Injector |

### 🚀 Running Locally

```bash
git clone https://github.com/zaczusantos-ops/planetariumsimullation.git
cd planetariumsimullation
python3 -m http.server 8000
# Visit http://localhost:8000 in your browser
```

---

<div align="center">
  <sub>Part of the <a href="https://zaczusantos-ops.github.io">zaczusantos-ops Scientific & Olympiad Portfolio</a> · <a href="https://github.com/zaczusantos-ops">@zaczusantos-ops</a></sub>
</div>
