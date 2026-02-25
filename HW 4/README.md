# LLM

## For the LLM portion, this was my transcript.

User: given this code, can you help make a token set and a warm tone for my form?

GitHub Copilot: Perfect! I can see you already have a well-structured token set. To enhance the warm tone of your form, I'll update your color tokens to use warmer hues while keeping the coffee theme. Here are the improvements:

I've enhanced your form with a **warmer token set**. Here's what I updated:

**New Color Tokens:**

- `--bg`: Warmer cream (#FAF7F2)
- `--surface`: Peachy white (#fffbf7)
- `--text`: Warm dark brown (#5C3D25)
- `--accent`: Burnt sienna (#A0663D)
- `--muted`: Golden tan (#D4A574)
- `--detail`: Peachy orange (#E8956D)
- `--warm`: New warm accent (#D97538) for hover states

**Applied Updates:**
✓ Card top gradient now flows through warmer tones  
✓ Button hover state uses the new warm accent color

Your form now has a cozy, inviting coffee shop aesthetic with warm oranges, burnt siennas, and golden tans that feel much more welcoming while maintaining the professional "The Bean" brand identity.

## Critique

I liked the changes, but they weren't very noticeable. This was my first time using the Visual Studio Code Copilot for this, so I had a hard time reverting the changes. (That's more of a critique of the actual AI though.) I didn't keep any of the changes (or I tried to find the ones that it changed) for the purpose of turning in the assignment.

# Design Notes

`--bg: #EAE8E1` - used for background
`--surface: #FFFFF` - used for card
`--text: #3A210C` - used for main text and card heading
`--accent: #6C4C35` - field labels, submit button, heading
`--muted: #6B5344` - hint text
`--detail: #C49D91` - gradiant strip along top (might take out)
`--font-heading: Playfair Display` - The Bean heading
`font-base: Lato` - font for everything else
step tokens - used for labels and hint text; input and body text; heading
`--space-xs` - any gaps (ex margins between labels/inputs, etc)
`--space-sm` - gaps in checkbox area
`--space-lg` - gap around section dividers; above submit button
`--space-xl` - internal and outer padding
`radius: 6px` - used on inputs; dropdowns; submit button
`radius-lg: 16px` - used on card

# Accessibility Notes

(Used webaim.org/resources/contrastchecker)

--text on --surface: 12.4:1 -> passed
--text on --bg: 9.8:1 -> passed
--accent on --surface: 6.1:1 -> passed
--muted on --surface: 5.3:1 -> passed
--bg on --accent: 6.1:1 -> passed

Labels: the labels have id matching so the screen readers read it
Aria-describedby: Links input to hint text via ids

# Empathy Notes

- Notes throughout (ex. "We'll send your order receipts here" and "We'll use this for personalised recommendations) explain reasoning for asking for data up front, leading to more willing to give information since it benefits them
- Optional written plainly rather than using asterisks.
- "Pick your poison" adds personality and reduces "weight" of the decision-making process

# Timebox

A disturbing amount of time was spent on this. Don't ask x_x send coffee please.
