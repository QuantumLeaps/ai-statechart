## Brought to you by:
[![Quantum Leaps](https://www.state-machine.com/attachments/logo_ql_400.png)](https://www.state-machine.com)
<hr>

[![GitHub](https://img.shields.io/github/license/QuantumLeaps/ai-statechart)](https://github.com/QuantumLeaps/ai-statechart/blob/main/LICENSE)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24519410.svg)](https://doi.org/10.5281/zenodo.24519410)

# Linear Statechart Notation: State machine modeling for the AI era

Interactive demonstration of the Linear Statechart Notation, designed for **collaboration between humans and AI**. Instead of state boxes nested inside boxes, with transitions running willy-nilly between them, the notation draws a state machine as an outline, like a modern file explorer. The drawing is computed from a model that stores no geometry.

<p align="center"><a href="https://www.state-machine.com/ai-statechart" title="Open the interactive demo"><img src="img/ai-statechart.png" alt="The toaster-oven state machine: (a) conventional two-dimensional diagram and (b) the same state machine in the Linear Statechart Notation"/></a></p>
<p align="center"><i>The same state machine in the conventional notation (left) and in the Linear Statechart Notation (right). Click to open the demo.</i></p>

- **Try it:** https://www.state-machine.com/ai-statechart
- **6-minute video:** https://youtu.be/eAPwT5HY15Y?si=mUox66c_2wJlXal_
- **Paper:** M. Samek, "State Machine Modeling for the AI Era: The Linear Statechart Notation", preprint, 2026. https://doi.org/10.5281/zenodo.24519410
- **Origin:** "Linear statechart notation", blog post, 2010. https://www.state-machine.com/linear-statechart-notation

# How it works

- A state is a row with its name and a horizontal line, its *rail*. Nesting is shown by indentation.
- Everything a state does is listed under its name: entry and exit actions, initial transition, history, and every transition it handles.
- Every transition leaves its row, runs up or down in a vertical lane, and ends with an arrowhead on the rail of its target state. Transitions to the same state share one lane, like wires in a schematic.
- Composite states fold and unfold like code blocks in an editor. Folding never moves a lane: a folded state's rail shows a hollow dot where a transition leaves from inside it, and a hollow arrowhead where a transition enters one of its hidden substates.
- The drawing is computed from the model by fixed rules, so it changes only where the model changes, and a model written or edited by an AI assistant can be drawn immediately.

<p align="center"><a href="https://youtu.be/eAPwT5HY15Y?si=t0qHMD-pr2Crl4Ta" title="Linear Statechart Notation video"><img src="img/vid_ai-statechartl.webp" alt="Linear Statechart Notation video"/></a></p>
<p align="center"><i>6-minute Linear Statechart Notation video</i></p>

# Using the demo

In the [demo](https://www.state-machine.com/ai-statechart) you can:

1. pick an example model (toaster, PELICAN or QHsmTst), or open any `.qmodel` file, such as the other models in `models/` or your own;
2. fold states, switch outline levels, and hover over or select states and transitions (the drawing and the XML highlight each other);
3. edit in the drawing (add states and transitions with **+ State** and **+ Transition**, move states, transitions and choice segments up or down, delete them, rename, retarget arrows) or edit the XML text: the drawing follows every edit, and one Undo/Redo covers both.

The demo page has a **Quick guide** with all the details. On phones, the demo is read-only.

# What is here

| Path | Content |
|---|---|
| `index.html` | The demo: open it in a web browser (no build, no server needed). |
| `js/qmodel-xml.js` | Reader, canonical writer and checker of the QModel file format (plain JavaScript, also runs in Node). |
| `js/ops.js` | Editing operations in the drawing as minimal edits of the model text. |
| `schema/qmodel-1.xsd` | XML schema of the QModel file format. |
| `models/toaster.qmodel` | The toaster oven, the running example of the paper (Figs. 1, 3, 5). Default model of the demo. |
| `models/pelican.qmodel` | The PELICAN (PEdestrian LIght CONtrolled) crossing, with a nested choice (Figs. 4, 11). |
| `models/qhsmtst.qmodel` | QHsmTst, a contrived test model with every kind of transition and up to four levels of nesting. |
| `models/pelican-briefs.qmodel` | The PELICAN crossing with a brief (a leading `// comment`) on each action, as in Fig. 10. |
| `models/pelican-choice.qmodel` | An excerpt of the PELICAN crossing with only the state pedsFlash and its nested choice, as in Fig. 9. |
| `img/` | Images for this README and for link previews of the demo page. |

# Status

This is the reference implementation of the notation described in the [paper](https://doi.org/10.5281/zenodo.24519410). Version 0.1.0 refines folding beyond version 1 of the paper (see below), in response to feedback from people who tried the demo. Coming next: a guided tour of the paper's figures, and support for trying the notation with your own AI assistant. Feedback is welcome (see below).

# Version history

## 0.1.1 (2026-12-18): adding states and transitions

Users thought the models could not be edited, because nothing on the toolbar added anything. Now:

1. **+ State** (key `s`) adds a state right after the selected one, as its next sibling; `Tab` then moves it under the state above it. With nothing selected, it adds a top-level state. (Before, a state could only be added in the XML.)
2. **+ Transition** (key `t`, previously the only way) adds a transition to the selected state: type `TIMEOUT -> off`, `A, B -> off`, or just `TIMEOUT` for an internal transition. The new state or transition is selected right away.
3. The input shows an example instead of a format that looked like a filled-in value. On an error, it stays open with the text typed so far and shows the full message next to it.

## 0.1.0 (2026-12-17): folding that keeps the drawing stable

Feedback from the first users: folding a state hid every transition leaving from inside it, so a folded state looked like a dead end, and the lanes jumped around on every fold. Folding now works as follows:

1. **Lanes never move.** Lanes are assigned once, on the fully unfolded model, and every folded view keeps them in place, so a reader can rely on where things are. (Version 1 of the paper reassigned the lanes after every fold.)
2. **Transitions out of a folded state are drawn.** A transition from inside a folded state leaves from that state's rail, marked with a **hollow dot**. (In version 1 of the paper, such transitions were not drawn.) The transitions of a folded choice leave from its trigger row in the same way.
3. **Transitions into hidden substates are marked.** A transition whose target is hidden inside a folded state ends on that state's rail with a **hollow arrowhead**; a transition to the folded state itself keeps its solid arrowhead. Hollow always means "the real end is hidden".
4. A transition with both ends inside the same folded state is not drawn.
5. **Outline levels start at the first useful one.** The view of the top-level states alone is rarely useful and is no longer offered: Level 1 now shows the top-level states with their contents and direct substates (the former Level 2), and so on.
6. **Simpler tooltips.** A row shows the name of its transition: the source state and trigger, such as `s1:B` (`s1:D[]` for a choice segment, `s1:init`, `s1:hist`). A lane shows its real target and every transition that ends there, such as `-> s211`, `s1:F`, `s11:G`. A lane's tooltip is the same anywhere along it and under any folding. Tooltips no longer show actions or guard code.
7. Slightly larger arrowheads.

## 0.0.2 (2026-11-25)

Editing in the drawing (move, delete), intro and quick guide on the demo page, link previews.

## 0.0.1 (2026-11-24)

First public version, published with version 1 of the paper.

# Licensing
The code is [licensed](LICENSE) under the MIT open source license. The notation itself is disclosed as prior art in the paper and is free for anyone to use.

# Comments/Discussion
If you'd like to discuss the Linear Statechart Notation or this demo, please use the ["Issues" tab](https://github.com/QuantumLeaps/ai-statechart/issues).

# How to Help this Project?
Please feel free to clone, fork, and make pull requests to improve the demo.
If you like this project, please give it a star
(in the upper-right corner of your browser window):

<p align="center"><img src="img/github-star.jpg"/></p>
