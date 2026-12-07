> **Archived fork snapshot.** This repository is retained for historical reference and is not the active Classinus Thonny plugin source. See the canonical repository: [https://github.com/granink/thonny-classinus](https://github.com/granink/thonny-classinus).

# thonny-classinus

Thonny plugin that adds a Classinus panel to the right of the editor.

Step 1: sign in to your Classinus account (through the browser), then type a
question in the panel and the answer appears as it is written.

Step 2: two buttons, "Send my code" (the open file, the selected part, the last
error and the program output) and "Explain this error". Nothing is sent without
a click from the student. The code is added to the message sent to Classinus;
the maximum sizes are in `defauts.json` (`max_code`, `max_sortie`).

The Thonny-specific instructions (where Classinus is, what the buttons do, how to
answer: plain text, Python code in a python block) are no longer in the plugin:
the server adds them itself (file `core/consignes_thonny.txt` of the backend) when
the plugin declares itself as a Thonny client. The plugin only sends `client` and
the names of its buttons in the student's language (`libelles_client`). Editing
that server file changes how Classinus behaves in Thonny.

Step 3: under each code block of the answer, "Copy", "Insert" (the student
confirms, then Ctrl+Z undoes it) and "New tab" (the code opens in an unsaved tab).
Running the script stays with Thonny's green button.

Panel buttons: "Send my code", "Fix my code", "Explain this error", "Explain my
selection" (sends only the selected part), "New conversation" (clears the
discussion). If the student is stepping through the debugger, the line they are
on is sent with the code.

Display: the student's question on the right, the answer on the left. The code
colors are those of Thonny's theme, and the backgrounds follow its light or dark
theme. Links like `[text](https://...)` are clickable, the real site is shown
next to the text and a confirmation window announces it before opening the
browser (http and https only). A "line 7" mention in an answer is clickable and
highlights that line in the editor.

Addresses (Classinus server, sign-in service) are never written in the code: they
come from `defauts.json`, from Thonny's Classinus settings page, or from the
environment variables `CLASSINUS_BACKEND_URL` and `CLASSINUS_SUPABASE_URL`.

Step 5: answer length (short, medium, long) and model choice when the agent offers
one, the same choices as the website. "Attach a file" button (photo 5 MB max,
document 15 MB max, 5 files): sent to the server when you press Send
(`pieces_jointes.py`). Each conversation in the panel has its own identifier and
its messages chain into the same thread of the website history
(`conversation.py`).

Tables: a Markdown table in the answer is shown as a real aligned table
(`tableaux.py`), with a horizontal scroll bar if the panel is too narrow. The
server's Thonny instructions allow tables.

Buttons at the bottom and top of the panel: "Attach a file" (on its own line,
full text) and "Settings" (answer length, effort, teaching mode, resource modes,
as on the website). The "Model" button is at the top of the panel, with the same
rules as the website: it only appears if the server offers models, the list is
grouped by provider, and there is no "Auto" mode. The active model is the
student's last choice if it is still offered, otherwise DeepSeek Flash
(`modele_par_defaut` in `defauts.json`). Provider icons are the real logos
(`logos_data.py`, free library `@lobehub/icons-static-svg`, MIT license), the
"Auto" icon is drawn by the plugin (`icones.py`). The teaching mode and the
resource modes are saved on the server for the current conversation
(`parametres_conversation.py`), as on the website.

Quoted lines: when the answer quotes lines of the code that was sent ("line 7",
"lines 3 to 5"), they are highlighted on their own in the editor at the end of the
answer, without moving the cursor or the text, and only if the open file is still
exactly the one the student sent (`editeur.surligner_lignes_citees`). In the
panel, "line N" stays clickable and shows in yellow.

Classinus files and pages: a link that points to a file served by Classinus
(server or storage) never shows the raw address. It is announced as "(Classinus)"
and opens the "Classinus file" window (`fichier_classinus.py`): open in Thonny
(text and code, new unsaved tab), save to the computer, open in the browser (PDFs
and images). The offered types are in `defauts.json` (`extensions_texte`,
`extensions_navigateur`, `taille_max_texte`), and the recognized addresses come
from the settings (`backend_url`, `supabase_url`, `site_url`). A link to a page of
the Classinus website opens in the browser with the usual confirmation window,
which announces "Classinus".

Updates: Thonny does not warn when a plugin has a new version, so the plugin does
it itself (`mise_a_jour.py`). At startup, it asks PyPI in a separate thread
(address and interval in `defauts.json`: `mise_a_jour_url`,
`mise_a_jour_intervalle_heures`, 24 h by default) and shows a banner at the top of
the panel if a newer version exists. The banner closes with "Close" and does not
come back for that version; an even newer version makes it reappear. Offline, or
on an unexpected answer, nothing is shown. Only versions already installed with
this feature can use it: it does not exist in versions published before it.

