# Framewise licensing and product direction

Decision brief, 2 December 2026. The recommendation is to park a general-purpose Framewise release and test a narrower idea first. Can a coding agent turn real product captures into a branded demo that stays easy to revise after the product changes?

## What can ship

| Intended use                                                                      | Practical reading                                                                                                                                                                                                                                                                                                          |
| --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| An individual or eligible company of up to three people makes a commercial video  | Official Remotion permits this under its free license. The finished video can be published.                                                                                                                                                                                                                                |
| A for-profit employer with four or more people makes production videos internally | The employer generally needs a Company License, even if a single employee runs the renderer. Remotion provides a separate exception for noncommercial evaluation.                                                                                                                                                          |
| Framewise publishes its current renderer as an MIT toolkit                        | Redistribution rights for the ported spring solver remain unresolved. The upstream license restricts licensing or relicensing a derivative toolkit. Giving a copy away under MIT still grants a license. The standard Company License grants the same permitted uses, so a paid seat alone does not resolve this question. |
| An independently authored renderer is released for use at companies of any size   | This is feasible in principle. Document the origin and license of the implementation, assets, and dependencies. A frame-indexed timeline and spring physics can be implemented independently.                                                                                                                              |

See the [Remotion license in effect at the first Framewise commit](https://github.com/remotion-dev/remotion/blob/0fdd2110fe759ae64a5089a557a623944c1a79f3/LICENSE.md), [current terms](https://www.remotion.dev/docs/terms), and [headcount and client-use FAQ](https://www.remotion.dev/docs/license/faq). The legal baseline used here is the [New Zealand Copyright Act 1994](https://www.legislation.govt.nz/act/public/1994/143/en/latest/), particularly sections 14, 16, 29 and 80C. Employer ownership and any separately negotiated permissions depend on the facts of the particular project.

## Evidence and outstanding rights questions

The August 2026 provenance review identifies Remotion as the upstream. A source comparison shows that the spring solver shares function structure, animation state fields, a 64 ms timestep cap, validation wording and a sequence of intermediate calculations with Remotion. Later performance work and a clamping fix leave those details recognizable. The absence of a Remotion package dependency does not resolve the origin of code already in the repository. [Historical upstream solver](https://github.com/remotion-dev/remotion/blob/0fdd2110fe759ae64a5089a557a623944c1a79f3/packages/core/src/spring/spring-utils.ts) · [Framewise provenance review](https://github.com/joshmcadams/framewise/blob/1c8a59ce4e710e17cc92e1d7a8528c211f65b064/docs/PROVENANCE.md)

The August changes narrowed the MIT grant to original work and added notices for the React Native ancestry of interpolation and easing. Before distributing the engine, compare both modules to the permissively licensed originals for additions introduced by Remotion, and check the other modules, documentation examples and demo assets. The source review was partial. The public GitHub repository already exposes the historical solver. The package's private flag prevents npm publication and has no effect on GitHub visibility. [Third-party notices](https://github.com/joshmcadams/framewise/blob/1c8a59ce4e710e17cc92e1d7a8528c211f65b064/THIRD-PARTY-NOTICES.md)

If retaining or redistributing the port matters, seek written permission covering that specific educational repository and the intended downstream rights, or have IP counsel review it. For an independent engine, start with behavioral requirements and independent references, use an implementer isolated from the port where practical, and record provenance. Having an agent paraphrase the existing function would preserve the provenance problem. A replacement can support future releases while permission for historical copies remains a separate question.

## Where a model helps

A generative video model can turn a prompt and reference imagery into an original clip and accept conversational edits. A coding agent can compose existing screenshots with a browser and FFmpeg, or use an established renderer. Remotion already offers an agent integration. These options make a general-purpose renderer difficult to justify for a single promotional clip. [Google video generation](https://ai.google.dev/gemini-api/docs/video) · [Remotion Codex plugin](https://www.remotion.dev/docs/agents/codex-plugin)

The opportunity is repeatable editing of accurate product footage. Let the agent choose the sequence, write captions and adjust timings. Let a renderer preserve the source screenshots, audio placement and approved layout. The audience gets an accurate demonstration, and the operator can inspect or repeat a change.

## First experiment

1. Give an agent three real SwatchPress captures showing reference selection, combination and the resulting prototype. Ask it to render a 20-second landscape demo using official Remotion under an applicable license or a small independent browser-and-FFmpeg script.
2. Replace the second capture and extend its hold by half a second. Check that the opening and closing visuals retain their approved content, the soundtrack remains synchronized and UI text matches the source captures.
3. Render a portrait edition. Review cropping, caption placement and legibility at the intended size.
4. Try the same workflow on Scanifest or Hooves. Record which inputs, edits and rendering steps repeat. Build a narrow tool callable by an agent only if the second product demonstrates enough reuse to justify maintaining it.

A successful first run delivers the clips and their editable source. That result has immediate value even if Framewise remains an educational repository.
