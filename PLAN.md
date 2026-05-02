# Paperboy — Bimanual Paper Digitization Robot

## Overview
Two SO-101 robotic arms working together to pick, photograph, flip, and stack sheets of paper for digitization. The core principle: learn only the pick, script everything else. With symmetric grippers the role asymmetry moves into software (which arm plays which role per cycle) rather than hardware.

---

## Gripper Choice (do this once, up front)
Both arms get identical fingertips: silicone-pad fronts with a slight chiseled leading edge. The silicone gives you the friction needed to peel a sheet; the chisel lets either arm wedge under an edge. This is a single 3D print + a strip of self-adhesive silicone per finger, ~$5 in materials. Get this right before anything else—every later step depends on the gripper actually being able to grab paper.

---

## Phase 1: Workspace and Scripted Skeleton (1–2 days)
Build the physical layout and the entire pipeline without any learning. Three zones left-to-right: source, imaging, output. Mount a top-down overview camera covering source + output, and a dedicated archival camera (USB webcam or phone) over the imaging zone with diffuse 45° lighting. Dark matte mat under everything.

Write the orchestration code as a state machine that calls a stub `pick()` function. Hardcode the imaging-pose move, wrist-flip rotation, archival camera trigger, and place-pose move. Test with you manually placing a sheet into the right gripper—this proves the photograph-flip-stack loop end to end before you spend any time on demos.

---

## Phase 2: Top-Down Perception (1 day)
Add a small CV module on the top-down camera that returns: bounding box of the topmost sheet in the source zone, centroid of the output stack, and an "empty source" boolean. Classical CV is fine—threshold against the dark mat, find the largest contour in the source ROI. This is the conditioning signal your pick policy will receive and the spatial input your scripted place uses to track stack drift.

---

## Phase 3: Pick-Skill Data Collection (1–2 weeks of part-time work)
Bimanual teleop, both arms collaborating on the pick. The natural choreography: arm A presses down on the stack near one edge, arm B wedges in at the opposite corner, peels up, arm A releases as B lifts clear. Either physical arm can play either role per episode—vary which is A and which is B so the policy doesn't overfit.

Target ~300 episodes, distributed roughly:
- **40%** across paper sizes (index card to letter)
- **40%** across thicknesses (tissue, printer, cardstock)
- **20%** recovery scenarios: failed grasps, double-sheet pickups, sheets at awkward angles

Vary stack position within the source zone every 5–10 episodes. Always record the grasp target from the top-down CV as a conditioning input alongside the wrist cam images.

---

## Phase 4: Train and Evaluate (2–3 days)
ACT first, with the grasp-target 2D coordinate as an extra observation input alongside both wrist cams and the top-down view. Train for 80k–100k steps. Evaluate on 30 sheets you didn't demo—measure pick success rate and "exactly one sheet" rate separately. If you're below 80% on either, collect another 100 episodes targeting your failure modes.

---

## Phase 5: Integration and Reliability (3–5 days)
Wire the trained pick into the state machine. Add the verification logic:

- **Pick verify:** gripper closure angle should land in a "holding paper" range, not "fully closed" (empty grab) or "blocked" (stack jam). Retry up to 2x on failure.
- **Single-sheet verify:** archival camera takes the front photo, simple CV checks for a single contour. If two sheets, return them and retry.
- **Output drift:** re-read output centroid from top-down before each place; abort if stack tilts past a threshold.

Add logging of every sheet's photos, grasp-target coordinate, attempt count, and outcome. This gives you a dataset for the next round of demo collection where the policy struggles.

---

## Phase 6: Hardening (ongoing)
Static cling, lighting changes across sessions, and edge cases (curled sheets, stapled corners) will surface here. Address them by adding targeted demos—50 episodes of "curled sheet" recovery is more effective than another 200 generic episodes.

---

## Timeline
Realistic: **4–6 weeks part-time** to a working v1, assuming the gripper design works on first or second iteration. The data collection is the bottleneck, not the training.
