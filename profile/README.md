# Maplore

**Open Earth-observation infrastructure, high-precision India cartography, and citizen-accessible geospatial tools.**

Website: **[maplore.in](https://maplore.in)** · Contact: `hello@maplore.in`

---

### Live Observatories & Public Data Tools

| Project | Description | Live URL |
| :--- | :--- | :--- |
| **NISAR India Observatory** | Real-time 3D orbital tracker & direct HDF5 radar streaming over Mumbai Harbour, Delhi NCR, and the Uttarakhand Himalayas using NASA–ISRO NISAR Level-2 scenes. | **[maplore.in/nisar/](https://maplore.in/nisar/)** |
| **India Ground Check** | Address-level land subsidence lookup built from 551,586 peer-reviewed InSAR measurements across Delhi NCR, Mumbai, Chennai, Kolkata, and Bengaluru. | **[maplore.in/ground-check/](https://maplore.in/ground-check/)** |
| **Maplore Atlas** | Canonical LGD district boundaries, coastal atlases, and high-resolution India cartographic tiles. | **[maplore.in](https://maplore.in)** |

---

### Open Source

- **[`maplore/maplore-nisar`](https://github.com/maplore/maplore-nisar)** — Pure-Rust HDF5 hyperslab streaming tile server & Three.js 3D orbital observatory for NASA–ISRO NISAR `GCOV` and `GUNW` Level-2 radar products (~16.8 MB idle RSS, `1.46 ms` cached tiles, zero GeoTIFF conversion).
