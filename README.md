# 📊 Descripción del DataSet de Exoplanetas

Este conjunto de datos contiene información sobre **exoplanetas descubiertos**, incluyendo sus características físicas, orbitales y métodos de detección.  

- **URL del dataset:** [Exoplanet Dataset CSV](https://raw.githubusercontent.com/AkashBommidi27/ExoplanetaryIntelligence/main/Exoplanet_Dataset.csv)  
- **Registros iniciales:** 5,986 exoplanetas  
- **Columnas:** 98 atributos  
- Algunos atributos tienen **márgenes de error (incertidumbre)** asociados a las medidas tomadas por los instrumentos de observación.  

---

## 🌍 2.2.1. Parámetros planetarios

| Parámetro | Descripción | Ejemplo (Tierra) | Explicación |
|-----------|-------------|------------------|-------------|
| `name` (object) | Nombre o designación del exoplaneta. | Earth | Es el nombre del exoplaneta. |
| `mass` (float) | Masa en masas de Júpiter (M_J). | ~0.00315 M_J | Mide cuán masivo es el planeta en comparación con Júpiter. |
| `radius` (float) | Radio en radios de Júpiter (R_J). | ~0.089 R_J | Indica qué tan grande es el planeta. |
| `orbital_period` (float) | Tiempo en días que tarda en orbitar su estrella. | 365.25 días | Duración del año en ese planeta. |
| `semir_major_axis` (float) | Distancia media a la estrella en AU. | 1 AU | 1 UA = distancia Tierra-Sol (~150 millones km). |
| `eccentricity` (float) | Excentricidad orbital (0=circular). | ~0.0167 | Si es 0 es circular, si es cercana a 1 es muy alargada. |
| `inclication` (float) | Inclinación orbital en grados. | ~90° | Ángulo de la órbita respecto a la línea de visión. |
| `angular_distance` (float) | Separación angular aparente desde la estrella. | ~0 | Indica qué tan lejos parece estar desde nuestra perspectiva. |
| `discovered` (int) | Año de descubrimiento. | N/A | Año en que fue encontrado. |
| `updated` | Última actualización del catálogo. | - | Fecha de la última revisión o modificación. |

🔹 **Notas:**  
- M_J = Masa de Júpiter = 1.898×10²⁷ Kg  
- R_J = Radio de Júpiter = 71,492 km  

---

## 🌌 2.2.2. Parámetros de dinámica orbital

| Parámetro | Descripción | Ejemplo (Tierra) | Explicación |
|-----------|-------------|------------------|-------------|
| `Omega` (float) | Ángulo del periastro. | ~114° | Punto más cercano en la órbita. |
| `Tperi` (float) | Tiempo del paso por el periastro (JD). | ~2451547.0 (Enero 2000) | Indica cuándo el planeta estuvo más cerca de su estrella. |
| `Tconj` (float) | Tiempo de conjunción. | Variable | Momento en que el planeta está alineado con la estrella. |
| `tzero_tr` (float) | Tiempo de tránsito medio. | - | Momento en que pasa frente a la estrella. |
| `lambda_angle` (float) | Ángulo de alineación planeta-estrella. | ~0° | Muestra si la órbita está alineada con la rotación de la estrella. |
| `impact_parameter` (float) | Parámetro de impacto. | ~0 | Qué tan central es el tránsito (0 = centro). |
| `tzero_vr` (float) | Tiempo de referencia velocidad radial. | JD observación | Marca el tiempo base para medir Doppler. |

🔹 **Notas:**  
- JD = Días Julianos (conteo continuo desde 4713 a.C.)  
- **Efecto Doppler**: permite detectar movimiento relativo por corrimiento al rojo/azul.  

---

## 🌡️ 2.2.3. Temperatura y reflectividad planetarias

| Parámetro | Descripción | Ejemplo (Tierra) | Explicación |
|-----------|-------------|------------------|-------------|
| `temp_calculated` (float) | Temperatura de equilibrio estimada (K). | ~255 K | Temperatura sin atmósfera (sin efecto invernadero). |
| `geometric_albedo` (float) | Albedo geométrico (0=negro, 1=reflejo perfecto). | ~0.3 | Proporción de luz reflejada. |

---

## 🌍 2.2.4. Gravedad superficial del planeta

| Parámetro | Descripción | Ejemplo (Tierra) | Explicación |
|-----------|-------------|------------------|-------------|
| `log_g` (float) | log₁₀ de la gravedad (cm/s²). | ~2.99 | Gravedad en escala logarítmica. |

---

## 📖 2.2.5. Publicación y método

| Parámetro | Descripción | Ejemplo | Explicación |
|-----------|-------------|---------|-------------|
| `publication` (object) | Fuente científica. | N/A | Publicación donde fue reportado. |
| `detection_type` (object) | Método de detección. | Transit / RV | Cómo fue detectado el planeta. |
| `mass_measurement_type` (object) | Método de medida de masa. | RV | Especifica el método usado. |
| `radius_measurement_type` (object) | Método de medida de radio. | Transit | Especifica cómo se midió el tamaño. |

---

## ☀️ 2.2.6. Parámetros de la estrella

| Parámetro | Descripción | Ejemplo (Sol) | Explicación |
|-----------|-------------|---------------|-------------|
| `star_name` (object) | Nombre de la estrella. | Sol | Nombre principal. |
| `ra` (float) | Ascensión recta. | ~286.13° | Coordenada celeste (longitud). |
| `dec` (float) | Declinación. | ~63.87° | Coordenada celeste (latitud). |
| `mag_v` (float) | Magnitud aparente banda V. | -26.74 | Brillo aparente (más negativo = más brillante). |
| `star_distance` (float) | Distancia a la estrella (pc). | 0.0000048 pc | 1 pc ≈ 3.26 años luz. |
| `star_metallicity` (float) | Metalicidad. | 0.0 | Igual al Sol. |
| `star_mass` (float) | Masa en masas solares. | 1.0 M_S | Referencia solar. |
| `star_radius` (float) | Radio en radios solares. | 1.0 R_S | Referencia solar. |
| `star_sp_type` (object) | Tipo espectral. | G2V | Clasificación del espectro estelar. |
| `star_age` (float) | Edad de la estrella (Gyr). | ~4.6 | Edad del Sol en miles de millones de años. |
| `star_teff` (float) | Temperatura superficial. | ~5778 K | Temperatura superficial del Sol. |

🔹 **Notas:**  
- **Tipo espectral**: organiza estrellas según su temperatura y composición.  

---
