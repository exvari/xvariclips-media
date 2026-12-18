# Taste reference: @xvariclips (reread before every batch)

Status: PROVISIONAL. Built from feedback so far. Update after every round of feedback; never delete reasons, add to them.

## REFERENCE FORMAT (from Ivan's examples, 2026-11-22). This is the main format.
Examples: "Lacy meets a Cat in GTA VI 😹" (kicks the cat, cut to his face, B&W shocked meme faces, "What?") and "sweeet 😭" ("Random act of violence! Sweet! Sweet!" while ramming traffic).
- LENGTH: 6–10s of footage. The action lands within 1–2s. No spoken setup.
- ONE BEAT: the streamer does something messed up, dark or absurd (animal, random violence, NPC mishap), and HIS REACTION/LINE is the joke.
- FACE: facecam big and visible; the reaction is half the clip.
- TEXT: one tiny caption = his quote or a 3–6 word description + emoji (emoji goes in the post caption: the burned-in font can't draw emoji). No header band, no word-by-word captions.
- ENDING: cut right after the reaction so it loops.
- Longer story clips (like the alien, 44s) can still work when the line is great, but default to the short format.

## What a keeper needs (gate: fill all 4 or reject)
1. SETUP, in one sentence: what is happening and why it matters.
2. PAYOFF, in one sentence: the exact thing that is funny (a line, an action, a consequence).
3. A new viewer understands it with zero stream knowledge.
4. The payoff is SEEN or HEARD in the clip, not implied by the title.

## Proven to work (approved / posted)
- CaseOh "keep it pristine" (car immediately wrecked): stated intention, then instant contradiction.
- Lacy pets a dog, then gets tackled by cops: wholesome setup into an absurd consequence. Context was extended from the VOD and that made it work.
- Kai girlfriend argument / "I can explain": interpersonal conflict with clear stakes.
- Speed stick-up / scooter getaway: committed chaos with a visible ridiculous visual.
- StacksWopo is the best seller (his voice and trolling). GTA 6 only.

## Rejected, and why (specific)
- No payoff / boring: generic driving, menus, cutscene-only, "funny NPC line" with no streamer reaction (xQc time zones, YourRAGE first mission, Tim timer, Ludwig rant).
- Not GTA 6: GTA V RP / FiveM, IRL clips from gaming streamers (Ron road rage).
- Starts too late: Stacks "I'm not fighting nobody" had no lead-up; "not ready for the cutscene" cut out the cutscene itself.
- Ends early / jumps: "it's a prank" ran into an unrelated scene, then ended. xQc NPC and Lacy 7s clips ended at the good part.
- Bad source: bleeped audio or pixelation baked into YouTube edits. Use raw VODs.
- Captions not word-for-word ("gang" became "bro"). Censored caption text is fine; censored audio is not.
- Layout: no blur boxes over chat/cam; no top-cam duplication; full game frame.
- Edits (Nick Eh 30): v1 hid the action (too dark, facecam-only); v2 cropped gameplay; v3 "alright" — whole moments, full frame, game audio audible.
- Last batch (Speed NPC, Lacy driver, Nick x2, Speed Hamilton, Kai NPC, xQc heli): "unfunny / boring". Likely causes: picked by view count, payoff is an NPC line or a vague claim, no real escalation.

## Latest verdicts (2026-11-22)
- APPROVED: Speed finds alien, "KSI! It was you the whole time, you fat forehead m***!". Why it works: an absurd thing visible on screen, plus the streamer's own specific, quotable line (a roast aimed at a known person), plus loud, genuine energy. No game knowledge needed.
- REJECTED (boring): Lacy "good clip" plane crash. A plain fail with a FAILED screen; the setup was long and quiet; no funny line after.
- REJECTED (boring): CaseOh "look at that drift… never mind". Mostly driving; the payoff is a mild throwaway line.
- Lesson: "stated intention then fail" is NOT enough by itself. The payoff needs a memorable LINE or REACTION from the streamer, not just a game failure.

## Selection heuristics (current)
- Strongest pattern so far: [absurd or surprising visual] + [streamer's specific quotable line or roast] + [high energy]. Score candidates on all three; need at least 2 strong.
- Prefer: streamer causes the chaos and reacts; failed plan; sharp comeback; escalation within 30s; consequence lands on screen.
- Distrust: clip titles; view counts from tiny channels; NPC monologues; "wtf/omg/??" titled clips with no transcript payoff.
- Twitch/Kick viewer clips are often cut wrong: always pull plus or minus 30s from the VOD before deciding start/end.

## Duplicates
- The same moment gets clipped by many viewers under different URLs. Before screening, run `python dupcheck.py <clip>`: it compares the speech against every clip already made. A score of 0.25 or more = probably the same moment, so reject it.

## Honest limits of this workflow
Claude reads word-timed transcripts, audio energy and frames. It cannot hear tone or comedic delivery, so "is it funny" stays UNVERIFIED until Ivan approves. Boundaries and captions can be verified.

## TikTok-safe rule (2026-11-22, user: "how many of these would get flagged and restricted")
- HARD REJECT at screening, before sending anything: nudity or sex scenes of any kind (Lucia shower, brothel/"check every room" mission, strip club, lap dance, bed scenes, characters in underwear), sexual dialogue as the main joke, "gyatt"/thirst clips.
- Blurring does not make these OK: the scene itself gets the post restricted.
- High view counts on Twitch are often BECAUSE of this content; don't trust views as a funny signal for these.

## Sourcing lessons (2026-11-23)
- Twitch top-viewed GTA 6 clips are mostly sex/nudity scenes -> poor source for TikTok-safe content.
- Loudness-spike VOD mining picks up music/game audio; not productive without laughter/speech detection.
- Best remaining sources: Stacks raw via user's PC (YouTube blocked in cloud); TikTok clipper accounts that already post clean GTA 6 clips (need account list).

## Sourcing lessons (2026-11-23 daily run, auto)
- 24h Twitch clips from the 15 channels: 504 listed, 34 screened, 0 kept. About 1 in 4 screened were TikTok-unsafe (brothel/bed, shower, nude Mandy, sex toys, club dancers) and about 1 in 5 were not GTA (chess, IRL, Marvel trailer, music).
- New rejection pattern: a payoff that happens far away (a tiny explosion in the background) doesn't count as SEEN on a phone screen, even when the streamer's line is good (ludwig_non_lethal).
- dupcheck.py has no history in a fresh cloud clone (work/*/words.json isn't in the repo), so the moment duplicate check falls back to ledger.csv moment_keys only.
- 2026-11-23 owner verdict on ludwig_non_lethal: "lame". A near-miss is still a miss, even when the owner asks for a post: if nothing clears the bar, say so instead of posting the closest one.
- Top 7-day GTA 6 Twitch clips rechecked: 17 of 20 were sex/nudity scenes. The Twitch top-clips feed is basically used up as a TikTok-safe source.
- 2026-11-23 owner on moist_posthumous: "not bad", "double face cam is a no no". Rule: show the facecam once. Use stack with facecam:null (full frame, cam stays where the stream has it). Never add a second, enlarged cam band.
- 2026-11-23 owner follow-up: "we can use top face cam, I like that, we just have to know when to use it". Rule: top cam is fine as long as the in-stream cam is cropped out of the game band (one cam only). Use top cam when the reaction is the joke and the cam sits on an edge or in a corner. Use full frame with no top cam when the cam is already big, overlaps the action, or the joke is visual. See RUN_DAILY Layout.
- 2026-11-24 owner: tag the creator's TikTok in every caption so we're not "stealing content". See RUN_DAILY step 6 and tools/creators.csv (verified handles only; fall back to twitch.tv/<channel>).

## Sourcing lessons (2026-11-24 daily run, auto)
- Twitch GQL (`clip(slug){game{name} video{id} videoOffsetSeconds}`) gives each clip's game and VOD offset: filter to "Grand Theft Auto VI" before downloading. 24h pass: 1,038 clips listed, 651 GTA VI, 72 screened, 1 kept.
- The VOD can be pulled by fetching the 10s HLS segments directly (yt-dlp --download-sections and context.py timed out / failed to align). Segment N covers VOD seconds N*10..N*10+10.
- Nick Eh 30's "family-friendly streamer turns evil" angle produced most of today's usable material; the rest was mission dialogue, driving, or flagged content.

# ============================================================
# 2026-11-24 RECALIBRATION (owner brief). This section overrides
# the narrower gate above where they disagree.
# ============================================================

## What the page is for
Clips people follow us for: funny streamer moments, interesting GTA 6 discoveries, unexpected chaos, moments worth sending to a friend. Judge entertainment value and say why; nobody can promise views.

## The widened gate (replaces "quotable line + loud reaction")
A clip qualifies if it is one or more of these AND a stranger gets it with no stream knowledge:
- funny failure, terrible timing, accidental comedy, misunderstanding, unexpectedly good dialogue
- bugs, physics, NPC behaviour, unpredictable interactions that read on screen
- a surprising detail, mechanic, discovery or experiment -> "wait, you can do that?"
- wild escape, close call, escalating disaster, impressive play with understandable stakes
- streamer interaction, argument, trolling, reaction with clear setup and payoff
- relatable enough to pull a "this happened to me" comment
Explicitly NOT required: a loud reaction, a famous streamer, or a quotable line. A quiet moment with a great payoff beats a loud reaction. A streamer yelling is not automatically funny.
Still ask of every candidate: what happens / what's funny or surprising / what stops a stranger scrolling / is the payoff worth staying for / does it work without knowing the streamer / would someone share, replay or leave a specific comment.

## Evidence levels (use these words in every report; never claim a level you didn't reach)
listed -> screened (downloaded + word-timed transcript + 10-frame strip) -> watched (2 fps sheet of the whole clip) -> verified in context (VOD window pulled, clip audio-aligned inside it, context transcript + frame sheet read).
Report access failures separately from quality rejections.

## Editing rules (owner: clips have been starting late and ending abruptly)
- Find the start of the real setup, not the loudest moment.
- Keep the dialogue/visual info needed to understand the payoff; include enough reaction after it.
- Never cut mid-sentence, before the reveal, or during the best reaction.
- Inspect surrounding footage before locking timestamps. Viewer clips routinely cut the payoff off: 2026-11-24 the best line of the ohnePixel scooter moment was 50s AFTER the viewer clip ended.
- Keep a source cut with handles, then a tighter posting cut. Length follows the moment; don't stretch a short joke or wreck a good sequence to hit a number.
- Hooks must be true to the footage. Never invent stakes or fake a discovery.

## Sourcing lessons (2026-11-24, the big one)
- THE CHANNEL LIST WAS THE PROBLEM. Searching a fixed list of 34 big entertainer channels returns top clips that are overwhelmingly sex/nudity scenes, because that is what their viewers clip. Two full passes that way (180 clips screened) produced 1 keeper.
- Searching the GTA VI CATEGORY itself (all channels, Twitch GQL `game(name:"Grand Theft Auto VI"){clips}`) plus mid-size streamers produced 10 real candidates in one pass.
- Channels that produced candidates on 2026-11-24: ohnepixel, lirik, missmikkaa, joe_bartolozzi, distortion2, avoidingthepuddle, theburntpeanut, 2xrakai, ramez05, symfuhny, vinesauce, pokelawls, dansgaming, clix. Add good ones to channels.json.
- Kick: the API works (`kick_clips.py`), GTA VI clips exist on iceposeidon, adinross, n3on, kaysan, konvy, xqc, cuffem. Nothing cleared the bar on 11-24 (UFO/bigfoot clips are long and meandering, most others are IRL-adjacent or slur-heavy), but it is a live source worth re-checking.
- YouTube is still blocked from the cloud (bot check), so compilation channels can only be used as a signal of which moments are circulating, not as a source.
- Week one of a new game: "wait, you can do that?" is currently a stronger lane for us than "streamer yells".

## Verdict log (fill in from owner feedback)
- 2026-11-24 batch of 10 sent for KEEP/MAYBE/BORING marking: see `candidates_2026-11-24.md`. No verdicts yet.

## Sourcing lessons (2026-11-25 daily run, auto)
- Twitch GQL `game{clips}` now fails with IntegrityCheckFailed after the first page, so each period gives ~100 clips (98 for 24h, 96 for 7d). 7d first page was 36 new, nearly all sex/nudity titles; only one usable (tminnzy 'one wrong button', 248k views, not sexual).
- 62 downloaded, all strip-screened, 14 watched at 2 fps, 3 verified in context. About 1 in 5 were unsafe on frames (nude beach, showers, strip clubs, bed scenes, 'sex dolls' container); most others were plain fails + WASTED with no line.
- Used one of the unreviewed 11-24 ranked candidates (MissMikkaa Attenborough gator, #2). LIRIK dog-on-jet-ski (#3) kept as a backup: no facecam in the clip, dog tiny until ~30s.
- VOD windows for tminnzy and LIRIK contain DMCA-muted segments; the viewer clip audio was used.

## 2026-11-25 owner verdict: auto-run picks "very boring and bad"
- tminnzy_triangle (plane jump fail + 'did I really press triangle?'), mikkaa_gator_narration (doc-voice bit), hasan_pet_big_cat (pet cat -> mauled -> 'okay I'm sorry'): all rejected.
- Lessons: small streamers don't carry it; a plain fail + mild line is boring; a voice bit isn't a reaction; 19-23s is too long. Need all 3: visible absurd thing + quotable line/roast + big reaction, from a big streamer, 6-12s.

## Sourcing lessons (2026-11-26 daily run, auto)
- Applied the 11-25 verdict: only the allowed big-streamer list (plus 50k+ view clips). Category GQL still caps at ~100 clips per period; the 7d channel pass for 15 big channels gave 777 GTA VI clips, 106 downloaded and strip-screened, 10 watched at 2 fps, 3 verified in context, 1 kept.
- About 1 in 5 screened were unsafe on frames again (Kai's top clips are nearly all bed/strip-club scenes; Jynxzi 'ftw' 8.6k = shower).
- Near misses show the 3-leg test works as a filter: Nick ATV cackle (visible + huge reaction, no line), CaseOh 'Nice scooter, idiot' (visible + roast, no reaction). Kept Lacy bulls because it has all three.

## Sourcing lessons (2026-11-27 daily run, auto)
- 148 clips strip-screened (130 Twitch from the allowed big-streamer list + category, 18 Kick), 12 watched at 2 fps, 1 verified in context, 1 kept. About 1 in 5 unsafe on frames again.
- Nick Eh 30's 'evil Nick' clips are now mostly gore (propeller deaths, headless bodies, bloody mermaid) or restaurant shootings: reject those; his clean ones lack a loud reaction.
- The keeper came from VOD context again: the viewer clip (Speed steals and returns a mobility scooter, ~30s) ended 40s before the real beat (fleeing cops on it, tased, 'this slow ass car, bro'). Always read +60s after a viewer clip.
- Kick clips from n3on/adinross have no facecam in the clip, which kills the reaction leg.
- Slot tracking: nick_bodies_truck (Tue 15:30) 428 views at ~48h; tminnzy (Wed 15:30) 92 at ~23h.

## 2026-11-28 owner reference ("make sum like this"): 411K-like TikTok
- Format: landscape 16:9 full game frame posted as-is (streamer's own small cam overlay in the corner), NO burned captions, NO header text. Only in-game subtitles.
- Structure (12s): cold open on the streamer's shocked frozen reaction (game paused, hand over mouth) -> setup (NPC walks up mid-conversation) -> sudden absurd violence -> back to the frozen reaction. Ends where it starts, so it loops.
- The reaction can be QUIET: a shocked face sells it. Don't reject only because the reaction is low in dB.
- First attempt in this format: nick_train_doors (Nick throws a man off the metro -> another train hits him -> "I didn't know there was another train"), 17.7s, sent for owner verdict.

## Sourcing lessons (2026-11-28 daily run, auto)
- 0 kept from 186 strip-screened (140 + a second 46-clip pass), 44 transcribed, 12 watched at 2 fps, 6 verified in context. Nothing scheduled. About 1 in 5 unsafe on frames again.
- The 7-day pool is mostly mined: 615 new GTA VI slugs, but the top titles from 11-21..11-24 were already screened under other slugs, and the newest clips (11-25..11-28) are thin because most big streamers have finished the game (lots of 'ending' clips, xQc talk, Fanum stream-title auto clips).
- Watch for reaction-to-submitted-clips segments: Jynxzi's best-looking clip (bucket truck flung into the sky) was him reacting to a viewer's gameplay, not his own. Pull VOD context before trusting any 'wow' clip.
- Twitch videoOffsetSeconds was off by about a minute on one Jynxzi clip (scooter); when the VOD window's transcript doesn't contain the clip's words, find the words before trusting the window.
- Near miss pattern again: trolling line + visible hit + deadpan delivery (Jynxzi 'think fast... gotta have better peripheral vision'). Same leg missing as caseoh_nice_scooter.
- Slot tracking so far (views at ~48h+): 15:30 slot 428 / 93 / 329, 18:30 slot 348 / 266. Too few rows (<30) to compare slots.

## Sourcing lessons (2026-11-29 daily run, auto)
- 130 strip-screened (from 401 eligible of 1,105 new GTA VI clips), 49 transcribed, 18 watched at 2 fps, 3 verified in context, 1 kept (jynxzi_trains_never_come, Sun 17:00). About 1 in 5 unsafe on frames again.
- The pool is now almost all low-view leftovers from 11-22..11-24; the newest clips are thin because most big streamers have finished the game.
- Jinx pattern worked as a keeper: a confident 'fun fact' ('trains never actually come') then the contradiction lands on screen seconds later, plus a frozen shocked face. Setup and payoff were 14s apart, so two jump cuts were needed to stay near 12s.
- Recurring near miss: a great visual with only 'oh my gosh' (Speed drawbridge jump). And a big reaction to something too small to see in a far top-down shot (Jynxzi cop) fails the SEEN test.
- Slot tracking (Buffer metrics snapshot 11-28 20:53 UTC, ~42-45h): hasan (Thu 15:30) 330, lacy bulls (Thu 18:30) 266; speed cart 160 at ~21h (not filled). 15:30: 428/93/329/330, 18:30: 348/266. Still under 30 rows.

## Sourcing lessons (2026-11-30 daily run, auto)
- 0 kept from 160 strip-screened (146 + 14 deeper Speed clips), 13 watched, 1 verified in context. Nothing scheduled. About 1 in 6 unsafe on frames.
- The 7-day big-streamer pool is effectively exhausted: new clips are 6-150 views, and the best-titled ones turned out to be duplicates of moments already screened under other slugs (CaseOh Peggy scooter = 11-19 caseoh_called_the_hip; Speed alligator = 11-26). Check VOD id + offset against old ledger rows before watching.
- The VOD check saved a bad post again: CaseOh's 'it cannot be any worse than the last stop' jinx looked ideal (setup, instant pause on the door opening), but the door reveal is a near-naked man in a thong. Never trust a 'pause on reveal' clip without seeing what was paused on.
- Slot tracking: speed cart (Fri 15:30) 160 at ~92h (flat since ~21h); jynxzi trains (Sun 17:00) 138 at ~18h. 15:30: 428/93/329/330/160, 18:30: 348/266. Still under 30 rows.
- The Buffer queue is now empty (no scheduled posts left). If the big-streamer list keeps coming up dry, the owner may want to widen the allowed-streamer list or the time window; this run kept to the current rules.

## Sourcing lessons (2026-12-01 daily run, auto)
- 0 kept from 166 strip-screened (all eligible new clips), 13 watched at 2 fps, 5 verified in context. Nothing scheduled for the second run in a row; the Buffer queue is still empty. About 1 in 7 unsafe on frames.
- The allowed big-streamer pool is dry: every new eligible clip was 5-1,100 views, no non-allowed GTA VI clip reached 50k, and most big streamers have finished the story (credits, endings, 'thoughts on GTA 6' talk). Nick Eh 30 is the only allowed streamer still producing gameplay, and his clips are mostly the curse-kill bit (gore/fire) or mild.
- Near misses again miss exactly one leg: Nick racing a granny on mobility scooters (visual + big laugh, no line), CaseOh 'Ma'am, you walked right in front of me' (visual + line, no reaction), CaseOh 'what if I got epilepsy' (line + reaction, dark night shot).
- Boardwalk/beach scenes almost always have swimsuit NPCs in frame; treat any beach clip as unsafe unless the frames are checked end to end.
- Slot tracking: jynxzi trains (Sun 17:00) 145 views at ~41h (not yet 48h, ledger left empty); speed cart 161 at ~4 days. Still under 30 rows.
- The current rules (allowed list or 50k+, 7-day window) leave nothing to post. The owner may want to decide whether to widen the streamer list or the window, or allow older clips from the launch week.

## Sourcing lessons (2026-12-02 daily run, auto)
- First run under the owner's 12-01 "post every day" lanes. Widened eligibility to easter-egg / find / stunt titles from any channel (plus the big-streamer list and 50k+): 178 eligible, 139 strip-screened and transcribed, 13 watched, 1 verified in context, 1 kept and scheduled (Wed 18:30).
- The keeper came from the easter-egg lane, not the funny lane: ohnePixel finds a giant nest on top of a lattice tower whose game prompt literally reads "EASTER EGG". When the game itself labels the thing on screen, the burned label can quote it and stay true to the footage.
- Easter-egg titles are noisy: "crash" titles are mostly vehicle crashes (or game crashes), "alien"/"ghost" clips are mostly dark night shots, and "Free Willy" was a scripted mission cutscene. Read the frames before trusting the title.
- Twitch videoOffsetSeconds was off by ~55s again (ohnePixel); align on the clip's words before cutting from the VOD.
- clipper.py only renders 9:16. The 12-01 landscape formats (funny + easter egg) were rendered by hand with ffmpeg; the command is in the batch.json record's `render` field.
- The allowed big-streamer funny pool is still dry (Speed/Kai/Jynxzi/CaseOh clips are now 20-80 views, mostly finales, menus, flagged scenes or reactions to viewer clips).
- Slot tracking: jynxzi trains (Sun 17:00) 146 views at ~64h. Still under 30 rows with views_48h.

## 2026-12-02 WIN: nick_train_doors (owner's reference format)
- Owner: "actually did pretty well": 321 views and 30 likes in 2 hours (~9% like rate, well above the account's usual).
- Recipe that worked: landscape full frame, no burned captions, cold open on the shocked face, setup line ("it'd be a real shame if these doors…"), visible absurd payoff (thrown off, second train), deadpan line ("I didn't know there was another train"), loops.
- Prefer this format and this kind of beat (announced bad idea -> carries it out -> unexpected extra consequence) above everything else.

## Sourcing lessons (2026-12-03 daily run, auto)
- 153 strip-screened and transcribed (111 from the usual pass + a 42-clip second pass over unscreened 11-26..12-03 category clips from other channels), 6 watched at 2-3 fps, 2 verified in context, 1 kept and scheduled (jynxzi_egg_was_joking, Thu 15:30).
- The keeper is the nick_train_doors recipe again: Jynxzi announces "this is gonna land on a random civilian and probably kill them", throws the tower's giant easter egg, the game cuts to an influencer NPC whose car gets smashed, and he freezes, hand over mouth, "I was joking". Big streamer + jinx line + visible payoff + shocked face.
- An easter egg that already went out can still give a second post when a different streamer gets a different, funnier beat out of it (pixel found the nest; Jynxzi threw the egg). Watch the owner's reaction to back-to-back tower posts.
- The second pass (non-allowed channels, 1k-27k views, titles about animals/crashes/chaos) gave nothing: about 1 in 3 of those clips were unsafe on frames (IRL cleavage cams, bikini/lingerie/nude NPC scenes), the rest small or dark. Not worth repeating at that size.
- Twitch videoOffsetSeconds was ~13s off this time (Jynxzi); align on the clip's words, as before.

## 2026-12-03 owner: NO cold opens
- jynxzi_egg_was_joking began with a 0.7s flash of the ending: "retarded 3-4 frames of a part towards the end". It reads as a glitch and spoils the payoff. Clips start on the setup, end on the reaction. (The nick_train_doors win did well despite its cold open, not because of it.)

## Sourcing lessons (2026-12-04 daily run, auto)
- 152 strip-screened (1,035 new GTA VI clips, 191 eligible), 107 transcribed, 13 watched, 3 verified in context, 2 rendered, 1 kept and scheduled (darkviper_damn_train_easter_egg, Fri 15:30). About 1 in 9 unsafe on frames.
- Keeper came from the easter-egg lane again: a reference to an older GTA (San Andreas' 'follow the damn train, CJ') spoken by the game itself, plus the streamer recognising it on stream. Callbacks to older GTA games are a lane worth searching titles for ('reference', 'san andreas', 'vice city', 'GTA 4/5').
- Check the FINAL file, not just the source sheet: nick_bulldozer_derails_train looked like a keeper on the VOD sheet ('you can derail a train with a bulldozer!'), but on the rendered 14.5s cut the derail itself doesn't read (train just stops, camera in the bushes), so it was dropped.
- Backup on file for a dry day: Nick's sewer TMNT easter egg (four turtles + pizza + 'sensei' rat), dark but real; see decisions.csv 2026-12-04.
- Twitch videoOffsetSeconds was off again (DarkViper ~45s, Nick bulldozer ~30s); align on words.
- Slot tracking: pixel_tower (Wed 18:30) 365 views and nick_train_doors (Wed 15:30) 325 at ~41-44h, jynxzi_egg (Thu 15:30) 357 at ~20h; none at 48h yet, so views_48h left empty. Under 30 rows.

## 2026-12-05 BIGGEST WIN so far: darkviper_damn_train_easter_egg
- 5,131 views, 124 likes, 14 saves in 10h. Next best is ~380, so it's 13x the usual.
- Why it worked: (1) a famous meme callback ("all you had to do was follow the damn train, CJ", San Andreas nostalgia) that viewers recognise instantly; (2) the burned label names the reference ("GTA 6 EASTER EGG: SAN ANDREAS"); (3) the post caption quotes the meme line, and TikTok turned it into a search suggestion ("all you gotta do is get on the damn train"), so it gets search traffic; (4) a clear visual payoff (the FAILED screen); (5) the streamer's laughing cam in frame.
- Do more of: easter eggs and moments that call back to famous GTA memes and older games (San Andreas, Vice City, GTA IV/V, RDR2). Put the meme or reference words in both the label and the caption, because people search them.

## Sourcing lessons (2026-12-09 daily run, auto)
- No runs were logged 12-05..12-08, so nothing posted those days. Step 0 (Buffer metrics, all posts 5+ days old): damn_train 8,113 views / 179 likes; pixel_tower 806; funny streamer clips ~300 median (94-581). Meme/nostalgia callbacks are winning by ~10x, so both slots went there.
- New sub-lane that matches the winner: returning characters from older GTA games. Week 3 of the game, streamers are reaching story cameos: Niko Bellic (GTA IV) in Giorgio's club and Jimmy De Santa (GTA V) in the nightclub-door minigame. Search titles for character names (niko, bellic, roman, jimmy, desanta, michael, trevor, franklin, lamar, cj, tommy) and 'cameo', 'gta 4/5', 'throwback'.
- The Niko scene is mostly unsafe: the reveal shot is clean, but the next shots are a near-naked man in underwear (streams blur it) and a shotgun interrogation. Only the ~8s reveal is usable; the streamer lines over the later frames can't be used. Same club appears in earlier 'red room' rejections.
- Put the famous meme line in the caption even when the clip doesn't say it ('Niko, it's your cousin! Let's go bowling!'), as with damn_train; the label names the character.
- Buffer upload_asset is refused ('connector requires additional permissions'); create_post with a video { url } (raw GitHub URL) still works.
- Slot tracking: views_48h for pixel_tower (806), jynxzi_egg (390) and damn_train (8,113) were filled from a 5-7 day read, not a true 48h read, because no run happened in between. Under 30 rows.

## Sourcing lessons (2026-12-10 daily run, auto)
- BLOCKED: the Buffer connector is now signed in to a different Buffer account (yodhikari003, org "My organization": pocketcutaway / pocketcutawaystudios / BlinkWrld). The @xvariclips TikTok channel 6b03a9578541f09ecb6ef4f4 returns 403, so no Step 0 performance read and nothing scheduled. Never post to the other channels as a fallback.
- 174 strip-screened and transcribed (1,090 new GTA VI clips), 9 watched, 2 verified in context, 1 rendered and QC-passed (varg_pool_backrooms_glitch), 0 scheduled.
- The meme/nostalgia lane was thin: no new cameo or older-GTA reference clips in the 7-day pool. Internet-meme lines ('I'm in the backrooms', 'thanks Obama', 'do a barrel roll') are the nearest substitute; only use them when the visual is clear on its own.
- Glitch clips from streams without a facecam can still work when the visual is big and centred (body falling through the map) and the voice carries the line; keep the jinx line ('almost flawless') at the start.
- Custom death screens are a small easter-egg lane (CROAKED when you die as the frog); most of those missions are very dark.
- Two-branch trim of a 1080p HEVC source in one ffmpeg filter graph got OOM-killed (8 GB); cut each keep range as its own input (-ss/-t) and concat instead.

## Sourcing lessons (2026-12-11 daily run, auto)
- No Buffer (owner 12-10): no Step 0 metrics; the clip went to the owner in tools/today.md instead of being scheduled. Performance ranking unchanged from 12-09 (meme/nostalgia easter eggs ~10x everything else).
- 150 strip-screened and transcribed (1,106 GTA VI clips, 884 new), 11 watched, 2 verified in context, 1 kept (mikkaa_bigfoot_binoculars). About 1 in 5 unsafe on frames again; the big-streamer pool is still finales, credits and club scenes.
- Keeper pattern: a jumpscare easter egg (coin binoculars -> Bigfoot fills the view -> dives into the swamp). Bigfoot is the most famous GTA San Andreas myth, so it fits the nostalgia lane: name the myth in the post caption. Binoculars, scopes and photo modes are worth searching titles for ('binoculars', 'jumpscare', 'bigfoot', 'scared').
- When a source has risky angles (short outfits, beach), cut tight around the payoff instead of rejecting the whole moment: the same Bigfoot encounter was rejected on 12-09 ('bigfoot is a troll') for its angles; today's cut keeps only the binocular view and the payoff.
- faster-whisper small.en can hallucinate short reactions under game audio ('Oh my god! Oh my god!' on this clip was not there per medium.en and the loudness trace). Check reaction lines against a second pass before quoting them.
- Twitch videoOffsetSeconds was ~30s late this time (MissMikkaa); align on frames when the words are sparse.

## Sourcing lessons (2026-12-12 daily run, auto)
- No Buffer (owner 12-10): no Step 0 metrics; the clip went to the owner in tools/today.md. Performance ranking unchanged from 12-09 (meme/nostalgia easter eggs ~10x everything else), but the 7-day pool had no new meme/nostalgia callbacks at all.
- 161 strip-screened and transcribed (1,299 GTA VI clips, 1,053 new), 9 watched, 1 verified in context, 1 kept (carmen_heli_without_crashing, funny lane, jinx recipe). About 1 in 8 unsafe on frames or dialogue.
- IRL facecams with a low-cut top: instead of rejecting a good gameplay moment, crop the cam corner out of the landscape frame (crop=1536:864:384:216 + scale back to 1080p, a 1.25x zoom). That also removes chat and the minimap. Costs the on-screen reaction, so only do it when the voice carries the reaction and the action sits centre/right.
- Cinematic slow-motion crash cameras with in-game subtitles usually mean the lines are game dialogue, not the streamer (ramez jet ski): check who is speaking before counting a 'line'.
- Twitch videoOffsetSeconds was ~30s late again (Carmen); align on words.

## Sourcing lessons (2026-12-13 daily run, auto)
- No Buffer (owner 12-10): no Step 0 metrics; the clip went to the owner in tools/today.md. Performance ranking unchanged from 12-09 (meme/nostalgia easter eggs ~10x everything else), but for the 3rd day running the 7-day pool had no meme/nostalgia callbacks or older-GTA cameos.
- 157 strip-screened, 154 transcribed (1,331 GTA VI clips, 1,038 new), 12 watched, 2 verified in context, 1 kept (alyska_waterfall_not_fine, funny lane, jinx recipe). About 1 in 6 unsafe on frames.
- The VOD paid off again: the viewer clip ended on 'it was not fine'; the better line ('That was crunchy') came 5s later, over the respawn. Skip the black load screen with a jump cut rather than holding on black.
- Vinesauce has a run of ragdoll/scooter chaos clips, but its VODs aren't saved (video = null), so the context check can't be done, and the scooter-launch moment has blood + a dead-pigeon close-up. Three clippers clipped the same moment under different titles; treat same-minute clips from one channel as one moment.
- An AI partner doing something stupid (sheriffeli's Jason leaping off a helipad) is a good premise, but only when the camera is close enough to see it.
- Twitch videoOffsetSeconds was ~20s late (alyska); align on words.

## Sourcing lessons (2026-12-14 daily run, auto)
- No Buffer (owner 12-10): no Step 0 metrics; the clips went to the owner in tools/today.md. Performance ranking unchanged from 12-09 (meme/nostalgia easter eggs ~10x everything else).
- 160 strip-screened and transcribed (2,623 GTA VI clips from an 83-channel 7d pass + category, 2,163 new after filters), 14 watched, 3 verified in context, 3 rendered and QC-passed: 2 easter eggs (ghost ship, Platypus IV) for today's slots + 1 stunt spare.
- The nostalgia lane came back after 4 dry days, and from 1-2k-view clips, not the top of the feed: a ship hull reading "PLATYPUS IV / LIBERTY CITY" (Niko's GTA IV ship) and a Flying Dutchman ghost ship seen from a lighthouse. Low-view titles with "easter egg", "GTA 4", "remaster", "lighthouse" are worth downloading even at 1 view.
- Both finds were surrounded by unsafe footage (a nude character walking up to the ship; a thong outfit on the lighthouse). Cutting to the photo-mode / binocular view alone keeps the find and drops the risk: first-person views (binoculars, scopes, photo mode, phone camera) are naturally safe frames.
- When the game sits in a stream layout with chat over it, crop the game area and letterbox it (scale 1700x956, pad to 1920x1080) so the label sits in the black top bar instead of on top of the text it's labelling.
- Twitch videoOffsetSeconds was ~60s late on two clips (jill, elina) and ~15s early on one (kyr); align on words or frames as before.

## Sourcing lessons (2026-12-15 daily run, auto)
- No Buffer (owner 12-10): no Step 0 metrics; clips went to the owner in tools/today.md. Performance ranking unchanged from 12-09 (meme/nostalgia easter eggs ~10x everything else), but no new callback survived screening today.
- 170 strip-screened (4,442 GTA VI clips from a 133-channel 7d pass + category, 3,785 new after filters), 63 transcribed, 21 watched, 3 verified in context, 2 rendered and QC-passed (both funny lane: boar/beer for today's 18:30, dahlia cop kick as a spare). About 1 in 8 unsafe on frames.
- Bulk faster-whisper small.en on 2 CPUs ran ~1 clip/min while strips were building; transcribing only the visual shortlist (base.en for screening, small.en for finalists) cut that to ~5 min. Look at the strips first, then transcribe.
- The hidden alien body in the bunker lab keeps resurfacing under new titles ('Just found an alien'): it is the approved speed_alien_ksi moment. Treat any green-lit alien-on-a-table clip as a duplicate.
- A callback said only in words (granny: gnome's undies 'like Tommy Vercetti's shirt') doesn't count when the thing isn't readable on screen.
- Twitch videoOffsetSeconds was ~6s late (ssohpkc) and ~30s late (dahlia); align on words.

## Sourcing lessons (2026-12-16 daily run, auto)
- No Buffer (owner 12-10): no Step 0 metrics; the clip went to the owner in tools/today.md. Performance ranking unchanged from 12-09 (meme/nostalgia easter eggs ~10x everything else), but no new callback today: the Niko/Jimmy titles were the 12-09 club scenes again, and the alien titles were the bunker-lab body (speed_alien_ksi) and the UFO beam.
- 125 strip-screened (3,920 GTA VI clips from a 139-channel 7d pass + category, 3,345 new after filters), 41 transcribed, 21 watched, 2 verified in context, 1 kept (kruzadar_dodge_ram_himself, funny lane, jinx recipe). About 1 in 4 unsafe on frames, the highest rate in a week.
- A new random event is everywhere: protesters free a polar bear from a truck and it mauls the crowd (3 streamers this week). It's the hasan_pet_big_cat beat the owner already rejected, with blood on the road: skip it.
- kruzadar's VOD only goes up to 900p60 ('Source'); vod_window.py silently falls back to 720p60 when 1080p60 is missing. Check `yt-dlp -F` and pass the source quality by name.
- Twitch videoOffsetSeconds was ~31s late (kruzadar); align on words.

## Sourcing lessons (2026-12-17 daily run, auto)
- No Buffer (owner 12-10): no Step 0 metrics; the clip went to the owner in tools/today.md. Performance ranking unchanged from 12-09 (meme/nostalgia easter eggs ~10x everything else), but no new callback today: 'push the damn boat' (darkviperau) is a rant, 'Mr. Gta4 himself' is the 12-09 Niko club scene, the easter-egg hunt titles are the 12-14 ghost ship.
- 223 strip-screened and transcribed (3,645 GTA VI clips from a 141-channel 7d pass + category, 3,171 new after filters), 12 watched, 4 VOD windows pulled, 1 kept (daddydimmu_died_slipping_three_feet, funny lane, roast recipe). About 1 in 9 unsafe on frames.
- base.en at 480p transcribed all 223 clips in ~15 min on 2 CPUs once the strips were done (~2-4s per clip); fine for screening, use medium.en on the final file.
- When the setup frame is unsafe (a ragdoll with the skirt up after a crash), start the cut after it and put the setup in the post caption ('she survived a bus crash 10 seconds earlier'), true to the VOD.
- Streamer overlays can carry sports-betting promo codes ('Code DaddyD On Underdog Fantasy'); a 1.12x crop (crop=1714:964:206:116, scale back to 1080p) drops a top-left promo without touching a bottom-right cam.
- Moments clipped by 3-4 viewers (sneegsnag heli tail-whip x4) are popular on stream but can still be DMCA-muted in the VOD (he was singing along to music), so the line can't be verified.
- Twitch videoOffsetSeconds was ~32s late (daddydimmutv); jerma985's offset didn't land on the moment at all.

## Sourcing lessons (2026-12-18 daily run, auto)
- No Buffer (owner 12-10): no Step 0 metrics; the clip went to the owner in tools/today.md. Performance ranking unchanged from 12-09 (meme/nostalgia easter eggs ~10x everything else), but no new callback today: 'Tommy Vercetti is back', 'gta IV c10' and 'Welcome to Vice City' are stream titles over ordinary story footage.
- 175 strip-screened and transcribed (4,195 GTA VI clips from a 144-channel 7d pass + category, 3,503 new after filters), 19 watched, 5 VOD windows pulled, 1 kept (julien_zero_car_crashes, funny lane, jinx recipe). About 1 in 6 unsafe on frames.
- Subscriber-only VODs exist (muvaellaivy): yt-dlp says 'subscriber-only content'. The context check can't be done there, so the clip can't pass, however good it looks.
- Lucia's default-ish outfits now include a bikini top + mini skirt; a great line (edybot 'That's a little shallow', 5 viewer clips) still fails on frames when the camera sits behind or above her.
- Passenger dialogue: when Lucia rides along, her subtitled lines ('Something about him's way off') can be mistaken for the streamer in a transcript. Check the subtitles before quoting.
- small.en invented 'Get out, get out' and 'The fuck?' over crash audio again; medium.en and a second pass on the 1080p audio had silence there. Quote only lines two passes agree on.
- Twitch videoOffsetSeconds was ~52s late (julien), ~45s late (edybot), ~35s late (teawithmandy).
