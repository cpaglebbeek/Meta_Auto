# Meta_Auto

Sub-master voor het **in-auto Android-display / screen-mirror**-ecosysteem.

Groepeert de projecten die Android-content of een Android-scherm op een display *in de auto*
brengen — elk met een eigen aanpak.

## Leden

| Project | Bron → Doel | Aanpak | Visibility |
|---------|-------------|--------|------------|
| **AutoMirror** | Telefoon → Android Auto-display | MediaProjection → parked Activity + SurfaceView | PRIVATE (lab-POC) |
| **Autoredirect** | Telefoon-input → AA-display | WebView-redirect, geen MediaProjection | PRIVATE (lab-POC) |
| **HorseOnTheGo** | Passagier-tablet (eigen display) | Fullscreen WebView + bookmarks, geen AA-protocol | PRIVATE (lab-POC) |
| **MirrorCast** | Telefoon → AA-display | Raw Surface-copy *(GEARCHIVEERD, opvolger AutoMirror)* | PRIVATE (archived) |
| **Android2AndroidMirror** | Z Fold 6 → trage cartablet | scrcpy-model (wireless ADB), view **+ besturing** | **PUBLIC AGPL-3.0** |

## Thema's per project
Elk project houdt zijn eigen codenaam-thema:
- AutoMirror / Autoredirect → Auto-pioniers (Benz, Daimler, Ford / Levassor, Peugeot, …)
- HorseOnTheGo → Mobile-device-pioniers (GRiDPad, Newton, …)
- MirrorCast → Knight Rider
- Android2AndroidMirror → Afstandsbedienings-/teleoperatie-pioniers (Tesla, Torres, …)

## Aangemaakt
2026-06-21, n.a.v. Android2AndroidMirror (newp). Vervult de eerder genoteerde TODO om een
"Auto" sub-master te maken voor de groeiende mirror-familie.