Languages: each language is a file in the `thonnycontrib/classinus/langues/`
folder (`fr.py`, `en.py`) with `NOM` and `TEXTES`. Every visible text goes through
`t("key")` and exists in all languages, never in just one. To add a language: copy
`en.py` to `<code>.py` (for example `ar.py`), change `NOM`, translate the values
without touching the keys or the `%s`. The language is discovered automatically
("auto" setting, or its code in Tools > Options > Classinus). The test
`python -m unittest discover tests` fails if a key is missing in a language, if a
text is empty, if the `%s` differ, or if the code calls a key that does not exist.

## Place in the Classinus ecosystem

State on 7 December 2026. All repositories listed here are under `github.com/granink`. Some code and workflows still use the former owner name `petitboura`; GitHub redirects those addresses to `granink` (checked on 7 December 2026). Only what is written in the repositories is stated here: where a role or a link is not documented, the table says so.

**This repository:** Historical fork of `thonny-classinus`. Its current use is not documented.

| Repository | Role | Links with the others |
|---|---|---|
| `classinus-frontend` | The Classinus interface (Next.js 14, React 18, TypeScript). The same code base is used for the website, the Android and iOS apps (Capacitor) and the Windows app (Electron). | Calls `classinus-backend` (variable `NEXT_PUBLIC_API_URL`) and Supabase. Its workflow `ota.yml` publishes the Android over-the-air updates in `classinus-updates` on each push to `main`. Its workflow `publier-pc.yml` publishes the Windows installers in `classinus-updates-pc` when a `pc-vX.Y.Z` tag is pushed, and fetches `class-tech` to embed the phone relay in the installer. |
| `classinus-backend` | The FastAPI API behind Classinus: AI engines, tools, document processing and MCP services. It also contains the sealed-box service (`boites_service`) used for code execution and the browser tool. | Used by `classinus-frontend`, by `maame-frontend` and by `thonny-classinus`. The Thonny-specific instructions given to the AI live here, in `core/consignes_thonny.txt`. |
| `classinus-mobile` | Historical reference: the original native Android (Kotlin) and iOS (Swift) projects. Most capabilities were migrated to Capacitor plugins in `classinus-frontend` (status recorded on 26 August 2026). The code does not prove that a feature is deployed today. | Its capabilities now live mostly in `classinus-frontend`. |
| `classinus-updates` | Serves the over-the-air updates of the Android app: a `latest.json` file and one `bundle.zip` release per version. It contains no source code. | Filled automatically by the workflow `ota.yml` of `classinus-frontend`. Independent from `classinus-updates-pc`. Nothing is edited by hand here. |
| `classinus-updates-pc` | Hosts the Windows installers of the Classinus PC app (`Classinus-Setup-X.Y.Z.exe`) and the description files read by electron-updater. It contains no source code. | Filled automatically by the workflow `publier-pc.yml` of `classinus-frontend`. Independent from `classinus-updates`. Nothing is edited by hand here. |
| `thonny-classinus` | A Thonny plugin that adds a Classinus panel to the right of the editor, so a student can ask Classinus about their code and errors. | Talks to the Classinus server (`CLASSINUS_BACKEND_URL`) and to the sign-in service (`CLASSINUS_SUPABASE_URL`). The server adds the Thonny instructions itself (`core/consignes_thonny.txt` in `classinus-backend`). |
| `class-tech` | Intelligent technical diagnostics, starting with phones and then PCs, powered by an AI model. Its README states that the repository is under construction. | The workflow `publier-pc.yml` of `classinus-frontend` fetches this repository and runs its `relais/construire_exe.py` script to embed the phone relay in the Windows installer. Its other links with Classinus are not documented yet. |
| `maame-frontend` | Maame, a voice assistant in Bambara (installable web app) served at maame.classinus.com. It was split from `classinus-frontend` on 6 December 2026. | Uses `classinus-backend` and the Supabase project of Classinus. Its chat components are copies of those of `classinus-frontend`, so a fix made there does not arrive here by itself. |
| classinus-docs (private) | Private repository for the internal documentation of Classinus: work registers, session notes, archived originals and the migration inventory. Not readable by the public. | Receives the internal documents moved out of the repositories above. |
| classinus-update (without the final s) | A fork of `classinus-updates`. Its role is not documented. | Unknown. |
| the four `-ancien-fork` repositories | Forks of `classinus-backend`, `classinus-frontend`, `classinus-updates` and `thonny-classinus`, described in the migration inventory as historical snapshots. Their current use is not documented. | Unknown. |

## Place dans l'écosystème Classinus

