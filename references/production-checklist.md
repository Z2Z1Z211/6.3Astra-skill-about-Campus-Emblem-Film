# Production Checklist

## Before the Render

- Confirm the target school's exact name, emblem file, aspect ratio, duration, frame rate, delivery format, music plan, and selected visual mode.
- Check source dimensions and inspect high-resolution crops at intended framing. A large file is not a useful shot if its subject is small, soft, unidentified, or geometrically mismatched.
- Keep a shot map with source provenance, school-specific meaning, measured image feature, corresponding emblem feature, and the next handoff.
- Use the exact official emblem supplied for the current school. Record its aspect ratio, orientation, and a stable coordinate system. Animate the camera or source imagery around it.
- Keep a known-good version; render to new, versioned filenames.

## Geometry and Motion

- Derive emblem paths from the exact target artwork, not from memory or a logo found for another school.
- Measure source edges and emblem landmarks; align to measured points, not visual guesses. Test the full frame, not just the center.
- Check source bounds and visible-feature coverage at the start, middle, and end of each camera move.
- Confirm screen-space continuity at every handoff. Scale, translation, and crop must not jump unexpectedly.
- In tracing mode, confirm each stroke follows its measured photo feature, progresses monotonically, and lands exactly at the intended emblem contour. Keep the final emblem hidden until the drawing reaches it.
- Keep the official emblem upright and undistorted in every frame, including intermediate transformations and the final lockup.

## Image and Finish

- Inspect sharpness at native output size. Avoid upscaling a low-resolution photo into an extended close-up; replace it if needed.
- Grade for a coherent film while retaining recognizable, natural campus details. Avoid hiding source features under darkness, glow, blur, or effects.
- Use restrained highlights to support linework without obscuring the photographed feature or emblem geometry.
- Check transition frames for doubled structures, cut-off landmarks, empty borders, mapping seams, and mismatched line endpoints.
- Keep the final emblem and exact school name readable against a stable background.

## Audio and Delivery

- Use user-supplied, legally usable, or newly generated original music. Preserve the user's existing audio workflow when one exists.
- Check that the soundtrack spans the intended duration, has clean starts and ends, and synchronizes with major visual beats.
- Decode the render and verify codec, dimensions, frame rate, duration, audio stream/sync, and representative frames.
- Provide a concise preview/contact sheet and clearly label alternate cuts. Do not call a render final until inspected.
