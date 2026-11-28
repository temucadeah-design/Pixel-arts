# Pixel-arts

## PRISON BREAK — Saison 1 (edit canvas)

Édition animée dessinée en direct dans un `<canvas>` (HTML + JavaScript, 60 fps), format vertical 1080×1920 pour TikTok.

### Utilisation
1. Ouvrir `prison-break-s1-edit.html` dans un navigateur (Chrome/Edge recommandé).
2. **Voix off ElevenLabs** : coller sa clé API (elevenlabs.io → Profil) dans le champ dédié, puis « Générer la voix off ». Les répliques françaises sont générées avec `eleven_multilingual_v2` et synchronisées au début de chaque scène. Sans clé : cocher « Voix navigateur » (synthèse vocale fr-FR native).
3. **Musique** : bouton 🎵 pour charger un fichier audio perso (sinon kicks + hi-hats synthétiques à 100 BPM).
4. « ▶ Lancer l'edit » démarre la timeline (36 s, 7 scènes).
5. **Touche H** : masquer l'interface pour la captation d'écran. **Espace** : pause/lecture.

### Structure
- Timeline à 100 BPM calée sur l'horloge audio (Web Audio)
- Scènes : titre, Michael (tatouage-plan), Fox River, blueprint, Lincoln (J-7), les 8 évadés, l'évasion
- Effets : zoom sur le beat, glitch par bandes, flashs, vignette, scanlines, grain
