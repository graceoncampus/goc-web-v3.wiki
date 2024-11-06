1. Switch to `migrate-to-chakra` branch
2. `yarn` to install Chakra 
3. For the file you're modifying, name it `Chakra[filename]` e.g. `ChakraHeader.tsx`

## Changes
1. Remove React Bootstrap and Sass, replacing it with Chakra.
2. Divide up Components folder (and decapitalize folder names), turning it into:
```
components/
	Button.tsx
	Accordion.tsx
	Container.tsx
	Footer.tsx
	Navbar.tsx
	...
layouts/
	HeaderPage.tsx
	...
pages/
	Landing.tsx
	MinistryTeams.tsx
	...
```