# Renur — Aplicația de vouchere

## Publicare pe GitHub Pages
1. Creează un repository nou pe GitHub (ex. `renur-vouchere`).
2. Urcă aceste 4 fișiere în repository: `index.html`, `manifest.webmanifest`, `apple-touch-icon.png`, `icon-512.png`.
3. În repository: Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, folder `/ (root)` → Save.
4. După ~1 minut, aplicația e live la `https://NUMELE-TAU.github.io/renur-vouchere/`.

## Pe telefonul soției (iPhone)
1. Deschide adresa în Safari, introdu parola.
2. Apasă butonul Share → "Add to Home Screen". Apare ca aplicație cu sigla Renur.

## Cum funcționează
- **Generează**: completezi datele, descarci JPEG-ul (are QR discret în colț) și îl trimiți clientului.
- **Verifică**: clienta arată voucherul → soția scanează QR-ul cu camera iPhone-ului (se deschide direct aplicația cu verdictul) sau din aplicație, cu butonul "Pornește camera".
- Verdict: **VOUCHER OK** (verde) / **VOUCHER NOT OK** (roșu) / **FOLOSIT DEJA** (dacă a mai fost scanat pe acel telefon) / avertisment **EXPIRAT**.

## Important
- Generează voucherele DIN APLICAȚIA PUBLICATĂ (de pe adresa github.io), nu din fișierul local — doar așa QR-ul conține linkul care deschide automat verificarea.
- Evidența "folosit deja" se ține pe telefonul care scanează (al soției).
- Nu schimba valoarea `SECRET` din index.html — voucherele deja emise nu ar mai fi recunoscute.
