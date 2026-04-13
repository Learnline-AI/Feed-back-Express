# Chrome Web Store Listing

## Short description (132 chars max)
Annotate, edit, and send UI feedback directly from any web page to Linear. Design mode with CSS editing, MCP integration for AI agents.

## Detailed description

**Feedback Express** turns your browser into a visual feedback tool. Designers, QA teams, and product managers can annotate any web page, edit CSS live, and send structured feedback to Linear — all without leaving the page.

### Three modes

**Annotate** — Click any element to capture feedback. The extension freezes the page, captures a high-resolution screenshot, and opens a dialog where you write your comment with intent (fix/change/question) and severity (blocking/important/suggestion). Every annotation includes the element's CSS selector, computed styles, React component path, and browser environment.

**Draw** — Draw rectangles on the page to highlight specific areas. The region outline is composited onto the screenshot so developers see exactly what you're pointing at.

**Design** — Select any element and edit its CSS properties live: typography, spacing, colors, layout, shadows, transforms, and more. Changes are tracked with full undo/redo history and exported as structured CSS diffs. Alt-drag to duplicate elements. Double-click text to edit inline.

### Key features

- **60+ design-mode tools** — Inspect computed CSS, edit properties, drag to move, resize, reparent with typography adoption, marquee multi-select, deep-select cycling, spacing measurements, auto-layout conversion (Flex/Grid), constraints panel
- **Styles panel** — Scan the page for all font sizes, families, and colors. Global/Page/Section scoping. Find & Replace across the entire page. Export as JSON, CSS Variables, or CSV.
- **Assets library** — Discover all images, fonts, and inline SVGs used on the page
- **Components tree** — Navigate the DOM hierarchy with React/Preact component detection, keyboard navigation, and search
- **Screenshot annotator** — Draw arrows, rectangles, circles, text, and markers on captures. 5 color presets, adjustable stroke width.
- **Responsive preview** — Preview the page at phone/tablet/laptop viewports with a centered device frame
- **Persist across reloads** — Design changes and annotations survive page reloads
- **Multi-page project view** — Track feedback across multiple pages
- **MCP integration** — 15 tools for Claude Code, Codex, and other AI agents to read annotations, generate reports, and create Linear issues programmatically

### Linear integration

Connect your Linear API key to send feedback directly as issues. Each issue includes:
- Page URL and element selector
- High-resolution screenshot (uploaded as attachment)
- CSS diff for design changes
- Viewport dimensions and browser environment
- Intent and severity mapped to Linear priority and labels

### Privacy

All data stays on your device. Only sent to Linear when you explicitly click "Send to Linear." No analytics, no telemetry, no third-party tracking. See our privacy policy for details.

---

## Screenshots needed (5 required, 1280×800)

1. **State B overview** — full chrome with TopBar, LeftRail, RightSidebar, BottomBar visible. Page content centered. (Use sidebar-dark.png baseline)
2. **Design mode** — element selected with resize handles, Properties panel showing CSS values
3. **Annotate mode** — FbxDialog open with comment textarea, intent/severity selectors
4. **Styles panel** — Typography tab showing font sizes and families with counts
5. **Components tree** — tree expanded showing DOM hierarchy with component names

## Category
Developer Tools

## Language
English
