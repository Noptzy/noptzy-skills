# Landing surface

Read before building any landing route: jenis web `Landing saja`, or the landing half of `Landing + dashboard`. Dashboard routes stay on the plain rules in `SKILL.md`; nothing below belongs in them.

## Stack

| Layer | Tech |
|---|---|
| Components | Aceternity UI, installed with the shadcn CLI from its registry; shadcn/ui base components fill the gaps through the same CLI |
| Animation | `motion` (`motion/react`) |
| Smooth scroll | Lenis (`lenis/react`) |
| Animated icons | `react-useanimations` (Lottie) |
| Static icons | the project's one icon library (`SKILL.md` §11); brand logos from `simple-icons` |

This is the agreed default for every landing. When the user names something else, theirs wins (`noptzy-web-ui-picker` §0); record the change in `.claude/keputusan-proyek.md`.

## Aceternity through the shadcn CLI

`components.json` carries the registry:

```json
{ "registries": { "@aceternity": "https://ui.aceternity.com/registry/{name}.json" } }
```

- Find: `npx shadcn@latest search @aceternity -q <word>`. Read before installing: `npx shadcn@latest view @aceternity/<name>`.
- Install: `npx shadcn@latest add @aceternity/<name>`. The registry is the source; hand-copying from the website drifts from it.
- Aceternity is the landing's one foundation. Reach for another registry (21st.dev, Magic UI) only for an effect Aceternity lacks, and adapt it the same way.

Every installed component is **adapted inside `components/ui/` before a feature uses it** (`noptzy-web-ui-picker` §4). Adapted means all of:

1. kebab-case file name, comment-free, `.tsx`, `: ReactElement` on exports.
2. Colours, radii and shadows from the project tokens in both themes, replacing its `neutral-*` / `slate-*` / hex palette and any gradient text.
3. Icons switched to the project's icon library; the extra icon package the registry pulled in is uninstalled.
4. Next-only APIs swapped for Vite + TanStack equivalents: `next/image` → `<img>` with width, height and `loading="lazy"`, `next/link` → TanStack `Link`; `"use client"` removed.
5. Idle cost removed: a `requestAnimationFrame` loop runs only while the pointer is inside or the effect is on screen, then stops. three.js, canvas and video effects load through `React.lazy`, out of the initial chunk.
6. Reduced motion gives a still, finished state.
7. Hover-only effects get a touch equivalent or a static state, checked at 360 px.

## motion

- `<MotionConfig reducedMotion="user">` at the root.
- Named variant objects (`SKILL.md` §11), one easing and duration scale for the whole landing, e.g. ease `[0.22, 1, 0.36, 1]`, 150–500 ms for state changes, up to 900 ms for scroll reveals.
- Scroll reveals use `whileInView` with `viewport={{ once: true }}`, animating transform and opacity.
- A clip-path reveal observes an **unclipped wrapper** with `useInView`: Chrome's IntersectionObserver counts the element's own clip-path, so a fully clipped element never reports itself visible and stays hidden.

## Lenis with TanStack Router

The router keeps `scrollRestoration: true`. In-page links pass `hashScrollIntoView: false` and Lenis scrolls to the anchor.

Two failures need code, because Lenis keeps its own scroll target across page changes:

- **Glide carries over.** Opening a page while Lenis is still easing toward the old target pulls the new page down, all the way to the bottom on a short page. Fix: on the router's `onRendered`, whenever the path changed, jump Lenis to where the router put the window: `lenis.scrollTo(window.scrollY, { immediate: true, force: true })`. `lenis.reset()` is private in the Lenis 1.3 typings and fails `tsc`.
- **Trackpad momentum carries over.** Wheel events keep arriving for a second or more after the click. Fix: from `onBeforeNavigate`, drop wheel events until the stream pauses for 150 ms. Lenis leaves a filtered event to the browser, so the filter calls `preventDefault()` itself.

`libs/lenis/`:

```ts
import type Lenis from "lenis"
import type { AnyRouter } from "@tanstack/react-router"

type TLocationChange = { pathChanged: boolean; toLocation: { hash: string } }

const wheel = { last: 0, hold: false }

export function filterWheel(data: { event: Event }): boolean {
	if (data.event.type !== "wheel") return true
	const gap = data.event.timeStamp - wheel.last
	wheel.last = data.event.timeStamp
	if (wheel.hold && gap < 150) {
		if (data.event.cancelable) data.event.preventDefault()
		return false
	}
	wheel.hold = false
	return true
}

export const LENIS_OPTIONS = {
	lerp: 0.12,
	anchors: { offset: 0 },
	stopInertiaOnNavigate: true,
	virtualScroll: filterWheel,
}

const isPageChange = (event: TLocationChange): boolean => event.pathChanged && !event.toLocation.hash

export function syncLenisWithRouter(router: AnyRouter, lenis: Lenis): () => void {
	const offBefore = router.subscribe("onBeforeNavigate", (event) => {
		if (isPageChange(event)) wheel.hold = true
	})
	const offRendered = router.subscribe("onRendered", (event) => {
		if (isPageChange(event)) lenis.scrollTo(window.scrollY, { immediate: true, force: true })
	})
	return () => {
		offBefore()
		offRendered()
	}
}
```

`<ReactLenis root options={LENIS_OPTIONS} />` and the `syncLenisWithRouter` subscription sit in one provider in `components/ui/`, where library hooks and effects are allowed. Dialogs call `lenis.stop()` on open and `lenis.start()` on close. Under reduced motion Lenis already drops the easing and jumps straight to the target (`respectReducedMotion`, on by default in Lenis 1.3).

## react-useanimations

- One deep import per animation (`react-useanimations/lib/mail`), so unused animations stay out of the bundle.
- `strokeColor="currentColor"`, so the icon follows the text colour in both themes.
- The `render` prop puts the hover and click events on the whole control, so hovering anywhere on the button plays the icon.
- `interaction="hover"` for buttons; `"click-toggle"` with `active` for a menu toggle; a two-state icon (sun and moon) swaps `animation` and `key` together.
- Wrapped once in `components/ui/icon-button.tsx`; feature code imports the wrapper.

```tsx
export function IconButton({ animation, href, children }: TIconButtonProps): ReactElement {
	return (
		<UseAnimations
			animation={animation}
			interaction="hover"
			size={18}
			strokeColor="currentColor"
			render={(eventProps, animationProps) => (
				<a href={href} className={buttonVariants({ tone: "primary" })} {...eventProps}>
					<span {...animationProps} />
					{children}
				</a>
			)}
		/>
	)
}
```

## Done

```
[ ] every Aceternity component adapted: all seven points above
[ ] Lenis resets on page change and drops leftover momentum; Back restores the position; hash links land on their section
[ ] Lottie icons through the wrapper, currentColor, events on the whole control
[ ] both themes, 360 px and reduced motion checked
[ ] initial JS within the SKILL.md §16 budget, read from the vite build output; heavy effects lazy-loaded
[ ] title, description, canonical, Open Graph and favicon exist for every public landing route; how crawlers and link previews receive them (prerender, a separate static landing, or client-only) is recorded in `.claude/keputusan-proyek.md`; audited with `fixing-metadata`
[ ] accessibility pass with `fixing-accessibility`: landmarks, keyboard order, visible focus, labels, contrast in both themes
[ ] motion performance pass with `fixing-motion-performance`: only transform and opacity animate, no layout thrash, Lenis and effects idle off-screen
```
