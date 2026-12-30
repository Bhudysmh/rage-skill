# Rage

**Say what you want in simple language. Get a really good prompt.**

Rage is a skill for Claude. You describe your idea the way you'd tell a friend, and Rage turns
it into the kind of prompt an expert in that field would write. You don't need to know the
technical words, because it looks them up for you.

Inspired by xQc.

## See it work

This idea comes from **Run a Monster Hotel**, a Roblox game made by the author of this skill.

You say:

> /rage I'm making a Roblox game where monsters check into your hotel. When a rare monster
> arrives I want a really intricate, fitting and special cutscene cinematic, so that when they
> arrive, the player feels like it's a special moment, that the monster that they got is really
> unique.

Rage works out what a professional would call each idea:

| You said | Professionals say | What it means |
|---|---|---|
| cutscene cinematic | in-engine cinematic, shot list | A scene the game renders live, planned shot by shot |
| when they arrive | character reveal | Hold back the full look, then show it |
| special moment | anticipation and payoff | Build tension, pause, then deliver |
| fitting | diegetic staging | It happens inside the hotel's own world |
| really unique | silhouette read, signature action | You know who it is by its shape and how it moves |

Then it writes the full prompt. "A special moment" became this:

```
- 0.0-1.5 s, omen: close-up on part of the hotel reacting (lights, door, desk bell). The monster is not visible.
- 1.5-4.0 s, build-up: low angle, slow push-in, backlit silhouette or a single body part in the doorway.
- 4.0-4.3 s, held breath: near silence, almost no movement.
- 4.3-6.3 s, reveal: full view of the monster, key light and rim light, effects burst, musical stinger on the exact reveal frame.
- 6.3-8.0 s, signature moment: the monster's own action, then a held pose.
```

[Read the whole prompt](examples/monster-hotel.md).

## Install

### Claude app

1. Download [`rage.skill`](rage.skill).
2. In Claude's settings, find where your skills are listed and upload the file.
3. Make sure `rage` is switched on, then start a new chat.

### Claude Code

Download this repository and copy the `rage` folder into your personal skills folder.

Mac or Linux:

```bash
mkdir -p ~/.claude/skills && cp -r rage ~/.claude/skills/
```

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null; Copy-Item -Recurse rage "$HOME\.claude\skills\"
```

Then start a new session.

## How to use it

Type `/rage` and then your idea. Messy, misspelled or dictated is fine.

```
/rage make me an edit plan for a 30 second tiktok selling my candles, cozy, not like an ad
/rage i need a schedule thing for my 12 employees so nobody gets double booked
/rage write a rental agreement thing for my spare room
```

If `/rage` doesn't come up, say "use the rage skill" and then your idea. Claude may also start
it by itself when you describe something you want made, but typing the command is the sure way.

You get back:

1. **Your prompt**, ready to copy or to start from.
2. **What your words became**, so you pick up the useful terms.
3. **What it assumed**, so you can correct a wrong guess.
4. **Suggestions**, up to three extras. These stay out of the prompt until you say yes.

Then say "go", or say what to change.

### Handy phrases

| Say | What happens |
|---|---|
| "just start from now on" | Rage shows the prompt and starts the work without waiting for your OK |
| "show me first again" | It goes back to waiting for your OK |
| "just do it this time" | It skips the wait for this request only |
| "I only want the prompt" | It gives you the prompt to use anywhere, and does no other work |

Rage starts by showing you every prompt first. After you approve five in a row without changes,
it asks whether you'd like it to start right away from then on.

## How it works

1. **Lists your ideas**, so that none get lost.
2. **Finds the industry.** If it can't tell what you want made, it asks before doing anything.
3. **Sends out researchers.** One to four subagents, one model tier below the one you're using,
   look up the right terms and current best practices. For example, Opus sends Sonnet.
4. **Writes the prompt** and checks it against your list of ideas.
5. **Shows it to you** and waits for your OK.

## What it covers

| Creative | Business | Technical and professional |
|---|---|---|
| Game design | Marketing and sales | Software, apps and websites |
| Video and editing | Online stores and retail | Data and analytics |
| 3D and animation | Finance and business planning | Manufacturing and logistics |
| Graphic design | HR, operations and support | Construction and real estate |
| Music and audio | Food, hospitality, travel, events | Healthcare, fitness and wellness |
| Writing | | Legal |
| | | Education and training |

Something else? Rage researches the field from scratch.

## Good to know

- **It uses extra tokens.** In testing, the research for one short request used about 185,000
  subagent tokens and took about a minute and a half. Skip it for quick questions and small edits.
- **It's new.** It has been tried on four sample requests. It has not been measured against
  plain prompts, and the "start right away" mode hasn't been tested yet.
- **Subagents depend on the app.** Where Claude can't open them, it does the research itself.
  Where it can't save files between chats, your mode and approval count start over in each chat.
- **Check the important things.** For legal, medical, financial or building work, treat the
  result as a draft and have a qualified person review it.

## Make it your own

Each industry has a short guide in [`rage/references`](rage/references). They are plain text:
everyday phrases matched to professional terms, best practices, and common mistakes. Edit one, or
add a new one and list it in the table in [`rage/SKILL.md`](rage/SKILL.md).

## License

[MIT](LICENSE). You can use, change and share Rage for free, as long as you keep the copyright
notice and license text with it.

---

Fan inspiration only. This project is not affiliated with or endorsed by xQc or Anthropic.
