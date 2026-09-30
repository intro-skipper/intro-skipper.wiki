# Black Frame Settings

Black-frame analysis finds sequences of very dark frames to identify credits and recap boundaries. The current credits analyzer can combine black-frame evidence with keyframe visuals and audio candidates. It is CPU work and is separate from hardware video decoding.

## Recap Detection

- **Detect Recap Using Black Frames** (Default: Disabled)
  - When chapter-based recap detection finds nothing, attempts to mark a recap from 0:00 to the latest black frame within the configured recap duration limits and before the detected intro.

## Credits Detection

- **Refine credits boundary** (Default: Enabled)
  - Probes between keyframes to move the credits start to the first matching frame. Disable for faster, keyframe-only boundaries.

- **Detect non-black credits** (Default: Enabled)
  - Adds credits shown on a near-uniform, low-saturation black, white, grey, or muted-colour card to the credits candidates. Vivid, highly saturated backgrounds are not covered.

- **Use chapter markers for credits detection** (Default: Enabled)
  - Uses chapter markers as evidence when locating credits with black-frame analysis. A recognized credits chapter is authoritative by default; enable **Enhance chapter credits** to combine it with the other credits candidates.

## Black Frame Thresholds

- **Minimum Percentage of Black Pixels** (Default: 85%)
  - Minimum percentage of a frame's pixels that must be below the threshold before the frame is counted as a black frame.

- **Black Frame Threshold** (Default: 28)
  - Pixel brightness value below which a pixel is classified as black.
  - Range: 16–255. Lower values require frames to be darker to qualify.
