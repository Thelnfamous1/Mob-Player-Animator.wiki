As of version 1.2.0, a config option called `emf_model_modifiers` was introduced. This allows EMF models with undesirable default part positioning during an EMF animation halt to be adjusted.

**JSON Format:**
* `emf_model_modifiers`: The config option. A map of Entity IDs to model modifiers. Entries are comma-separated.
    * An entry made of a mapping of an Entity ID to a model modifier.
        * An <a href="https://minecraft.fandom.com/wiki/Java_Edition_data_values#Entities" target="_blank" rel="noreferrer noopener">Entity ID</a>.
        * A model modifier, in string JSON format (all quotation marks surrounding fields in this string JSON must be prefixed by a `\`).
            * `part_modifiers`: A map of part paths to part modifiers. Entries are comma-separated.
                * An entry made of a mapping of a part path to a part modifier.
                    * A part path. Either a root part, or a path from a root part down to a descendant part, with each part separated by `#`. Note that parts added through EMF must be prefixed with `EMF_`.
                    * A part modifier.
                        * _[Only in 1.3.0+]_ `animated_group`: Optional. A list of values representing the names of specific body parts used by Player Animator, any of which must be currently animated by it to allow this part modifier to be applied. Valid values are `"body"`, `"head"`, `"torso"`, `"leftArm"`, `"leftItem"`, `"rightArm"`, `"rightItem"`, `"leftLeg"`, and `"rightLeg"`.
                            * **Note**: Instead of specifying the animated group here, you can set the `guess_emf_part_modifier_animated_groups` config value to true to allow the internal system to use a default group based on the part path.
                        * `offset_position`: Optional. An array of floats to offset a part's x, y and z positions.
                            * A value to offset the part's x position by.
                            * A value to offset the part's y position by.
                            * A value to offset the part's z position by.
                        * `offset_rotation`: Optional. An array of floats to offset a part's x, y and z rotations.
                            * A value to offset the part's x rotation by.
                            * A value to offset the part's y rotation by.
                            * A value to offset the part's z rotation by.
                        * `offset_scale`: Optional. An array of floats to offset a part's x, y and z scales.
                            * A value to offset the part's x scale by.
                            * A value to offset the part's y scale by.
                            * A value to offset the part's z scale by.
                        * `visible`: Optional. A boolean determining whether or not the part should be visible.

**Example:**

```
"emf_model_modifiers": {
    "minecraft:vindicator": "{
        \"part_modifiers\": {
            \"body#EMF_body#EMF_arms_rotation\": {
                \"visible\":false
            },
            \"left_arm\": {
                \"visible\":true
            },
            \"right_arm\": {
                \"visible\":true
            },
            \"right_leg#EMF_right_leg\": {
                \"offset_position\":[0.0,12.0,0.0]
            },
            \"left_leg#EMF_left_leg\": {
                \"offset_position\":[0.0,12.0,0.0]
            }
        }
    }"
}
```

To validate your config option entry, use <a href="https://jsonlint.com/" target="_blank" rel="noreferrer noopener">JSONLint</a>.