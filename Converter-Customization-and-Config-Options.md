The osu! to Audica converter is a flexible system with a lot of different parameters and customization options. This page gives and overview of the different options available in the config.json file. Many of these values are parameters relating to the map conversion, some being quite technical and difficult to tweak. The default parameter values have been configured to give a good conversion result across a wide range of map types, difficulties and player skill levels, but these can be tweaked to better suit your personal preferences and skill level.

Options that are user friendly and particularly relevant to tweak are [scalingOptions](#scalingOptions) and "timeThres" in [chainConversionOptions](#chainConversionOptions), enabling and disabling of sustains in the [sustainConversionOptions](#sustainConversionOptions) and melees in the [meleeConversionOptions](#meleeConversionOptions).

If you ever wish to revert the config to default settings, you can simply delete the config file, and a new file will automatically be generated with default settings upon running the converter.

### metadata
* **version:** Version of the converter the config was last used for. Updates automatically, **DO NOT** edit this field manually!

### converterOperationOptions
These options relate to the operation of the converter itself and its file management.

* **customExportDirectory:** Path to the directory/folders where the resulting converted .audica files will be placed. This can for example be pointed to the Audica songs folder to make the conversion process more convenient. If left empty, an "audicaFiles" folder in the same folder as the converter will be created and used.

* **autoMode:** Whether to use auto mode for map conversion. Auto mode allows bulk map conversion without requiring manual input. Please see [this wiki page](https://github.com/octoberU/AudicaConverter/wiki/Auto-Conversion-Mode-Configuration-and-Operation) and make sure you understand how the auto conversion mode works before enabling.

**[difficulty]AutoOptions**

These options relate to the functioning of auto conversion mode. A separate set of options are available for each Audica difficulty slot.

* **useDifficultySlot:** Whether this difficulty slot should be attempted filled during conversion, or simply left empty.

* **targetDifficultyRating:** The desired Audica difficulty rating for the difficulty slot. The osu! difficulty that best matches this target difficulty rating is automatically chosen for each slot.

* **acceptedDifficultyRatingDifference:** The maximum amount of difficulty above or below the target difficulty rating that a map can be and still be included in the slot. If no osu! difficulties fit into the accepted difficulty range, the Audica difficulty slot is left empty.

### generalOptions
* **allowOtherGameModes:** Whether other game modes than osu!standard should be allowed for full map conversion. Note that these often makes for very poor or even broken/unplayable maps. Enabling this option is not recommended if you intend to play them unedited.

* **customMapperName:** Name that is automatically filled into the mapper/author metadata field. You can fill in your own mapper name for convenience if you plan on using the converter to generate levels / timings as a base for further mapping yourself. If left blank, the mapper name of the original osu! map is automatically used.

* **introPadding:** Minimum amount of time in milliseconds before the first note of the level. The map and music are automatically padded to meet this requirement. Notes too early at the start of the level generate a pre-glow and can be unhittable in Audica.

* **skipIntro:** Settings for automatically cutting the intro of songs with long intros without notes. Particularly useful for quest users who can not use the intro skip mod. If the intro is longer than _threshold_ milliseconds, the intro is cut to _cutIntroTime_ milliseconds before the first target.

* **snapNotes:** Whether to snap the notes in the map other than chains to the original pitches/grid Audica uses.

* **useStandardSounds:** Whether to overwrite the converted map hitsounds with default sounds for chains and melees.

### endPitchKeyOptions
The level end sound pitch should preferably be set to the key of the song, however information about the key is not available within the osu metadata. The converter supports automatically searching and scraping song keys from [tunebat.com](https://www.tunebat.com) to use for the end pitch sound. Note that the search might find and pick the wrong song, tunebats key is only an estimate and that the song key can change throughout the song, making the found key not the correct key for the song ending. It is still recommended to verify and set end pitch manually if editing the level.

* **scrapeKey:** Whether to scrape song key from tunebat.com.

* **scrapeLimit:** Maximum number of scrapes performed during one run of the converter. Prevents triggering Tunebat's rate limit, which triggers after 15 requests in quick succession. If more songs than this is converted in one go, the default end event will be used for the remaining songs.

* **defaultEndEvent:** The default end event / end pitch to use if either key scraping is disabled, gives no results, hits limit or fails.

### scalingOptions

**[difficulty]MapScaleOptions**

These options allow for adjusting the spatial scale of the map. Separate options are provided for each difficulty slot. This allows for lower difficulties to have more appropriate spacing. These scaling factors can also be set to greater than 1, if you're of the slightly insane type.

* **xScale:** Scaling factor for the horizontal scaling of the level. At a value of 1, the map spans 8 pitches / grid spaces in width.

* **yScale:** Scaling factor for the vertical scaling of the level. At a value of 1, the map spans 6 pitches / grid spaces in height.

* **zOffset:** Fixed set offset applied to all non-melee notes, moving them further away from the player. For example, a zOffset value of 0.5 moves all targets 50% further from the center of the mapping sphere. Also supports negative values to bring targets closer. **Note:** Opening the map in _Not Reaper_ removes applied zOffset.

**adaptiveScalingOptions**

Adaptive scaling moves individual notes to prevent extreme peaks in spacing, which translates poorly to Audica's FOV-limited gameplay. The distance between notes and a simulated FOV focus point is rescaled based on a linear relationship until a threshold, after which spacing scales logarithmically. [This graph](https://www.desmos.com/calculator/ypgjxzedgz) illustrates the relationship between original spacing on the x-axis (in osu!pixels) and resulting spacing after applying adaptive scaling (in osu!pixels). You can move the sliders on the left-hand side to plot the function for different parameter values.

* **useAdaptiveScaling:** Whether to use adaptive scaling or not.

* **fovMotionFactor:** Controls the speed of the simulated FOV motion lag. Increasing this value increases the speed at which the simulated FOV point, which targets are scaled towards, can move across the playspace.

* **fovRecenterTime:** The amount of time without notes after which the player is assumed to have reset to looking forwards.

* **scaleDistanceThres:** The distance after which logarithmic distance scaling is applied in osu!pixels (osu! playspace is 512x384 osu!pixels). _a_ in [this graph](https://www.desmos.com/calculator/ypgjxzedgz).

* **scaleLogBase:** The base for the logarithmic distance scaling. _b_ in [this graph](https://www.desmos.com/calculator/ypgjxzedgz).

### streamOptions

Settings for detecting and transforming streams. Streams are moved together as one unit during adaptive scaling, preventing deformation of the stream. Streams are also exempt from stack detection, and get their own rescaling to meet a minimum average spacing for readability instead. Streams also have additional bias towards starting on a specific hand (right by default) and maintaining hand alternation in the hand selection algorithm. See [Stream Start Strain](#Stream-Start-Strain) and [Stream Alternation Strain](#Stream-Alternation-Strain) sections.

* **streamTimeThres:** Time in milliseconds between targets to be counted as a stream.

* **streamDistanceThres:** The maximum distance between targets in order to be counted as a stream in osu!pixels (osu! playspace is 512x384 osu!pixels).

* **streamMinNoteCount:** The minimum number of notes required to be counted as a stream.

* **streamMinAverageDistance:** The average distance between elements in a stream in osu!pixels (osu! playspace is 512x384 osu!pixels). Streams are scaled up as much as possible without going out of bounds to meet this requirement if distance is too small.

### sliderConversionOptions

* **onBeatSliderEndConvert:** Whether on-beat slider ends should be converted to targets.

* **sliderEndStreamStartConvert: Whether on-half-beat slider ends going into streams/stacks should be converted to normal targets.**

* **slowRepeatEndConvert:** Whether slowly repeating sliders should be converted to normal targets on each end each time the slider repeats and when it ends.

* **fastRepeatStackConvert:** Whether quickly repeating sliders should be converted to stacked target at the slider start.

* **fastRepeatTimeThres:** Time in milliseconds between each repeat that distinguishes slow and fast repeating sliders.

* **targetMinTime:** The minimum amount of time in milliseconds between normal (non-chain converted) targets resulting from repeating slider conversion. If the slider repeats more frequently than this, not every repeat is converted to a target, but a subsample of repeats that meet this requirement is converted (based of the metre of the song).

### sustainConversionOptions

* **convertSustains:** Whether to convert long osu! sliders to sustain targets.

* **minSustainLength:** Minimum duration in MIDI ticks (480 = 1 beat) a slider needs to be to be converted into a sustain.

* **maxSustainFraction:** The maximum fraction of targets in the level allowed to be sustains. The minimum slider duration required for sustain conversion is automatically extended to keep sustain fraction below this threshold. This prevents sustain overuse on lower difficulties.

* **sustainExtension:** Amount of time in MIDI ticks (480 = 1 beat) a sustain can be extended by to end on-beat if there is a target on that beat.


### chainConversionOptions

* **convertChains:** Whether to convert targets in quick succession into chains.

* **timeThres:** Time in milliseconds between targets in order to be converted into chains.

* **switchFrequency:** The frequency in MIDI ticks (480 = 1 beat) with which a generated chain should swap hands.

* **ignoreSlidersForChainConvert:** Whether chains ending in an (originally) osu! slider should ignore the final slider when converting to chains.

* **ignoreSustainsForChainConvert:** Whether chains ending in an Audica sustain should ignore the final sustain when converting to chains.

* **minChainLinks:** The minimum number of chain links (in addition to chain head) required in a chain. Shorter chains will be reduced to a single standard target.

* **minChainSize:** The minimum required size chains have to meet. Smaller chains are resized to meet this requirement. Size is measured as maximum distance between chain link and chain head.

* **maxAvgLinkDistance:** The maximum allowed average distance between chain links in a chain in osu!pixels. Chains with a greater average link distance are scaled down to meet this requirement.

* **reformChains:** Whether chains should be reformed if detected as poorly shaped. This replaces the chain with a simple time-proportionately spaced chain from head to last chain link.

* **sharpChainAngle:** The threshold for how great the angle change over a single chain link has to be to count as a too sharp angle, resulting in the chain being reformed.

* **maxSpeedRatio:** The threshold for how great the difference between min and max movement speed within the chain can be. If the ratio is greater than this threshold the chain is reformed. Must be greater or equal to 1.

* **endMinDistanceFromHead:** The minimum required distance between the last chain link and the chain head in osu!pixels (osu! playspace is 512x384 osu!pixels). Chains with less distance than this are reformed.

### meleeConversionOptions

Targets are converted into melees if they meet a bunch of different conditions related to timing, and surrounding target handing and positioning. These parameters controls several of these restrictions. A unique set of parameters are given per difficulty, contained in the [difficulty]MeleeOptions object.

* **convertMelees:** Whether melees should be converted to for this difficulty.

* **normalAttemptFrequency:** The frequency of melee conversion attempts in attempts per measure outside of osu! [kiai time](https://osu.ppy.sh/help/wiki/Kiai_time). Can be fractional, e.g. 0.5 for melee conversion every other bar.

* **normalCooldown:** Cooldown/minimum amount of time between melees in bars outside of osu! [kiai time](https://osu.ppy.sh/help/wiki/Kiai_time).

* **kiaiAttemptFrequency:** The frequency of melee conversion attempts in attempts per measure during osu! [kiai time](https://osu.ppy.sh/help/wiki/Kiai_time). Can be fractional, e.g. 0.5 for melee conversion every other bar.

* **kiaiCooldown:** Cooldown/minimum amount of time between melees in bars during osu! [kiai time](https://osu.ppy.sh/help/wiki/Kiai_time).

* **preRestTime:** The amount of time in milliseconds before a melee where there should be no other targets for the intended melee hand, and where all targets for the other hand has to be within the target position window.

* **postRestTime:** The amount of time in milliseconds after a melee where there should be no other targets for the intended melee hand, and where all targets for the other hand has to be within the target position window.

* **prePositionTime:** The amount of time in milliseconds before a melee where all targets must be within the side of the target position window furthest away from the melee. Prevents out of FOV melees.

* **positionWindowMinDistance:** Defines the position of the side of the target position window closest to the melee. Position is given in Audica grid slots towards the center from the melee position.

* **positionWindowMaxDistance:** Defines the position of the side of the target position window furthest away from the melee. Position is given in Audica grid slots towards the center from the melee position.

* **preNoTargetTime:** The amount of time in milliseconds before a melee where no targets are allowed for either hands.

* **postNoTargetTime:** The amount of time in milliseconds after a melee where no targets are allowed for either hands.

* **removeNoTargetWindowTargets:** Whether targets that fall within the no target time window should be removed, in order to enable a melee.

### stackDistributionOptions

Options relating to stack distribution. Stack distribution distributes perfectly stacked notes in osu! in order to be more readable. Stacks are distributed away from the previous target immediately before the stack start.

* **distributeStacks:** Whether perfectly stacked notes should be distributed.

* **inclusionRange:** The maximum distance from the previous stack target for a new target to be counted as a part of that stack.

* **handSeparation:** The distance (pre-scaling) between left and right hand during stack distribution.

* **itemDistance:** The distance (pre-scaling) between each item in the stack. Sets the distribution speed of the stack based on the time between first and second stack element, and uses this speed for time proportional item distribution.

* **maxDistance** The max distance (pre-scaling) a stack can be distributed. A stack surpassing this distance will be rescaled to meet this requirement.

* **resetTime** The amount of time in MIDI ticks (480 = 1 beat) that a stack after the previous note in the stack that the stack will stay active.

# handAssignmentAlgorithmParameters

These parameters relate to the hand assignment algorithm. Many of these are quite technical, and can have complicated and potentially catastrophic impact on hand assignment quality. Be careful and test thoroughly when adjusting these parameters. Refer to [this wiki page](https://github.com/octoberU/AudicaConverter/wiki/Hand-Selection-Algorithm:-How-It-Works) for an explanation of how the hand assignment algorithm works.

### searchParameters
These parameters relate to the search strategy employed by the hand assignment algorithm to minimize strain over a window of targets into the future. The search strategy uses a combination of a shallow exhaustive search followed by a deeper greedy simulation.

* **exhaustiveSearchDepth:** When assigning a hand to a target, all possible hand assignment combination for this number of targets into the future are evaluated to find the best assignment. Higher value gives deeper, perfect foresight, at the cost of higher conversion time (exponential complexity).

* **simulationSearchDepth:** For each combination of hand assignments from exhaustive search, a greedy simulation strategy is carried out to (imperfectly) estimate strain into the future. Higher values gives deeper, imperfect foresight, at the cost of higher conversion time (linear complexity).

* **searchStrainExponent:** The exponent of the power transform of the resulting strains that are being added up and minimized over the searched/simulated target window. This parameter balances the priority of minimizing peak strain over the search/simulation window. Higher values of this parameter increases the focus on minimizing peaks, where as lower values prioritizes all targets more evenly.

### accumulatedStrain

* **strainDecayBase:** The base for exponential decay of accumulated strain on each hand. E.g. a value of 0.5 means accumulated strain on each hand is halved every second.

* **historicalStrainWeight:**  Weights the impact of accumulated historical strain compared to the immediate strain of the new target when choosing hand.

### timeStrain
Strain relating to amount of time since last target of the same hand.

* **transformExponent:** Exponent of the power transformation for time strain. Adjusting this requires retuning of timeStrainWeight.

* **weight:** The weight of time strain relative to other strain types.

### movementStrain
Strain based on required movement speed to move from previous target of the same hand.

* **weight:** The weight of movement speed strain relative to other strain types.

### directionStrain
Strain for moving a hand in the opposite horizontal direction of its side (aka inwards).

* **weight:** The weight of direction strain relative to other strain types.

### lookAheadDirectionStrain
Strain for assigning targets to a hand when the next target is further in the direction of that hand.

* **timeLowerLimit:** Lower limit for the time in milliseconds to next target the strain is divided by, to prevent overinflation when moving from a chain/sustain to target with little/no time between sustain/chain end and next target.

* **fixedStrain:** The size of the distance-independent fixed strain caused by next target being on the selected hands side.

* **weight:** The weight of look-ahead direction strain relative to other strain types.

### crossoverStrain
Strain that detects and discourages prolonged crossovers.

* **weight:** The weight of crossover strain relative to other strain types.

### holdRestStrain
Heavy strain for shooting shortly after the end of a sustain/chain on the same hand.

* **time:** Duration of the hold rest window (in milliseconds) following a chain/sustain end.

* **transformExponent:** Exponent of the power transformation for the hold rest strain. Should be tuned in conjunction with holdRestStrainWeight.

* **weight:** The weight of hold rest strain relative to other strain types

### streamStartStrain
Strain that encourages starting streams on a specific hand.

* **startHandPreference:** "right" or "left". Indicates which hand streams are preferred to start on.

* **weight:** The weight of stream start strain relative to other strain types.

### streamAlternationStrain
Strain that encourages alternations in streams especially.

* **weight:** The weight of stream alternation strain relative to other strain types.