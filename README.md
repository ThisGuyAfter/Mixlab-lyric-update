# MixLab V4.7 — Producer Workshop UI

Mobile-first Progressive Web App for audio engineering, music production, mixing and mastering reference.

## V4.0 foundation
- Preserves the V3.2 instrument-chain library, 41 sound-target recipes, genre profiles, plugin arsenal and third-party stage recommendations, chain builder, routing studio, troubleshooting, favorites and local notes.
- Adds a searchable encyclopedia with 28 initial articles across fundamentals and processing, including plain-language and advanced technical explanations, practical use, limitations and related topics.
- Adds three structured learning paths: Mixing Foundations, Dynamics & Tonal Control, and Advanced Audio Engineering.
- Adds interactive educational models for static compression ratio/threshold behavior and frequency-band exploration. These are teaching simulations, not real-time audio processors.
- Adds article favorites, copyable study notes, cross-links and local learning-path navigation.
- Keeps the existing PWA/offline architecture and increments the service-worker cache to `mixlab-v4-0-studio`.

## Content roadmap
V4.0 establishes the architecture and first content set. Planned expansion includes deeper instrument pages, a larger source-verified plugin directory, genre-specific engineering articles, mastering and delivery standards, troubleshooting, and additional interactive labs. The initial plugin list is inherited from V3 and is not an exhaustive catalogue. Pricing, availability, compatibility and product specifications should be checked against developers.

## Editorial policy
- Settings are starting points, never universal presets.
- Technical principles are separated from subjective taste.
- Plugin claims and current pricing/compatibility require source verification.
- The project does not mirror unauthorized installers or provide license bypasses.
- Learning simulations are explicitly labeled as simplified models.

## Deploy
Upload the contents of this folder to a GitHub repository, enable GitHub Pages from `main` / root, then open the HTTPS URL in Safari and choose Share → Add to Home Screen. HTTPS is required for service-worker caching.

## Local data and compatibility
Favorites, notes and custom chains remain stored in browser local storage on the current device. The V4 additions use namespaced `mixlab-v4-*` keys and do not overwrite V3 saved data. Clearing browser website data can remove locally stored preferences.

## Validation
The JavaScript syntax is checked with Node.js. A full cross-browser visual and interaction test is still required before treating this build as production-certified.


## V4.1 workspace redesign
- Reworked the visual system into a calmer blue-violet neon interface with more readable typography and spacing.
- Replaced the crowded ten-item navigation with six primary destinations and a compact More tools drawer.
- Added a dedicated vocal-chain library: lead, doubles, harmonies, backing vocals, ad-libs, whisper/texture, rap lead and vocal bus.
- Expanded genre playbooks with common tempo tendencies, instruments/sounds, rhythmic character, vocal approach and mix priorities. Tempo ranges are guidance, not hard boundaries.
- Preserved the existing chains, sound recipes, builder, plugin catalogue, routing, troubleshooting, encyclopedia and learning paths.
- Vocal chain stages can be loaded into the existing chain builder.

This remains a static PWA. Existing locally saved notes, favorites and custom chains are retained where their original storage keys are unchanged.


## V4.2 DAW-aware chain guidance
- Restored and made explicit the expandable processing-stage interaction. Each stage header opens its starting settings, rationale, plugin alternatives, engineer's note and DAW-specific application guidance.
- Added a persistent DAW selector for FL Studio, Ableton Live, Logic Pro, REAPER, Pro Tools, Studio One and Generic / Other. The choice is saved locally on the device.
- Added step-by-step vocal reverb/delay send workflows for each supported DAW, including return/aux creation, 100% wet setup, source send controls and automation of effect throws.
- Added a routing quick guide explaining inserts versus sends/returns and common checks to avoid doubled dry signals.
- Updated the service-worker cache version so deployed devices can fetch the new release.

DAW menu names can vary slightly between versions and custom layouts. The routing concepts remain consistent; consult the DAW's current manual if a control has moved.


## V4.3 update
- Vocal roles are integrated into the main Chains family selector. Every vocal stage uses the same expandable stage cards as instrument chains, including settings, rationale, plugin suggestions and DAW-aware steps.
- Genre playbook now includes a subgenre selector with a more specific BPM tendency, instrument palette, rhythmic feel, vocal approach and mixing priorities. Tempo values are tendencies, not hard rules.
- Unified blue-violet neon identity and refreshed vector MixLab mark; PWA manifest and service-worker cache updated.


## V4.3 / Unified Chains + Genre Substyles

