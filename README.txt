MICKLEOVER FC RIVER — MATCHDAY MANAGER

Standalone iPhone Progressive Web App for Mickleover FC Juniors River.

DEFAULT SQUAD
Theo (suggested goalkeeper), Jacko, Austin, Teddy, Laith, Chaz and Jacob.
Any squad member can be selected as the starting goalkeeper. If the goalkeeper is
substituted off, the paired incoming player automatically takes over in goal.

MATCH FORMATS: 2 x 20 minutes or 4 x 10 minutes. Coach ends every period manually.
SUBSTITUTIONS: double is the default, single is available.

PUBLISH
1. In the Mickleover FC Juniors GitHub organisation, create a NEW PUBLIC repository
   named River-Matchday-App (Add a README: off).
2. Upload ALL files in this folder to the repository root (including anton.ttf).
3. Settings -> Pages -> Build and deployment -> Source: Deploy from a branch ->
   Branch: main, folder /(root) -> Save.
4. Wait for the Pages deployment to succeed (Actions tab shows a green tick).
5. Open https://ORG-NAME.github.io/REPO-NAME/ in Safari on iPhone (repo name exactly as
   created): Share -> Add to Home Screen.

DATA
Separate local-storage namespace (river-matchday-v1). Export history to CSV periodically.
Do not clear Safari website data if you want to keep records.

FEATURES
- EA FC style full-time graphic with club badge, gold Player of the Match card and
  contribution rows for up to 11+ players. Own goals count in the score but are not listed.
- Live match autosave: restored after a crash or restart. DISCARD MATCH button.
- History with saved graphic previews, REBUILD GRAPHIC, delete match and CSV export.
- Headline font Anton (anton.ttf, SIL Open Font Licence, see anton-licence.txt).
- Tip: turn off iPhone Settings -> Accessibility -> Touch -> Shake to Undo.


VERSION 2 – GOAL EDITING AND NO PLAYER OF THE MATCH
- Goal scorer stays highlighted on the assist step and can be changed before the assist is chosen.
- Player of the Match list now has a 'No Player of the Match' option. The graphic then leaves out the gold card and moves the contributions up; History and CSV show 'None awarded'.
- Cache bumped to river-matchday-v2.