État au 7 décembre 2026. Tous les dépôts listés ici sont sous `github.com/granink`. Du code et des workflows utilisent encore l'ancien nom de propriétaire `petitboura` ; GitHub redirige ces adresses vers `granink` (vérifié le 7 décembre 2026). Seul ce qui est écrit dans les dépôts est affirmé ici : quand un rôle ou un lien n'est pas documenté, le tableau le dit.

**Ce dépôt :** Fork historique de `thonny-classinus`. Son usage actuel n'est pas documenté.

| Dépôt | Rôle | Liens avec les autres |
|---|---|---|
| `classinus-frontend` | Interface de Classinus (Next.js 14, React 18, TypeScript). La même base de code sert le site web, les applis Android et iOS (Capacitor) et l'appli Windows (Electron). | Appelle `classinus-backend` (variable `NEXT_PUBLIC_API_URL`) et Supabase. Son workflow `ota.yml` publie les mises à jour Android à distance dans `classinus-updates` à chaque push sur `main`. Son workflow `publier-pc.yml` publie les installeurs Windows dans `classinus-updates-pc` quand une étiquette `pc-vX.Y.Z` est poussée, et récupère `class-tech` pour embarquer le relais téléphone dans l'installeur. |
| `classinus-backend` | L'API FastAPI de Classinus : moteurs IA, outils, traitement de documents et services MCP. Elle contient aussi le service de boîtes isolées (`boites_service`) utilisé pour l'exécution de code et l'outil navigateur. | Utilisée par `classinus-frontend`, par `maame-frontend` et par `thonny-classinus`. Les instructions propres à Thonny données à l'IA sont ici, dans `core/consignes_thonny.txt`. |
| `classinus-mobile` | Référence historique : les projets natifs d'origine Android (Kotlin) et iOS (Swift). La plupart des capacités ont migré vers des plugins Capacitor dans `classinus-frontend` (état noté le 26 août 2026). Le code ne prouve pas qu'une fonctionnalité est déployée aujourd'hui. | Ses capacités vivent désormais surtout dans `classinus-frontend`. |
| `classinus-updates` | Sert les mises à jour à distance de l'appli Android : un fichier `latest.json` et un `bundle.zip` par version en release. Aucun code source. | Alimenté automatiquement par le workflow `ota.yml` de `classinus-frontend`. Indépendant de `classinus-updates-pc`. Rien ne s'y modifie à la main. |
| `classinus-updates-pc` | Héberge les installeurs Windows de l'appli PC de Classinus (`Classinus-Setup-X.Y.Z.exe`) et les fichiers de description lus par electron-updater. Aucun code source. | Alimenté automatiquement par le workflow `publier-pc.yml` de `classinus-frontend`. Indépendant de `classinus-updates`. Rien ne s'y modifie à la main. |
| `thonny-classinus` | Un plugin Thonny qui ajoute un panneau Classinus à droite de l'éditeur, pour qu'un élève questionne Classinus sur son code et ses erreurs. | Parle au serveur Classinus (`CLASSINUS_BACKEND_URL`) et au service de connexion (`CLASSINUS_SUPABASE_URL`). Le serveur ajoute lui-même les instructions Thonny (`core/consignes_thonny.txt` dans `classinus-backend`). |
| `class-tech` | Diagnostic technique intelligent, d'abord pour les téléphones puis pour les PC, par un modèle IA. Son README indique que le dépôt est en construction. | Le workflow `publier-pc.yml` de `classinus-frontend` récupère ce dépôt et lance son script `relais/construire_exe.py` pour embarquer le relais téléphone dans l'installeur Windows. Ses autres liens avec Classinus ne sont pas encore documentés. |
| `maame-frontend` | Maame, un assistant vocal en bambara (appli web installable) servi sur maame.classinus.com. Il a été séparé de `classinus-frontend` le 6 décembre 2026. | Utilise `classinus-backend` et le projet Supabase de Classinus. Ses composants de chat sont des copies de ceux de `classinus-frontend` : un correctif fait là-bas n'arrive pas ici tout seul. |
| classinus-docs (private) | Dépôt privé de la documentation interne de Classinus : registres de chantiers, notes de session, originaux archivés et inventaire de migration. Non lisible par le public. | Reçoit les documents internes sortis des dépôts ci-dessus. |
| classinus-update (without the final s) | Un fork de `classinus-updates`. Son rôle n'est pas documenté. | Inconnu. |
| the four `-ancien-fork` repositories | Forks de `classinus-backend`, `classinus-frontend`, `classinus-updates` et `thonny-classinus`, décrits dans l'inventaire de migration comme des instantanés historiques. Leur usage actuel n'est pas documenté. | Inconnu. |