### Chains
- Vocal roles are now part of the main Chains family selector under **Vocals**. The separate Vocal Library destination has been removed.
- Lead, doubles, harmony, backing, ad-lib, whisper/texture, rap lead and vocal bus chains all use the same expandable processing-stage cards as instrument chains.
- Each stage includes a purpose, starting approach, why it belongs there, plugin/tool options, DAW-aware setup guidance and an engineer's note.

### Genre playbook
- Added a second selector for subgenre/style.
- Specific profiles include common tempo tendencies, instrumentation, rhythmic feel, vocal approach and mixing priorities.
- Tempo ranges are presented as tendencies; free-time styles explicitly say when there is no fixed BPM.

### Visual system
- Unified the interface around a deep navy background with restrained electric-blue and violet accents.
- Replaced the text-only wordmark with a custom neon MixLab monogram and refreshed app icons.
- Updated PWA metadata and service-worker cache to ensure the new release is picked up.

### Validation
- Inline JavaScript syntax check passed.
- Genre-profile coverage checked against all genre keys in the database.
- Vocal integration test passed: 8 vocal roles and 43 expandable processing stages, each using the six-field stage structure.
- ZIP integrity check passed. Full interactive browser testing could not be completed in the build environment.


## V4.5 update
- Removed the redundant version/status chip strip beneath the DAW selector.
- Made chain detail routing contextual: drum chains now show a drum-bus and parallel drum-return guide; vocal chains retain vocal reverb/delay routing; other sources receive generic FX-send guidance.
- Clarified the difference between a group bus, an FX send/return and a sidechain input.
- Plugin alternatives are now ranked using both processing-stage purpose and source family, so drum, vocal, bass, guitar and keys recommendations are better contextualized.
- Added restrained ambient background motion and short view/category transitions, with reduced-motion accessibility support.
- Updated the PWA cache key to prevent stale V4.3 assets from persisting.


## V4.5 / Producer Workshop
- Moved the DAW picker into a compact top-bar dropdown.
- Added rotating-by-section micro-taglines so each workspace has its own voice.
- Expanded the knowledge library with music theory, synthesis, sampling, phase, arrangement and deeper compressor behavior articles.
- Added more plugin choices across dynamic EQ, compressors, synths, tape, clipping, reverb and utility collections.
- Added a named-chain review tool. It checks the chain name, source role and listed stages, then offers constructive structural suggestions. It cannot listen to audio and does not claim to judge sound quality.

## V4.7 / Workspace UI overhaul
- Removed the oversized global “Mix with intention” hero entirely. Each destination now has its own title hierarchy and a single section-specific tagline; the main identity no longer repeats on every screen.
- Rebuilt the top bar around the MixLab mark and compact DAW dropdown, with a cleaner horizontal primary navigation.
- Replaced the cramped nine-destination bottom bar with five focused shortcuts and a More drawer for secondary workspaces.
- Reworked responsive spacing, typography, search/filter rows, category cards, stage cards, article grids, plugin cards, routing cards and builder controls.
- Grouped chain name and source/role into a dedicated builder setup panel so the chain's identity is clear before adding processors.
- Preserved the existing content, local storage keys, chain grader, DAW routing logic, learning library and PWA behavior. Updated the service-worker cache key to force the new layout to refresh.

### V4.7 validation
- Inline JavaScript and service-worker syntax checks passed with Node.js.
- HTML structure checks confirmed the global hero is removed, all ten workspace sections remain, the builder setup panel is present and the bottom navigation has five primary shortcuts plus More.
- Full visual/browser interaction testing was not completed in this environment.


## V4.7 / Recommendation and stability audit
- Fixed workspace header injection: all previously injected headings/taglines are removed before rendering a single fresh one. Repeated navigation can no longer stack duplicate taglines.
- Replaced the Chains tagline with “Shape the signal. Serve the song.”
- Rebuilt plugin-alternative classification to prioritize the named processing stage and avoid broad keyword collisions (for example, “level” in a gain-cleanup explanation no longer triggers compressor recommendations).
- Cleanup/input trim stages no longer receive compressor alternatives. Their matching tool roles are gain, corrective EQ, filtering, gating or repair as appropriate.
- Removed generic fallback recommendations that could populate unrelated plugin categories. Unknown stages now show no alternatives rather than confidently recommending the wrong processor.
- Plugin alternatives are now restricted to compatible processing categories before source-aware ranking is applied.
- Updated the service-worker cache key so existing installs fetch the corrected interface and recommendation logic.

### V4.7 validation
JavaScript syntax, recommendation-role assertions and ZIP integrity were checked. A full interactive browser test was not completed.
