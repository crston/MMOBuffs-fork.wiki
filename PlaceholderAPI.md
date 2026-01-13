<html>
<body>
<!--StartFragment--><html><head></head><body><h2 data-path-to-node="2" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">PlaceholderAPI Integration</h2><p data-path-to-node="3" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">MMOBuffs supports <b data-path-to-node="3" data-index-in-node="18" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">PlaceholderAPI</b> to display buff information in any plugin that supports placeholders (e.g., Tab, Scoreboards, Chat).</p><h3 data-path-to-node="4" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">General Format</h3><p style="padding-top: 0px; padding-bottom: 0px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">All placeholders follow this pattern:</p><p style="padding-top: 0px; padding-bottom: 0px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">%mmobuffs_&lt;option&gt;_&lt;effect_id&gt;%</p><h3 data-path-to-node="6" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Basic Placeholders</h3><p data-path-to-node="7" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">These placeholders return general information about a specific effect.</p>
Placeholder | Description | Return Example
-- | -- | --


%mmobuffs_name_<id>% | The display name of the effect. | Strength II

%mmobuffs_has_<id>% | Whether the player has the effect. | true / false

%mmobuffs_duration_<id>% | Formatted remaining time. | 02:45

%mmobuffs_seconds_<id>% | Remaining time in raw seconds. | 165

%mmobuffs_stacks_<id>% | Current stack count. | 3

%mmobuffs_maxstacks_<id>% | Maximum possible stacks. | 5

<hr data-path-to-node="12" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><h3 data-path-to-node="13" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Usage Examples</h3><ol start="1" data-path-to-node="14" style="padding-inline-start: 32px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="padding-top: 0px; padding-bottom: 0px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Check if a player has a "Bleed" effect:</p><p style="padding-top: 0px; padding-bottom: 0px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">%mmobuffs_has_bleed%</p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="padding-top: 0px; padding-bottom: 0px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Display remaining time for "Power_Boost":</p><p style="padding-top: 0px; padding-bottom: 0px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Time Left: %mmobuffs_duration_power_boost%</p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="padding-top: 0px; padding-bottom: 0px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Show how many stacks of "Fury" a player has:</p><p style="padding-top: 0px; padding-bottom: 0px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Fury Stacks: %mmobuffs_stacks_fury% / %mmobuffs_maxstacks_fury%</p></li><li style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="padding-top: 0px; padding-bottom: 0px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Get the current value of the "attack_damage" stat from the "Berserk" buff:</p><p style="padding-top: 0px; padding-bottom: 0px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Damage Bonus: +%mmobuffs_value_attack_damage_berserk%</p></li></ol><blockquote data-path-to-node="15" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p style="padding-top: 0px; padding-bottom: 0px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">[!NOTE]</p><p style="padding-top: 0px; padding-bottom: 0px; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Replace &lt;id&gt; with the unique ID of the effect defined in your configuration files. All IDs are case-insensitive.</p></blockquote></body></html><!--EndFragment-->
</body>

`%mmobuffs_name_id%    Displays the name of the buff.`

`%mmobuffs_has_id%    Check if player has the buff (true/false).`

`%mmobuffs_duration_id%    Formatted time remaining.`

`%mmobuffs_seconds_id%    Seconds remaining (raw number).`

`%mmobuffs_stacks_id%    Current stack count.`

`%mmobuffs_maxstacks_id%    Max possible stacks for this buff.`

`%mmobuffs_value_stat_id%    Current value of a specific stat within the buff.`

`%mmobuffs_basevalue_stat_id%    Configured base value of a stat.`
</html>