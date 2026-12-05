# WEVE v1.0 (Dec 4, 2026)

Western Engineering Virtual Explorer (WEVE) is a block-based virtual tour of three Western Engineering buildings (TEB, SEB and ACEB) in Luanti, at 1 block = 1 m. It was built by SE 3351 Team 50.

To join or run it, see the [README](README.md).

## What's in it

- Three buildings with walkable tour areas, 10 info points with text, photos and program links, and a hub with a pad for each building.
- Quick travel and a guided tour (`/go`, `/tour`), a location label at the bottom of the screen, and wayfinding signs inside each building.
- A text companion page for accessibility, a staff guide for editing content without code, and anonymous usage analytics (no names or IP addresses).

## Changes in Sprint 3 (this release)

- **TEB uses the on-site measurements.** It is now 97 x 23 m (it was 100 x 23 m), and its main entrance is on the east side, 43.7 m from the north end. The walking path now leads to the new entrance (WEVE-68).
- **Controls card.** First-time visitors see a card listing the controls. Type `/weve_help` to see it again (WEVE-60).
- **Easier-to-spot info points.** A glowing purple "i" now sits above every info point (WEVE-60).
- **Privacy fix.** The noticeboard in the Dean's office photo, which showed small headshots, is now blurred in the game and on the companion page (WEVE-78).

## Earlier sprints

- **Sprint 2:**
  - Wayfinding signs in all three buildings (WEVE-41).
  - SEB stop 5 arrival point fixed (WEVE-40).
- **Sprint 1:**
  - Real ECE teaching-lab photo (WEVE-36).
  - Text fixes (WEVE-32).
  - Tour stops moved inside their rooms (WEVE-37, WEVE-38).
  - Team server and README join steps (WEVE-25, WEVE-26).

## Verification

- **Peer review:** all three buildings are within tolerance (2 m outside, 1 m inside). Each was reviewed by a member who did not manage it, and all three were signed off on Dec 3 (WEVE-18).
- **User tests:** 5 of 5 people from outside the team finished all three tasks. Their mean rating was 4.7 out of 5 (TC-17, WEVE-43).
- **Regression:** TC-01 to TC-18 all pass on the release commit (Dec 4). TC-14 (privacy) first failed on the Dean's office photo and passed after the privacy fix above. Results are on the Sprint 3 Release Test page (WEVE-22).

## Known issues

- On some Mac screens, the controls card's text is cut off at the edge (WEVE-77).
- Some wayfinding signs take a moment to spot (WEVE-57, open).
- Upper floors and rooms behind grey doors are not part of the tour. This is by design.
