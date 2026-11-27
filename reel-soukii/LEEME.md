# Reel @lash.bysoukii (borrador)

Reel vertical 1080x1920, 18,5 s, en inglés. Idea A ("never need mascara again") con el toque B (servicio a domicilio).

Para poner las fotos reales, reemplaza los archivos de `assets/` con el mismo nombre (vertical, 9:16 ideal):

| Archivo | Qué foto va | Cuándo sale |
|---|---|---|
| photo1.jpg | Primer plano del mejor resultado (gancho) | 0–2,6 s |
| photo2.jpg | ANTES: pestañas naturales | 2,6–4,3 s |
| photo3.jpg | DESPUÉS: mismo ojo, terminado | 4,3–6,6 s |
| photo4.jpg | Extensiones | 6,6–7,8 s |
| photo5.jpg | Lash lift | 7,8–9 s |
| photo6.jpg | Cejas / microblading | 9–10,2 s |
| photo7.jpg | Ella trabajando a domicilio | 10,2–13,2 s |

Luego: `npx hyperframes render -o reel.mp4`. Sin música a propósito: añade un audio en tendencia dentro de Instagram al publicar.

## Audio (demo final)
- Voz en off: Kokoro, voz `af_heart` (uso comercial permitido), archivos en `assets/voice/`.
- Música: catálogo HeyGen, pista `07f3d9bb0c06471a8f45543f8c2f6aaa` (120 BPM, sin voces), `assets/music/bed.wav`.
- Efectos: incluidos con HyperFrames, `assets/sfx/`.
- Mezcla final normalizada a -14 LUFS (estándar para redes).
