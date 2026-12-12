# Input Normalization

## Minimum Data

- For a full consultation, collect:
  - `date`: `YYYY-MM-DD`, the calendar date as written on the birth record. Never pre-adjust it — see [Day Boundary](#day-boundary-2300-换日).
  - clock time: exact `HH:MM` if possible, otherwise a named 时辰. This feeds the tool parameters `time_index` and, whenever known, `birth_hour` / `birth_minute`. There is no `time` parameter.
  - `gender`: the value the chart engine expects, usually `男` or `女` — see [Gender](#gender).
  - `calendar`: `solar` by default; use `lunar` only when the user explicitly gives 农历
  - `is_leap_month`: ask only when the user explicitly gives a lunar leap month
  - `birthplace` or `longitude`: required for 真太阳时 correction
- If exact birth time is unknown:
  - Ask once if the user knows the hour or approximate 时辰.
  - If still unknown, say that palace placement and fortune timing may change.
  - Offer a reduced-confidence reading instead of pretending certainty.

## Gender

The engine needs a binary value because 大运 direction derives from it (阳男阴女顺行、阴男阳女逆行). It is a computation parameter, not a judgement about identity.

- If the user states 男 or 女, use it.
- If the user has not stated it, ask once. It flips 大运 direction and therefore every timing conclusion.
- Never infer it from a name.
- If the user is non-binary or declines either value, say plainly that the traditional algorithm only branches two ways, and ask which value to use for the calculation. Note the choice in `排盘口径与置信度`.

## Parameter Defaults

- Default `calendar` to `solar`.
- Default `language` to the language the user is writing in; use `zh-CN` when in doubt. Keep 星曜, 宫位, 十神, and 干支 names in Chinese even in a non-Chinese reading, with a translation on first use — translating a 星曜 name loses the referent.
- Default `format` to `json` for internal reasoning.
- If birthplace is unknown, assume:
  - timezone conceptually `Asia/Shanghai`
  - `utc_offset=8`, `use_solar_time=false` and no inferred coordinates
  - no location-based correction claimed

## Time Mapping

Derive `time_index` from the **original local clock time**, including when solar correction is on. Read [Chart Consistency Contract](#chart-consistency-contract) before filling this in.

| time_index | Time range | 时辰 |
| --- | --- | --- |
| 0 | 00:00-00:59 | 早子时 |
| 1 | 01:00-02:59 | 丑时 |
| 2 | 03:00-04:59 | 寅时 |
| 3 | 05:00-06:59 | 卯时 |
| 4 | 07:00-08:59 | 辰时 |
| 5 | 09:00-10:59 | 巳时 |
| 6 | 11:00-12:59 | 午时 |
| 7 | 13:00-14:59 | 未时 |
| 8 | 15:00-16:59 | 申时 |
| 9 | 17:00-18:59 | 酉时 |
| 10 | 19:00-20:59 | 戌时 |
| 11 | 21:00-22:59 | 亥时 |
| 12 | 23:00-23:59 | 晚子时 |

Important rules:

- Treat `23:00-23:59` as `晚子时 (12)` and `00:00-00:59` as `早子时 (0)`.
- If the user only says `子时` and cannot clarify whether it was before or after midnight, say so before reading. The two indices produce different 日柱 and often a different 命宫, so state which conclusions are unaffected; offer to run both charts for comparison only if the user wants that resolved, since it doubles the call count.
- If the user gives only a named 时辰 such as `午时`, map directly to the index and do not fabricate minute-level precision. Do not enable solar-time correction in this case — there is no minute to correct.

## Day Boundary (23:00 换日)

One of the three 排盘事故源 named in `consultation-standards.md` §1.4. The characteristic failure is a **double advance**: the reader advances the date to the next day *and* the engine advances it internally, leaving 日柱 two days off. Nothing errors; the 日主 is simply wrong, and with it every 十神 and 格局 conclusion.

Rule: **pass `date` exactly as it appears on the birth record. Never advance it yourself.** `time_index = 12` is what carries the 晚子时 semantics — let the engine apply its own convention.

Then verify, because conventions differ between 八字 schools as well as between the two systems:

- 八字 has two live conventions. The traditional 子初换日 rule starts the new day at 23:00, so a 23:xx birth gets the 日柱 of `date + 1` — this school does not distinguish 早/晚子时 at all. The 早晚子时 (夜子时) school changes the day at 00:00 instead: a 23:xx birth is 晚子时 of the current day, 日柱 stays on `date`, 时柱 stays 子. An engine exposing a 0-vs-12 split speaks the second school's vocabulary, but that alone does not guarantee its 日柱 handling — hence the check below.
- 紫微 in most schools keeps the calendar day for 命宫 and 身宫 placement and does not advance.

For any 23:00–23:59 birth, check the returned 日柱 against both candidates before interpreting:

- returned 日柱 matches the 干支 of `date` → the engine uses 子正换日 (the 早晚子时/夜子时 convention)
- returned 日柱 matches the 干支 of `date + 1` → the engine uses 子初换日 (the traditional 23:00 changeover, no 早/晚 split)

State which convention applies in `排盘口径与置信度`, and note that 日主, 十神, and 格局 conclusions rest on it. If the returned data does not let you tell, treat every 日柱-based conclusion as low confidence rather than guessing.

Solar-time correction can move the date across this boundary in either direction — see below.

## Chart Consistency Contract

The cross-validation mechanism in `SKILL.md` ("when Ziwei and Bazi agree, raise confidence") is only valid if both charts come from the **same instant under the same conventions**. If Ziwei runs on 真太阳时 while Bazi runs on clock time, the two charts describe different people — and the resulting divergence gets misread as a school-level disagreement, silently lowering confidence for the wrong reason. This failure is invisible in the output.

Use one recorded calendar date and local clock for every natal and fortune call.
Keep the recorded `birth_date` and original `time_index` even across midnight.
If the clock time is known, always send both `birth_hour` and `birth_minute`.
With only a named period, omit both fields. State when the instant of a solar term
falls inside that period and the year or month pillar is uncertain.

Pass `utc_offset` as hours east of UTC at the birthplace on the date of birth,
including historical daylight saving time. It can be fractional. Confirm uncertain
offsets with the user. If the tool lacks this input and the offset matters, explain
the limitation before drawing conclusions.

## Solar-Time Correction

Only enable correction with a known longitude and reliable time. The server uses
the recorded instant for year and month, then corrects day and hour for longitude,
equation of time and date rollover. Inspect `birth_clock.civil`, `birth_clock.chart`
and `birth_clock.time_index` in both results. Describe any change of day or period.
When the two results disagree on the time basis, pause cross-validation and clarify.
Never apply a second adjustment. Use the corrected chart date when checking the
day pillar near 23:00. With an older server, disclose missing precision.

## Suggested Base Calls

Read `tools/list` before the first chart call. The following examples use the
current JSON schema. First, a local 15:30 birth with correction enabled.

```json
{"birth_date":"1990-10-21","time_index":8,"gender":"女","calendar":"solar","format":"json","longitude":100.0,"utc_offset":8,"birth_hour":15,"birth_minute":30,"use_solar_time":true}
```

New York, winter, local noon, without correction.

```json
{"birth_date":"2024-02-04","time_index":6,"gender":"男","calendar":"solar","format":"json","utc_offset":-5,"birth_hour":12,"birth_minute":0,"use_solar_time":false}
```

Named period only, with a fractional UTC offset.

```json
{"birth_date":"1990-10-21","time_index":6,"gender":"女","calendar":"solar","format":"json","utc_offset":5.5,"use_solar_time":false}
```

Pass the same `birth_date`, `time_index`, `gender`, `calendar`, and solar-time basis to `get_ziwei_chart` and `get_bazi_chart`.

For fortune tools (`get_ziwei_fortune`, `get_bazi_fortune`):

- Pass `query_year` for a calendar year or `query_date` for a specific day.
- Otherwise use the current date and say the fortune reading is anchored to that date.
- Pass the same natal basis as the chart calls.

For the analysis tools (`analyze_bazi_element`, `analyze_ziwei_palace`): the palace and element argument vocabulary is engine-defined. Take it from `tools/list` rather than guessing between `官禄`, `career`, and a numeric index. If the schema is unavailable, say what you could not compute instead of spending calls on guesses.

## Call Budget

Chart calls are metered under a daily quota — take the current figure from the purchase page or the server's limit error, never from this file, for the same reason `SKILL.md` does not hardcode the price. Treat calls as a budget:

- Compute each chart once per consultation and reuse the returned facts for follow-up questions. Re-call only when the birth data, the 时辰 basis, or the requested period changes.
- A full reading is 3 calls; adding both fortune tools makes 5. A two-person comparison doubles it.
- Never re-run a chart to double-check it. Re-read the JSON already in the conversation — including for the Day Boundary verification above, which is an inspection of returned 日柱, not a second call.
