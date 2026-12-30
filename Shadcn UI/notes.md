# Shadcn UI

## Facts
- ```<body className={`dark`}>``` changes to dark mode in Shadcn UI.
- In shadcn/ui, dark mode is controlled by the `dark` class on `<html>` or `<body>` (CSS variables).
- In shadcn/ui, dark theme styles are defined under the `.dark` selector in `styles/globals.css`.
- On Windows when using shadcn presets with URLs → use CMD, not PowerShell.
- Shadcn needs WireGuard as Protocol in VPN to work in my country (Myanmar).
- Base UI and Radix UI are different libraries with different DOM behaviors, even though their APIs look similar.
- Hydration errors aren’t always SSR issues, they can happen when incompatible UI libraries (e.g., Base UI vs Radix UI) are mixed.
- In shadcn/ui, `background` defines the main surface, `foreground` is primary content on it, `muted` is a subtle surface, and `muted-foreground` is low-emphasis content on muted surfaces, all adapting automatically to light and dark themes.
- Shadcn/ui’s purpose is to avoid hard-coded Tailwind color utilities (like `dark:`) by using semantic, theme-aware CSS variables.
- Shadcn/ui provides a theme-aware color system that automatically adapts to light and dark modes, so you don’t need to manually adjust colors.
- In Base UI, ```PopoverTrigger``` already renders a <button>. You cannot place another <button> inside it (invalid HTML). asChild is not supported in Base UI. HTML has strict rules → no nested <button>. Violating this → hydration errors in React/Next.js. The Correct Approach is use the existing ```PopoverTrigger``` as your button and Apply your button styles directly to it.
- If you encounter hydration or nested descendant errors `<button>` inside `<button>`, use `buttonVariants()` to apply the styles directly to the primitive trigger component.
- When choosing Base UI, shadcn/ui components use Base UI's APIs and primitives to handle component behavior and interactions.
- In shadcn/ui, background and foreground are complementary theme tokens:
 - For backgrounds (bg-):
   - bg-background → Light in light mode, dark in dark mode.
   - bg-foreground → Dark in light mode, light in dark mode.
 - For text (text-):
   - text-foreground → Dark in light mode, light in dark mode.
   - text-background → Light in light mode, dark in dark mode.
 - These colors automatically adapt when switching between light and dark themes.
- shadcn/ui provides semantic color tokens such as `background`, `foreground`, `muted`, `muted-foreground`, and `primary`, which can be used through Tailwind utility classes like `bg-background` and `text-foreground`.
- In shadcn/ui, adding the `dark` class to the root element activates dark mode, applying the dark theme's CSS variable values.
- You can create multiple switchable themes using shadcn's semantic color tokens, such as `foreground` and `muted-foreground`, and customize them by overriding CSS variables.

## Syntax
**Shadcn using custom font**
```css 
@import url('https://fonts.googleapis.com/css2?family=Playwrite+AU+NSW:wght@100..400&display=swap');

@theme inline {
  --font-heading: "Playwrite AU NSW", cursive; 
} 

@layer base {
  .font-heading {
    font-family: var(--font-heading);
  }
}
```
- In globals.css with shadcn ui, defining `--font-heading` + `.font-heading` creates a custom font utility
- If you use `--font-sans` at `@theme inline` it change the entire font


**Heading 2**
```js 
 <!-- code here -->
```
- Description

## Terminal Commands
### Shadcn

**My shadcn present**
```cmd
pnpm dlx shadcn@latest create --preset "https://ui.shadcn.com/init?base=base&style=nova&baseColor=neutral&theme=red&iconLibrary=lucide&font=roboto&menuAccent=bold&menuColor=default&radius=default&template=next&rtl=false" --template next
```
- An opinionated shadcn/ui initialization preset for Next.js built as a clean and scalable starting point for modern applications, featuring:
- Style: Nova
- Base color palette: Neutral
- Theme: Red
- Menu accent: Bold
- Icon library: Lucide
- Font: Roboto
- Border radius: Default


**Heading 2**
```bash
 <!-- code here -->
```
- Description


### Terminal tool name 2

**Heading 1**
```bash
 <!-- code here -->
```
- Description


**Heading 2**
```bash
 <!-- code here -->
```
- Description

## Tools
- Notes

## My Confusion & Understanding

-Confusion:Example note

Understanding:Example note

-Confusion:Example note

Understanding:Example note




